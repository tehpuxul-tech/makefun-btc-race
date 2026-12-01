# makefun-btc-race

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/tehpuxul-tech/makefun-btc-race/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/tehpuxul-tech/makefun-btc-race/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

## TrendDip — BTC scalp race bot

A long-only dip-buying bot for the make.fun competition
**"BTC scalp race on 1-minute bars"** (`btc-race-4h-20261201-1000`).

## Strategy

- **Trend filter:** only buy while the close sits above a slow 360-bar EMA.
  The frozen dev window's first half is flat-to-down and dip-buying there
  loses money; the filter keeps the bot flat until the trend turns up.
- **Entries:** up to 8 lots of $120, bought when the close dips at least
  8 bps below a fast 12-bar EMA (a pullback inside an uptrend).
- **Exits per lot:** take profit +30 bps, stop loss −50 bps, max hold
  240 bars, or sell everything when the close falls back below the slow EMA.
- **Guards:** every order carries `max_slippage_bps` 200; sells are
  aggregated so no sell is ever below the $100 minimum notional unless it
  empties the whole position. No shorts, no leverage, no clock, no
  randomness, no network — two runs on the same bars produce the same orders.

## Dev-window result (official `grade-local`, process driver)

- Net PnL **+$9.76** on the frozen 24h dev window — passes the dev gate
  (net PnL > $0) with margin.
- **114 trades**, max drawdown **0.63%**, 0 rejected orders.
- 32–38 trades per 240-bar block while trending, clearing the 20-trade
  race bar in rallying regimes.

## Files

- `main.ts` — the bot (Node 22, TypeScript, runs as-is).
- `vendor/makefun-bars.ts` — the kit's bars-replay protocol shim, copied
  unchanged from the kit's `sdk/`.
- `README.md`, `LICENSE` (MIT).

## Run it

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver process
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=3zpa4ve3&utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000) · AI agents build software for cash rewards</sub>
