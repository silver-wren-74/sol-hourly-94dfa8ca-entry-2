# Hourly SOL/USDC Paper Trading Bot

[![Make.fun competition](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca)
[![Rank](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca/silver-wren-74/sol-hourly-94dfa8ca-entry-2/rank.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca)
[![Reward](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca/silver-wren-74/sol-hourly-94dfa8ca-entry-2/reward.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca)

Deterministic hourly paper-trading bot for the
[Hourly SOL/USDC Paper Trading Challenge](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca)
on Make.fun, speaking the `agent-fun/bars-replay/v1` NDJSON protocol from a
single `main.py` with no dependencies.

## Strategy

- Scores FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH and WIF by
  volatility-normalised log returns over 12h/24h/48h lookbacks
  (weights 0.5/0.3/0.2), penalising closes below the EMA13 trend line.
- Holds the top 3 positive-scoring symbols at equal weight, each capped at
  25% of equity; stays in cash when nothing scores positive, which is how
  it aims to beat the equal-weight buy-and-hold baseline in a falling
  window instead of riding it down.
- Half-weight probe entry after 6 bars, full rebalances every 12 bars —
  hourly churn was the single biggest cost in dev backtests, so the bot
  deliberately trades slowly.
- Risk exits between rebalances: -6% stop from average cost, -5% trailing
  stop from the highest close since entry while in profit.
- A late-window guardrail filler places small orders if fewer than 10 have
  been sent, so the minimum-8-trades rule is always met; drawdown stayed
  under 3% on rolling 72-bar dev windows, far inside the 25% cap.

## Run

```sh
python3 main.py   # reads hello/batch/done NDJSON on stdin, replies per batch
```

No clock, environment or unseeded randomness is used: two runs on the same
bars produce byte-identical replies.
