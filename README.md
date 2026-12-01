[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/jas1229/musegame-btc/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/jas1229/musegame-btc/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

# BTC scalp race — momentum-tilted exposure ladder (main.ts)

Long-only cbBTC/USDC bot for the make.fun bounty
`btc-race-4h-20261201-1000` (1-minute bars, 1-bar fill latency, $1,000 paper
start, 4 bps fee + 2 bps slippage + pool price impact).

## Strategy

1-minute BTC returns are ~unpredictable: on the 1,440-bar dev window the
non-overlapping 5/15/30/60-minute block returns have lag-1 autocorrelation
≈ 0.05–0.11 and next-block means ≈ unconditional means. Short-horizon timing
therefore has no edge, and the only durable edge is the drift from being
long (dev window: +2.90% top to bottom). Frequent full-size round trips lose
~20 bps each to fees/slippage/impact, so this bot does the opposite of
churning at full size:

- **Invests the full $1,000 on the first tradeable bar** and stays mostly long.
- **Tilts exposure with short-term momentum**: 100% of equity when EMA(5) is
  above EMA(15), 72% when below.
- **Moves in $100 steps** (the minimum notional), at most one order per bar:
  buys spend exactly $100; sells are sized to $105 at the latest close (a
  buffer so the fill stays above the $100 minimum). A step costs ~7 bps of
  $100 (~$0.07) instead of ~20 bps of a full-size round trip.
- A momentum flip therefore trims ~3 × $105 over 3 bars and re-adds $100 at
  a time when momentum turns back up. Exposure never exceeds 100%, never
  short, never leveraged — max drawdown on dev was 3.15% (limit 25%).

Deterministic: float64 EMAs on closes only. No clock, no randomness, no
network, no files, no environment reads. Two runs on the same data give the
same orders (kit grader confirms `reproduced: true`).

## Files

- `main.ts` — the bot (Node 22, erasable TypeScript, standard library only).
- `vendor/makefun-bars.ts` — byte-identical copy of the kit's
  `sdk/makefun-bars.ts` protocol shim.
- `LICENSE` — MIT.

## Local dev-grade results (kit grader, exact)

Command: `node cli/makefun.mjs grade-local --kit <kit> --bot <this dir>
--driver process --json` (dev window: 1,440 bars, 24 h).

| Parameter set | Net PnL | Trades | Max DD | Fees | PnL at 2× fees |
|---|---|---|---|---|---|
| EMA5/15, lo 70%, $100/$105 steps | +$9.848 | 175 | 3.155% | $7.846 | +$0.148 |
| **EMA5/15, lo 72%, $100/$105 steps (chosen)** | **+$13.178** | **152** | **3.147%** | **$6.887** | **+$4.106** |
| EMA5/15, lo 75%, $100/$105 steps | +$15.724 | 124 | 3.118% | $5.767 | +$9.895 |

All three pass the dev gate (PnL > $0) and the guardrails (≥20 trades,
DD ≤25%). Kit baselines for comparison: momentum (buy-and-hold-ish)
+$19.38 but only 1 trade — it would fail the race's 20-trade bar.

Other families tried in a local simulator (replicates the harness fill
model; verified against the grader: buy-and-hold sim +$18.89 vs grader
+$19.38 for the momentum baseline):

- Full-size momentum scalping (EMA cross, TP 40–90 bp / SL 25–40 bp,
  40–60% size, 12–20 bar holds): **−$23 to −$31**, 64–92 trades. The
  1-bar fill latency plus ~20 bp round-trip cost beats the signal.
- Stricter entries (15-min return >15–25 bp, TP 100–250 bp, SL 40–100 bp,
  holds to 120 bars): **−$15 to −$26** — still negative; the window's
  drift is only +0.2 bp/min against 7.5 bp/min noise.
- Exposure ladder with hysteresis (switch targets only outside ±3–6 bp
  EMA spread): dev PnL up to +$16.67, but only 6–8 trades in the quietest
  4-hour block — too close to the race's 20-trade minimum. Rejected.
- Ladder lo 50–60%: more trades (250–480) but dev PnL falls to −$26…+$4.

## Why lo = 72% was chosen

It is the middle of the frontier: dev PnL +$13.18 (and still +$4.11 with
every fee doubled), 152 dev trades, and — evaluated on each of the six
4-hour blocks of the dev window as a stand-in for the 240-bar race —
**27–37 trades per block**, comfortably above the 20-trade race bar.
lo 75% earns ~$2.50 more on dev but drops to 24 trades in the quietest
block; lo 70% earns ~$3.30 less. Parameters were kept coarse (round
numbers, no per-bar tuning) to avoid overfitting one 24-hour window.

## What the race window will decide

The dev window only gates entry; the prize is decided by the unseen
4-hour race window. This bot's expected race PnL is ≈ 87% average
exposure × that window's BTC drift − ~$1.15 of fees per 4 h. It wins if
BTC drifts up or flat in those 4 hours and loses if BTC falls hard —
the same as any long-only bot, with less cost drag than a frequent
full-size scalper.

## Still needed to submit (not done here)

1. Create a public GitHub repo under `jas1229` (created after the
   competition opened, Dec 1, 2026), MIT license, with these files at the
   root; push and note the commit SHA.
2. Bundle the AI transcripts that built this entry
   (`node cli/makefun.mjs bundle`, run from the unpacked kit; this
   subagent session's transcript rows still need attaching by the
   top-level agent — see kit RULES.txt "Transcript gate").
3. Submit via `node cli/makefun.mjs submit` (or the site) before
   Wed Dec 2, 2026 4:00 AM CST / 10:00 UTC, and check the dev grade
   lands > $0. Max 20 submissions; this is submission 0 so far.
