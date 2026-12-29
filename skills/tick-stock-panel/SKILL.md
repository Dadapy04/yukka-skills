---
name: tick-stock-panel
description: Self-hosted A-share (China) quant workbench — strategy screening, backtesting, factor mining, market-regime analysis, and anomaly monitoring — with a React panel, a 65-endpoint open API, and a 12-tool MCP server. Use to run, query, or build on the TSP panel for A-share research; it does research and monitoring only and places no live orders. Source repo cloned at ~/workspace/research/tick-stock-panel.
---

# Tick Stock Panel (TSP) — A股智能量化工作台

TSP is a self-hosted, single-container A-share quant workbench (Python 3.11+
FastAPI + Polars backend, React 18 + TypeScript frontend). One container runs
the API **and** serves the frontend build; all data stays local in Parquet
files — no external database. Source:
<https://github.com/shy3130/tick-stock-panel> (cloned 2026-11-19, commit
`362fd69`, version 0.3.37, MIT). Full source lives in
`~/workspace/research/tick-stock-panel`; docs are in `docs/` (Chinese) and
the README is Chinese — quote the Chinese terms below when searching them.

**Scope warning from the project itself:** TSP is a local quant research
tool, explicitly **not** investment software and **not** a charting terminal
(no Tonghuashun/TDX parity, no built-in "AI stock picks / limit-up
prediction"). It places **no live orders** — the only trading-adjacent
surface is a paper-trading plan in `docs/paper-trading-plan.md`.

## When to use it

- Run the panel to screen A-share strategies, run backtests, mine factors,
  or watch market regime / anomalies (auction, intraday, deviation alerts).
- Query panel data from another tool via the open API (65 endpoints) or the
  MCP server (12 tools) — e.g. an AI client asking for a kline, market
  overview, regime state, strategy list, or recent alerts.
- Extend it: plugin data sources, custom factors/strategies, page plugins
  (`docs/plugin-development.md`, `docs/secondary-development.md`).

## When NOT to use it

- Anything outside A-shares — data, strategies, and market logic are
  A-share-specific (T+1, fees/slippage, limit-up boards).
- Live trading / order placement — not supported; do not wire an execution
  path onto it.
- Modifying the repo without reading its house rules first: per
  `AGENTS.md`, read `CONTRIBUTING.md` fully before changing/debugging code,
  and `docs/secondary-development.md` before extensions — and never invent
  an API from a design doc that is not implemented yet.

## Setup (status: JALAN — dev mode, verified 2026-11-19)

### Setup status — 2026-11-19 (smoke test, no live trading)

**Result: panel RUNNING in dev mode on this VM.** Backend
`http://127.0.0.1:3018` + frontend `http://127.0.0.1:3011`
(both localhost-only; started manually, not via `dev.sh` — see below).
Free/no-key mode (`TICKFLOW_API_KEY` empty, `.env` mode 600, no keys
anywhere). No orders/trading involved — research tool only.

What was tried, in order:
- `docker`/`uv`/`pnpm` all absent at start (only `node` v24.22.1 /
  `npm`, Python 3.12.3). Docker NOT installed (per task rule, no sudo/apt).
- `uv` 0.13.9 installed user-level via the official Astral installer
  (`curl -LsSf https://astral.sh/uv/install.sh | sh`) → `~/.local/bin/uv`.
- `pnpm` 9.15.9 installed user-level via
  `npm install -g --prefix ~/.local pnpm@9` → `~/.local/bin/pnpm`
  (npm's default global prefix is `/usr`, so a plain `npm i -g` was avoided).
- `dev.sh` read first (requires `uv`+`pnpm`, kills whatever listens on
  3018/3011, runs `uv sync --frozen` + `pnpm install`, then starts both
  with `--reload`). First `./dev.sh` run failed at `uv sync --frozen`:
  wheel downloads from `files.pythonhosted.org` timed out after 3 retries
  (~15 s/attempt). Root cause: the pipe is ~800 KB/s and uv's default 50
  concurrent downloads starve each other; a single-file curl of the same
  7 MB wheel succeeds in ~9 s. `uv.lock` pins 1,721
  `files.pythonhosted.org` URLs, so a PyPI mirror index alone does NOT
  redirect downloads under `--frozen`. Fix that worked:
  `UV_CONCURRENT_DOWNLOADS=4 uv sync --frozen` (backend venv complete:
  FastAPI, Polars 1.44.1, uvicorn, duckdb, pyarrow, tickflow).
  CPU has AVX2+FMA, so no `legacy-cpu` extra needed.
- `.env` copied from `.env.example` (keys left empty = free mode).
- Backend started manually (no `--reload`, to save RAM — the box had
  ~1.1 GB available at the time):
  `cd backend && uv run --no-sync python -m uvicorn app.main:app --env-file ../.env --host 127.0.0.1 --port 3018`
  (RSS ~260 MB; PID changes per start — find it via
  `ps -eo pid,cmd | grep '[u]vicorn app.main'`). NOTE: the first instance
  (started ~20:05 WIB) was wiped by a runtime/service restart that also
  cleared /tmp; servers were re-started the same way and re-verified
  (`/health` ok, frontend 200) — they are plain nohup background
  processes, not a supervised service, so a VM restart will stop them.
- Frontend: `pnpm install` (1m 20s) then
  `BACKEND_HOST=127.0.0.1 BACKEND_PORT=3018 pnpm dev --host 127.0.0.1 --port 3011`
  (Vite 5.4.21, RSS ~390 MB).

Verification (2026-11-19 ~20:06 WIB):
- `GET /health` → 200 `{"status":"ok","version":"0.3.37","mode":"none",...}`
- `GET /api/openapi.json` → 200 (127,838 bytes, 65 paths / 49 GET — matches spec)
- `GET /docs` → 200; `GET /api/screener/market-snapshot` → 200 `{"as_of":null,"rows":[]}`;
  `GET /api/kline/instruments/search?query=000001` → 200 `{"results":[]}`
  (empty results are expected: fresh install, no data backfill run yet).
- Frontend `GET /` → 200, React app HTML (`lang="zh-CN"`).
- Boot log: "Application startup complete", "boot integrity check:
  近 7 个交易日数据完整"; strategy engine 0 strategies, monitor 0 rules.

Known quirks (non-fatal, free mode):
- `GET /api/health` → 404 (only `/health` exists); `/api/market/overview`
  → 404 (no such path in v0.3.37 — market snapshot lives at
  `/api/screener/market-snapshot`).
- Log warnings at startup: `PullScheduler: ext_gn_ths / ext_hy_ths error:
  Invalid port: ':1]'` and `FinancialScheduler skipped: 财务数据 ←
  TickFlow(档位不足) 不可用` — TickFlow tier insufficient in free mode.
- Data is empty until a backfill/pull runs (panel Settings → data source,
  or the ext-pull scheduler); realtime/minute/financials need a TickFlow key.

How to (re)start / stop:
- Start (from repo root, with `~/.local/bin` on PATH): backend as above,
  frontend as above; or just run `./dev.sh` now that `uv`+`pnpm` exist
  (note: it kills anything on 3018/3011 first and uses `--reload`).
- Stop: `pkill -f 'uvicorn app.main:app'` and
  `pkill -f 'vite --host 127.0.0.1 --port 3011'`;
  check with `curl http://127.0.0.1:3018/health` (should fail to connect).
- Docker path still untested (no Docker on this VM); VPS alternative if
  Docker is ever preferred: `docker run -p 3018:3018 ghcr.io/shy3130/tick-stock-panel:latest`.

### Option A — Docker, prebuilt image (recommended, no local build)

```sh
docker run -d --name tsp -p 3018:3018 -e DATA_DIR=/app/data \
  -v "${PWD}/data:/app/data" ghcr.io/shy3130/tick-stock-panel:latest
# Open http://localhost:3018
```

With config: copy `.env.example` to `.env` first and add
`--env-file .env` (keep `-e DATA_DIR=/app/data` and the data mount).
On Linux, add `--add-host=host.docker.internal:host-gateway` if a
host-side data source must be reached from the container.

### Option B — Docker Compose (local build, full mounts)

```sh
cd ~/workspace/research/tick-stock-panel
cp .env.example .env
docker compose up --build
# Open http://localhost:3018
```

### Option D — Dev mode (for二次开发 / frequent updates)

Requires Python ≥ 3.11, Node ≥ 20, `uv`, `pnpm`.

```sh
cd ~/workspace/research/tick-stock-panel
cp .env.example .env        # fill TICKFLOW_API_KEY as needed (empty = free mode)
./dev.sh                    # Windows: .\dev.ps1
# backend  -> http://localhost:3018   frontend -> http://localhost:3011
# Custom ports: BACKEND_PORT=8000 FRONTEND_PORT=5173 ./dev.sh
# Ctrl-C stops both. NOTE: dev.sh kills whatever listens on those ports.
```

Manual split start (instead of `dev.sh`): backend
`cd backend && uv run --no-sync python -m uvicorn app.main:app --reload --host 0.0.0.0 --port 3018`;
frontend `cd frontend && pnpm dev --host 0.0.0.0 --port 3011`.
Old CPUs without AVX2: set `BACKEND_EXTRAS=legacy-cpu`; vectorbt
backtests need `BACKEND_EXTRAS=backtest`.

## Configuration (`.env`, copied from `.env.example`)

| Key | Meaning |
|---|---|
| `TICKFLOW_API_KEY` | Built-in default data source. **Empty = free "None" mode**: historical daily K via free-api (same-day data ~1–2h after close), enough for core strategy/backtest use. A key unlocks tiers: Free = first 5 watchlist symbols realtime (≥6s refresh); Starter+ = full-market realtime; Pro = minute K + order book; Expert = WebSocket + financials + full minutes. |
| `AI_PROVIDER`, `AI_BASE_URL`, `AI_API_KEY`, `AI_MODEL` | Optional AI assistant (default `openai_compat`, e.g. DeepSeek). Leave blank to skip AI features. |
| `HOST`, `PORT` | Default `0.0.0.0:3018`. |
| `AUTH_PASSWORD` | Optional first-boot access password (≥6 chars). Set it for any public deployment; keep `.env` mode 600 and never commit it. |
| `DATA_DIR` | Data dir (`./data` local, `/app/data` in Docker). |
| `BACKEND_EXTRAS` | `legacy-cpu`, `backtest`, or both. |

Data sources are pluginized — switch/add sources in panel
**Settings → Data source** or via YAML plugin declarations
(`docs/custom-data-source.md`); the strategy → backtest → monitor chain
shares one "enriched" data standard (68 indicator/signal columns in one
Parquet scan).

## What the panel does (19 pages — see `docs/features.md`)

- **Data & research:** capability routing (6 dataset classes routed per
  source), indicator pipeline, strategy engine (custom + AI-generated
  strategies, ms-level full-market scan), backtests (factor / strategy /
  minute, T+1 + fees + slippage, factor attribution), factor platform
  (DSL custom factors) and factor mining (out-of-sample search).
- **Market watch:** regime (6-stage sentiment cycle + concept/sector
  leaders), anomaly monitor (auction / intraday / deviation), monitor
  center (AND/OR rules + voice + Feishu push), single-stock analysis
  (9 key price levels + AI 4-dimension analysis), limit-up ladder.
- **Open capabilities:** open API, MCP server, AI chat assistant
  (one sentence → panel data, with a visible tool trace and a
  confirmation card before generating signals / running backtests /
  backfilling data), extension pages and page plugins.

## Open API (65 endpoints, token scopes)

Create a token in panel **Settings → Open API** (shown once, `tsp_...`
prefix). Six scopes; the panel gateway is the final authority — a scope
declared but not granted returns 403.

```sh
curl -H "Authorization: Bearer tsp_xxxx" http://127.0.0.1:3018/api/...
```

Contract + examples: `examples/open-api/README.md`,
`docs/features.md` (open-API section). SSE event stream is available.

## MCP server (12 tools — the agent-friendly path)

In `mcp-server/` (`tsp-mcp-server` entry point, `pyproject.toml`).
It is a thin bridge: MCP stdio → HTTP + Bearer token → panel open
gateway. All permission/rate-limit/contract decisions stay on the panel.

```json
{
  "mcpServers": {
    "tick-stock-panel": {
      "command": "uv",
      "args": ["--directory", "/path/to/tick-stock-panel/mcp-server", "run", "tsp-mcp-server"],
      "env": {
        "TSP_BASE": "http://127.0.0.1:3018",
        "TSP_TOKEN": "tsp_xxxx",
        "TSP_SCOPES": "read:market,read:ext,read:analysis"
      }
    }
  }
}
```

| Scope | Tools |
|---|---|
| `read:market` | `search_instrument` (code/name/pinyin), `get_kline` (daily K, forward-adjusted), `get_index_kline`, `get_market_overview` (advancers/decliners, turnover, limit-ups, sentiment) |
| `read:analysis` | `get_regime_state`, `list_strategies` / `get_strategy_detail`, `get_recent_alerts` |
| `read:ext` | `list_ext_tables` / `query_ext_table` |
| `write:ext` | `write_ext_rows` (enters the strategy data plane — grant cautiously) |
| `run:backtest` | `run_backtest` (pure Polars engine) |

Deliberately **not** included: paper/live trading endpoints — do not hand
order capability to an AI client; add it in `server.py` only if the user
explicitly asks. Manual check: `cd mcp-server && TSP_TOKEN=tsp_xxxx uv run tsp-mcp-server`
(see `mcp-server/README.md` and `mcp-server/smoke_test.py`).

## Input / output

- **Input:** A-share code/name/pinyin, date range, strategy definition or
  factor DSL, backtest params (T+1, fees, slippage), API token + scopes.
- **Output:** panel pages at `http://localhost:3018`; API/MCP return raw
  JSON (kline rows, market overview, regime state, strategy hits,
  backtest equity/drawdown/trade list, alerts). Errors come back as
  readable text the caller can correct from.

## Limits

- A-shares only; UI and docs are Chinese — use the Chinese terms above
  when navigating or searching the repo.
- Free (no-key) mode is historical daily K only; realtime/minute/financial
  data needs a TickFlow subscription tier.
- Single container, local Parquet storage — back up `./data` before
  upgrades (`docker pull ...:latest && docker rm -f tsp` then re-run with
  the same mounts); verify the data dir first per `docs/deployment.md`.
- Repo layout: `backend/app/` (FastAPI), `frontend/src/` (React),
  `mcp-server/src/tsp_mcp_server/`, `docs/`, `examples/` (data-source
  plugin, open-api), `tiers.yaml`, `docker-compose.yml`, `dev.sh`.
