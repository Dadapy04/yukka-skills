---
name: freqtrade
description: "Free open-source crypto trading bot framework (Freqtrade, Python): backtest, hyperopt, and run strategies on major CEX/DEX exchanges with dry-run first. Use for any Freqtrade task: setting it up, writing a strategy, downloading data, backtesting, optimizing parameters, or running the bot in dry-run/live mode. Source repo cloned at ~/workspace/research/freqtrade."
---

# Freqtrade

[Freqtrade](https://github.com/freqtrade/freqtrade) is a free and open-source crypto trading bot written in Python. It supports all major exchanges, is controlled via Telegram or web UI, and ships backtesting, plotting, money-management, and machine-learning strategy optimization (FreqAI). Full source and docs live in `~/workspace/research/freqtrade` — read `docs/` there before a deep task instead of re-deriving it here. Cloned 2026-11-19, shallow (`--depth 1`), commit `56a3326`, version `2026.11-dev`.

## When to use this skill

- Set up Freqtrade, write or modify a strategy, download market data, backtest, hyperopt-tune, or run the bot.
- Compare or evaluate a Freqtrade strategy's backtest results.
- Any question about Freqtrade commands, config, or supported exchanges.

Do NOT use this skill for Flint Devnet scalping (use `flint-scalping`), Flap token trades on BNB (use `trade-flap-token`), or Binance Agentic Wallet actions (use `binance-agentic-wallet`). Freqtrade is a separate, general crypto bot framework.

## Critical rules

- **Dry-run first, always.** Start with `freqtrade trade --dry-run`. Never switch to live trading without the user's explicit approval for that specific action, and never with real funds until a backtest has been reviewed.
- **Exchange API keys live in the config file only.** Never print keys or secrets in chat, logs, or files. Use read-only/trading keys with IP restrictions where the exchange supports it; never enable withdrawals on a bot key.
- **Backtest before live, and distrust a backtest alone.** Check lookahead bias with `lookahead-analysis` / `recursive-analysis` before trusting a result. A backtest is not a promise of live profit.
- **No trade, order, or config change on a live exchange without the user's explicit per-action approval.** This skill documents the tool; it does not authorize spending.
- **Do not run the repo's `./setup.sh` blindly and do not use sudo/apt.** Follow the setup section below.

## Setup status on this machine (verified 2026-11-19)

- **INSTALLED and runnable (venv, dry-run only).** Venv: `~/workspace/research/freqtrade/.venv` (Python 3.12.3, 84 packages, ~732 MB). Install path: `python3 -m venv .venv` in the repo, then `.venv/bin/pip install -r requirements.txt` (all 64 pinned lines incl. `ccxt==4.5.92`, `TA-Lib==0.8.3` — TA-Lib installed from wheel with no errors, no system lib needed) + `.venv/bin/pip install -e . --no-deps`. `pip check`: no broken requirements. `TMPDIR=~/tmp` used (`/tmp` tmpfs is only 512 MB). No Docker (not present on this VM), no sudo/apt, repo `setup.sh` not run.
- **Verified working (all offline, no keys, no orders):**
  - `.venv/bin/freqtrade --version` → `freqtrade 2026.11-dev-56a3326`, CCXT 4.5.92, Python 3.12.3.
  - `.venv/bin/freqtrade --help` → all 32 subcommands listed.
  - `.venv/bin/freqtrade create-userdir --userdir ~/tmp/ft-smoke/user_data` → OK (exit 0).
  - `.venv/bin/freqtrade list-strategies --userdir ~/tmp/ft-smoke/user_data` → OK; bundled `SampleStrategy` loads (shown twice as `sample_strategy.py` + the copy `SampleStrategy.py` — duplicate-name warning is cosmetic).
  - `.venv/bin/freqtrade list-exchanges` → OK (exit 0, full table).
  - Smoke userdir kept at `~/tmp/ft-smoke/user_data` (config `config_smoke.json`: Binance, dry-run, empty keys, pair `BTC/USDT`, 5m; sample candles `tests/testdata/BTC_USDT-5m.feather`, 3,106 rows 2025-11-24→2025-12-04, copied to `data/binance/` and `data/kraken/`).
- **NOT YET VERIFIED — network-blocked on this VM (not a setup problem):** `download-data` and `backtesting` both fail at `reload_markets` with `ExchangeNotAvailable`. Root cause, verified 2026-11-19: this VM has no direct egress (direct curl → connection failure) and only an authenticated egress proxy; ccxt passes `proxy=None` explicitly on every request, which overrides aiohttp's `trust_env` proxy lookup, so even `ccxt_config: {"aiohttp_trust_env": true}` does not help (raw aiohttp with `trust_env=True` reaches Kraken fine, HTTP 200; ccxt with the same setting still fails). Separately, `api.binance.com` returns HTTP 451 (geo-block) through the proxy, while `data-api.binance.vision` and `api.kraken.com` return 200. Fix for real use: run Freqtrade on a host with direct internet, or point ccxt at a user-owned proxy via `exchange.ccxt_config` / `ccxt_async_config` (`aiohttp_proxy`) — do NOT reuse the VM runtime's egress proxy credential. Until then, backtest/download/hyperopt/live-trade commands cannot run here; all offline commands above do work.
- **Not installed (optional extras):** `requirements-hyperopt.txt`, `requirements-plot.txt`, `requirements-freqai.txt` — install only when hyperopt/plotting/FreqAI is needed.
- No exchange API keys are configured anywhere here; dry-run only unless the user explicitly approves otherwise per the critical rules above.

## Supported exchanges (from README)

- **Spot:** Binance, BingX, Bitget, Bybit (incl. EU), Gate (incl. EU), HTX, Hyperliquid (DEX), Kraken, OKX (incl. MyOKX).
- **Futures:** Binance, Bitget, Bybit, Gate, Hyperliquid, Kraken, OKX.
- Many other CCXT exchanges may work but are not guaranteed. Read `docs/exchanges.md` for exchange-specific notes (esp. leverage, in `docs/leverage.md`) before using one.

## Workflow

All commands run from the repo directory (or any directory once `freqtrade` is on PATH), with a user directory holding config, strategies, and data (default `user_data/`).

### 1. Scaffold

```bash
cd ~/workspace/research/freqtrade
freqtrade create-userdir --userdir user_data
freqtrade new-config --config user_data/config.json        # interactive: exchange, keys, stake, dry-run
freqtrade new-strategy --strategy MyStrategy --template minimal   # creates user_data/strategies/MyStrategy.py
```

Config templates live in `config_examples/` (`config_binance.example.json`, `config_kraken.example.json`, `config_full.example.json`, `config_freqai.example.json`). Copy one and edit — do not paste secrets into chat. A sample strategy is `freqtrade/templates/sample_strategy.py`.

### 2. Get data

```bash
freqtrade download-data --config user_data/config.json --pairs BTC/USDT ETH/USDT --timeframes 5m 1h --days 30
freqtrade list-data --config user_data/config.json        # what is cached
freqtrade list-pairs --config user_data/config.json --exchange binance   # available pairs
```

### 3. Backtest and validate

```bash
freqtrade backtesting --config user_data/config.json --strategy MyStrategy --timerange 20260101-20261101
freqtrade backtesting-show --config user_data/config.json --strategy MyStrategy   # detail per trade
freqtrade lookahead-analysis --config user_data/config.json --strategy MyStrategy
freqtrade recursive-analysis --config user_data/config.json --strategy MyStrategy
freqtrade plot-dataframe --config user_data/config.json --strategy MyStrategy --pairs BTC/USDT
```

### 4. Optimize

```bash
freqtrade hyperopt --config user_data/config.json --strategy MyStrategy --hyperopt-loss SharpeHyperOptLoss --epochs 100
freqtrade hyperopt-show --config user_data/config.json --strategy MyStrategy
freqtrade edge --config user_data/config.json --strategy MyStrategy
```

### 5. Run

```bash
freqtrade trade --config user_data/config.json --strategy MyStrategy --dry-run   # always first
freqtrade trade --config user_data/config.json --strategy MyStrategy              # LIVE — explicit user approval only
freqtrade webserver --config user_data/config.json   # web UI (install UI first: freqtrade install-ui)
```

### 6. Inspect and maintain

```bash
freqtrade list-strategies --config user_data/config.json
freqtrade list-exchanges --config user_data/config.json
freqtrade list-markets --config user_data/config.json --exchange binance
freqtrade show-trades --config user_data/config.json
freqtrade show-config --config user_data/config.json
freqtrade test-pairlist --config user_data/config.json
freqtrade strategy-updater --config user_data/config.json   # migrate old strategies
freqtrade convert-data --config user_data/config.json
```

Full subcommand list (verified in `freqtrade/commands/arguments.py`): `trade`, `create-userdir`, `new-config`, `show-config`, `new-strategy`, `download-data`, `convert-data`, `convert-trade-data`, `trades-to-ohlcv`, `list-data`, `backtesting`, `backtesting-show`, `backtesting-analysis`, `edge`, `hyperopt`, `hyperopt-list`, `hyperopt-show`, `list-exchanges`, `list-markets`, `list-pairs`, `list-strategies`, `list-hyperoptloss`, `list-freqaimodels`, `list-timeframes`, `show-trades`, `test-pairlist`, `convert-db`, `install-ui`, `plot-dataframe`, `plot-profit`, `webserver`, `strategy-updater`, `lookahead-analysis`, `recursive-analysis`.

## Strategies

- Strategies are Python classes in `user_data/strategies/`, subclassing `IStrategy`, with `populate_indicators()` / `populate_entry_trend()` / `populate_exit_trend()`. See `freqtrade/templates/sample_strategy.py` and `docs/strategy-customization.md` (in `docs/`).
- FreqAI (ML strategies) is optional and heavier: `requirements-freqai.txt` (+ `requirements-freqai-rl.txt` for reinforcement learning), templates in `freqtrade/templates/FreqaiExampleStrategy.py`. Only set it up when the user asks for ML.
- Telegram control: configure `telegram` in the config for `/status`, `/profit`, `/stop`, `/forcesell` etc. — see `docs/bot-usage.md`.

## Input / output

- **Input:** a config JSON (exchange + credentials + stake currency/amount + `dry_run` flag), a strategy file, a timerange, and (for backtests) downloaded OHLCV data.
- **Output:** backtest tables (total profit, win rate, max drawdown, Sharpe/Sortino, per-pair results), hyperopt best parameters, trade logs / SQLite DB (`tradesv3.sqlite` in the user directory), web UI at `http://127.0.0.1:8080` by default when the webserver runs.

## Limits

- Heavy native install; runnable on this machine since 2026-11-19 (venv, see setup status), but any command needing exchange network access (`download-data`, `backtesting`, `trade`, `hyperopt`, `list-markets`) is blocked by the VM egress design — use a host with direct internet for those. No exchange credentials are configured here.
- Backtests use historical data and can overfit; hyperopt results need out-of-sample validation.
- Some exchanges need extra config (e.g. futures/leverage settings); check `docs/exchanges.md` first.
- Freqtrade is for educational use per its own disclaimer: never risk money the user cannot afford to lose.

## Available connectors

- [GitHub](/opt/hatch/connectors/github/CONNECTOR.md) for cloning/updating the Freqtrade repo and reading issues.
- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

## Websites

- [Freqtrade docs](https://www.freqtrade.io) — installation, configuration, strategy guides.
- [Freqtrade GitHub](https://github.com/freqtrade/freqtrade) — source, issues, releases.
- [Freqtrade Discord](https://discord.gg/p7nuUNVfP7) — community support.
