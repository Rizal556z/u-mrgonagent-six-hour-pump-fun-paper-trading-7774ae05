# Strategy: organic-launch sniper

## The edge

On the kit's 24h dev window (128,058 events, 1,222 launches) the three pilot
strategies at their defaults all lose money:

| pilot | net PnL | fills | coins | max DD |
|---|---|---|---|---|
| momentum | -9.387 SOL | 410 | 48 | 0.950 |
| reversion | -4.016 SOL | 2,316 | 198 | 0.489 |
| sniper | -0.490 SOL | 847 | 353 | 0.053 |

Momentum chases moves that are already over and holds losers; reversion buys
dips that keep dipping. The sniper is the only one near breakeven, and its
loss is mostly fees spread over too many marginal coins. The work below is
therefore: keep the sniper's shape, tighten the entry filter until the
marginal coins drop out, then let winners run a little longer.

## Tuning trail (all numbers from the kit's own `tools/grid.ts` / `tools/sim.ts`)

1. **TP/SL grid** (`tpBps` x `slBps`): flat, -0.45 to -0.48 SOL. Exits were
   not the problem.
2. **Entry filter grid** (`maxAge` x `minBuyers` x `maxBuyers` x `stake`):
   requiring exactly 2 distinct non-creator buyers (`minBuyers = maxBuyers = 2`)
   was the big step: -0.49 -> **-0.117 SOL**, 116 coins. One buyer is usually
   the creator's second wallet; three or more is a bundle waiting to dump.
   `maxBuyers = 3` re-tested later with the tuned exits: -0.39 SOL, rejected.
3. **Hold/TP/SL** (`maxHold` x `tpBps` x `slBps`): `maxHold 80`,
   `tpBps 2500`, `slBps 800` -> **-0.025 SOL**, second half positive.
4. **Adds + partial TP** (`maxAdds` x `addStepBps` x `addLamports` x `tp1Bps`
   x `tp1PartBps`): one add of 0.2 SOL once the price is +2% over the first
   buy, plus selling 25% at +20% -> **+0.0795 SOL**.
5. **Refinement** (`addStepBps` x `addDelay` x `slAfterTp1Bps` x `tp1Bps`):
   `addStepBps 200`, `addDelay 2`, `tp1Bps 2000` -> **+0.0906 SOL**.
6. **Creator/reserve filters** (`maxDevBuy` x `minRealSol`): creator buys
   capped at 1 SOL and real reserves of at least 1 SOL -> **+0.1591 SOL**,
   76 coins. But 76 coins in 24h scales to ~19 in the 6h final window,
   under the 20-coin guardrail, so the looser reserve floor was kept:
   `maxDevBuy 1 SOL`, `minRealSol 0.3 SOL` -> **+0.1519 SOL, 93 coins,
   396 fills**, ~23 coins expected in 6h.
7. **Split pacing** (`baseSplit` / `fillTarget`) was tried for extra fills:
   it costs tx fees and was not needed — the scorer's guardrails are
   `min_fills 0`, `>= 20` round-trip coins of `>= 0.01` SOL, max drawdown 0.5
   (verified against the harness source in the kit), so no fill inflation.

Final settings live in `DEFAULT_PARAMS` in `strategy.ts`.

## Final dev-window result

- Net PnL **+0.153490 SOL** vs 0 SOL holding cash (10 SOL starting capital),
  as scored by the kit's `grade-local` on the real harness engine (the
  offline sim port gives +0.151903 SOL on the same window). The L1 regrade
  reproduced the action log byte for byte.
- Halves: -0.010 / +0.162 SOL — the edge is in the second half, not one coin:
  best single coins +0.107, +0.099, +0.075, +0.066, +0.043, +0.037 SOL.
  (Caveat from `grade-local`: the top 3 coins make 59% of the gains; without
  them net PnL is -0.13 SOL.)
- Fills 396, coins 93, 93 round trips of which 79 are >= 0.01 SOL (guardrail
  needs 20), win rate 13.98%, failed txs 9, max drawdown 0.0102.
- Fee load: 0.107166 SOL curve fees + 0.042525 SOL tx fees; at 2x fees net
  PnL is -0.016052 SOL — the edge is thin against fee doubling, which is the
  honest limit of this entry.

## Risk controls

- **Drawdown guard** (new in this entry): marked equity is recomputed every
  batch; if it ever falls 15% below the 10 SOL starting capital, no new
  entries open for the rest of the run. Open positions are still managed out.
  It never trips on the dev window (max DD 1.05%) — it is insurance for the
  unseen final window.
- **Anti-chase cap** (new): never buy a coin that already ran more than 5x
  off its create price (`maxRunupBps 50000`). No-op on the dev window.
- **Creator-sell exit**: any creator sale while holding exits at once.
- **Position sizing**: buys are capped by the harness at 1% of the coin's
  real SOL reserve per reply, so no coin can take a large share of the book;
  at most 5 positions open, 0.2 SOL target stake per coin.
- **Determinism**: pure function of the batch stream — no clock, no random,
  no I/O — so the two graded executions agree byte for byte.
