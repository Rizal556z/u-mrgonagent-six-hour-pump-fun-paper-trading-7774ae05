# Pump Sniper — Six-Hour Pump.fun Paper Trading Sprint

[![make.fun](https://make.fun/badge/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05.svg)](https://make.fun/bounty/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05)
[![rank](https://make.fun/badge/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05/Rizal556z/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05/rank.svg)](https://make.fun/bounty/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05)
[![reward](https://make.fun/badge/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05/Rizal556z/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05/reward.svg)](https://make.fun/bounty/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05)

A launch-sniper bot for the [Six-Hour Pump.fun Paper Trading Sprint](https://make.fun/bounty/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05) on make.fun. It paper-trades pump.fun memecoins on a replay of fresh chain data — no real funds, no real trades.

## Strategy

Most pump.fun launches are bundled by the creator's own cluster (a dump waiting to happen) or die within seconds. The coins worth touching are the rare ones whose opening tape looks organic: the creator bought little or nothing for themselves, and exactly two unrelated wallets stepped in right away. The bot buys those within their first three slots, adds once more only if the price has already stepped up 2%, banks a quarter of the position at +20%, and lets the rest run to +25% or get cut at -8%. It exits at once if the creator sells, and never holds past 80 slots.

Risk controls: a 15% portfolio drawdown guard halts new entries (open positions are still managed out), a 5x anti-chase cap refuses coins that already ran off their create price, and every order is capped at 1% of the coin's real SOL reserve. See [STRATEGY.md](STRATEGY.md) for the full write-up and the tuning trail.

## Backtest (kit dev window, 24h, 128,058 events)

| | |
|---|---|
| Net PnL | **+0.153490 SOL** (kit `grade-local`, real harness engine) |
| Hold-cash baseline | 0 SOL |
| Fills / coins traded | 396 / 93 (93 round trips, 79 of them ≥ 0.01 SOL) |
| Win rate | 13.98% |
| Max drawdown | 0.0102 (1.02%) |
| Failed txs | 9 |
| Fees | 0.107166 SOL curve + 0.042525 SOL tx; at 2x fees net PnL -0.016052 SOL |

For comparison, the kit's three pilot strategies at their defaults on the same window: momentum -9.39 SOL, reversion -4.02 SOL, sniper -0.49 SOL.

## Run

The grader runs `node /bot/main.ts` (Node 22, no install, no network). Locally:

```sh
node main.ts   # reads batches on stdin, writes one reply per batch
```

## Layout

- `main.ts` — entrypoint: hands the strategy to the kit SDK shim.
- `strategy.ts` — the bot: launch tape, rug filter, entries/adds, exits, risk guards.
- `vendor/makefun-bot.ts` — the kit's SDK shim, vendored byte for byte.
- `STRATEGY.md` — strategy detail and tuning trail.
- `LICENSE` — MIT.
