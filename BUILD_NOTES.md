# BUILD_NOTES — QuadRide (stocks-race-24h-20261202-0400)

Entry dir: `~/workspace/makefun/stocks-race-24h-entry/`
(`main.py`, `vendor/makefun_bars.py`, `README.md`, `LICENSE`,
`.makefun/owner.json`, this file). Built from scratch; baselines were read
only as protocol reference, never copied. `vendor/makefun_bars.py` is a
byte-identical copy of the kit SDK shim
(md5 `63e556fe812169a71979343005df8f5f`, same as the kit file).

## Strategy (final)

Multi-asset one-ride trend rider, causal and fully deterministic
(no randomness, no wall clock, no environment):

- **Entry — 240-bar breakout + multi-minute trend.** Per asset, enter only
  when ALL hold: 90-bar return above a per-asset threshold (NVDAX/TSLAX
  60 bps, QQQX 30 bps, SPYX 20 bps — the quiet assets move far less per
  bar, so one threshold for all four would starve them of rides), 240-bar
  return > 0, price above EMA-96, and price above its 240-bar high.
  No trading before 241 bars of history; missing bars are tolerated.
- **Pyramid entry.** Slices of $100 (NVDAX/TSLAX) / $50 (QQQX/SPYX),
  max 5/5/4/4 slices per asset, min 15 bars between slices of the same
  asset. Target allocation NVDAX/TSLAX-heavy (~35/35/15/15 of $1,000).
- **Exit — TP ladder + trailing + stops.** Sell half at +80 bps vs cost,
  sell the rest at +150 bps; trailing stop sells all when the gain falls
  60 bps below its peak (armed once the peak reaches TP1); hard stop at
  −100 bps; reversal exit when the 90-bar return falls to −80 bps.
  Forced flatten from bar 1380 (~60 min before the end; orders on the
  last batch are rejected).
- **Circuit breaker.** At 45 filled trades, stop opening new positions;
  only manage exits.
- **Guardrail top-up (coordinator addition, see section below).** From bar
  1200, if filled trades are below 24, relaxed entries (r90 > 0 + price
  above EMA-96, no breakout, $50 slices, max 4 buys) keep the 20-trade
  guardrail met by design even in a falling window.
- **max_slippage_bps = 150** per order (fee 10 + slippage 5 + impact
  ~3–6 bps per leg, so a tight cap would risk rejections).

## What the sweep found (local replay simulator, dev window)

The first design (uniform r90 threshold, no breakout) LOST money in every
variant — the plain trend rider buys after the move and bleeds back through
the ~35–42 bps round-trip cost. The 240-bar breakout was the change that
flipped the sign; per-asset thresholds then lifted the trade count to a
safe margin above the 20-trade guardrail.

Round 1 — uniform r90, base 40 / TP 80-150 / trail 60 (all negative):

| variant | PnL | trades | DD |
|---|---|---|---|
| base 40/80-150/60 | −$10.36 | 42 | 1.37% |
| r90=30 | −$8.49 | 44 | 1.32% |
| r90=60 | −$3.21 | 29 | 0.79% |
| TP 60/120 | −$6.44 | 42 | 1.21% |
| TP 100/200 | −$5.82 | 37 | 1.17% |
| trail=40 | −$10.36 | 42 | 1.37% |
| trail=100 | −$7.00 | 36 | 1.16% |

Round 2 — structural variants:

| variant | PnL | trades | DD |
|---|---|---|---|
| r90=80 | −$1.63 | 26 | 0.57% |
| r90=120 | −$5.31 | 21 | 0.67% |
| r90=60 + r240>50 | +$1.38 | 23 | 0.40% |
| breakout-240 | −$0.36 | 19 | 0.46% |
| breakout-240 + r90=60 | +$3.83 | 18 | 0.26% |
| breakout-240 + trail-arm-40 | +$0.38 | 22 | 0.27% |
| breakout-240 + max-hold-240 | +$1.71 | 21 | 0.26% |
| single-slice + breakout | +$1.41 | 14 | 0.18% |
| max-hold-240 (no breakout) | −$6.85 | 43 | 1.01% |
| stop −100 (no breakout) | −$7.62 | 42 | 1.17% |

Round 3 — around breakout-240 + r90=60 (trade count stuck at 18: too few
rides, pyramid adds rarely fire because r90 decays after entry):

| variant | PnL | trades | DD |
|---|---|---|---|
| breakout-240 + r90=60 + gap-15 + slices-5 | +$5.24 | 19 | 0.40% |
| + stop −100 | +$4.41 | 18 | 0.24% |
| + reversal-exit −40 | +$4.92 | 18 | 0.24% |
| breakout-120 + r90=60 | −$1.40 | 23 | 0.59% |
| breakout-90 + r90=60 | −$1.33 | 23 | 0.59% |
| r90=60 + r240>50 + gap-15 | +$0.24 | 29 | 0.72% |

Round 4 — per-asset r90 thresholds (60/60/30/20) + breakout-240:

| variant | PnL | trades | DD |
|---|---|---|---|
| base per-asset | +$4.64 | 24 | 0.32% |
| + gap-15 + slices-5 | +$6.08 | 27 | 0.51% |
| + stop −100 | **+$6.65** | **27** | **0.51%** |
| + stop −100 + reversal −40 | +$5.02 | 30 | 0.47% |
| quiet 20/15 | +$6.29 | 27 | 0.51% |
| r240>50 | +$6.35 | 24 | 0.47% |
| TP 60/120 | +$2.17 | 28 | 0.51% |
| TP 100/200 | +$2.78 | 25 | 0.52% |

Round 5 — neighbours of the winner (robustness check):

| variant | PnL | trades | DD |
|---|---|---|---|
| winner (gap-15, slices-5, stop −100) | +$6.65 | 27 | 0.51% |
| + trail 40 | +$7.02 | 27 | 0.51% |
| + trail 100 | +$6.09 | 27 | 0.51% |
| + r240>50 | +$6.91 | 24 | 0.47% |
| + quiet 20/15 | +$6.86 | 27 | 0.51% |
| + stop −80 | +$6.84 | 27 | 0.51% |
| + stop −120 | +$6.42 | 27 | 0.51% |
| + TP 100/200 | +$3.35 | 25 | 0.52% |
| + TP 60/120 | +$2.85 | 28 | 0.51% |
| + max-hold-240 | +$0.07 | 31 | 0.47% |

**Choice:** the winner row as-is. Trail 40 scored +$0.37 higher but is a
grid edge; trail 60 (mid-grid) was kept per the robustness rule — the whole
neighbourhood sits at +$6.1–7.0, i.e. a plateau, not a fragile peak.
TP 60/120 and 100/200 are both clearly worse, so TP 80/150 (mid-grid)
stays. Reversal-exit −40 and max-hold both hurt and were left out.

## Verification (official grade-local, from inside the kit dir)

Command:
`node cli/makefun.mjs grade-local --kit . --bot <entry> --driver process`

- Status: `finished`, **net PnL +$6.652215** (return +0.67%),
  90% interval $0.53 .. $12.77
- **27 trades** over 4 symbols (NVDAX 7, QQQX 6, SPYX 5, TSLAX 9),
  win rate 66.7%, **max drawdown 0.509%**, exposure 31.2%, Sharpe 0.023
- Fees $2.607727; at 2x fees net PnL +$4.036727; **0 rejected orders**
- Guardrails met (trades ok, symbols ok, drawdown ok); dev gate passed
  (PnL > $0)
- Per-symbol PnL: NVDAX +$1.82, QQQX +$0.83, SPYX −$0.57, TSLAX +$4.56
- `action_log_sha256 26e169598872ef57d98006f6e1de984f84775cfbccad487a6c07d9dddc75e53e`
- `result_sha256 fff7ca5e25ce430c99906f5601761c91c8e7ecca44642dadf58d7da28dbdd6ef`
- **L1 regrade: reproduced byte for byte** (deterministic; two executions
  identical). Note: `result_sha256` cannot equal the server's because local
  Node is v24.22.1 vs the server grader's v26.13.1 — the scores themselves
  are unaffected, per the tool's own note.
- Environment note: this machine's `python3.13` symlink resolves to
  Python 3.12.3; the bot uses no 3.13-only syntax and the server runs the
  pinned Python 3.13.17, so this changes nothing about the entry.

Local replay simulator (`~/workspace/makefun/stocks-race-24h-dev/replay.py`,
kept OUT of the entry) re-implements the harness fill model exactly
(fee 10 bps, slippage 5 bps, constant-product impact on o_depth, decision
checks in harness order, flatten at last close vs c_depth). On the real
dev window it reproduces grade-local **exactly** (PnL +$6.65, 27 trades,
fees $2.61, DD 0.51%) — that calibration is what makes the proxy numbers
below credible. (One bug found and fixed during this work: the proxy's
return transform was additive at first and blew prices up; it is now
multiplicative on the original bar returns.)

## Coordinator update (2 Des ~11.50 WIB — guardrail top-up)

The builder's down proxy landed EXACTLY on the 20-trade guardrail (20 trades)
— zero margin in a falling race window. The coordinator added one rule-driven
mechanism (tested first on a copy in /tmp, then applied to the entry):
**guardrail top-up** — from bar 1200, if filled trades are below 24, allow
relaxed entries (r90 > 0 + price above EMA-96, no breakout, no per-asset r90
threshold, $50 slices, max 4 buys). It is NOT fitted to any window: it only
fires when the bot would otherwise risk missing a published guardrail, and
each top-up buy is a real trend-following entry whose exit follows the same
ladder/trailing.

Measured effect (replay simulator, exact fill model):
- real/dev: UNCHANGED (+$6.65, 27 trades — the top-up never fires in dev,
  the bot is already above 24 trades by bar 1200)
- down proxy: −$5.95 → **−$5.63, trades 20 → 25** (guardrail margin 0 → 5)
- up proxy: unchanged (+$4.34, 38 trades); flat: unchanged ($0.00, 0 trades)

Re-verified after the change (official grade-local): net PnL +$6.652215,
27 trades, max DD 0.509%, guardrails met, L1 regrade byte-for-byte,
`action_log_sha256 26e169598872ef57d98006f6e1de984f84775cfbccad487a6c07d9dddc75e53e`
— byte-identical to before the change, because the top-up never fires on dev.

## Race proxy (same simulator, dev window with returns transformed)

| scenario | PnL | trades | max DD |
|---|---|---|---|
| up — every bar return ×1.5 | +$4.34 | 38 | 0.61% |
| down — every bar return ×−1 | −$5.63 | 25 | 0.68% |
| flat — every bar return = 0 | $0.00 | 0 | 0.00% |

## Honest limits

- Dev PnL +$6.65 beats buy-and-hold (+$1.96) and clears the dev gate, but
  is far below the hindsight DP ceiling (+$51.52) and rank-1's dev score
  (+$51.20, an exact-DP dev schedule — not causal, not a race target).
- **The race is a coin flip on drift direction.** The dev window rose in
  all four assets; the race window may fall. The down proxy loses −$5.63
  (bounded by the trailing stop / hard stop / reversal exit), and after the
  guardrail top-up it still clears the 20-trade bar with 25 trades
  (was exactly 20 before the top-up), while the
  up proxy gains +$4.34. In a falling race window most entries lose; the
  places go to the fifty highest net PnLs whatever their sign, so losing
  the least is still the realistic target.
- A truly flat race window would give 0 trades (no trend, no entry by
  design) and fail the guardrail — judged unrealistic for a 24 h window.
- Dev-window tuning on one 24 h sample can overfit: the chosen parameters
  sit on a flat +$6–7 plateau across neighbours rather than a sharp peak,
  which is the best available defence, not a guarantee.
