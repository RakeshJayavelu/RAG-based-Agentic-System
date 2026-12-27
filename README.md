# RAG over LLM Research Papers (Django, pgvector, LangGraph, Ollama)

A retrieval-augmented question answering service over a collection of LLM research papers. It
ingests PDFs, stores chunk embeddings in PostgreSQL with **pgvector**, and answers questions with a
two-step **LangGraph** workflow (retrieve, then generate) using a **local Mistral model through
Ollama**. Nothing is sent to a hosted API.

It also tracks query latency and retrieval similarity, and includes a terminal chat client for
testing.

## How it works

```mermaid
flowchart LR
    PDF[PDF folder] -->|PyMuPDF| Split[600-character chunks<br/>100 overlap]
    Split -->|all-MiniLM-L6-v2| DB[(PostgreSQL + pgvector<br/>384-dim vectors)]
    Q[Question] --> R[retrieve node<br/>top 3 by inner product]
    DB --> R
    R --> G[generate node<br/>Mistral via Ollama]
    G --> A[Answer + similarity]
```

- **Ingestion** (`POST /api/ingest/`): reads every PDF in a folder with PyMuPDF and splits the
  text with LangChain's `RecursiveCharacterTextSplitter` (600 characters, 100 overlap). Each chunk
  is embedded with `all-MiniLM-L6-v2` (normalised) and bulk-inserted into a pgvector column.
- **Retrieval:** the question is embedded and the 3 nearest chunks are fetched by maximum inner
  product. The node also records the average cosine similarity of those chunks.
- **Generation:** Mistral (through Ollama's REST API) is prompted to answer **only** from the
  retrieved context. If nothing is retrieved, the service returns "No context found".
- **Metrics** (`GET /api/metrics/`): queries served, P50 latency, average retrieval similarity and
  average query-vector norm, held in memory.

## Tech stack

| Layer | Choice |
|---|---|
| API | Django 5, Django REST Framework |
| Orchestration | LangGraph `StateGraph` |
| Vector store | PostgreSQL + pgvector |
| Embeddings | SentenceTransformers `all-MiniLM-L6-v2` (384 dimensions) |
| LLM | Mistral, served locally by Ollama |
| PDF parsing | PyMuPDF |

## Setup

**Prerequisites:** Python 3.10+, PostgreSQL with the `vector` extension, and
[Ollama](https://ollama.com/).

```bash
git clone https://github.com/RakeshJayavelu/RAG-based-Agentic-System.git
cd RAG-based-Agentic-System
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
```

Create the database and enable pgvector:

```sql
CREATE DATABASE ragdb2;
\c ragdb2
CREATE EXTENSION IF NOT EXISTS vector;
```

Set your PostgreSQL user and password in `DATABASES` in `ragLLM/settings.py`, then run the
migrations:

```bash
python manage.py migrate
```

Pull and start the model:

```bash
ollama pull mistral
ollama serve
```

## Load the papers

1. Download the [100 LLM Papers to Explore](https://www.kaggle.com/datasets/ruchi798/100-llm-papers-to-explore)
   dataset from Kaggle and extract the PDFs into a `dataset/` folder in the project root.
2. Start the server: `python manage.py runserver`
3. In another terminal, trigger ingestion:

```bash
curl -X POST http://localhost:8000/api/ingest/ \
  -H "Content-Type: application/json" \
  -d '{"directory_path": "dataset"}'
```

## Ask questions

With the server running, start the terminal client:

```bash
python terminalchatbot/chatbot.py
```

Type a question to get an answer with its retrieval similarity and request time. Commands:

| Command | What it does |
|---|---|
| `/health` | Server and PostgreSQL status |
| `/metrics` or `/stats` | Queries served, P50 latency, average similarity, average query norm |
| `exit` or `quit` | End the session |

## API

| Method | Path | Body | Returns |
|---|---|---|---|
| GET | `/api/health/` | none | Server and PostgreSQL status |
| POST | `/api/ingest/` | `{"directory_path": "dataset"}` | Number of chunks ingested |
| POST | `/api/query/` | `{"question": "..."}` | Answer and average retrieval similarity |
| GET | `/api/metrics/` | none | Query count, P50 latency, average similarity, average query norm |

## Limitations

- **Requests are synchronous:** each query blocks until Mistral responds (30-second timeout), and
  ingestion runs inside the request.
- **Metrics live in memory** and reset when the server restarts.
- **No vector index:** retrieval scans the table, which is fine for this dataset size. An HNSW
  index would help at larger scale.
- **Query embeddings are z-score standardised**, while stored chunks are unit-normalised. The
  query norm is therefore about √384 ≈ 19.6, not 1, so the metrics endpoint's `drift_alert` is
  always on. Ranking by inner product is unaffected, because every query is scaled the same way.
- **Development settings:** `DEBUG = True` and Django's default development secret key. Not for
  deployment as-is.
- **No automated evaluation** of answer quality yet.

## Project structure

```
api/graph.py               LangGraph workflow: retrieve and generate nodes
api/views.py               ingest and metrics endpoints
api/query.py               query endpoint
api/health.py              health check
api/models.py              DocumentChunk model with a 384-dimension VectorField
api/utils.py               in-memory metrics store
ragLLM/settings.py         Django settings (database connection)
terminalchatbot/chatbot.py terminal client
```
