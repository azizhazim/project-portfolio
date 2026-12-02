# BTC15 Decision Console

**Market monitoring and paper-trading research · Python, React, TypeScript**

I built a dashboard to answer two questions about a 15-minute Bitcoin contract. What does it cost to enter, and what would each outcome pay? It combines the opening target, current quotes, time remaining, and a fee-aware calculator in one view.

![BTC15 dashboard with a synthetic price chart, contract asks, a payout calculator, and a NO TRADE decision](../images/btc15.jpg)

*The running dashboard is shown with synthetic market data.*

## How the two parts work together

The Python service evaluates entry policies and supplies market data to the React dashboard. Changing the budget updates the number of contracts, upfront cost, payout, and possible loss. The interface distinguishes a live observation from a simulated decision.

A research policy must pass after-cost validation before it can produce a paper entry. The policies evaluated in this build failed that check, so the console displays **NO TRADE** and remains useful as a monitor and calculator. If the research service is unavailable, the dashboard falls back to market information.

[All projects](../README.md)
