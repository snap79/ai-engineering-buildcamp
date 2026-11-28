# AI Engineering Buildcamp — Learning and Experiments

Hands-on work from the **AI Engineering Buildcamp**, covering retrieval-augmented generation (RAG), agent workflows, evaluation, and monitoring.

> **Project type:** Learning repository and experiments. The code and notebooks document coursework and exploration; they are not presented as a production service.

## Explore the repository

| Area | Where to look |
| --- | --- |
| RAG foundations and examples | [`02-rag-usecases-tech/`](02-rag-usecases-tech/) · [`rag.ipynb`](rag.ipynb) |
| Agents | [`03-agents/`](03-agents/) |
| Documentation agent exercises | [`04-documentation-agent/`](04-documentation-agent/) |
| DuckDB / SQL homework | [`04-duckdb-sql-homework/`](04-duckdb-sql-homework/) |
| Monitoring exercises | [`05-trivia-monitoring/`](05-trivia-monitoring/) |
| Evaluation exercises | [`06-recipe-evaluation-homework/`](06-recipe-evaluation-homework/) |
| Additional notebooks | [`notebooks/`](notebooks/) |
| Python project setup | [`pyproject.toml`](pyproject.toml) · [`uv.lock`](uv.lock) |

These paths describe material in the repository and do not imply that every experiment was production-validated.

## Environment

The repository contains a [`pyproject.toml`](pyproject.toml), [`uv.lock`](uv.lock), and [`.python-version`](.python-version). Review these files for the recorded Python version and dependencies before running individual lessons. Some exercises may need environment variables or external services; refer to their own instructions.

## Related project

**[XLabs AI Guide](https://github.com/snap79/xlabs-ai-guide-buildcamp)** is a separate **educational** Kubernetes troubleshooting assistant built as a Buildcamp capstone, with its own documentation, evaluation artifacts, and verification reports.

## Source of truth and history

- `main` retains the working course repository.
- A separate [Codespaces backup branch](https://github.com/snap79/ai-engineering-buildcamp/tree/backup/codespace-2026-11-27-ai-engineering-buildcamp) preserves additional work and artifacts from the migration. It has **not** been merged into `main`.
- This README is a documentation improvement, not evidence of new test runs or deployment.

## Approach

Learn by building, testing assumptions, comparing outputs, and documenting the distinction between what has been verified and what remains experimental.
