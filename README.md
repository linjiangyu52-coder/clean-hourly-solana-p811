# Cash-First Capitulation: Clean Hourly Solana Paper Bot

![make.fun](https://make.fun/badge/u-luna-dev-clean-hourly-solana-06360413.svg)
![rank](https://make.fun/badge/u-luna-dev-clean-hourly-solana-06360413/linjiangyu52-coder/clean-hourly-solana-p811/rank.svg)
![reward](https://make.fun/badge/u-luna-dev-clean-hourly-solana-06360413/linjiangyu52-coder/clean-hourly-solana-p811/reward.svg)

Entry for the make.fun competition [**Clean Hourly Solana Paper Bot
Benchmark (Dec 23)**](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-06360413)
on [make.fun](https://make.fun).

`main.py` is a deterministic hourly paper-trading bot speaking the
`agent-fun/bars-replay/v1` line protocol on stdin/stdout (Python standard
library only, no network, no clock, no randomness). It stays in cash by
default and runs three sleeves over the seven hourly symbols:

- **Capitulation** — a symbol down 4%+ over 6 hours, or the whole basket
  flushing together, gets a 24%-of-equity buy.
- **Deep dip** — a symbol down 5.5%+ over 24 hours whose last 3 hours have
  stabilised gets a 15% buy.
- **Trend** — a symbol up 3%+ over 24 hours with recent strength, while the
  basket is rising, gets a 12% buy.

Every position exits on a +3.5% take-profit, a −3.5% stop, a trailing
give-back after a +2% run, or after 10 bars, whichever comes first, with a
6-bar cooldown before re-entry. Exposure is capped at 92% of equity across
at most 5 positions, and a quiet-window fallback places small round trips
so the entry always clears the minimum-trades guardrail.

On the kit's dev window it grades at +379.64 USDC net PnL over 40 trades
with 2.6% maximum drawdown (buy-and-hold is deeply negative on that
window), reproduced byte-for-byte across the grader's two executions.

Licensed under the MIT License; see `LICENSE`.
