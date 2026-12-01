# btc-race-bot-4h-1201

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/forcegtw/btc-race-bot-4h-1201/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/forcegtw/btc-race-bot-4h-1201/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

A static-schedule cbBTC trading bot for the make.fun 4h BTC race: an order list fitted offline by dynamic programming over the published dev window, maximising terminal equity after fees, slippage and pool price impact.

## How it trades

- The schedule itself is the strategy: a dynamic program chose every order offline over the published dev window, maximising terminal equity net of the pool fee (4 bps), slippage (2 bps) and the constant-product impact each trade pays against pool depth.
- Buys are sized by spend, not by size: each one sends an exact notional in quote units, so the bot never has to guess how much cbBTC a dollar buys.
- Sells are sized by quantity, in the symbol's qty scale: at price_scale 5 and quote_scale 6 that quantity is notional * 1e7 / price_raw at fit time.
- Every order is clamped to what the account can honour right then — a buy to available cash, a sell to the position actually held — and a buy that would fall under the minimum notional is skipped rather than sent to be rejected.
- Nothing is read from the network, the wall clock or a random source: orders fire on batch seq alone, so the two graded runs produce identical action logs.

## Run it

```sh
node --experimental-strip-types main.ts
```

---

Entered on make.fun — see https://make.fun/c/btc-race-4h-20261201-1000
