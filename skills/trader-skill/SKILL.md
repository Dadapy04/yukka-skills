---
name: trader-skill
description: The Trader skill — 11 Claude skills for long-term stock investing (copy famous investors from 13F filings, watch news and Congress trades, screen, budget, risk-check, rebalance, tax lots, price alerts) using free public data and plain stdlib Python. Nothing places an order without the user's explicit yes; paper trading is the default. Source repo cloned at ~/workspace/research/trader-skill.
---

# Trader Skill

11 Claude skills that copy the investors you trust, watch the news and Congress, size every trade to your budget, and never place an order without your yes. Free, MIT, no signup, no API key. The tools are plain Python (standard library only — nothing to pip install) reading public data: SEC EDGAR, the House Clerk, news feeds, Yahoo Finance chart endpoint. Source repo: [Jakeschincariol/trader-skill](https://github.com/Jakeschincariol/trader-skill), cloned at `~/workspace/research/trader-skill`. Each sub-skill is a folder `trader-<name>/` with its own `SKILL.md` + Python tool — read that sub-skill's `SKILL.md` before running its workflow.

## The eleven

| Sub-skill | Job | Tool |
|---|---|---|
| `trader-copycat` | Reverse Engineer — rebuild an investor's portfolio from their 13F-HR (bought/added/trimmed/sold vs last quarter) as weights to copy | `trader-copycat/edgar13f.py` |
| `trader-news` | News Monitor — headlines + SEC 8-Ks for every stock held | `trader-news/news.py` |
| `trader-budget` | Budget Manager — size every position to a budget, cash buffer, per-stock cap | `trader-budget/size.py` |
| `trader-pelosi` | Pelosi Tracker — Congress stock-trade disclosures (House PTRs) as soon as they post | `trader-pelosi/ptr.py` |
| `trader-analyst` | Earnings Analyst — reported numbers from SEC XBRL (revenue, margins, EPS, growth) + latest earnings release | `trader-analyst/facts.py` |
| `trader-screener` | Stock Screener — screen companies against your own rules, rank what passes | `trader-screener/screen.py` |
| `trader-risk` | Risk Manager — check every proposed order against limits; PASS or BLOCK | `trader-risk/check.py` |
| `trader-broker` | Order Executor — turn an APPROVED order into the exact ticket for the brokerage connector; never places anything itself | `trader-broker/ticket.py` |
| `trader-tax` | Tax Optimizer — cost-basis lots, gains/losses, tax-loss harvesting, wash sales | `trader-tax/lots.py` |
| `trader-alerts` | Price Alerts — price targets, stops, opening bell, NYSE calendar; writes `trader/prices.json` for the other skills | `trader-alerts/alerts.py` |
| `trader-rebalance` | Rebalancer — bring the portfolio back to target weights when it drifts past a band | `trader-rebalance/rebalance.py` |

## Workflows (everything lands in a `trader/` folder in the project; each skill reads what the last one wrote)

```
copycat -> budget -> risk -> broker            (copy an investor)
news / pelosi / alerts                          (watch, on a schedule)
analyst -> screener -> budget -> risk -> broker (pick your own)
rebalance / tax -> risk -> broker               (maintain)
```

Example — copying Berkshire Hathaway with $5,000: `/trader-copycat` "copy Berkshire's top 5" finds CIK 1067983, reads the latest 13F-HR, writes `trader/targets.json` (top 5 renormalised); `/trader-budget` sizes it ($5,000, 10% cash buffer, 25% cap) and writes `trader/orders.json` as proposals; `/trader-risk` checks all five (PASS/BLOCK with reason); `/trader-broker` shows each ticket ("Buy $1,250 of AAPL, market, day") and the user types yes for that exact order.

## Commands (working dir: `~/workspace/research/trader-skill`; Python 3.8+, stdlib only)

```bash
python3 trader-copycat/edgar13f.py find buffett                        # a filer's CIK
python3 trader-copycat/edgar13f.py filings 1067983                     # its 13F-HR filings
python3 trader-copycat/edgar13f.py --help                              # holdings, diff, copy
python3 trader-news/news.py --tickers AAPL AXP GOOGL KO BAC --hours 24 # headlines + 8-Ks
python3 trader-pelosi/ptr.py index --member pelosi                     # her PTRs this year
python3 trader-pelosi/ptr.py --help                                    # new, fetch, parse
python3 trader-analyst/facts.py AAPL                                   # quarters, growth, EPS
python3 trader-screener/screen.py trader/metrics.json --rules trader/rules.json
python3 trader-budget/size.py --budget 5000 --write                    # -> trader/orders.json
python3 trader-risk/check.py                                           # PASS / BLOCK per order
python3 trader-broker/ticket.py show                                   # the tickets, READY or not
python3 trader-tax/lots.py harvest --min-loss 100                      # with wash-sale checks
python3 trader-alerts/alerts.py clock                                  # NYSE open or closed
python3 trader-rebalance/rebalance.py --band 5                         # the drift table
python3 -m unittest discover -s tests -v                               # offline test suite
```

Run `--help` on any tool before first use; each sub-skill's `SKILL.md` documents its flags, inputs, and output files. Example configs live next to the tools (`*.example.json` — copy to `trader/config.json`, `trader/targets.json`, `trader/rules.json` as needed; never commit real keys).

## Setup / prerequisites

- Python 3.8 or newer. Nothing to pip install.
- SEC asks every script to identify itself: put your name and email in `trader/config.json` (`"sec_user_agent": "Your Name you@example.com"`) or in the `SEC_USER_AGENT` environment variable. Without one, the SEC-dependent parts are skipped.
- No API key, no signup. Data comes from free public sources (SEC EDGAR, House Clerk, news RSS, Yahoo Finance chart endpoint — unofficial, can change; verify anything that matters against the broker before acting).
- Brokerage (Alpaca MCP / Interactive Brokers) is optional and only used by `trader-broker` after approval; `"paper": true` is the default in `config.example.json`, keys live in environment variables, never in chat.

## Hard rules (from the repo — do not soften)

- **No trade goes through until the user says yes.** Only `trader-broker` can lead to an order, and only after `trader-risk` passes that exact order and the user types yes for it. Set the brokerage tool to "Needs approval", never "Always allow", so the approval card is a second check. This skill never places an order on its own.
- **Paper first.** Default to paper trading; never switch to live without the user's explicit instruction for that specific switch.
- **Not financial advice.** This reads public data and does arithmetic; it cannot see the future, and copying an investor does not copy their results. Say so when presenting results.
- No options, margin, short selling, or leverage unless the user explicitly turns them on.
- **13F data is old and partial.** Funds file 45 days after quarter-end; a 13F lists long positions in US-listed stocks only — no shorts, no cash, no foreign-listed shares. What you see is what they held, not what they hold today.
- Congress trades are public disclosures under the STOCK Act, not inside information; amounts are filed as ranges.
- `trader-tax` does lot/wash-sale arithmetic only — it is not tax advice.

## Overlap with day-trader-skill — NOT a duplicate

Same author (Jakeschincariol); the day-trader repo calls itself "the Trader skill v2" and its README points back here for the long-term-investing parts. Compared file-by-file on 2026-11-19:

- **7 sub-skills exist in both packs** (`trader-alerts`, `trader-analyst`, `trader-broker`, `trader-budget`, `trader-news`, `trader-pelosi`, `trader-risk`) — but they are **not identical files**: the day-trader versions are adapted for intraday trading (e.g. `alerts.py` differs by 418 lines, `budget/size.py` by 665, `risk/check.py` by 711; TSLA intraday fixtures instead of Berkshire quarterly ones). Only `trader-pelosi` is near-identical (12 diff lines). Use the day-trader version when the task is intraday/day-trading, this pack's version when it is long-term position sizing.
- **4 sub-skills exist ONLY in this pack** — `trader-copycat` (13F reverse-engineering), `trader-screener`, `trader-tax`, `trader-rebalance`. These are the reason this skill exists alongside day-trader-skill; do not treat them as covered by it.
- Conversely, `trader-entry`, `trader-exit`, `trader-scanner`, `trader-timemachine` exist only in day-trader-skill — for those, use that skill, not this one.

## Verification

Run 2026-11-19: `python3 -m unittest discover -s tests` in `~/workspace/research/trader-skill` — **175 tests, OK** (2.3s, offline fixtures). Individual tools also support `--help` (verified via the documented commands above). No dependencies to install; no key needed.
