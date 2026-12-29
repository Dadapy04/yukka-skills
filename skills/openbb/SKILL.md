---
name: openbb
description: Financial market data via the OpenBB Open Data Platform (ODP) — Python library, REST API server, and CLI for equities, crypto, ETFs, forex, fixed income, economy, and news from many providers. Use for market-data research, screening, and backtesting; never for placing trades. Source repo cloned at ~/workspace/research/OpenBB.
---

# OpenBB — Open Data Platform (ODP)

OpenBB ODP is the open-source data layer that connects once to many market-data
providers and exposes the same data to Python, a REST API, a CLI, an MCP server,
and OpenBB Workspace / Excel. It is **data only — not a broker and not a
trading/execution tool**. Source: <https://github.com/openbq-org/OpenBB>
(mirror of OpenBB-finance/OpenBB; cloned 2026-11-19, commit `fac2bd4`,
version 5.0.0). Full source lives in `~/workspace/research/OpenBB` — read the
relevant provider/extension code there before a deep task instead of
re-deriving it here. Docs: <https://docs.openbb.co>.

## When to use it

- Historical prices, OHLCV, dividends/splits for a ticker.
- Fundamentals / financial statements, ratios, analyst estimates.
- Screener-style queries: find symbols, sector/industry data, ETF holdings.
- Macro data: FRED, ECB, IMF, OECD, BLS, Fed, SEC EDGAR filings.
- Crypto, forex, commodities, fixed income, derivatives, news.
- Feeding data into a quant script, a backtest, or an AI copilot via the
  REST API (`openbb-api`) or the MCP server.

## When NOT to use it

- Placing orders or managing a live portfolio — OpenBB has no execution.
- Real-time tick data for latency-sensitive trading — providers vary, and
  many feeds are delayed or end-of-day; check the provider's terms.
- As a sole source for a trading decision — cross-check the provider and
  the timestamp of any quote before acting on it.

## Setup (status: INSTALLED — see "Setup status" below)

Install (Python 3.11–3.14, from the repo README) — always inside the
per-skill venv, never into system Python:

```sh
python3.12 -m venv ~/workspace/custom-skills/openbb/.venv
export TMPDIR=~/tmp   # /tmp tmpfs is only 512 MB; pip builds need more room
~/workspace/custom-skills/openbb/.venv/bin/pip install --no-cache-dir openbb openbb-cli
```

Or, to work from the cloned source (monorepo, `uv` workspaces):

```sh
cd ~/workspace/research/OpenBB/openbb_platform
uv sync                       # or: pip install -e .  (heavy — many provider deps)
```

## Setup status

- **2026-11-19 — INSTALLED and smoke-tested.** Venv:
  `~/workspace/custom-skills/openbb/.venv` (Python 3.12.3, ~1.2 GB).
  Installed: `openbb 5.0.0`, `openbb-cli 2.0.1`, plus provider packages
  (`openbb-sec`, `openbb-nasdaq`, `openbb-fred`, `openbb-bls`,
  `openbb-us-eia`, `openbb-ecb`, `openbb-cboe`, `openbb-news`, …).
  Install log: `~/workspace/custom-skills/openbb/install.log` (exit 0).
  Note: an earlier `pip install` run was killed mid-way by a runtime
  restart (empty log, nothing installed); the retry completed cleanly.
- **Verified (all passed, no key, no trading):**
  - `~/workspace/custom-skills/openbb/.venv/bin/python -c "from openbb import obb"` → import OK.
  - `~/workspace/custom-skills/openbb/.venv/bin/openbb --help` → exit 0, CLI help prints.
  - `~/workspace/custom-skills/openbb/.venv/bin/python smoke_test.py` → `SMOKE TEST OK`
    (`obb.sec.cik_map("AAPL")` → CIK `0000320193`, provider `sec`).
  - `~/workspace/custom-skills/openbb/.venv/bin/openbb sec.cik_map --symbol AAPL` →
    `{"ok": true, "result": {"results": {"cik": "0000320193"}, "provider": "sec"}}`.
  - Bonus no-key check: `obb.ecb.key_interest_rates()` → 10,184 rows
    (ECB rates from 1999-01-01).
- **v5 API change (important):** OpenBB 5.0 dropped the v4
  `obb.equity.price.historical(...)` shape. Data is now accessed
  **per provider**: `obb.<provider>.<namespace>.<command>(...)`, e.g.
  `obb.nasdaq.equity.historical("AAPL")`, `obb.sec.cik_map("AAPL")`,
  `obb.ecb.key_interest_rates()`. The CLI is provider-based the same way
  (`openbb sec.cik_map --symbol AAPL`). Old v4 examples below were
  updated to v5.
- **Known caveat — Nasdaq provider returns empty data:** on 2026-11-19
  both `obb.nasdaq.equity.historical("AAPL", 2026-11-10..18)` and
  `obb.nasdaq.equity.quote("AAPL")` raised `EmptyDataError` ("No
  historical prices / quotes were returned"). This is provider-side
  (Nasdaq API), not an install problem — SEC/ECB calls in the same
  session returned live data. For equity prices, prefer another
  no-key provider or a keyed one (see Providers table).
- **Still missing (needs Yukka):** provider API keys for keyed
  providers — FRED (`fred_api_key`), BLS (`bls_api_key`), EIA
  (`eia_api_key`), etc. No key has been entered anywhere. If a task
  needs one of those providers, ask Yukka for the key via the Secure
  Vault / connector flow — never paste it in chat or a file.
- **Not yet verified:** `openbb-api` server boot (FastAPI on :6900) and
  the MCP server (`openbb-mcp`) — both installed, smoke test only
  covered import + CLI + direct data calls.

## Python usage

Working directory: anywhere with the package installed. No repo checkout
needed for normal use.

```python
from openbb import obb

# v5 API is per-provider: obb.<provider>.<namespace>.<command>(...)
output = obb.nasdaq.equity.historical("AAPL")   # may return empty — see Setup status
output = obb.sec.cik_map("AAPL")                # no key; verified 2026-11-19
df = output.to_dataframe()          # pandas DataFrame

# Other namespaces (per provider under obb.<provider> — run
# obb.coverage.commands or `openbb --list-commands` for the full tree):
#   obb.nasdaq.equity.*   historical, quote, profile, screener, search
#   obb.sec.*              cik_map, company_filings, financial_statements, ...
#   obb.ecb.*              key_interest_rates, yield_curve, exchange_rates
#   obb.fred.*             (needs fred_api_key)
#   obb.news.*             company, rss
#   obb.deribit.*, obb.cboe.*, obb.tmx.*, obb.famafrench.*, obb.imf.*, obb.oecd.*

# Every call returns an OBBject envelope: .results, .provider, .warnings, .extra
# Use obb.reference (or --describe in the CLI) to list the full command tree.
```

## REST API server

```sh
pip install openbb
openbb-api                      # FastAPI via Uvicorn at http://127.0.0.1:6900
```

Open <http://127.0.0.1:6900> to check it is up; the OpenAPI docs are served
there. To connect it to OpenBB Workspace (pro.openbb.co): Apps tab →
Connect backend → Name `Open Data Platform`, URL `http://127.0.0.1:6900` →
Test → Add.

## CLI (`openbb-cli`)

```sh
pip install openbb-cli
openbb sec.cik_map --symbol AAPL                 # one-shot, prints one JSON line (verified 2026-11-19)
openbb --list-commands                               # full command tree
openbb --describe sec.cik_map                       # params + result schema per provider
openbb -i                                            # interactive REPL
openbb --batch < requests.ndjson                     # NDJSON batch mode
openbb --server http://127.0.0.1:6900 <command>      # dispatch via a running openbb-api server
openbb --generate-spec --server http://127.0.0.1:6900 -o openbb.spec   # ~50ms cold starts afterwards
```

## Providers and API keys (prerequisite — never paste a key in chat)

Providers live in `openbb_platform/providers/` (20 in the clone). Many need
no key; some do. Examples from the repo README:

| Provider | Key setting | No-key? |
|---|---|---|
| Cboe, Nasdaq, SEC, Fama-French, ECB, IMF, OECD, Deribit, TMX, FINRA, CFTC (`cftc_app_token` optional) | — | Yes |
| FRED | `fred_api_key` | No |
| BLS | `bls_api_key` | No |
| EIA | `eia_api_key` | No |
| U.S. government (Congress/Treasury/USDA) | `congress_gov_api_key` | No |

Set credentials in Python (`obb.user.credentials.<provider> = ...`) or via
environment variables as documented at <https://docs.openbb.co/python>.
If a call fails with an auth error, the missing key is the first thing to
check — do not invent a key and do not ask the user to paste one into a
plain message; use the Secure Vault / connector flow if a key must be stored.

## Input / output

- **Input:** ticker/symbol (`"AAPL"`, `"BTCUSD"`), date range, interval,
  provider name (`--provider fred`), and provider-specific params.
- **Output:** an `OBBject` (`id`, `results`, `provider`, `warnings`, `chart`,
  `extra`); `.to_dataframe()` / `.to_dict()` / `.to_json()` convert it.
  The CLI prints one JSON line per command, NDJSON in batch mode.

## Limits

- Data coverage, delay, and rate limits are per provider — a symbol that
  works on one provider may be missing on another; pass `--provider` to pin
  one, and read `output.warnings` for provider notes.
- `pip install openbb` pulls a large dependency tree; prefer installing in a
  venv, and prefer the `openbb-api` server + CLI `--server` for repeated
  calls (avoids the ~2s `import openbb` cold start per invocation).
- Repo layout for reference: `openbb_platform/core/` (engine),
  `openbb_platform/providers/` (data sources),
  `openbb_platform/extensions/` (namespaces incl. `platform_api`,
  `mcp_server`), `cli/` (the `openbb` CLI), `examples/` (notebooks).
