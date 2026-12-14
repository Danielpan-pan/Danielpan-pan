# Danielpan-pan

I work on futures backtesting in Python and contribute to open-source developer tools.

## HERMES Trading Bot · Creator & maintainer

[**quantProject**](https://github.com/Danielpan-pan/quantProject) is my [vn.py](https://github.com/vnpy/vnpy)-based workspace for testing futures strategies. The silver example replays historical bars through a strategy and records a separate log for each run.

- [Backtest runner](https://github.com/Danielpan-pan/quantProject/blob/main/back_testing.py) sets the contract, date range, fees and slippage.
- [SilverT strategy](https://github.com/Danielpan-pan/quantProject/blob/main/strategies/silver_t.py) processes minute and daily bars.
- [Run logger](https://github.com/Danielpan-pan/quantProject/blob/main/utils/logger.py) keeps experiment logs separate and supports optional PostgreSQL logging.

## Orca · Contributor

I [reported a recovery bug](https://github.com/stablyai/orca/issues/55440) in [Orca](https://github.com/stablyai/orca). When Antigravity started without a planning model, the chat could stay attached to a failed connection.

My [fix in PR #55445](https://github.com/stablyai/orca/pull/55445), was merged on December 3, 2026. Orca can now reopen the same conversation on the next message. I added regression tests for both the reply notice and the protocol error.
