# Engineering Decisions

> Each decision lists the alternatives considered and the trade-off that drove
> the choice. Anything marked **Open** has not been built or measured yet.

---

## D-001: Vector store — Postgres + pgvector

**Decision**: PostgreSQL with the `pgvector` extension.

**Alternatives considered**:
- **Pinecone** — managed, fast, but external dependency and pricing tier per project.
- **Chroma** — easy local setup, but less production-grade indexing options.
- **Weaviate** — feature-rich, but heavier ops overhead.
- **FAISS (flat file)** — fastest local, but no SQL, no metadata filtering.

**Trade-off**: Picked pgvector for self-hosted control, no monthly cost, native
SQL filtering on metadata, and because every team running enterprise software
already operates Postgres — minimal new infra to learn.

**Cost of being wrong**: At <1M chunks, pgvector with IVFFlat is more than fast
enough; if scale demands sub-100ms p95 over 10M+ chunks, migration to a
dedicated vector DB is a known path.

---

## D-002: Embedding model — OpenAI `text-embedding-3-small`

**Decision**: OpenAI's `text-embedding-3-small`, 1536 dimensions.

**Alternatives considered**:
- **`text-embedding-3-large` (3072d)** — higher quality, ~6× cost.
- **Voyage `voyage-3`** — strong on code/technical text but extra API key.
- **`sentence-transformers/all-MiniLM-L6-v2` (local, 384d)** — free, but lower quality.

**Trade-off**: `text-embedding-3-small` hits the cost-quality sweet spot for a
mid-size technical corpus ($0.02/1M tokens). Easy to swap later via `.env` —
the schema stores `EMBEDDING_DIMENSION` and the code reads it.

**Open**: compare MRR against `voyage-3` on the same eval set.

---

## D-003: Chunking strategy — fixed-size by default

**Decision**: Fixed-size chunks of about 512 tokens with 50 of overlap
(approximated as 4 characters per token).

**Alternatives considered**:
- **Semantic chunking** (LangChain `SemanticChunker`) — splits at semantic
  boundaries, but needs extra embedding calls and is slower to ingest.
  Implemented and available with `--strategy semantic`.
- **Markdown-aware** — split on `##` headers; good for docs but brittle if the
  source HTML→MD conversion is messy. Not implemented.

**Trade-off**: Fixed-size is simple, predictable and cheap to re-run, which
makes it a reasonable baseline.

**Open**: the two strategies have not been compared yet. The
`chunking_strategy` column lets both live in the same database, so the eval
harness can run against each one.

---

## D-004: Top-k retrieval — k = 5 by default

**Decision**: `top_k = 5`, as a starting point that keeps the LLM context small.

**Open**: sweep `top_k ∈ {3, 5, 10}` and record precision@k and recall@k.

---

## D-005: Reranking — not implemented

**Current state**: `retrieval/rerank.py` is a passthrough and
`RERANK_ENABLED` is `false` by default.

**Planned approach**: Two-stage retrieval — pull top-20 by cosine, rerank with
a cross-encoder or Cohere `rerank-3`, keep top-5, and measure the change in
precision@5.

---

## D-006: Generation prompt — citation enforcement

**Decision**: The system prompt requires the model to cite source URLs inline
for every claim, and to say "I don't know" rather than guess if retrieval
returned nothing relevant.

**Why**: Hallucination is the dominant failure mode for documentation RAG.
Citation requirements + a strong refusal rule are the simplest non-eval
guardrails.

**Limit**: Citation accuracy is not (yet) automatically verified — only
faithfulness via LLM-as-judge. A future pass could parse citations and
validate they match retrieved chunks.

---

## D-007: Evaluation — LLM-as-judge for answer quality

**Decision**: Use `gpt-4o-mini` to score faithfulness (grounded in context?)
and relevance (answers the question?) on a 1–5 scale.

**Risk**: The same model generates and judges, which adds bias. For a
public-facing product, the judge should come from a different model family.

---

## D-008: Stack omissions (intentional)

- **No hybrid search (BM25 + vector)**: Would likely improve precision on
  literal keyword matches. Skipped for time.
- **No query rewriting**: Single-turn retrieval only. Multi-turn refinement
  is a natural next addition.
- **No streaming**: UI returns full response; streaming token-by-token is a
  UX nicety, not a quality lift.
- **No auth/rate-limiting on the demo**: This is a portfolio project, not
  multi-tenant production. Documented as a "next steps" item.

## D-009: Two-phase ingestion for resilience

**Problem discovered**: The current ingestion pipeline does scrape → chunk → embed
in a single loop, persisting to DB only when a flush batches 500 chunks. On the
first ingestion run a failure in the embed step (invalid OPENAI_API_KEY placeholder)
aborted the entire pipeline mid-way, losing all in-memory scraped content from
both n8n (150 pages) and MCP (10 pages partial). Re-running required re-scraping
from zero.

**Proposed redesign**: Split the pipeline into two independent phases:
1. **Scrape-and-persist**: scrape pages and immediately upsert into the
   `documents` table with `raw_content`. No chunking or embedding in this phase.
2. **Chunk-and-embed**: read documents from DB that don't yet have chunks for
   the target `chunking_strategy`, process them, write chunks back. Idempotent
   and resumable.

**Why it matters**: scraping is the most expensive failure to recover from
(network I/O, rate-limited, slow). Embedding failures are cheaper but more
common (API key issues, rate limits, transient errors). Decoupling means a
failure in the cheap phase doesn't trash the expensive phase.

**Alternatives considered**:
- *Checkpoint scraping to disk* (JSONL per page before embedding): works, but
  adds a parallel storage layer to manage. Postgres-only is cleaner.
- *Retry embedding with backoff*: handles transient errors but doesn't help
  with hard failures like wrong API keys or schema mismatches.

**Status**: Identified, not yet implemented.

**Risk if not addressed**: Any future ingestion failure mid-embedding wastes
the full scraping time (3–15 min depending on MAX_PAGES). Low impact for
one-off runs, higher impact when iterating on chunking strategies — each
strategy re-runs the full pipeline today, including re-scraping the corpus
that didn't change.

## D-010: Corpus coverage — prioritized path ingestion

**Problem discovered**: Initial ingestion with MAX_PAGES_PER_SOURCE=150 took the
first 150 URLs from the n8n sitemap in default order. Eval revealed clear in-scope
queries (e.g., "how do I create a webhook trigger") failed with refusal because
node-specific documentation was never ingested.

**Decision**: Added `_prioritize_urls()` to score each URL by path pattern before
applying MAX_PAGES truncation. High-priority patterns: `/integrations/builtin/core-nodes/`,
`/integrations/builtin/trigger-nodes/`, `/integrations/builtin/credentials/`,
`/hosting/configuration/` and `/integrations/creating-nodes/`.
Raised the limit to 400 pages per source (`MAX_PAGES_PER_SOURCE=400`;
`.env.example` ships with 150).

**Iteration**: Initial broad pattern `/integrations/builtin/` caused app-nodes
(hundreds of pages) to crowd out core-nodes alphabetically. Refined to explicit
sub-paths to guarantee webhook, schedule trigger, IF, and HTTP Request pages
enter the corpus.

**Corpus coverage gaps identified via eval set construction**:
The corpus has strong coverage of:
- Node-specific docs (`/integrations/builtin/core-nodes/`) — webhook, HTTP request,
  code, schedule trigger, IF node all present
- Server configuration (`/hosting/configuration/`) — well covered

Missing from corpus:
- Workflow conceptual guides (`/workflows/`) — only 2 env-var pages present
- Expressions (`/code/expressions/`, `/data/expressions/`) — 0 pages
- Error handling (`/error-handling/`) — 0 pages
- Flow logic (`/flow-logic/`) — 0 pages
- Data transformations (`/data/`) — 0 pages

**Impact on eval**: 5 of the 15 eval queries (workflow concepts) have no relevant
page in the corpus, so the correct behavior is to refuse.

**Open**: the harness scores those 5 queries as 0 on precision, recall and MRR.
They need to be scored separately before quoting any average.

**Next step**: Add `/workflows/`, `/code/`, `/flow-logic/`, `/data/` as
medium-priority patterns in `_prioritize_urls()` and re-ingest to close
the conceptual coverage gap.

## D-011: Multi-tenant knowledge bases — proposed

**Current state**: Documents carry a `doc_type` (`n8n` or `mcp`), and callers can
filter by it.

**Proposal**: Replace it with a `knowledge_bases` table and a
`documents.knowledge_base_id` foreign key, so new knowledge bases can be added
without schema changes.

**Architectural choice**: The caller declares which knowledge bases to search.
Alternative considered: letting the classifier infer the right one from the
query. Rejected for a first version because (a) an explicit choice is more
predictable for users, (b) wrong routing fails silently and is hard to debug,
(c) explicit is easier to migrate to RBAC later.

**Status**: Not implemented.

## D-012: HTML text extraction quality — root cause of ranking failures

**Problem discovered**: During eval, "how do I create a webhook trigger in n8n"
returned content from Facebook integration docs despite the dedicated Webhook
node page being in the corpus. Top-20 retrieval did not include the correct
page at all.

**Initial hypotheses** (all wrong): coverage gap, chunking granularity,
conceptual-vs-operational content mismatch.

**Actual root cause**: BeautifulSoup `get_text(separator="\n")` was inserting
line breaks between inline HTML elements (code, a, strong, em). Natural
sentences like "Use the Webhook node to create webhooks" were fragmenting into
"Use the Webhook node to create / webhooks / ,". Embedding quality of the
resulting text was degraded enough that the conceptual Webhook page never
ranked in top-20.

**Fix**: Unwrap inline elements before extraction:
    for inline_tag in main.find_all(['code', 'a', 'strong', 'em', 'span', 'b', 'i']):
        inline_tag.unwrap()
    main.smooth()
    text = main.get_text(separator="\n", strip=True)

**Lesson**: In RAG, text extraction quality is upstream of everything else.
No amount of reranking, hybrid search, or query rewriting fixes a corpus
where natural sentence flow is broken at ingest time.

**Impact**:
- Before: top-1 = facebookapp/ credentials (sim=0.596), webhook node page absent from top-20
- After: top-1 = webhook-url configuration page (sim=0.564), entire top-10 is webhook/n8n-config related
- Root cause confirmed: BeautifulSoup NavigableString fragmentation after unwrap().
  Fix: main.smooth() consolidates adjacent strings before get_text().

## D-013: Query semantic mismatch — conversational vs documentation vocabulary

**Problem**: Conversational queries like "how do I create a webhook trigger"
return hosting/configuration pages instead of the Webhook node documentation.
Both contain high density of "create", "configure", "webhook", "trigger" but
in different contexts. The node-doc page ranks below config pages in cosine
similarity despite being more relevant to the intent.

**Root cause**: Embedding models encode semantic proximity, not user intent.
Hosting configuration pages have operationally dense text that overlaps
with the query vocabulary at higher similarity than conceptual node docs.

**Proposed solution**: Add a query rewriting node to the LangGraph agent
(classify → rewrite → retrieve → generate). The rewriter transforms
conversational phrasing into documentation-style terms before retrieval.
e.g. "how do I create a webhook trigger in n8n" → "n8n Webhook node usage"

**Status**: Identified, not yet implemented. Clear path forward.

---

## What I'd do next, with more time

1. **Baseline eval** — score correct refusals separately, grow the eval set, and
   publish precision@k, recall@k and MRR.
2. **Vector index** — build the IVFFlat index after ingestion instead of on an
   empty table, tune `lists` and `probes`, and compare against exact search.
3. **Hybrid retrieval** (vector + BM25) for better keyword-match queries.
4. **Query rewriting** — use the LLM to expand or clarify before retrieval.
5. **Citation validation** — parse the generator output and verify every cited
   URL was in the retrieved chunks.
6. **Multi-tenant isolation** — Session ID per user, RLS at the chunk level
   if serving multiple clients.
7. **Observability** — log every retrieval (query, top-k IDs, scores, judge
   verdict) for offline analysis.
8. **Embedding model sweep** at scale — `voyage-3`, `text-embedding-3-large`.
