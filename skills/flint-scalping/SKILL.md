# Flint Scalping — quick trades around the core swing (Flint Trade Devnet)

Purpose: compound competition PnL fast and chase rank #1 with short-hold trades
around the core swing position. NOT per-minute scalping — holds are 15–60 min,
checks run every 15 min, max 2 scalps/hour (min 30 min apart), max 8/day
(Yukka 18:03 WIB, "banyakin scalp nya hajar terus"). Built for Yukka 2026-11-14
("Pakai skill scalping, top 1 beneran melejit", after "ga perlu tiap menit").

## Market & execution reality
- Flint Trade devnet perps (paper money), SOL-USDC-PERP. Execution ONLY through
  the browser UI (window `browser-task:349d5bbe-53f2-537f-8a73-7b06073d50b3`) —
  about 1 min per action. No fast API exists. True seconds-level scalping is
  impossible; this skill is 15M-timeframe scalping.
- Taker fee 0.035% per side; round trip 0.07% of notional. FIXED TARGET (Yukka
  18:01 WIB, "bikin paten aja"): $500 net per scalp. Standard scalp = 550 SOL,
  TP $1.00 → ~$521 net (550 × $1.00 − ~$29 fees); SL $0.80 → loss ~$469.
  Skip any setup whose expected net is under $500.
- One SOL position per market: a scalp ADDS TO or TRIMS the net position. It
  never opens a separate position. Bracket TP/SL orders auto-scale when size
  increases — always verify the bracket after any size change.
- UI LIMIT: the page allows only ONE TP price and one bracket for the whole
  position — a scalp CANNOT have its own separate TP/SL orders. So a scalp =
  add size (bracket scales to the new size at the core TP/SL), then TRIM the
  added size manually at the scalp target via a reduce-only order at the next
  15-min check (scalp TP: trim when mark ≤ target; scalp SL: trim when mark ≥
  stop). The core SL $79.00 is the hard backstop for the added size. Record
  every open scalp (size, entry, scalp TP, scalp SL) in
  ~/workspace/flint-scalp-state.md so the next loop run can trim it.

## The core position (DO NOT TOUCH except by its own rules)
- Leg 2: SHORT 1,428 SOL @ $77.257, TP $74.55 / SL $79.00, liq ~$84.1.
- If TP $74.55 fills, the 17:31 WIB rule takes over: IMMEDIATELY max-margin
  re-entry, execute without asking, SL tight (liquidation sits close).
  Scalping PAUSES until that leg is placed.
- Never flip the core direction with a scalp. Never scalp against the core
  swing without a confirmed reversal (see below).

## Key levels (14 Nov 2026)
- $75.885 — bounce swing-high watch line. Break + HOLD above it with momentum
  → tighten SL / treat as reversal warning. Rejected 3x (13:14 to $76.393,
  14:10 $75.861, 16:52 $75.892).
- $74.80 — trailing trigger: mark breaks ≤ $74.80 with downward momentum →
  trail core TP to $72 / SL to $75.50.
- 79.898 (BOS) / 80.526 (CHoCH invalidation) — sharp rise toward these →
  tighten SL or exit early.
- $77.50–78.00 with higher-high structure → tighten core SL to ~$77.50.

## Scalp setups (need at least 2 triggers)
Short-scalp (with the trend):
1. Rejection at $75.885 (wick above, close below), or a fresh 15M lower high.
2. Sell-flow dominance (>65% sells in last 50 trades).
3. Funding positive (longs pay shorts) and 1H structure still bearish.
Long-scalp (counter-trend, SMALL only): break + HOLD above $75.885 with
momentum, or a 15M BOS upward with sell exhaustion. Max 300 SOL.

## Size & targets
- Short-scalp: FIXED 550 SOL (never more than half the core 1,428).
- Long-scalp: max 300 SOL (target stays $500 net — only take it if the
  numbers reach $500).
- NEVER max margin on a scalp — max margin is reserved for the post-TP rule.
- TP: FIXED $1.00 move in the scalp direction (e.g. short from $75.80 → TP $74.80).
- SL: FIXED $0.80 against the scalp (trim manually at the next 15-min check;
  the core SL is the hard backstop).
- R:R ≈ 1.1:1 after fees at the standard size. If a setup cannot reach the
  $500 net target (e.g. TP capped by the core TP $74.55), skip it.
- The first scalp (17:47 WIB, 400 SOL, target ~$379) keeps its own numbers —
  the fixed $500 rule applies from the NEXT scalp on.
- After a scalp TP fills, the profit stays in the account — do NOT immediately
  re-enter; wait for the next 15-min check and a fresh setup.

## Hard guards
- Max 2 scalps/hour (at least 30 min between scalps), max 8/day. No scalp
  within 30 min of a core-position event (TP/SL fill, trailing move, add).
- No scalp when health < 70% or account value < $12,000.
- Every scalp gets its SL set BEFORE the entry is considered done. Verify the
  bracket in Orders after placing.
- If a scalp's SL hits, stop scalping for 2 hours.
- If the core SL $79.00 is hit, stop scalping for the day and reassess.
- Never average down. Never trade without an SL. Never wipe capital to chase #1:
  full risk, but stay profitable — the account floor from the swing rules stands.

## Execution loop (every 15 min)
1. Read-only check in the browser window: mark, position, uPnL, health, rank,
   last 15M candles, $75.885 tests, flow, funding.
2. Score the setup against this skill. No setup → do nothing, stay silent.
3. Setup found → place the scalp + bracket in the same session, verify Orders,
   then report: entry, size, TP/SL, expected net, new uPnL/rank.
4. If the core TP filled → run the 17:31 max-margin rule immediately instead.
