# Backend RAG Bot

> Backend-only development snapshot of the HR Compliance RAG project.

## How this repository differs
This repository isolates the Python API and retrieval services. It does not contain the Next.js employee/admin frontend.

The more modular full-stack version is [hr-compliance-ragbot](https://github.com/rugvedi-patil/hr-compliance-ragbot). The earlier combined frontend/backend snapshot is [hr-compliance-rag-bot](https://github.com/rugvedi-patil/hr-compliance-rag-bot).

## Technology stack and structure
- Python, FastAPI, Docker.
- `app/api/` — authentication, document and RAG routes.
- `app/services/` — document processing, vector store and retrieval service.
- `data/vector_store/` — historical FAISS index artifacts.
- `requirements.txt`, `run.py`, `test_api.py` — dependencies, entry point and development testing.

## Status
Historical development snapshot, not a separate project or production-ready service. Review configuration and remove tracked environment files before running or distributing. Never commit credentials. Do not load untrusted serialized vector-store artifacts.
