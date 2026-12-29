---
name: daily-stock-analysis
description: "AI stock analysis system (Daily Stock Analysis, Python): analyze A/HK/US/JP/KR/TW stocks and ETFs and run whole-market reviews, producing an AI decision dashboard (conclusion, trend, buy/sell points, risk alerts). Use when the user wants a single stock, several stocks, or the whole market analyzed, or wants the daily analysis job / web UI / API set up. Source repo cloned at ~/workspace/research/daily_stock_analysis."
---

# Daily Stock Analysis

[Daily Stock Analysis](https://github.com/ZhuLinsen/daily_stock_analysis) is an AI stock analysis system (MIT, Python 3.10+) covering A-shares, Hong Kong, US, Japanese, Korean, and Taiwanese stocks plus ETFs. Pipeline: fetch market data → technical analysis + news search → LLM analysis → decision dashboard report → push to WeChat Work / Feishu / Telegram / Discord / Slack / email. Full source and docs live in `~/workspace/research/daily_stock_analysis` — read them before a deep task instead of re-deriving it here. Cloned 2026-11-19, shallow (`--depth 1`), commit `3acb2c5`.

Upstream ships its own skill file at repo root (`SKILL.md`, skill name `stock_analyzer`, in Chinese) and repo-internal skills in `.claude/skills/` (`analyze-issue`, `analyze-pr`, `fix-issue`). This wrapper translates and extends that into the house skill format; the repo files remain the source of truth.

## When to use this skill

- Analyze one stock, several stocks, or run a whole-market review (`大盘复盘`).
- Set up the daily analysis job (local schedule, Docker, or GitHub Actions), the FastAPI service, the web/desktop workbench, or a bot integration.
- Add a custom natural-language strategy (YAML) or ask the agent strategy Q&A.
- Any question about DSA config, data sources, LLM setup, or notification channels.

This skill is **analysis only — it never places trades**. Do not use it for crypto bot trading (use `freqtrade` for Freqtrade, `flint-scalping` for Flint, `trade-flap-token` for Flap).

## Critical rules

- **Never put real API keys, tokens, or passwords in chat, logs, or skill files.** Keys live in `.env` (copied from `.env.example`) or GitHub Actions Secrets only. Never print them.
- **Analysis is not financial advice and not a trade signal.** Present the dashboard, the reasoning, and the risks; never present a buy/sell point as a guaranteed outcome.
- **Do not modify the repo's git state** (no commit/push/tag) without the user's explicit confirmation — the repo's own `AGENTS.md` forbids it. Installing/using the tool does not need any commit.
- **Do not run the repo's build/setup scripts blindly** and do not use sudo/apt. Follow the setup section below.

## Setup status on this machine (verified 2026-11-19)

- **INSTALLED and smoke-tested.** Venv: `~/workspace/research/daily_stock_analysis/.venv` (Python 3.12.3, `pip install -r requirements.txt` → EXIT 0; installed e.g. litellm 1.98.1, pandas 3.1.1, akshare 1.19.5, fastapi 0.165.0, yfinance 1.8.0, baostock 0.9.4). Note: the first install run was interrupted by a runtime restart mid-way (pip had only reached ~109 pkgs); re-running the same command resumed and completed cleanly.
- **`.env` created** from `.env.example`: `STOCK_LIST=600519,300750,002594`; Hcnsec wiring added (`OPENAI_BASE_URL=https://api.hcnsec.cn/v1`, `LITELLM_MODEL=openai/sensenova-6.8-flash`, backup `openai/sensenova-6.8-flash-lite`). **The Hcnsec API key is NOT in `.env`** — it is a placeholder (`PASTE_HCNSEC_KEY_HERE`) on purpose; the real key lives in Muse Secure Vault (`custom.hcnsec`) and must never be pasted by an agent.
- **Verification commands that passed (2026-11-19):**
  - `.venv/bin/python main.py --help` → exit 0, full CLI listed.
  - `.venv/bin/python scripts/check_env.py --fetch` → exit 0; fetched 600519 daily data (8 rows, 2026-11-12–18, close 1442.66 on 11-18) via `TencentFetcher` after the fallback chain ran: Baostock login failed (network), YFinance timed out (~100 s). Fallback chain works as designed.
  - `from src.services.analyzer_service import analyze_stock, analyze_stocks, perform_market_review` → import OK; 15 strategies in `strategies/*.yaml` load; config resolves `litellm_model='openai/sensenova-6.8-flash'`.
  - Hcnsec gateway verified alive separately via the vault-backed helper: `GET /v1/models` → 25 models incl. `sensenova-6.8-flash` / `sensenova-6.8-flash-lite`; `chat --model sensenova-6.8-flash` returned a completion with `model: sensenova-6.8-flash`.
- **Still missing (needs Yukka):** the real Hcnsec API key pasted into `.env` as `OPENAI_API_KEY` (replacing the placeholder) — without it, `--dry-run` / data fetch works but no AI analysis is produced. `check_env.py --llm` has NOT been run (would fail on the placeholder key). Do NOT run a full `main.py` analysis until the key is in place.
- **Known quirks:** LiteLLM logs a benign warning on import (`Failed to fetch remote model cost map ... Invalid port`, falls back to local backup) — does not block anything. YFinance is slow/timeouts from this VM for A-shares; TencentFetcher is the working fallback for 600519. Data fetch for one stock took ~162 s end-to-end (mostly YFinance timeouts) — batch runs will be slow without a Tushare token.
- **Install (for reference):**
  ```bash
  cd ~/workspace/research/daily_stock_analysis
  python3 -m venv .venv
  TMPDIR=~/tmp .venv/bin/pip install -r requirements.txt   # TMPDIR: /tmp tmpfs is only 512 MB
  cp .env.example .env   # then fill STOCK_LIST + LLM key (see above)
  ```
  Docker and GitHub Actions are supported alternatives — see `docs/DEPLOY.md` and `docs/full-guide.md`.
- **Verify setup:** `python scripts/check_env.py --llm` (LLM only), `--fetch` (data sources), `--db` (database), `--notify` (notification channels). See `scripts/check_env.py` for flags.
- Until the LLM key is filled in, every AI-analysis command below is documented-but-not-runnable here; `--dry-run` (data only) works now.

## Prerequisites (`.env`)

- **Stocks (required):** `STOCK_LIST=600519,300750,002594` — comma-separated codes. Shanghai `600xxx/601xxx/603xxx`, Shenzhen `000xxx/002xxx/300xxx`; also supports HK (`hk00700`) and US (`AAPL`) codes.
- **LLM API key (at least one, required for AI analysis):** `GEMINI_API_KEY`, `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, or a compatible gateway via `OPENAI_BASE_URL` + `OPENAI_MODEL` (+ key). Model routing via LiteLLM; see `docs/LLM_CONFIG_GUIDE.md`. Without any LLM key the data fetch still works (`--dry-run`) but no AI report is produced. An OpenAI-compatible gateway key the user already holds can be used here — ask the user which one, do not assume or reuse keys silently.
- **Data sources (optional, free defaults built in):** AkShare, Baostock, efinance, YFinance work with zero config. More stable/paid sources are opt-in: `TUSHARE_TOKEN`, `TICKPLUS_API_KEY`, `TICKFLOW_API_KEY`, Longbridge. See `docs/full-guide.md` → data-source config for market coverage and fallback order.
- **Notifications (at least one for push):** `WECHAT_WEBHOOK_URL`, `FEISHU_WEBHOOK_URL`, `TELEGRAM_BOT_TOKEN` + `TELEGRAM_CHAT_ID`, `DISCORD_WEBHOOK_URL`, `SLACK_BOT_TOKEN` + `SLACK_CHANNEL_ID`, or email (`EMAIL_SENDER` + `EMAIL_PASSWORD`).

## How to use it

All commands run from the repo directory: `cd ~/workspace/research/daily_stock_analysis`.

### CLI (main entry `main.py`)

```bash
python main.py                                  # analyze STOCK_LIST from .env, push report
python main.py --stocks 600519,hk00700,AAPL     # analyze specific stocks (overrides STOCK_LIST)
python main.py --market-review                  # whole-market review only
python main.py --dry-run                        # fetch data only, no AI analysis
python main.py --schedule                       # run on schedule (daily job)
python main.py --serve                          # run analysis + start web server
python main.py --serve-only                     # start web server only
python main.py --portfolio futu                 # use real Futu OpenD holdings as the stock list (overrides --stocks)
python main.py --debug
```

### Web service / workbench

```bash
uvicorn server:app --reload --host 0.0.0.0 --port 8000   # FastAPI service (api/)
python webui.py                                           # web UI entry (WEBUI_HOST/WEBUI_PORT env)
```

Web frontend: `apps/dsa-web/` (`npm ci && npm run lint && npm run build`); desktop app: `apps/dsa-desktop/` (Electron). The workbench supports manual analysis, task progress, history reports, full Markdown, backtesting, holdings, and config management.

### Python API (from the repo's own `SKILL.md`)

```python
from src.services.analyzer_service import analyze_stock, analyze_stocks, perform_market_review

result = analyze_stock("600989")                 # single stock -> AnalysisResult or None
results = analyze_stocks(["600989", "000001"])   # list -> List[AnalysisResult]
report = perform_market_review()                 # whole-market review -> str or None
```

## Output: the decision dashboard (`AnalysisResult`)

Every analysis returns an `AnalysisResult` whose `dashboard` has four parts:

1. **`core_conclusion`** — one-sentence summary, signal type, position advice.
2. **`data_perspective`** — technicals: trend status, price position, volume analysis, chip (cost-basis) structure.
3. **`intelligence`** — qualitative info: news, risk alerts, positive catalysts.
4. **`battle_plan`** — actionable plan: sniper buy/sell points, position strategy, risk-control checklist.

Also surfaced: `result.name`, `result.code`, `result.sentiment_score`, `result.operation_advice`. Use `full_report=True` on `analyze_stock`/`analyze_stocks` for the complete report.

## Strategies (natural-language, no code)

`strategies/` holds 15 built-in YAML strategies, auto-loaded at startup: `ma_golden_cross`, `chan_theory` (缠论), `wave_theory`, `bull_trend`, `bottom_volume`, `box_oscillation`, `dragon_head`, `emotion_cycle`, `event_driven`, `expectation_repricing`, `growth_quality`, `hot_theme`, `one_yang_three_yin`, `shrink_pullback`, `volume_breakout`. See `strategies/README.md`.

Add a custom one by creating a `.yaml` file in `strategies/`:

```yaml
name: my_strategy
display_name: My Strategy
description: Short description of when it applies
category: trend   # trend / pattern / reversal / framework
instructions: |
  Describe entry conditions, exit conditions, and judgement criteria
  in natural language. Reference tools like get_daily_history,
  analyze_trend, get_realtime_quote, get_sector_rankings,
  search_stock_news, get_stock_info where relevant.
```

## Input / output

- **Input:** stock codes (or index aliases like `sh000016`, `000300.CSI`, `930955.CSI`), optional `config` object (defaults to the `.env`-loaded global singleton), `full_report` flag, optional notifier.
- **Output:** `AnalysisResult` objects (CLI prints/pushes a Markdown decision dashboard), history reports in the web workbench, and push messages to the configured notification channels.

## Limits

- Installed and smoke-tested 2026-11-19 (see setup status); still needs the Hcnsec LLM key in `.env` for the AI part — free data sources alone give data, not analysis.
- Free data sources (AkShare/Baostock/YFinance) are rate-limited and can break when upstream changes; long-running or batch use should configure Tushare/Longbridge.
- Market coverage and per-market capability boundaries differ — see `docs/market-support.md`.
- News search needs a search key (Tavily / SerpAPI / Bocha / Brave / SearXNG) for full coverage; without one, news is degraded.
- Futu portfolio import needs a running Futu OpenD (IPv4 only) and `futu-api`.
- Single data-source failure degrades that leg only (fallback chain), it does not abort the whole run — but verify the report actually contains fresh data before quoting it.

## Available connectors

- [GitHub](/opt/hatch/connectors/github/CONNECTOR.md) for cloning/updating the repo and reading issues.
- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

## Websites

- [Daily Stock Analysis GitHub](https://github.com/ZhuLinsen/daily_stock_analysis) — source, issues, docs index (`docs/INDEX.md`).
- [Full guide](https://github.com/ZhuLinsen/daily_stock_analysis/blob/main/docs/full-guide.md) — config, deployment, data sources, notifications.
- [LLM config guide](https://github.com/ZhuLinsen/daily_stock_analysis/blob/main/docs/LLM_CONFIG_GUIDE.md) — model providers and routing.
