# Dante Jeon

**Software engineer · Systematic trading · AI automation**

I build trading systems and the tools I use to test them. When a live trade differs from a backtest, I trace it from the strategy signal through the order to the final fill.

## [Ohlryn](https://github.com/ohlryn/ohlryn)

I develop Ohlryn, an open-source framework for backtesting and live trading.

- **One strategy, two environments.** I reuse Python strategy code in backtests and live trading so I can compare signals directly.
- **Two engines, shared examples.** I run Python and Rust backtests against the same scenarios to catch differences in how the engines size and fill orders.
- **Recovery after a lost reply.** If the connection drops after an order goes out, the bot looks up the original order ID on restart to avoid sending a duplicate.

[Explore the design](https://ohlryn.github.io/ohlryn/design/) · [Run a backtest](https://ohlryn.github.io/ohlryn/guide/installation/) · [한국어 가이드](https://ohlryn.github.io/ohlryn/ko/guide/installation/)

## How I work with AI agents

I build tools that coordinate coding agents across separate Git worktrees. I define the expected behavior up front and separate implementation from review. For a bug fix, I ask the reviewer to reproduce the failure, then check that reverting the fix makes the test fail again.
