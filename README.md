# AstraRAG

Agentic Retrieval-Augmented Generation (RAG) platform that answers user queries strictly from an ingested document corpus. A CrewAI agent orchestrates the Q&A flow, retrieves evidence from a Chroma vector store, and returns a structured, source-grounded answer.

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Repository Structure](#repository-structure)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [Usage](#usage)
- [Design Decisions](#design-decisions)
- [Roadmap](#roadmap)

## Overview

AstraRAG implements a two-stage RAG pipeline:

1. **Document ingestion** (`src/rag_doc_ingestion`) — loads PDFs from a documents directory, chunks them into nodes, embeds the chunks, and persists them in a ChromaDB collection.
2. **Agentic question answering** (`src/agents_src`) — a CrewAI crew with a single Question Answer Agent that uses a RAG retrieval tool. The agent is instructed to answer only from retrieved context and to explicitly report when the knowledge source does not contain the required information, which reduces hallucination.

Every answer is returned as a validated Pydantic object containing the answer text, the source files used, the tool invoked, and the rationale.

## Architecture

```text
                 ┌──────────────────────────────┐
  PDF documents  │  Document Ingestion Pipeline │
  (docs_dir) ───▶│  SimpleDirectoryReader        │
                 │  SimpleNodeParser (1024/50)  │
                 │  HuggingFaceEmbedding         │
                 └──────────────┬───────────────┘
                                │ nodes
                                ▼
                 ┌──────────────────────────────┐
                 │  ChromaDB Persistent Client  │
                 │  (doc_vector_store)          │
                 └──────────────┬───────────────┘
                                │ retrieval
                                ▼
┌─────────────┐  ┌──────────────────────────────┐
│  User query │─▶│  CrewAI QA Crew              │
└─────────────┘  │  Question Answer Agent        │
                 │  └─ rag_query_tool (top-k=3)  │
                 │     LlamaIndex Query Engine   │
                 │  └─ Groq LLM (gpt-oss-120b)   │
                 └──────────────┬───────────────┘
                                ▼
                 AnswerStructure { answer, sources,
                   tool_used, rationale }
```

Key components:

| Component | Location | Responsibility |
|---|---|---|
| Ingestion pipeline | `src/rag_doc_ingestion/ingest_docs.py` | Load, chunk, embed, and index documents into ChromaDB |
| QA agent | `src/agents_src/agents/question_answer_agent.py` | CrewAI agent with role, goal, and backstory |
| QA task | `src/agents_src/tasks/question_answer_task.py` | Task definition with structured output schema |
| RAG tool | `src/agents_src/tools/rag_qa_tool.py` | Retrieval + generation tool exposed to the agent |
| LLM factory | `src/agents_src/llm/` | Maps agent names to model/temperature configuration |
| Crew | `src/agents_src/crew.py` | Assembles agents and tasks into a runnable crew |

## Repository Structure

```text
AstraRAG/
├── docs_dir/                  # Source PDFs to be ingested
├── doc_vector_store/          # Generated ChromaDB data (gitignored)
├── src/
│   ├── rag_doc_ingestion/     # Offline ingestion pipeline
│   │   ├── config/            # DocIngestionSettings (pydantic-settings)
│   │   └── ingest_docs.py     # Ingestion entry point
│   ├── agents_src/            # Online agentic QA subsystem
│   │   ├── agents/            # CrewAI agent definitions
│   │   ├── tasks/             # CrewAI task definitions and output schemas
│   │   ├── tools/             # RAG retrieval tool
│   │   ├── llm/               # LLM configuration and factory
│   │   ├── config/            # AgentSettings (pydantic-settings)
│   │   ├── crew.py            # Crew assembly
│   │   └── check_crew.py      # Crew smoke-test script
│   ├── backend_src/           # Reserved for the API service layer
│   └── frontend/              # Reserved for the UI layer
├── .env                       # Local environment configuration (not committed)
├── requirements.txt           # Pinned dependencies
└── README.md
```

## Tech Stack

- **Agent orchestration:** CrewAI
- **RAG framework:** LlamaIndex
- **Vector store:** ChromaDB (persistent client)
- **Embeddings:** HuggingFace embedding model
- **LLM inference:** Groq API (`openai/gpt-oss-120b`)
- **Configuration:** pydantic-settings with `.env` loading
- **Planned serving layers:** FastAPI (backend), Streamlit (frontend)

## Getting Started

### Prerequisites

- Python 3.10+
- A Groq API key
- Source documents (PDF) placed in the configured documents directory

### Installation

```bash
git clone <repository-url>
cd AstraRAG

python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
```

### Configuration

Create a `.env` file in the repository root:

| Variable | Required For | Description |
|---|---|---|
| `GROQ_API_KEY` | QA pipeline | Groq API key used by the LLM |
| `DOCUMENTS_DIR` | Ingestion | Directory containing source PDFs (e.g. `docs_dir`) |
| `VECTOR_STORE_DIR` | Ingestion, QA | ChromaDB persistence path (e.g. `doc_vector_store`) |
| `COLLECTION_NAME` | Ingestion, QA | Chroma collection name |
| `MODEL_NAME` | QA pipeline | Groq model identifier |
| `MODEL_TEMPERATURE` | QA pipeline | Sampling temperature (e.g. `0.0`) |
| `CHAT_ENDPOINT_URL` | Reserved | Endpoint for the planned backend chat service |

Settings are validated at startup by `DocIngestionSettings` and `AgentSettings` (pydantic-settings), so the application fails fast on missing configuration.

## Usage

Run all commands from the repository root so that `src.*` package imports resolve.

1. **Ingest documents** (one-time or whenever the corpus changes):

   ```bash
   python -m src.rag_doc_ingestion.ingest_docs
   ```

2. **Run the QA crew** (smoke test):

   ```bash
   python -m src.agents_src.check_crew
   ```

   The script kicks off the crew with a sample query and pretty-prints the structured result (`answer`, `sources`, `tool_used`, `rationale`).

## Design Decisions

- **Ingestion and serving are decoupled.** Vector store writes happen offline; the QA path only reads, which keeps the online path lightweight and reproducible.
- **Structured outputs.** The task returns a Pydantic `AnswerStructure`, giving downstream consumers a stable contract instead of free-form text.
- **Hallucination guardrail.** The agent is explicitly instructed to report that the knowledge source lacks the information rather than fabricating an answer.
- **Centralized LLM configuration.** `llm_configuration.py` maps agent names to models and temperatures, so model rollout is a one-line change.

## Roadmap

- FastAPI chat endpoint in `backend_src` exposing the crew as a service
- Streamlit frontend in `frontend` for interactive Q&A
- Multi-agent crews (summarization, follow-up question generation)
