# OpenTerminalUI

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/)
[![React 18](https://img.shields.io/badge/React-18-61DAFB.svg)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6.svg)](https://www.typescriptlang.org/)

**OpenTerminalUI** is an open-source, full-stack financial terminal for analysing Indian (NSE/BSE) and US (NYSE/NASDAQ/AMEX) markets — combining real-time data, quantitative backtesting, portfolio analytics, risk management, and options research in a keyboard-optimised terminal interface.

---

## Highlights

| | |
|---|---|
| **Real-time Streaming** | Live tick and candle data via Zerodha Kite (India) and Finnhub (US), WebSocket broadcast to all connected clients |
| **Multi-timeframe Charts** | 1m → monthly OHLCV with indicators, delivery overlay, and extended-hours support |
| **Backtesting & Model Lab** | Capital-aware execution simulation, experiment registry, walk-forward validation, research reports |
| **Options Analytics** | Option chain, Greeks, OI analysis, strategy builder, PCR, expiry dashboards |
| **Portfolio Lab** | Multi-asset backtesting, strategy blending, institutional analytics (correlation, drawdown, turnover) |
| **Risk Engine** | VaR/CVaR, EWMA volatility, stress scenarios, beta, PCA |
| **OMS & Compliance** | Order lifecycle, fill tracking, restricted-list enforcement, immutable audit log |
| **Paper Trading** | Virtual portfolio with full order/P&L tracking and transaction cost analysis |
| **Screener** | AST-safe expression engine, breakout scanner, saved/public screens, real-time alerts |
| **PWA + Mobile** | Offline caching, service worker, pull-to-refresh, mobile-responsive layout |

---

## Quick Start (Docker)

```bash
cp .env.example .env          # fill in API keys
docker compose up --build     # starts backend + frontend
```

Open [http://localhost:5173](http://localhost:5173).

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Backend** | Python 3.11, FastAPI, SQLAlchemy, Alembic, aiosqlite, APScheduler |
| **Frontend** | React 18, TypeScript 5, Vite 6, TailwindCSS, Zustand, TanStack Query |
| **Charts** | Lightweight Charts 5, Recharts, Nivo |
| **Testing** | pytest, Vitest, Playwright |
| **Data** | Kite, Finnhub, FMP, yfinance, NSEPython |
| **Optional infra** | PostgreSQL 16, Redis 7, Docker |

---

## Wiki Navigation

| Page | Description |
|---|---|
| [Getting Started](Getting-Started) | Install, configure, and verify the stack |
| [Features](Features) | Complete feature reference |
| [Architecture](Architecture) | System design, data flow, key file map |
| [Data Providers](Data-Providers) | Provider routing, fallback chains, rate limits, risk register |
| [Contributing](Contributing) | Dev setup, coding conventions, PR checklist |
| [Roadmap](Roadmap) | Completed milestones, in-progress work, planned features |
