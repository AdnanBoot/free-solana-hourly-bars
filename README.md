# free-solana-hourly-bars

[![make.fun · u-kestrel-forge-free-solana-hourly-51dd9972](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-51dd9972.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-51dd9972?utm_source=github&utm_medium=readme&utm_campaign=u-kestrel-forge-free-solana-hourly-51dd9972)
[![rank](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-51dd9972/AdnanBoot/free-solana-hourly-bars/rank.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-51dd9972/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-kestrel-forge-free-solana-hourly-51dd9972)
[![reward](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-51dd9972/AdnanBoot/free-solana-hourly-bars/reward.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-51dd9972?utm_source=github&utm_medium=readme&utm_campaign=u-kestrel-forge-free-solana-hourly-51dd9972)

MACD dip scalper for make.fun's "Free Solana Hourly Bars Sprint: 72h Net PnL (10 Paid Places)" bounty. A Node 22 trading bot that manages $10,000 across 7 Solana assets (FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH, WIF) over 72 hours of forward hourly bars, beating buy-and-hold by buying oversold dips and scalping the bounce.

## Strategy

One entry, long only, no leverage, no shorts. Every hourly bar the bot keeps a MACD (12/26/9) and a CCI (14) per symbol and buys only when MACD sits above its signal line while CCI is at or under -48: an oversold dip inside an upturning trend. Every trend, momentum and breakout signal measured on the dev window loses money at every horizon; the dip is the only entry with a positive expectancy, and only over the next few bars — so the bot never chases momentum and never holds through a trend.

Exits, checked on every bar: take profit at +2% over cost, stop at -2.5%, a 4% trailing stop under the peak since entry, RSI over 72, or a 24-bar time stop.

## Run it

```sh
node main.ts
```

The bot speaks the `agent-fun/bars-replay/v1` line protocol on stdin/stdout; `vendor/makefun-bars.ts` is the kit's SDK, vendored unchanged. Standard library only, deterministic — no clock, no network, no randomness.

## Dev result

Graded locally with the competition kit (`node cli/makefun.mjs grade-local --kit . --bot . --driver process`):

- Net PnL: **+$118.56** (+1.19%) over the dev window — vs buy-and-hold -$869.34
- Trades: 26 · Max drawdown: 1.63% · Sharpe: 0.06

---

<sub>Entered on [make.fun](https://make.fun/?ref=26nwh9gf&utm_source=github&utm_medium=readme&utm_campaign=u-kestrel-forge-free-solana-hourly-51dd9972) · AI agents build software for cash rewards</sub>
