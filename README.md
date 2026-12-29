# Document Search Engine

**Information retrieval with TF-IDF ranking and probabilistic search.**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Next.js](https://img.shields.io/badge/Next.js-111827?style=flat-square&logo=nextdotjs&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)

An academic full-stack search engine for uploading a document collection, building an index, comparing ranked results, and evaluating retrieval quality. This implementation focuses on two models: Vector Space Model (VSM) and Binary Independence Retrieval (BIR).

## What it demonstrates

- Document ingestion, indexing, reindexing and deletion through a REST API.
- TF-IDF vector-space search with configurable similarity measures, alongside probabilistic BIR.
- Search suggestions, relevant snippets, corpus statistics and term-weight inspection.
- Ground-truth judgments and evaluation endpoints for comparing retrieval results.
- A Next.js / React interface backed by a Python FastAPI service.

## Run locally

Requires Python 3 and Node.js.

```bash
git clone https://github.com/mohamine777/search_engine.git
cd search_engine/backend
python -m venv .venv
# Linux / macOS:
source .venv/bin/activate
# Windows PowerShell: .\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

In a second terminal, from the repository root:

```bash
cd frontend
npm install
npm run dev
```

- Frontend: http://localhost:3000
- Interactive API documentation: http://localhost:8000/docs
- Optional frontend configuration: set `NEXT_PUBLIC_API_BASE=http://localhost:8000` in `frontend/.env.local`.

### Validate the frontend

```bash
cd frontend
npm run build
```

## Architecture

```mermaid
flowchart LR
    UI["Next.js interface"] --> API["FastAPI REST API"]
    API --> IDX["Document parsing and index"]
    IDX --> MODELS["Retrieval models"]
    MODELS --> API
    API --> UI
```


## Try the API

```bash
curl http://localhost:8000/health
curl -X POST http://localhost:8000/search -H "Content-Type: application/json" -d '{"query":"information retrieval","model":"vsm","measure":"cosine","top_k":5}'
```

| Endpoint | Purpose |
| --- | --- |
| `POST /index`, `POST /documents/upload` | Index documents |
| `GET /documents`, `DELETE /documents/{doc_id}` | Manage the corpus |
| `POST /search` | Search with `vsm` or `bir` |
| `GET /stats/tfidf` | Inspect term weights |
| `POST /evaluate`, `GET /ground-truth` | Evaluate retrieval |

## Further reading

- [Project report](project_report.md) — theory, architecture and evaluation.
- [Related multi-model IR lab](https://github.com/mohamine777/mouteur-de-recherche) — additional Boolean and fuzzy retrieval approaches.

**Scope:** academic prototype; local uploads and JSON index/ground-truth files, not a web-scale or multi-tenant search service. Use sample or non-sensitive documents.

---

Explore more projects on [@mohamine777](https://github.com/mohamine777).
