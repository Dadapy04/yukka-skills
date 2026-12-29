# TradingAgents — Multi-Agent LLM Financial Trading Framework

Wrapper for [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents)
(v0.7.1, Apache 2.0, arXiv:2412.20138). Full source lives in
`~/workspace/research/TradingAgents` — read the README there before a deep
run instead of re-deriving it here.

## What it is

A multi-agent framework that mirrors a real trading firm. Specialized
LLM-powered agents collaborate on one ticker + one analysis date and produce
a trading decision (BUY / SELL / HOLD with a written report):

- **Analyst team** (run in parallel): Fundamentals (financials, intrinsic
  value, red flags), Sentiment (news headlines, StockTwits, Reddit),
  News (global news + macro/FRED indicators), Technical (MACD, RSI, patterns).
- **Researcher team**: a bull and a bear debate the analysts' reports.
- **Trader agent**: turns the debate into a trade decision (timing, size).
- **Risk management + Portfolio Manager**: risk team challenges the proposal;
  the Portfolio Manager approves/rejects it. Approved orders go to a
  **simulated** exchange only.

Data is point-in-time correct: a run dated in the past reads only data that
was public by that date (SEC EDGAR filings as filed, prices/indicators as of
that date). Decisions are settled later against realised returns and written
to a memory log, so later runs learn from earlier ones.

## When to use it

- User asks for a researched view on a stock/crypto ticker ("analisa NVDA",
  "should I buy AAPL", "what does the multi-agent say about BTC").
- Backtesting a decision rule over a ticker × date grid.
- Portfolio-aware analysis (pass the user's actual holdings so the agents
  work against the real book).

Do NOT use it for: placing real orders (it cannot — simulated exchange
only), Flint devnet SOL scalping (use `flint-scalping`), or fast intraday
US-stock timing (use `day-trader-skill` — scanner/entry/exit/timemachine).

## Prasyarat / setup (STATUS: TERINSTALL 2026-11-19 — lihat "Setup status" di bawah; full run masih terblokir data Yahoo)

```bash
cd ~/workspace/research/TradingAgents
python3 -m venv .venv && source .venv/bin/activate   # or: uv venv --python 3.13
pip install .                                        # installs package + deps; console script `tradingagents`
# Optional extras: pip install ".[bedrock]"  (AWS Bedrock only)
```

## Setup status (2026-11-19, diverifikasi)

- **Venv:** `~/workspace/research/TradingAgents/.venv` (Python 3.12.3).
  `pip install .` sukses — `tradingagents 0.7.1` terinstall, console script
  `tradingagents --help` jalan, `import tradingagents` OK (error `dotenv`
  yang dulu sudah hilang).
- **LLM via Hcnsec (OpenAI-compatible) — WIRING TERBUKTI JALAN.**
  `GET /v1/models` hidup (25 model, `sensenova-6.8-flash` dan
  `sensenova-6.8-flash-lite` ada); chat test via helper
  (`bin/hcnsec.py chat --model sensenova-6.8-flash`) jawab OK. Lebih penting:
  client langchain TradingAgents (`openai_compatible` provider,
  `TRADINGAGENTS_LLM_BACKEND_URL=https://api.hcnsec.cn/v1`) berhasil chat ke
  Hcnsec pakai **surrogate** `hsurr:` dari authd sebagai
  `OPENAI_COMPATIBLE_API_KEY` (di-set in-process saja, TIDAK pernah ditulis
  ke `.env`/file dan TIDAK pernah di-print) — Sentinel menukar surrogate
  jadi key asli saat request ke `api.hcnsec.cn`. Bukti: script
  `/tmp/ta_hcnsec_smoke.py` (venv python) balas `OK`. Jadi `.env` TIDAK
  butuh key mentah untuk rute ini.
- **Full run BELUM berhasil — terblokir data harga, bukan LLM.**
  Smoke test headless `tradingagents --ticker AAPL --date 2026-11-10
  --analysts market --save --no-show` (provider `openai_compatible`,
  deep=`sensenova-6.8-flash`, quick=`sensenova-6.8-flash-lite`, debate/risk
  1 ronde): semua config dari env terbaca benar, TAPI analis market
  mentok di `yfinance` — Yahoo Finance tidak terjangkau dari VM ini
  (`Cookie/crumb fetch failed (Timeout)`, `Vendor 'yfinance' unavailable
  for get_stock_data/get_indicators: Yahoo Finance request failed:
  Timeout`, diulang berkali-kali). Run di-stop paksa di 540 detik, tanpa
  keputusan/laporan. **Yang masih kurang: rute data harga yang hidup**
  (Yahoo bisa dijangkau, atau vendor lain — cek apakah repo mendukung
  Alpha Vantage / data key lain sebelum run berikutnya).
- **Tidak ada live trading** — exchange-nya simulasi saja; tidak ada order
  yang dibuat/diuji dalam setup ini.

LLM provider key — set exactly one (or use a keyless local route):

```bash
cp .env.example .env   # then fill in the key you use
export OPENAI_API_KEY=...        # or GOOGLE_API_KEY / ANTHROPIC_API_KEY /
                                 # XAI_API_KEY / DEEPSEEK_API_KEY / GROQ_API_KEY /
                                 # OPENROUTER_API_KEY / MISTRAL_API_KEY / NVIDIA_API_KEY ...
```

- Keyless alternatives: ChatGPT Plus/Pro plan — `tradingagents login
  chatgpt` (browser sign-in once, kept in `~/.tradingagents/chatgpt-auth.json`);
  local Ollama — `llm_provider: "ollama"` (default `http://localhost:11434/v1`,
  `OLLAMA_BASE_URL` to point elsewhere); any OpenAI-compatible endpoint —
  `llm_provider: "openai_compatible"` + `TRADINGAGENTS_LLM_BACKEND_URL`
  (vLLM, LM Studio, llama.cpp, or an OpenAI-compatible gateway the user
  already has connected — keys live in the Secure Vault, never pasted here).
- Optional data keys: `FRED_API_KEY` (free, macro data),
  `ALPHA_VANTAGE_API_KEY`, `TYPESAFE_API_KEY` (screens social posts for the
  Sentiment Analyst; without it posts pass through unscreened).
- SEC EDGAR needs no key but wants a contact address:
  `SEC_EDGAR_USER_AGENT="Your Name your@email.com"`.
- Never ask the user for a key in chat and never print one. If a run fails
  on auth, say which provider env var is missing and stop.

## Cara menjalankan

Working dir: `~/workspace/research/TradingAgents` (activate the venv first).
Interactive CLI (prompts for ticker, date, provider, depth):

```bash
tradingagents                 # installed console script
python -m cli.main            # alternative, direct from source
```

Headless (for scripts / scheduled jobs — every prompt answered by a flag
or a `TRADINGAGENTS_*` env var; a missing answer stops the run before it
starts and names the flag/variable):

```bash
export TRADINGAGENTS_LLM_PROVIDER=openai
export TRADINGAGENTS_QUICK_THINK_LLM=gpt-6-luna
export TRADINGAGENTS_DEEP_THINK_LLM=gpt-6-sol
export TRADINGAGENTS_OUTPUT_LANGUAGE=English
export TRADINGAGENTS_MAX_DEBATE_ROUNDS=1 TRADINGAGENTS_MAX_RISK_ROUNDS=1
tradingagents --ticker NVDA --date 2026-09-23 --analysts market,news,fundamentals --save --no-show
```

Other useful flags: `--portfolio my_book.json` (portfolio-aware run),
`--checkpoint` (resume after a crash), `--clear-checkpoints`,
`tradingagents backtest NVDA,AAPL --start 2026-06-01 --end 2026-08-01 --every 7`.

Python usage (from the repo root):

```python
from tradingagents.graph.trading_graph import TradingAgentsGraph
from tradingagents.default_config import DEFAULT_CONFIG

config = DEFAULT_CONFIG.copy()
config["llm_provider"] = "openai"
config["deep_think_llm"] = "gpt-6-sol"
config["quick_think_llm"] = "gpt-6-luna"
config["max_debate_rounds"] = 2

ta = TradingAgentsGraph(debug=True, config=config)
state, decision = ta.propagate("NVDA", "2026-09-01")
print(decision)
ta.save_reports(state, "NVDA")   # report tree under results_dir/reports
```

## Input / output

- **Input:** ticker (any market Yahoo Finance covers: US `AAPL`/`SPY`,
  HK `0700.HK`, Tokyo `7203.T`, London `AZN.L`, India `RELIANCE.NS`,
  crypto `BTC-USD`/`ETH-USD`), analysis date `YYYY-MM-DD`, analyst
  selection (`market,news,fundamentals,social`), optional portfolio JSON
  (`{"cash": 25000.0, "currency": "USD", "positions": [{"ticker": "NVDA",
  "quantity": 120, "average_price": 150.0}]}`).
- **Output:** the decision + full report (saved with `--save`, including
  `complete_report.html`, one page with all sections). Memory log:
  `~/.tradingagents/memory/trading_memory.md` (override with
  `TRADINGAGENTS_MEMORY_LOG_PATH`); checkpoints:
  `~/.tradingagents/cache/checkpoints/<TICKER>.db`; results/reports dirs
  overridable via `TRADINGAGENTS_RESULTS_DIR` / `TRADINGAGENTS_CACHE_DIR` /
  `TRADINGAGENTS_DATA_DIR`.
- **Backtest:** `run_backtest()` over a ticker × date grid scores each
  decision on realised alpha vs the instrument's regional benchmark
  (entered at the first close after its date); re-running with the same
  `run_id` skips cells that already ran.

## Batasan — baca sebelum dipakai

- **Research only, not financial advice** (project disclaimer). One run =
  one decision; it says nothing about whether the system decides well —
  use the backtest for that.
- **LLM non-determinism:** two runs of the same ticker/date can differ
  (sampling + live news/social inputs). Lower `temperature`
  (`TRADINGAGENTS_TEMPERATURE=0.0`) helps only on models that honour it;
  reasoning models largely ignore it.
- **Costs real API usage** on every run (multiple agents × debate rounds).
  Keep debate/risk rounds at 1 for a first run.
- **No live trading.** The "exchange" is simulated; nothing here places,
  and nothing here may be wired to place, a real order. Any real trade
  needs the user's explicit per-trade approval through a separate,
  authorised route.
- **Docker alternative** (no local install): `cp .env.example .env`,
  then `docker compose run --rm tradingagents` (results in the
  `tradingagents_data` volume, or `TRADINGAGENTS_DATA_DIR=./data`).
- **Do not run `setup.sh`/install scripts blindly** — the repo has none
  beyond `pip install .` / Docker; keep it that way.
