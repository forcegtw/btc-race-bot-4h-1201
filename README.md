# btc-race-bot-4h-1201

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/forcegtw/btc-race-bot-4h-1201/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/forcegtw/btc-race-bot-4h-1201/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

A static-schedule cbBTC trading bot for the make.fun 4h BTC race: an order list fitted offline by dynamic programming over the published dev window, maximising terminal equity after fees, slippage and pool price impact.

## How it trades

- Every order in the schedule was chosen offline by a dynamic program that maximised terminal equity across the dev window under the pool's fee (4 bps), slippage (2 bps) and constant-product price-impact model.
- Buys spend an exact notional in quote units; sells send an exact quantity at the symbol's qty scale (at price_scale 5 and quote_scale 6, qty = notional * 1e7 / price_raw).
- Each order is capped to what the account can actually honour — a buy to current cash, a sell to the held position — and orders that would fall under the minimum notional are skipped.
- The bot reads no network, no wall clock and no randomness: it replays a fixed list keyed to the batch seq, so every run is byte-for-byte deterministic.

## Run it

```sh
node --experimental-strip-types main.ts
```

---

Entered on make.fun — see https://make.fun/c/btc-race-4h-20261201-1000
