# Portfolio

Personal projects built while studying computer science. Each one is self-contained, runs locally, and exists as a place to practice end-to-end software engineering — from data model and API to tests and documentation.

## Projects

| # | Project | Stack | Summary |
|---|---------|-------|---------|
| 1 | [TaskFlow API](https://github.com/itsabdullahasif/taskflow-api) | Python, FastAPI, SQLAlchemy, PostgreSQL/SQLite, JWT, Docker | REST API for projects, tasks, and team collaboration with JWT auth, role-based access, and Alembic migrations. |
| 2 | [PathViz](https://github.com/itsabdullahasif/pathviz) | React 18, TypeScript, Vite, Tailwind, Zustand | Interactive visualizer for graph pathfinding (BFS, DFS, Dijkstra, A\*) and sorting algorithms. |
| 3 | [DocuMind](https://github.com/itsabdullahasif/documind) | Python, FastAPI, Streamlit, ChromaDB, sentence-transformers | Free, offline retrieval Q&A system over user-uploaded PDFs with citation tracking. |
| 4 | [FinSight](https://github.com/itsabdullahasif/finsight) | Python, Streamlit, pandas, scikit-learn, SQLite | Personal expense analytics with rule-based + ML transaction categorization, anomaly detection, and budgets. |
| 5 | [LinkLytics](https://github.com/itsabdullahasif/linklytics) | Node.js, TypeScript, Express, Prisma, PostgreSQL, Redis | URL shortener with click analytics, Redis caching, rate limiting, and OpenAPI docs. |

## Project highlights

### TaskFlow API
A backend REST API for project and task management. Implements user registration with hashed passwords, JWT access + refresh tokens, project membership and role-based authorization, full CRUD for projects, tasks, comments, and labels, plus Alembic-managed migrations. Tests run against an in-memory SQLite using pytest and httpx.

**Highlights:** JWT auth with refresh-token rotation · Pydantic v2 schemas · SQLAlchemy 2.0 typed models · Alembic migrations · Docker + docker-compose · Auto-generated Swagger docs at `/docs` · pytest fixtures and integration tests.

### PathViz
A browser app for visualizing classic algorithms. Pathfinding mode lets you draw walls on a grid, place a start and end, and watch BFS, DFS, Dijkstra, or A\* explore the graph step-by-step. Sorting mode animates compares and swaps for bubble, insertion, merge, quick, and heap sort.

**Highlights:** Generic algorithm runner that emits step events for clean separation of logic and rendering · Zustand state management · Speed slider and step-through controls · Vitest unit tests for each algorithm · Tailwind UI · Keyboard shortcuts.

### DocuMind
A retrieval-based document Q&A system that runs fully free and offline. Upload PDFs, the app parses them with `pypdf`, chunks paragraphs with overlap, embeds chunks with `sentence-transformers`, and stores them in ChromaDB. At query time it retrieves the top-k chunks and renders them as a structured, cited answer — verbatim passages from the documents, so the system cannot hallucinate.

**Highlights:** Fully local — no API keys, no paid services · Citation tracking on every answer · FastAPI backend + Streamlit UI sharing the same retrieval logic · Optional generative-mode hook for plugging in a local LLM (e.g. Ollama) · Tiny eval harness that scores keyword recall against a question set.

### FinSight
A local dashboard for analyzing personal spending from a CSV. A regex rule engine handles obvious merchants (Starbucks → Coffee, Uber → Transport), then a TF-IDF + logistic-regression classifier fills in the rest using a small synthetic training set bundled with the repo. Pages show monthly KPIs, category breakdowns, top merchants, rolling-average trends, z-score anomalies, and a configurable budget tracker.

**Highlights:** Rule-engine + ML hybrid categorization · Re-trainable classifier with user feedback · Plotly charts · SQLite persistence for budgets and labels · pytest-covered ingestion, classifier, and analytics modules.

### LinkLytics
A URL-shortener API with a real analytics layer. `POST /links` creates a short slug (or accepts a custom one with collision retry); `GET /:slug` 302-redirects and writes a click event with referrer and user-agent. `GET /links/:id/stats` returns aggregates grouped by day, country, or referrer. Slug → URL lookups are cached in Redis with TTL, and per-IP rate limits gate creation.

**Highlights:** TypeScript + Prisma + Postgres + Redis · Zod request validation · Read-through Redis cache · Sliding-window rate limiter · OpenAPI spec served at `/docs` · Vitest + Supertest integration tests against docker-compose dependencies · Background batcher that flushes click events from Redis to Postgres.

## How to run any project

Each repository has its own README with setup steps, environment variables, and commands. In short:

- **Python projects** ([taskflow-api](https://github.com/itsabdullahasif/taskflow-api), [documind](https://github.com/itsabdullahasif/documind), [finsight](https://github.com/itsabdullahasif/finsight)): `pip install -r requirements.txt` then follow the README.
- **Node project** ([linklytics](https://github.com/itsabdullahasif/linklytics)): `npm install` then follow the README. Postgres + Redis via the bundled `docker-compose.yml`.
- **Frontend** ([pathviz](https://github.com/itsabdullahasif/pathviz)): `npm install && npm run dev`.

Project READMEs include `.env.example` files where local config is required. No secrets are committed.

## License

MIT — see individual projects.
