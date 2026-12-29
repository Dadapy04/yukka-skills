# Day Trader Skill — 11 US Stock Day-Trading Skills

Ready-made pack from [Jakeschincariol/day-trader-skill](https://github.com/Jakeschincariol/day-trader-skill)
(MIT, 2026). Full source + all 11 sub-skill `SKILL.md` files live in
`~/workspace/research/day-trader-skill` — read the sub-skill file there
before running that step instead of re-deriving it here.

## What it is

Eleven Claude skills for US-stock day trading. Each is a folder
`trader-<name>/` with a `SKILL.md` (the method) and a plain-Python tool
(standard library only). The tools read free public data: Yahoo Finance
charts, Nasdaq Trader's symbol lists, SEC EDGAR, and the House Clerk.
**No pip install, no API key, no signup.** Verified 2026-11-19:
`python3 -m unittest discover -s tests` → **315 tests OK** (offline,
fixtures cut from real data), and every tool answers `--help`.

## When to use it

- User asks to scan the market / find setups / what is breaking out.
- User asks for news on a ticker, why a stock is moving, a morning briefing.
- User wants an entry timed, a stop + target planned, odds before risking
  money, a position sized to a budget, a risk check, or a price alert.
- User asks what Congress (Pelosi) is buying/selling, or how earnings looked.

Do NOT use it for: Flint devnet SOL scalping (use `flint-scalping`),
multi-agent LLM research reports (use `trading-agents`), crypto, options,
or non-US markets — this pack is US-listed stocks, long side only.

## The eleven (pipeline order)

Everything lands in a `trader/` folder in the working project dir, and each
skill reads what the last one wrote:

```
scanner -> news -> entry -> exit -> timemachine -> budget -> risk -> broker   (one trade)
alerts: stop, target, flat by the close                                       (while it is open)
news / analyst / pelosi                                                        (on a schedule)
```

| Skill | Job | Command (from the repo dir unless noted) |
|---|---|---|
| `trader-scanner` | Chart Scanner — scans ~5,900 US charts: opening-range breakouts, flags, oversold bounces; writes `trader/watchlist.json` | `python3 trader-scanner/scan.py universe` · `python3 trader-scanner/scan.py daily` · `python3 trader-scanner/scan.py orb --at 10:15` |
| `trader-news` | News Monitor — Yahoo headlines + 8-Ks on EDGAR for the watchlist, newest first, NY time, tagged, never repeats | `python3 trader-news/news.py --tickers TSLA --hours 12` |
| `trader-entry` | Entry Timer — watches a setup bar by bar; entry on first 5-min close above the opening range (default first 15 min) | `python3 trader-entry/entry.py check TSLA --setup orb` · `python3 trader-entry/entry.py watch TSLA --every 30` |
| `trader-exit` | Exit Planner — stop + target before entry (default stop = range midpoint, target = 2R); writes `trader/plan.json` | `python3 trader-exit/exit.py plan --stop or-mid --target 1R --write` |
| `trader-timemachine` | Time Machine — replays the rest of the session 10,000× from the stock's own last-60-day 5-min bars + every past time the setup fired; prints target-first / stop-first / neither odds + one honest verdict | `python3 trader-timemachine/timemachine.py run --write` |
| `trader-budget` | Budget Manager — sizes the position to budget + max loss per trade; writes ONE bracket order to `trader/orders.json` | `python3 trader-budget/size.py --write` |
| `trader-risk` | Risk Manager — PASS/BLOCK against the user's limits (max loss, daily loss, trades/day, reward:risk, entry window, blocked tickers, cash buffer) | `python3 trader-risk/check.py` |
| `trader-broker` | Order Executor — shows the ticket in plain words; only after the user's yes for that exact order, via the brokerage connector (Alpaca MCP, paper by default) | `python3 trader-broker/ticket.py show` |
| `trader-alerts` | Price Alerts — stop / target / flat-by-close alerts, each ringing once; knows NYSE hours + 2026/2027 holidays | `python3 trader-alerts/alerts.py add --from-plan` · `python3 trader-alerts/alerts.py check` |
| `trader-analyst` | Earnings Analyst — reads 10-Q/10-K XBRL facts + latest earnings 8-K from EDGAR, sums up what changed QoQ/YoY | `python3 trader-analyst/facts.py TSLA` |
| `trader-pelosi` | Pelosi Tracker — House Clerk Periodic Transaction Reports the minute they post; flags trades in stocks the user holds | `python3 trader-pelosi/ptr.py index --member pelosi` |

Worked example (from the repo README, Tesla Mon 19 Oct 2026, real data):
scanner 10:15 ET finds TSLA closed above its 15-min opening range
(354.47–362.18, close 364.18) → news flags earnings-week headlines →
entry triggers 10:15 → exit sets stop 358.32 (range midpoint, $5.86/share
at risk), target 370.04 (1R), flat by 3:55 PM → timemachine: target first
29.4%, stop first 25.5%, still open 45.1% — "close to a coin flip" →
budget ($5,000 account, $50 max loss): 8 shares ($2,913.44) → risk PASS →
broker shows the ticket, user says yes → alerts watch stop/target/close.

## Setup

```bash
cd ~/workspace/research/day-trader-skill
python3 --version   # 3.8+ required; this machine has 3.12.3 — OK
# Nothing to pip install. No API key.
```

Config (copy the example, edit the numbers — this is the user's risk
profile, never invent it; ask if unknown):

```bash
cp trader-budget/config.example.json trader/config.json
```

Key fields in `trader/config.json`: `budget`, `max_loss_per_trade_usd`,
`max_daily_loss_usd`, `max_trades_per_day`, `min_reward_risk`,
`no_entries_before` / `no_entries_after` / `flat_by` (NY time),
`paper: true` (default — keep it), `broker: "alpaca"`,
`allow_options` / `allow_margin` / `allow_short` (all `false` by default —
only turn on if the user explicitly says so), `pdt_guard`,
`sec_user_agent: "Your Name you@example.com"` (or env var
`SEC_USER_AGENT` — SEC tools ask callers to identify themselves).

Broker (only for `trader-broker`): Alpaca's official MCP server, paper
account by default; keys in environment variables, never in chat. See
`trader-broker/claude_desktop_config.example.json` and
`trader-broker/SKILL.md`. Interactive Brokers is covered as a documented
manual route in the same file.

## Input / output

- **Input:** tickers, the `trader/config.json` limits above, a plan from
  `trader-exit` (`trader/plan.json`).
- **Output / state files** (all under the working dir's `trader/`):
  `universe.txt`, `watchlist.json`, `entry.json`, `plan.json`,
  `orders.json`, `prices.json`, `alerts.json` — each step reads the
  previous step's file; never hand-edit them, re-run the step instead.
- **Tests:** `python3 -m unittest discover -s tests -v` (offline fixtures;
  315 tests, all passing at install time).

## Batasan — baca sebelum dipakai

- **Not financial advice. Most people who day trade lose money.**
  The Time Machine is a simulation, not a prediction — built from the
  stock's own last 60 days; the future can do things those 60 days never
  did (earnings, halts, headlines). Treat its odds as a reality check,
  never a promise.
- **No trade goes through until the user says yes.** Only `trader-broker`
  can lead to an order, and only after `trader-risk` PASSes that exact
  order and the user types yes for it. Paper trading is the default;
  never switch `paper` to `false` without the user's explicit approval
  for that specific change. A stop is a plan, not a guarantee — in a fast
  market or across a gap it can fill well past its price.
- **Data is free and unofficial.** Yahoo Finance's chart endpoint is not
  an official API: it can lag, change, or rate-limit. Scanner/entry read
  1-min or 5-min bars, not every tick. Check anything that matters against
  the broker before acting on it.
- **Long side only; no options, margin, short selling, or leverage**
  unless the user explicitly turns them on in config.
- **Day-trading rules:** FINRA removed the $25,000 pattern-day-trader
  minimum on 4 Jun 2026 (Notice 26-10), but brokers may phase the change
  in until 20 Oct 2027 — if the user's broker still applies the old rule,
  set `"pdt_guard": true` and `trader-risk` counts day trades.
- **Congress trades are public, not inside information** (STOCK Act:
  members disclose trades over $1,000 within 45 days).
- **Taxes:** day-trading gains are short-term gains; frequent trading
  makes wash sales likely. Nothing here is tax advice.
- Never submit, mint, or place any order from this skill without the
  user's explicit per-order yes — the install task itself authorises
  no trading at all.
