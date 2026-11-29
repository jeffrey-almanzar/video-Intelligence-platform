# Video Intelligence Platform

> Turn hours of video into actionable knowledge.

An AI-powered platform that turns long-form video (podcasts, lectures, conference talks, webinars, tutorials) into a structured, interactive **intelligence report**. The report has an executive summary, key takeaways, chapters, highlights and topics, and an "Ask AI" chat whose answers cite the exact moments they come from.

I built it to grow as a backend and AI engineer. I wanted a problem big enough to need real **backend engineering** (a modular monolith, asynchronous event-driven processing, idempotent jobs, clean module boundaries) and real **AI engineering** (hierarchical summarization, structured outputs, grounded RAG, evaluation), all running on local models on a 16 GB laptop.

https://github.com/user-attachments/assets/e4ef1ce6-b327-42bb-b43d-d8b33bbbe9fb

**A few measured results** (M1 Pro, 16 GB; details in [BENCHMARKS.md](docs/BENCHMARKS.md)):

- A 60-minute video is transcribed in about 4 minutes, with a 1.8% word error rate.
- Ask AI answers 82% of answerable questions correctly on a 52-question test set (up from 64% before hybrid retrieval), and declines every question the video doesn't cover.
- Each answer is labeled "Stated in the video" or "Includes AI interpretation", so you know how far to trust it.

---

## Architecture at a glance

```mermaid
flowchart LR
  subgraph Client
    WEB[Next.js web app]
  end
  subgraph Core["NestJS API (modular monolith)"]
    API[REST + SSE]
  end
  subgraph Data
    PG[(PostgreSQL + pgvector)]
    RD[(Redis / BullMQ)]
    S3[(S3 / SeaweedFS)]
  end
  subgraph AI["Python AI service"]
    FA[FastAPI: Q&A, search, health]
    WK[Pipeline workers]
  end
  subgraph Inference["Local inference (host, Metal)"]
    OL[Ollama: Qwen3 / Qwen3-VL / embeddings]
    MW[MLX Whisper]
  end

  WEB -- REST/SSE --> API
  WEB -- presigned multipart upload --> S3
  API --> PG
  API -- enqueue --> RD
  RD -- consume --> WK
  WK --> S3
  WK --> PG
  WK --> OL
  WK --> MW
  API -- internal HTTP --> FA
  FA --> PG
  FA --> OL
```

- **NestJS** owns the product domain: auth, users, videos, uploads, job creation and orchestration, and the read APIs.
- **Python** owns media processing and AI: FFmpeg, PySceneDetect, Whisper, LangGraph pipelines, embeddings, and Q&A.
- **Redis + BullMQ** carry the asynchronous pipeline. **PostgreSQL + pgvector** store everything relational, plus the vectors for semantic search.
- On a Mac, **AI inference runs natively on the host** (Docker cannot use Apple's Metal GPU). Everything else runs in Docker Compose.

Full details: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

---

## Tech stack

| Layer      | Technology                                                         |
| ---------- | ------------------------------------------------------------------ |
| Frontend   | Next.js (App Router), React, TypeScript (strict)                   |
| API        | NestJS, Node.js, TypeScript (strict), Drizzle ORM                  |
| AI service | Python 3.12, FastAPI, LangGraph, Pydantic v2, SQLAlchemy Core      |
| Speech     | `mlx-whisper` (local, Apple Silicon); `faster-whisper` (cloud/CI)  |
| LLMs       | Qwen3 (text), Qwen3-VL (vision), Qwen3-Embedding, served by Ollama |
| Media      | FFmpeg / ffprobe, PySceneDetect                                    |
| Data       | PostgreSQL 16 + pgvector, Redis 7, S3 (SeaweedFS locally)          |
| Queue      | BullMQ (Node producer, Python consumer)                            |
| Ops        | Docker, GitHub Actions, OpenTelemetry, Grafana                     |

The reasoning behind each choice: [docs/TECHNICAL_DECISIONS.md](docs/TECHNICAL_DECISIONS.md).

---

## Repository layout

```
video-intelligence-platform/
├── apps/
│   ├── web/                 # Next.js frontend
│   └── api/                 # NestJS modular monolith
├── services/
│   └── ai/                  # Python: FastAPI app + pipeline workers (one package, two entrypoints)
├── packages/
│   └── contracts/           # JSON Schemas for queue payloads/events → generated TS + Pydantic types
├── infra/
│   └── compose/             # docker-compose.yml + profiles
├── evals/                   # Golden datasets + evaluation harness
├── docs/
└── .github/workflows/
```

---

## Running it locally

**Prerequisites** (Apple Silicon Mac, 16 GB+ RAM): Docker Desktop, Node.js 24+ with pnpm 10, [uv](https://docs.astral.sh/uv/), FFmpeg, and [Ollama](https://ollama.com) installed natively (not in Docker).

```bash
make setup       # pnpm install + uv sync, creates .env from .env.example
make models      # pulls the Qwen3 models into Ollama (~11.6 GB)
make up          # Postgres, Redis, SeaweedFS (S3), migrations, NestJS API (Docker)
make ai          # Python ai-api + ai-worker, native on the host (Metal access)
make web         # web app on http://localhost:4000
```

Then sign up at http://localhost:4000 and drop in a video. Run `make check` for lint, type checks and unit tests (what CI runs), and `make help` for every command. Ports and troubleshooting: [docs/LOCAL_DEVELOPMENT.md](docs/LOCAL_DEVELOPMENT.md).

---

## Documentation

| Doc                                                   | Purpose                                                                        |
| ----------------------------------------------------- | ------------------------------------------------------------------------------ |
| [ARCHITECTURE.md](docs/ARCHITECTURE.md)               | System design, service responsibilities, pipeline, AI design, failure handling |
| [TECHNICAL_DECISIONS.md](docs/TECHNICAL_DECISIONS.md) | Architecture Decision Records (ADRs) with trade-offs                           |
| [DATABASE_SCHEMA.md](docs/DATABASE_SCHEMA.md)         | Schema, indexes, ownership rules                                               |
| [BENCHMARKS.md](docs/BENCHMARKS.md)                   | Measured speed and quality numbers, with how to reproduce them                 |
| [LOCAL_DEVELOPMENT.md](docs/LOCAL_DEVELOPMENT.md)     | Setup, ports and troubleshooting                                               |
| [ROADMAP.md](docs/ROADMAP.md)                         | Phased plan with exit criteria and risks                                       |
| [Phase notes](docs/phases/)                           | What each phase built, its exit criteria, and follow-ups                        |

---

## Engineering principles

1. Strict typing everywhere: TypeScript `strict`, Python type hints checked by `mypy --strict` on core packages.
2. No large payloads through synchronous API requests. Media bytes go straight to object storage.
3. Every pipeline stage is idempotent, retryable and observable.
4. Deterministic processing first. LLMs only where they add real value.
5. Every AI claim traces back to transcript segments, and so to timestamps.
6. Tests ship with features. No performance claims without measurements (measured numbers go in [BENCHMARKS.md](docs/BENCHMARKS.md)).
7. Secrets come only from the environment. Nothing is hardcoded.
