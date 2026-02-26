# Features

OpenTerminalUI is organised into functional modules. Each module combines a React frontend with dedicated FastAPI backend routes and services.

---

## Equity & Market Data

### Chart Workstation
- **Multi-symbol workspace** — up to 6 charts side-by-side with independent symbols and timeframes
- **Intervals** — 1m, 5m, 15m, 30m, 1h, 4h, 1d, 1wk, 1mo
- **Technical indicators** — SMA, EMA, Bollinger Bands, RSI, MACD, VWAP, delivery volume overlay
- **Extended hours** — pre-market and post-market candles for US symbols
- **Live candles** — WebSocket tick stream aggregated to selected interval in real time
- **Drawing tools** — trendlines, Fibonacci, horizontal levels; persisted to backend

### Fundamental Research
- Company overview, income statement, balance sheet, cash flow trends
- Peer comparison with sector benchmarks
- Shareholding pattern trends (NSE filings + fallback)
- Capex tracker and capital allocation history
- Earnings calendar with timeline UI

### News & Sentiment
- Ticker-aware news feed (Finnhub + FMP fallback)
- Sentiment tagging per article
- Background news ingestion every 3 minutes

---

## Screener & Watchlists

### Screener
- **Expression engine** — AST-whitelisted, no `eval()`. Safe pattern rules like `close > sma(20) and volume > 1000000`
- **Breakout scanner** — pre-built breakout, volume surge, and momentum presets
- **Saved screens** — user-scoped and public screens with visualisation
- **Real-time alerts** — trigger when screener condition fires for a watched symbol

### Watchlist
- Real-time quotes with live price updates
- One-click chart launch from watchlist row
- Multiple watchlists per user

---

## Futures & Options

### Option Chain
- Full strike structure for NSE derivatives
- Greeks (Delta, Gamma, Theta, Vega) per strike
- Open Interest by strike and expiry
- IV surface and term structure

### Strategy Builder
- Multi-leg payoff constructor with templates (Bull Call Spread, Iron Condor, etc.)
- Payoff diagram with breakeven markers
- P&L simulation across spot price range

### OI & PCR Analysis
- Put/Call Ratio dashboard with historical trend
- OI concentration heatmap by strike
- Expiry dashboard — participant positions, rollover analytics

### Futures Terminal
- Shared chart and indicator stack with equity view
- Basis, cost of carry, rollover spread tracking

---

## Backtesting & Model Lab

### Model Lab
- **Experiment registry** — tag runs with parameters, benchmarks, execution cost models
- **Capital-aware execution** — model allocation percentage determines share quantity from starting capital
- **Result accounting** — initial capital → final equity → net P&L per run
- **Trade audit** — buy/sell markers on chart, full execution log, blotter
- **Research reports** — equity curve, drawdown chart, rolling Sharpe, monthly return heatmap, return distribution

### Robustness Tools
- Walk-forward validation with configurable windows
- Parameter sweep with grid search
- Multi-run comparison table with overlaid equity curves and scatter plots
- Pareto highlighting (best risk-adjusted runs)

---

## Portfolio Lab

### Portfolio Definitions
- Reusable instrument universes with rebalance policy and constraints
- Symbol-level weights, sector caps, turnover limits

### Strategy Blending
- Weighted combination of multiple models into a composite portfolio
- Blend-level backtest with contribution attribution

### Portfolio Backtesting
- Multi-asset orchestration across equity + derivatives + ETFs
- Async long-running jobs: submit → poll status → retrieve results

### Institutional Analytics
- Equity and drawdown curves
- Correlation matrix across holdings
- Monthly turnover analysis
- Dividend tracking and tax lot accounting

---

## Risk Engine

| Metric | Description |
|---|---|
| VaR / CVaR | Historical and parametric value-at-risk at configurable confidence levels |
| EWMA Volatility | Exponentially weighted moving average volatility estimate |
| Stress Scenarios | Pre-defined shock scenarios (2008 GFC, 2020 COVID, custom) |
| Beta | Market beta vs Nifty 50 and S&P 500 |
| PCA | Principal component analysis of portfolio return drivers |
| Drawdown Attribution | Per-holding contribution to portfolio drawdown |

---

## OMS & Compliance

- **Order lifecycle** — full audit trail from submission through fill or rejection
- **Fill tracking** — execution price, quantity, timestamp, venue
- **Restricted list enforcement** — orders against restricted symbols are blocked pre-submission
- **Audit log** — immutable append-only log; no DELETE operations allowed
- **Compliance reports** — exportable to PDF or Excel

---

## Paper Trading

- Virtual portfolio with configurable starting capital
- Full order entry (market, limit, stop)
- Real-time P&L and position tracking
- Transaction Cost Analysis (TCA) — commission, slippage, spread, market impact breakdown
- Strategy deployment — run a Model Lab strategy live against paper orders

---

## Cockpit Dashboard

The Cockpit is the quant operations aggregator — a single-page view combining:
- Portfolio snapshot (current positions, daily P&L, beta, VaR)
- Active signals from deployed strategies
- Risk metrics (drawdown, VaR breach alerts)
- Upcoming events (earnings, economic releases)
- Latest news filtered to portfolio symbols

---

## Platform & Infrastructure

### Plugin System
- YAML manifest-based plugins with sandboxed Python execution
- Plugin marketplace UI with install/uninstall
- Example plugins bundled (custom indicator, data adapter, screener preset)

### Authentication & Access
- JWT access + refresh token flow
- Role-based access control (admin, trader, read-only)
- Login, register, and password recovery flows

### Export Engine
- PDF reports via ReportLab
- Excel workbooks via openpyxl
- CSV export for all tabular data

### Alerts Engine v2
- User-scoped alert rules (price, screener condition, portfolio metric)
- Evaluator service runs rules on each market tick
- Alert history with acknowledge/dismiss
- WebSocket push for triggered alerts

### PWA & Mobile
- Web App Manifest + service worker for offline caching
- Mobile-responsive layout with touch interactions
- Pull-to-refresh on data views
- Swipe navigation between panels

### Data Quality
- Scan-based monitoring with configurable checks
- Historical scan results dashboard
- Per-symbol data quality score
