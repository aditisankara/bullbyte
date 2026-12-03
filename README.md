# BullByte

**Do CEOs deliver on what they promise?** BullByte reads a company's earnings-call transcripts from SEC EDGAR, pulls out the forward-looking promises management made ("we expect revenue to grow 10% next year"), checks each one against the financials that were actually reported, and rolls the results up into a **CEO Delivery Score**.

Every verdict comes with the reasoning behind it, so you can see *why* a claim was marked delivered or missed, not just that it was.

## How it works

1. **Ingest** — fetch roughly the last 8 quarters of earnings-call transcripts (8-K exhibits) for a ticker from SEC EDGAR.
2. **Extract** — an LLM reads each transcript and pulls out concrete, checkable forward-looking claims (metric, target, timeframe).
3. **Align** — each claim is matched to the fiscal period it refers to, using the filing that reports that period.
4. **Verify** — the claim is compared against reported financials (EDGAR XBRL facts, with yfinance as a fallback) and given a verdict:
   - `DELIVERED` / `MISSED` — the target was or wasn't met
   - `PENDING` — the period hasn't been reported yet (re-checked on later runs)
   - `INSUFFICIENT_DATA` — the numbers needed to judge it aren't available
5. **Score** — CEO Delivery Score = delivered ÷ (delivered + missed).

Progress is streamed live to the browser while the analysis runs.

## Architecture

```
┌────────────┐  HTTP / SSE  ┌──────────────┐  BullMQ   ┌───────┐
│  Angular   │ ───────────▶ │  NestJS API  │ ◀───────▶ │ Redis │
│  frontend  │ ◀─────────── │  :3000       │           └───────┘
│  :4200     │   progress   └──────┬───────┘
└────────────┘                     │ POST /analyze/{ticker}
                                   ▼        ▲ progress webhook
                            ┌──────────────┐│
                            │ FastAPI ML   │┘
                            │ sidecar      │──▶ SEC EDGAR, yfinance, LLM
                            │ :8000        │
                            └──────┬───────┘
                                   ▼
                            ┌──────────────┐
                            │ PostgreSQL 16│ (shared by API and sidecar)
                            └──────────────┘
```

| Service | Stack | Role |
|---|---|---|
| [`frontend/`](frontend) | Angular 21, TypeScript | Ticker search, company page, claims list, score, live progress |
| [`api/`](api) | NestJS 11, Drizzle ORM, BullMQ | Public REST API, job queue, SSE progress stream, DB migrations |
| [`ml-sidecar/`](ml-sidecar) | Python 3.12, FastAPI, uv | EDGAR ingestion, LLM claim extraction, verification, scoring |
| `db` | PostgreSQL 16 | Companies, transcripts, claims, verdicts, reasoning traces, financial actuals |
| `redis` | Redis 7 | BullMQ backing store |

The sidecar is only reachable from inside the Docker network in production; the API calls it and it reports progress back through an internal webhook authenticated with a shared secret.

## Getting started

### Prerequisites

- Docker and Docker Compose
- An API key for Anthropic or OpenAI

### 1. Configure

Copy the example environment file and fill it in:

```powershell
Copy-Item .env.example .env
```

| Variable | Description |
|---|---|
| `LLM_PROVIDER` | `anthropic` or `openai` |
| `ANTHROPIC_API_KEY` / `OPENAI_API_KEY` | Key for the provider you chose |
| `EDGAR_USER_AGENT` | **Required by the SEC**: `AppName/Version your-email@example.com` |
| `INTERNAL_WEBHOOK_SECRET` | Shared secret between sidecar and API — set a random value |
| `DATABASE_URL`, `REDIS_URL`, `ML_SIDECAR_URL`, `NESTJS_WEBHOOK_URL` | Defaults work with Docker Compose as-is |
| `LOG_LEVEL`, `THROTTLE_TTL`, `THROTTLE_LIMIT` | Logging and per-IP rate limiting |

`.env` is git-ignored — never commit it.

### 2. Run

```powershell
docker compose up --build
```

`docker-compose.override.yml` is picked up automatically for local development and enables hot reload for all three app services. Database migrations run automatically when the API starts.

| URL | What |
|---|---|
| http://localhost:4200 | Web app |
| http://localhost:3000/api/v1/health | API health check |
| http://localhost:8000/health | Sidecar health check (dev only) |

Search for a ticker (e.g. `AAPL`), start an analysis, and watch the claims and verdicts fill in.

## API

All routes are prefixed with `/api/v1`.

| Method | Route | Description |
|---|---|---|
| `GET` | `/health` | Health check |
| `GET` | `/companies/:ticker` | Company details |
| `POST` | `/companies/:ticker/analyze` | Queue an analysis job; returns a job ID |
| `GET` | `/jobs/:jobId/progress` | Server-Sent Events stream of job progress |
| `GET` | `/companies/:ticker/claims` | Paginated claims with verdicts |
| `GET` | `/claims/:claimId` | One claim with its verdict and reasoning trace |
| `GET` | `/companies/:ticker/score` | CEO Delivery Score and verdict breakdown |

## Development

Each service can also be run and tested on its own.

**API**

```powershell
cd api; npm install; npm run start:dev
```

Tests and lint: `npm run test`, `npm run lint`. Generate a migration after changing `src/db/schema.ts` with `npm run db:generate`.

**Frontend**

```powershell
cd frontend; npm install; npm start
```

Tests: `npx ng test`.

**ML sidecar**

```powershell
cd ml-sidecar; uv sync; uv run uvicorn src.main:app --reload --port 8000
```

Tests: `uv run pytest`.

### CI

GitHub Actions ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)) runs lint, type-check and unit tests for the API and frontend, and pytest for the sidecar, on every pull request to `main`. Pushes to `main` verify that all three Docker images build.

## Project layout

```
bullbyte/
├── api/              NestJS API (claims, companies, jobs, score, verdicts, db)
├── frontend/         Angular app (features/search, features/company)
├── ml-sidecar/       FastAPI service
│   └── src/
│       ├── core/     EDGAR client, LLM providers, filing selection, temporal alignment
│       ├── services/ ingestion, extraction, financials, verification, scoring
│       ├── routers/  /analyze endpoint
│       └── db/       asyncpg queries
├── docker-compose.yml
├── docker-compose.override.yml   local hot-reload overrides
└── .env.example
```

## Disclaimer

BullByte is an analysis tool, not investment advice. Verdicts are produced automatically by an LLM working from public filings and may be wrong; check the reasoning trace and source filings before relying on any result.
