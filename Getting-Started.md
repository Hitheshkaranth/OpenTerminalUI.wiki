# Getting Started

## Prerequisites

| Requirement | Version | Notes |
|---|---|---|
| Python | 3.11+ | Required |
| Node.js | 22+ | Required for frontend |
| Git | any | Required |
| Docker + Compose | v2+ | Optional but recommended |
| Redis | 7+ | Optional L2 cache |
| PostgreSQL | 16+ | Optional (SQLite used by default) |

---

## Option A: Docker (recommended)

```bash
# 1. Clone the repo
git clone https://github.com/YOUR_ORG/OpenTerminalUI.git
cd OpenTerminalUI

# 2. Configure environment
cp .env.example .env
# Edit .env and fill in your API keys (see table below)

# 3. Start everything
docker compose up --build
```

Open [http://localhost:5173](http://localhost:5173). The backend API runs on port 8000.

To enable PostgreSQL and Redis (optional):

```bash
docker compose --profile postgres --profile redis up --build
```

---

## Option B: Manual Setup

### Backend

```bash
cd OpenTerminalUI

# Create virtual environment
python -m venv .venv
source .venv/bin/activate    # Windows: .venv\Scripts\activate

# Install dependencies
pip install -r backend/requirements.txt

# Configure environment
cp .env.example .env         # edit with your keys

# Run the backend
PYTHONPATH=. uvicorn backend.main:app --reload --port 8000
```

### Frontend

```bash
cd frontend

# Install dependencies
npm ci

# Start dev server
npm run dev
```

Open [http://localhost:5173](http://localhost:5173).

---

## Environment Variables

Copy `.env.example` to `.env` and set these variables:

| Variable | Type | Default | Description |
|---|---|---|---|
| `FMP_API_KEY` | string | — | Financial Modeling Prep API key (US historical data) |
| `FINNHUB_API_KEY` | string | — | Finnhub API key (US real-time WebSocket) |
| `FINNHUB_WS_ENABLED` | bool | `true` | Enable Finnhub WebSocket feed |
| `KITE_API_KEY` | string | — | Zerodha Kite API key (India real-time) |
| `KITE_API_SECRET` | string | — | Zerodha Kite API secret |
| `KITE_ACCESS_TOKEN` | string | — | Daily Kite access token (refresh each morning) |
| `REDIS_URL` | string | _(empty)_ | Redis connection URL for L2 cache. Leave empty to skip Redis. |
| `OPENTERMINALUI_PREFETCH_ENABLED` | int | `0` | Set to `1` to enable background data prefetching |
| `OPENTERMINALUI_SQLITE_URL` | string | `sqlite:////data/openterminalui.db` | SQLite database path |
| `OPENTERMINALUI_CORS_ORIGINS` | string | `http://localhost:5173` | Comma-separated allowed CORS origins |
| `CHART_CACHE_TTL` | int | `900` | Chart data cache TTL in seconds |

> **Security:** Never commit `.env` to git. The file is already in `.gitignore`.

---

## Verifying the Installation

1. Open the browser at [http://localhost:5173](http://localhost:5173) — you should see the login page.
2. Check the backend health endpoint: `curl http://localhost:8000/api/health`
3. Run the test gate:

```bash
make gate
# or individually:
PYTHONPATH=. pytest backend/tests -q --cov=backend --cov-fail-under=45
cd frontend && npm test
```

All tests should pass. Coverage must remain ≥ 45%.

---

## Common Issues

### Kite access token expired

Kite access tokens expire daily. Regenerate at [kite.trade](https://kite.trade) and update `KITE_ACCESS_TOKEN` in `.env`. See [Data Providers](Data-Providers#kite-token-refresh) for the refresh workflow.

### Finnhub free tier — 50 symbol limit

The Finnhub free tier allows a maximum of 50 symbols subscribed to the WebSocket at one time. If you need more, either upgrade to a paid plan or set `FINNHUB_WS_ENABLED=false` to use REST polling only.

### yfinance rate limiting

yfinance is scraping-based with no SLA. If you see `429 Too Many Requests`, reduce the number of concurrent chart requests or add delays between lookups. It is the last-resort fallback provider.

### SQLite vs PostgreSQL

SQLite is the default and works fine for local development. For production or high-concurrency deployments, set `DATABASE_URL` to your PostgreSQL 16 connection string and enable the `postgres` Docker profile. Run `alembic upgrade head` after switching.

### Port conflicts

- Backend default: `8000`
- Frontend default: `5173`

Change these in `docker-compose.yml` or by passing `--port` to uvicorn.
