# MNQ Futures Research

**Futures backtesting and risk modeling · Python**

I built a research toolkit for turning a trading idea into rules that can be replayed on historical Nasdaq futures data. The question is whether the result survives realistic execution costs and the constraints of a simulated evaluation account.

## What the simulator checks

- **Entry and exit rules.** Each hypothesis specifies the conditions that open or close a simulated position.
- **Execution costs.** Commission and modeled slippage affect the result. Stop slippage also affects whether a proposed position fits the risk budget.
- **Account constraints.** The analysis applies drawdown and consistency rules so a strategy can fail even when the sum of its trades is positive.

The research distinguishes reused historical samples from forward evidence. I use that distinction to decide whether a candidate deserves another experiment. This is a backtesting project.

[All projects](../README.md)
