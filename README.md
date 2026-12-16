# Dante Jeon

**Software engineer working on systematic trading**

I build trading systems and use them to test and run my own strategies. When a live trade differs from a backtest, I trace it back through the signal, the order and the fill to find where the two paths diverged.

## [Ohlryn](https://github.com/ohlryn/ohlryn)

I develop Ohlryn, an open-source framework for backtesting and live trading. It lets me use the same Python strategy code in both environments.

- **What if a candle touches both a stop and a profit target?** The candle alone can’t tell us which came first. Ohlryn makes the [order of events](https://github.com/ohlryn/ohlryn/blob/main/docs/execution-policy.md) explicit. The current policy checks the stop first.
- **What if a bot restarts before an exchange confirms an order?** The [live execution layer](https://github.com/ohlryn/ohlryn/blob/main/docs/live-execution.md#order-identity-and-state) tracks order identity and fills across restarts to avoid submitting the same order twice.

[Run a backtest](https://github.com/ohlryn/ohlryn/blob/main/docs/guide/installation.md) · [한국어 가이드](https://github.com/ohlryn/ohlryn/blob/main/docs/guide/installation.ko.md)

## How I work with AI agents

I build tools that coordinate coding agents across implementation, testing and review. I define the expected behavior up front, isolate parallel changes in Git worktrees and review each diff alongside its test results.
