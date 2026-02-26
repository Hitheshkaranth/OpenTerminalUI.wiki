# Roadmap

---

## Completed Milestones

### Foundation & Core Infrastructure
- ✅ FastAPI application skeleton with auth middleware, JWT access/refresh tokens
- ✅ React 18 + TypeScript + Vite frontend scaffold with Zustand and TanStack Query
- ✅ Docker Compose setup with optional PostgreSQL and Redis profiles
- ✅ GitHub Actions CI: pytest (45% coverage threshold), Vitest, Playwright, frontend build
- ✅ Alembic database migration chain (4 versions through institutional data layer)

### Market Data & Charting
- ✅ Multi-provider OHLCV waterfall (Kite → yfinance → NSEPython for India; FMP → Finnhub → yfinance for US)
- ✅ WebSocket real-time tick and candle streaming via MarketDataHub
- ✅ Candle aggregator (tick stream → 1m/5m/15m/30m/1h/4h/1d/1wk/1mo candles)
- ✅ Extended-hours service for US pre/post-market candles
- ✅ SQLite OHLCV cache with TTL; optional Redis L2
- ✅ Chart Workstation (6-chart multi-symbol workspace, drawing tools, persistence)
- ✅ Delivery volume overlay and Fibonacci/trendline drawing tools
- ✅ Instrument map and cross-exchange symbol resolution

### Equity Research
- ✅ Fundamental deep-dive (income statement, balance sheet, cash flow, peers)
- ✅ Shareholding pattern trends with NSE filing support
- ✅ Capex tracker and earnings calendar
- ✅ News ingestion service (3-minute cycle, Finnhub + FMP fallback) with sentiment tagging

### Screener & Alerts
- ✅ AST-safe screener expression engine with breakout scanner presets
- ✅ Saved and public screens with visualisation
- ✅ Alert Engine v2 — user-scoped rules, WebSocket push, history

### Futures & Options Pack
- ✅ Option chain with Greeks and OI analysis
- ✅ Multi-leg strategy builder with payoff diagrams
- ✅ PCR analysis, OI heatmap, and expiry dashboards
- ✅ Futures terminal with shared chart/indicator stack
- ✅ PCR snapshot background service

### Backtesting & Model Lab
- ✅ Capital-aware execution simulation with commission/slippage/spread/market-impact models
- ✅ Experiment registry (tags, parameters, benchmark bindings)
- ✅ Walk-forward validation and parameter sweep
- ✅ Multi-run comparison table with overlaid equity curves
- ✅ Research reports (equity curve, drawdown, rolling Sharpe, monthly heatmap)
- ✅ Trade audit blotter with buy/sell chart markers

### Portfolio Lab
- ✅ Portfolio definitions with rebalance policy and constraints
- ✅ Multi-model strategy blending
- ✅ Async multi-asset portfolio backtest jobs
- ✅ Institutional analytics (correlation matrix, turnover, drawdown attribution)
- ✅ Dividend tracking and tax lot accounting

### Risk, OMS & Governance
- ✅ VaR/CVaR, EWMA volatility, stress scenarios, beta, PCA
- ✅ Order lifecycle tracking and fill management
- ✅ Restricted-list enforcement and immutable audit log
- ✅ Ops dashboard with feed health and kill-switch controls
- ✅ Model governance (code hash binding, promotion workflow)

### Portfolio Analytics & Paper Trading
- ✅ Paper trading engine (orders, positions, P&L, TCA)
- ✅ Portfolio analytics (benchmarks, correlation heatmaps, performance attribution)
- ✅ Cockpit dashboard (portfolio snapshot, signals, risk, events, news aggregator)

### Platform
- ✅ Plugin system (YAML manifests, sandboxed loader, marketplace UI)
- ✅ JWT auth with login, register, and password recovery flows
- ✅ PDF, Excel, CSV export engine
- ✅ PWA with service worker, offline caching, pull-to-refresh
- ✅ Mobile-responsive layout with touch interactions
- ✅ Terminal Design System v2 (semantic CSS tokens, IBM Plex + JetBrains Mono)
- ✅ Data quality monitoring (scan-based, dashboard, per-symbol score)

---

## In Progress

| Task | Description |
|---|---|
| **T-003 — Persona Workflows** | Define workflows and session flows for trader, quant researcher, PM, risk analyst, and ops/compliance personas. Maps each persona to required panel regions and keyboard-first interaction requirements. |
| **T-005 — Typography System** | Standardise the typography scale: compact mono data styles + modern sans navigation/heading styles. Responsive scale, line heights, and usage guidance for dense tables, charts, and panel headers. |
| **T-008 — Dense Data Grid Patterns** | Standardised table/grid patterns for dense terminal screens: row heights, sticky headers, sorting, inline actions, selection states, and keyboard navigation. Applicable to watchlists, blotters, screeners, and option chain tables. |

---

## Planned

### Near-term
- **Keyboard-first navigation** — command palette, keyboard shortcut registry, modal-less panel focus cycling
- **Workspace presets** — save/restore full multi-panel layouts by persona (trader, quant, risk analyst)
- **Context rail** — persistent sidebar with quick-access to symbols, alerts, portfolio positions

### Medium-term
- **Crypto adapter** — pluggable adapter for crypto exchanges (Binance, Coinbase) using the existing multi-exchange adapter framework
- **Order routing integration** — connect paper trading order flow to a simulated or live brokerage adapter
- **Advanced NLP research** — entity extraction and event classification on news feed; connect to screener alerts
- **Notebook-style research cells** — inline Python execution cells in Model Lab for exploratory analysis

### Longer-term
- **Expanded plugin marketplace** — community-published plugins with versioning and dependency management
- **Real-time risk streaming** — live VaR and portfolio Greeks updating on each tick
- **Multi-broker adapter** — support for Interactive Brokers, Upstox, and other Kite-compatible APIs
- **Institutional data expand** — additional point-in-time fundamental data sources beyond FMP

---

## Known Limitations

| Limitation | Impact | Workaround |
|---|---|---|
| Kite access token must be refreshed daily | Breaks real-time India data after midnight IST | Automate morning refresh via cron + Kite TOTP flow |
| Finnhub free tier limited to 50 WebSocket symbols | Only 50 US symbols can stream live simultaneously | Upgrade to paid Finnhub plan for larger watchlists |
| yfinance has no SLA | India/US fallback data may be unavailable | yfinance is last-resort only; primary providers provide coverage |
| FMP free tier limited to 250 API calls/day | US historical data may be rate-limited on heavy usage | Cache responses aggressively (CHART_CACHE_TTL); use paid FMP plan |
| NSEPython is scraping-based | India tertiary data source may break on NSE website changes | Pin NSEPython ≥ 2.97; monitor for upstream breakage |
