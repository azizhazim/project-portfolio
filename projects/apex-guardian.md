# Apex Guardian

**Simulation and replay tools for NinjaTrader · C#**

I built a NinjaTrader research tool to explain why a simulated Micro E-mini Nasdaq-100 futures entry was accepted or rejected. A replay is easier to debug when the record identifies which input failed and which rule made the decision.

## A decision in replay

The tool checks the market-data timestamps and whether the required sequence of one-minute bars is complete. A missing interval can invalidate an indicator for the session. The risk checks then evaluate the candidate position, and the audit records the reasons for accepting or rejecting each direction.

A quote can arrive at the application just now and still describe an old market event. Checking both receipt time and event time catches that difference. The implementation targets NinjaTrader simulation and playback.

[All projects](../README.md)
