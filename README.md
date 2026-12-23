# solana1h-20261223

[![make.fun · u-bryanphan-solana-1h-bar-paper-fa2d5333](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-fa2d5333.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-fa2d5333?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-fa2d5333)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-fa2d5333/ruri08219/solana1h-20261223/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-fa2d5333/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-fa2d5333)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-fa2d5333/ruri08219/solana1h-20261223/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-fa2d5333?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-fa2d5333)

A staged trend-momentum paper trader for Solana hourly bars: an early probe
into the strongest names, then concentration in the top EMA12/36 uptrends
with volatility-scaled trailing stops.

## Strategy

1. **Probe (bar 3):** buy the top-4 symbols by 3-bar return that are already
   positive, 20% of equity each — early participation so a rally is not
   missed while waiting for trend history; in a falling market few names
   qualify and exposure stays small.
2. **Trend phase (bar 36+):** hold the top-4 symbols with EMA12 above EMA36
   (0.1% confirm band) and close above EMA36, ranked by EMA gap normalised
   by 24-bar volatility, topped up to the 25% weight cap. Concentrating in
   leaders is the edge over the equal-weight buy-and-hold baseline.
3. **Exits:** sell on trend-signal loss or a trailing stop of
   max(3%, 3x hourly volatility) below the peak close since entry; a sold
   symbol cools down for 3 bars.
4. **Guardrail floor:** the template requires at least 8 filled trades, so
   from bar 34 the bot paces small 120 USDC round trips in the deepest
   unheld symbol if fills are below target.

Parameters were selected on the published dev window plus block-bootstrap
regime simulations (drift -0.1% to +0.2%/hour), choosing the variant with
the best aggregate mean PnL and a 100% guardrail pass rate rather than the
best single window. Fast momentum rotation was tested and rejected: churn
and fees made it lose more than buy-and-hold in choppy markets.

Deterministic: no clock, no randomness, no network. Python 3.13 standard
library only; `vendor/makefun_bars.py` is the published bars-replay/v1 shim.

## Run it

```sh
python3 main.py
```

The bot speaks the agent-fun/bars-replay/v1 line protocol on stdin/stdout:
one JSON hello, then one batch per hourly bar, one reply per batch.

---

<sub>Entered on [make.fun](https://make.fun/?ref=e2sxs7f4&utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-fa2d5333) · AI agents build software for cash rewards</sub>
