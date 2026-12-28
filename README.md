# aero-rag

**Question answering over public aviation maintenance documents (FAA, EASA, NASA), with page-level citations and the ability to say "I don't know".**

> 🚧 Early stage. PDF ingestion works and is tested. Retrieval and answer generation are not built yet.

## Why

In aircraft maintenance, a confident wrong answer is worse than no answer. The goal is a RAG system that always points to the source page, and abstains when the documents don't contain the answer.

## Progress

- [x] First corpus: 5 public documents, 72 pages ([sources](corpus/SOURCES.md))
- [x] PDF text extraction, page by page, so that citations match the PDF viewer
- [x] FastAPI service skeleton
- [ ] Chunking, embeddings and retrieval
- [ ] Answers with citations and abstention
- [ ] Evaluation, Docker image and CI

## Run it

Requires [uv](https://docs.astral.sh/uv/).

```bash
uv sync
uv run pytest
```

**Stack:** Python 3.12, FastAPI, pypdf, pytest

## Licence

Code under the [MIT licence](LICENSE).
