# n8n + MCP Copilot

A retrieval-augmented AI assistant for engineers building automations with
[n8n](https://n8n.io) and the [Model Context Protocol](https://modelcontextprotocol.io).

Answers from the official documentation, cites its sources, and includes an
evaluation harness for retrieval and answer quality.

> **Built as a focused weekend project to ship a production-shape RAG system
> end-to-end: ingestion → embedding → retrieval → generation → evaluation,
> with documented trade-offs in `DECISIONS.md`.**

---

## Architecture

```
┌──────────────┐     ┌──────────────┐     ┌──────────────────┐
│ Docs sources │ ──▶ │  Ingestion   │ ──▶ │  Postgres +      │
│ (n8n, MCP)   │     │ scrape→chunk │     │  pgvector        │
└──────────────┘     │ → embed      │     │  (1536-dim)      │
                     └──────────────┘     └────────┬─────────┘
                                                    │
                          ┌─────────────────────────┘
                          ▼
                   ┌─────────────┐     ┌──────────────┐     ┌────────────┐
                   │  Retriever  │ ──▶ │  Generator   │ ──▶ │ Streamlit  │
                   │ cosine top-k│     │ gpt-4o-mini  │     │    UI      │
                   │             │     │ + citations  │     │            │
                   └─────────────┘     └──────────────┘     └────────────┘

                                                                  ▲
                          ┌──────────────────────┐                │
                          │ Evaluation Harness   │ ───────────────┘
                          │ precision@k, MRR,    │
                          │ LLM-as-judge         │
                          └──────────────────────┘
```

## Stack

| Layer        | Choice                                  | Why                                      |
|--------------|-----------------------------------------|------------------------------------------|
| Vector store | PostgreSQL + pgvector                   | Self-hosted, no ext. service, enterprise |
| Embeddings   | OpenAI `text-embedding-3-small` (1536d) | $0.02/1M tokens, strong quality          |
| Generation   | OpenAI `gpt-4o-mini`                    | Good cost/quality for documentation Q&A  |
| Orchestration| LangChain + LangGraph (agentic mode)    | Industry-standard, swappable             |
| UI           | Streamlit                               | Fast to ship, good for demos             |
| Eval         | Custom harness + LLM-as-judge           | Reproducible numbers                     |

See `DECISIONS.md` for the trade-offs behind each choice and what is still open.

## Quick start

### Prerequisites
- Python 3.11+
- Docker + Docker Compose
- OpenAI API key (embeddings, generation and judge)

### Setup

```bash
# 1. Clone & enter
git clone https://github.com/joaquinbarrientoscr/n8n-mcp-copilot && cd n8n-mcp-copilot

# 2. Python env
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# 3. Env vars
cp .env.example .env
# edit .env: paste your OPENAI_API_KEY

# 4. Start Postgres + pgvector
docker compose up -d

# 5. Ingest the docs (5–15 min depending on MAX_PAGES_PER_SOURCE)
python -m ingestion.ingest

# 6. Launch UI
streamlit run ui/app.py
```

Open <http://localhost:8501>.

### Evaluation

```bash
python -m eval.run_eval
```

Reports `precision@k`, `recall@k`, `MRR` for retrieval and a
faithfulness/relevance score (LLM-as-judge) for generation.

---

## Status

**Working**
- Ingestion of the n8n and MCP docs, with fixed-size or semantic chunking
- Cosine retrieval on pgvector, with a filter by source
- Answers with source citations, and a refusal when the docs don't cover the question
- LangGraph agent (classify → refuse, clarify or retrieve → generate), run with
  `python -m agents.retrieval_agent "your question"`. The Streamlit UI calls
  retrieval and generation directly.
- Evaluation harness: precision@k, recall@k, MRR and LLM-as-judge

**Open**
- Publish a baseline eval run. The eval set has 15 queries so far.
- Compare fixed-size and semantic chunking, and sweep `top_k`
- Reranking (`retrieval/rerank.py` is a passthrough for now)
- Query rewriting and hybrid search

---

## Project layout

```
n8n-mcp-copilot/
├── docker-compose.yml          # Postgres + pgvector
├── db/init.sql                 # Schema (documents, chunks tables)
├── ingestion/
│   ├── scrape.py               # Pull docs from n8n + MCP
│   ├── chunk.py                # Fixed-size and semantic chunking
│   ├── embed.py                # OpenAI embeddings
│   └── ingest.py               # End-to-end orchestrator
├── retrieval/
│   ├── vector_store.py         # pgvector interface
│   ├── retriever.py            # Top-k similarity search
│   └── rerank.py               # Reranker hook (passthrough for now)
├── generation/
│   ├── prompts.py              # System prompts with citation rules
│   └── generator.py            # Answer generation with context
├── agents/
│   └── retrieval_agent.py      # LangGraph agent
├── eval/
│   ├── metrics.py              # precision@k, recall@k, MRR
│   ├── llm_judge.py            # Faithfulness/relevance scoring
│   └── run_eval.py             # Eval runner
├── data/eval/eval_set.jsonl    # Ground truth (15 queries)
├── ui/app.py                   # Streamlit interface
└── DECISIONS.md                # Trade-offs and open items
```

---

## License

MIT — built by [Joaquín Barrientos](https://joaquinbarrientoscr.com).
