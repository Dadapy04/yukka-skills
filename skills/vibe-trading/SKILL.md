---
name: vibe-trading
description: "Personal trading agent framework (HKUDS Vibe-Trading v0.1.19): finance research, backtesting across 13 engines and 28 market-data sources, Alpha Zoo (478 pre-built alphas), 89 finance skills, 30 multi-agent swarm teams, Shadow Account trade-journal loop, paper trading, and broker connectors (paper + mandate-gated live). Use for equity/crypto/futures research, strategy backtests, options analysis, and portfolio work. NOT for Flint — use flint-scalping for that. Source repo cloned at ~/workspace/research/Vibe-Trading."
---

# Vibe-Trading

Distilled from [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) v0.1.19 (MIT, Python 3.11+, FastAPI backend + React frontend + CLI + MCP server). The full source, the complete upstream skill spec, all 89 bundled finance skills, and the guides live in `~/workspace/research/Vibe-Trading` — read `agent/SKILL.md` there before a deep run, `agent/src/skills/<name>/SKILL.md` for a specific methodology, and `guides/*.md` for installation, brokers, and research workflows.

## What it is

A natural-language finance research agent: ask a question in plain English and get research reports, runnable backtests, and paper portfolios. It covers HK/US/Canada equities, China A-shares, India, Korea, Taiwan, Vietnam, Brazil, Argentina, crypto, futures, forex, and options — with 28 market-data sources and ordered fallback.

What it does, in one line each:

- **Backtesting** — 13 engines (ChinaA, GlobalEquity, IndiaEquity, KoreaEquity, VietnamEquity, BrazilEquity, ArgentinaEquity, TaiwanEquity, Crypto, ChinaFutures, GlobalFutures, Forex, cross-market Composite) plus an options portfolio engine. Each engine models its market's real rules (price limits, lots, taxes, settlement, short-sale bans).
- **Alpha Zoo** — 478 pre-built alphas across qlib158 (154), alpha101 (101), gtja191 (191), academic (12), fundamental (20); one-line IC/IR benchmarking.
- **Finance skills (89)** — technical analysis (candlestick, Elliott wave, Ichimoku, SMC, harmonic, chanlun), quant methods, risk (VaR/CVaR, stress testing), options (Black-Scholes, Greeks, multi-leg payoffs), SEC filings, earnings, ETF flows, crypto desk (funding, liquidations, flows, unlocks), behavioral finance, macro, credit, sector rotation.
- **Shadow Account (flagship loop)** — feed a broker CSV export: `analyze_trade_journal` profiles behavior → `extract_shadow_strategy` distills 3–5 if-then rules from profitable roundtrips → `run_shadow_backtest` computes delta-PnL vs realized trades → `render_shadow_report` produces an HTML/PDF report → `scan_shadow_signals` lists today's matching symbols (research only).
- **Swarm teams (30)** — Investment Committee (bull/bear debate → risk review → PM decision), Global Equities Desk, Crypto Trading Desk, Earnings Research Desk, Macro/Rates/FX Desk, Quant Strategy Desk, Risk Committee, and 23 more.
- **Paper trading** — daily accounts persist cash, fills, and NAV between sessions; a separate simulation replays an A-share session in five-minute steps. `paper_trade_step` never places real orders.
- **Research artifacts** — versioned, searchable, dated evidence; compare any two revisions; export JSON/Markdown.
- **Brokers (19 connectors)** — read-only and paper profiles plus mandate-gated live-trade profiles (e.g. Alpaca, Binance, IBKR, Robinhood, Longbridge, KIS, Upbit). See "Safety rules" below — live trading is never the default.

## When to use it

- "Backtest this strategy on AAPL / BTC / 2330.TW" — pick the engine for the market, write `config.json` + `code/signal_engine.py`, run `backtest()`.
- "Compare AAPL vs MSFT over 2024" / "which month accounts for the largest gap in returns?" — research session.
- "Benchmark alpha101 on CSI300 2018–2025" — Alpha Zoo CLI.
- "Review my trades" — `/journal` then `/shadow` (Shadow Account loop).
- "Run an investment committee on TSLA" — swarm run.
- "What are the Greeks / payoff for this multi-leg options position?" — Options Lab / `analyze_options_payoff`.
- "Screen stocks by market cap / factor" — `screen_market`, `factor_analysis`.
- Market data, SEC filings, earnings, fund flows, options chains — the 85 MCP tools.

Do NOT use it for Flint Trade devnet — that is `flint-scalping` (browser UI, SOL-USDC-PERP, paper money). Vibe-Trading has no Flint support. Do NOT use it for on-chain/BNB work — that is `trade-flap-token` / `binance-agentic-wallet` territory.

## Setup / prerequisites — INSTALLED 2026-11-19

The package is **installed** in its own venv (see "Setup status" below). Install is heavy — full dependency set includes langchain/langgraph, pandas, numpy, scipy, yfinance, akshare, ccxt, fastapi, duckdb, scikit-learn.

```bash
pip install vibe-trading-ai        # PyPI package; gives vibe-trading, vibe-trading serve, vibe-trading-mcp
vibe-trading init                  # setup wizard: pick a model provider
vibe-trading                       # interactive CLI / TUI
```

## Setup status (2026-11-19)

- **Status: WORKING (smoke-tested).** `vibe-trading-ai` 0.1.19 installed from PyPI.
- **Venv:** `~/workspace/custom-skills/vibe-trading/.venv/` (Python 3.12.3, ~187 packages). Install log: `install.log` in the same dir. First `pip install` attempt was interrupted by a runtime restart mid-install (partial: 114 pkgs); re-run completed cleanly (`PIP_EXIT=0`). Always use `TMPDIR=~/tmp` for builds (`/tmp` tmpfs is only 512 MB).
- **Verified commands (all pass):**
  - `~/.venv/bin/vibe-trading --help` → full CLI help (run/serve/alpha/swarm/paper/…)
  - `~/.venv/bin/vibe-trading alpha list` → Alpha Zoo table, "50 of 478 alphas", no LLM needed
  - `./run_with_hcnsec.sh provider doctor` → provider `openai`, model `sensenova-6.8-flash`, base `https://api.hcnsec.cn`, key `set`
  - `./run_with_hcnsec.sh run -p "Answer in one short sentence: what is 2+2? Do not use any tools." --max-iter 2 --json` → `{"status": "success", "run_id": "20261118_201412_81_f00505"}`; `llm_usage.json` confirms 1 LLM call via provider `openai`, model `sensenova-6.8-flash` (14,057 in / 12 out tokens). NO live trade, no order placed.
- **LLM wiring (Hcnsec):** `run_with_hcnsec.sh` in this dir sets `LANGCHAIN_PROVIDER=openai`, `LANGCHAIN_MODEL_NAME=sensenova-6.8-flash` (backup: `sensenova-6.8-flash-lite`), `OPENAI_BASE_URL=https://api.hcnsec.cn/v1`, `LANGCHAIN_MAX_TOKENS=2000`, and fetches an `hsurr:` surrogate for the Hcnsec key from the Secure Vault at runtime — the key itself is NEVER written to any file. Verified live 2026-11-19 ~03:14 WIB: `GET /v1/models` lists sensenova models, and a direct `chat` call to `sensenova-6.8-flash` answered. Note: sensenova spends reasoning tokens before answering — keep `LANGCHAIN_MAX_TOKENS` ≥ 2000 or replies truncate. Hcnsec gateway had deteriorated before (HTTP 500 on 2026-11-15); if a run fails with 5xx, re-check with `python3 ~/workspace/custom-connectors/custom.hcnsec/bin/hcnsec.py models` before blaming the skill.
- **Still missing / needs Yukka:** nothing blocking for paper research. Live trading is NOT wired and NOT authorized — it needs (a) a broker connector mandate + his explicit per-action approval, and (b) if he ever wants a key baked into `~/.vibe-trading/.env` instead of the surrogate wrapper, he must supply it himself (never paste keys in chat). Xingchi is NOT used (chat blocked for non-coding clients).
- **Usage:** `cd ~/workspace/custom-skills/vibe-trading && ./run_with_hcnsec.sh run -p "<research prompt>" --max-iter <n>`; no-LLM commands work directly: `.venv/bin/vibe-trading alpha list`, `.venv/bin/vibe-trading --help`. Paper only; see "Safety rules" below.

Alternative from the cloned checkout (needs Docker for the web app):

```bash
cd ~/workspace/research/Vibe-Trading
cp agent/.env.example agent/.env   # set provider + API key in agent/.env
docker compose up --build          # frontend + API together at http://localhost:8899
```

- Python 3.11+ required.
- LLM provider: any supported provider key (OpenRouter, OpenAI, Anthropic, DeepSeek, Gemini, Groq, Ollama local, GitHub Copilot, Claude Code CLI, OpenAI Codex OAuth). `run_swarm` needs an LLM key (`OPENAI_API_KEY` + `LANGCHAIN_MODEL_NAME`); most other tools work without one.
- Market data with **no key at all**: HK/US/Canada equities + crypto (yfinance/stooq/yahoo + OKX), China A-shares (akshare/baostock/tencent/sina/eastmoney).
- Optional keys, graceful fallback to free sources: `TUSHARE_TOKEN` (A-share premium quality), `FINNHUB_API_KEY` / `ALPHAVANTAGE_API_KEY` / `TIINGO_API_KEY` / `FMP_API_KEY` (premium US data), `FRED_API_KEY` (macro), `GILDATA_TOKEN` (opt-in financial queries/screening — token alone enables nothing without explicit opt-in), `TICKERALL_API_KEY` + `TICKERALL_ACCOUNT_ID` (hosted MT5 forex feed, explicit-only).
- Never paste broker API keys or LLM keys into a chat. Enter secrets only in the local hidden terminal prompt, the local connection form, or `agent/.env`. Never print a credential.

## How to use it (once installed)

```bash
vibe-trading                        # interactive CLI; /help lists commands
vibe-trading alpha list             # browse factor libraries
vibe-trading alpha bench --zoo gtja191 --universe csi300 --period 2018-2025
vibe-trading playbook list          # scheduled research templates
vibe-trading --swarm-run investment_committee '{"target":"TSLA","market":"US"}'
vibe-trading serve --port 8899      # FastAPI server; docs at http://localhost:8899/docs
vibe-trading-mcp                    # MCP server (stdio) for Claude Desktop / OpenClaw / Cursor
```

CLI shortcuts inside a session: `/model` (switch provider/model), `/history` (resume a prior conversation), `/show <run-id>` (inspect a saved run), `/pine` (export strategy as Pine Script), `/journal` (analyze exported trade history), `/shadow` (shadow-account comparison), `/alpha-zoo`, `/paper-trading`, `/journal`, `/portfolio`, `/options`, `/correlation`, `/research-artifacts`, `/scheduled`.

API: `POST /sessions` → `POST /sessions/{id}/messages` → `GET /sessions/{id}/events` (streaming); `GET /runs` and `GET /runs/{run_id}` for saved runs. Authenticated clients send `Authorization: Bearer <key>`.

MCP config (e.g. Claude Desktop `claude_desktop_config.json`):

```json
{ "mcpServers": { "vibe-trading": { "command": "vibe-trading-mcp" } } }
```

Key MCP tools (85 total; full table in `agent/SKILL.md`): `list_skills`, `load_skill`, `backtest`, `alpha_bench`, `alpha_zoo`, `factor_analysis`, `get_market_data`, `analyze_options`, `analyze_options_payoff`, `pattern_recognition`, `screen_market`, `get_sec_filings`, `get_financial_statements`, `get_options_chain`, `analyze_trade_journal`, `extract_shadow_strategy`, `run_shadow_backtest`, `render_shadow_report`, `scan_shadow_signals`, `list_swarm_presets`, `run_swarm`, `paper_trade_step`, `paper_trade_reconcile`, `quantlib_call` (235 read-only callables), `cashflow_performance`, `orderbook_depth`, `sentiment`, `technical_indicators`, `trading_account` / `trading_positions` / `trading_orders` / `trading_quote` (selected connector, read-only unless a mandate-gated write profile is selected).

Backtest workflow (from the upstream skill):

1. `list_skills()` to discover strategy patterns.
2. `load_skill("strategy-generate")` for the strategy creation guide.
3. `write_file()` to create `config.json` and `code/signal_engine.py`.
4. `backtest()` to run and get metrics (Sharpe, return, drawdown, etc.).

## Safety rules — read before any trading action

- **Paper first, always.** Backtests and `paper_trade_step` are research; they never place real orders.
- **Live trading needs two gates:** the broker connector's own mandate gate (live-write profiles require a mandate) AND Yukka's explicit approval for that specific action. Standing rule: no wallet transaction and no live order without his explicit approval for that specific action. Never auto-submit, never live-trade on a general "go ahead".
- **Per-broker reality:** some connectors are structurally read-only or paper-only (e.g. Shoonya/Dhan, Upbit, Toss, Trading 212 — live order placement is disabled by design; KIS has a genuine paper sandbox on a separate host/port from live). Check the connector profile in `guides/portfolio-and-brokers.md` before assuming a live trade is even possible.
- **Broker keys** go only in the local connection form / hidden terminal prompt / `agent/.env` — never in chat, never in a file that gets shared.
- **Backtests are not promises.** Report the benchmark actually evaluated, fees/slippage applied, and the out-of-sample result separately from the in-sample fit; never present an in-sample Sharpe as expected live return.

## Limits

- Installed 2026-11-19 in `~/workspace/custom-skills/vibe-trading/.venv/` (vibe-trading-ai 0.1.19, smoke-tested incl. Hcnsec LLM round-trip); see "Setup status" above.
- Heavy dependency footprint; do not install inside a minimal venv without checking disk/Python version first.
- yfinance is an unofficial Yahoo client — availability is best-effort and subject to Yahoo's personal-use terms.
- Intraday backtests are rejected for Korea/Taiwan/Vietnam engines (daily bars only); some engines are long-only (KRX, HOSE, TWSE short selling is not modelled).
- Options IV diagnostics check model-price consistency; they do not certify an arbitrage-free surface and are not executable quotes or trading advice.

## Available connectors

- [GitHub](/opt/hatch/connectors/github/CONNECTOR.md) for cloning repos and reading audit history.
- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills (`flint-scalping` for Flint devnet, `last30days-skill` for 30-day community/market sentiment, `trade-flap-token` for Flap token trades).
