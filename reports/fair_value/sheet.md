# GPU1/GPU2 balance-of-month fair value

As of 2026-12-23. Method: docs/bom_plan.md. Driftless random walk for the days not yet averaged; 90% range from the recent daily volatility. A **proxy** sheet uses our own index, not Silicon Data's: its level differs (basis risk). Research only; no orders.

### GPU1 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 17/23 | 3.567 | 3.547 | 3.457-3.639 | - | - |
| 2027-01 | 0/21 | - | 3.490 | 2.782-4.378 | - | - |
| 2027-02 | 0/20 | - | 3.490 | 2.433-5.006 | - | - |
| 2027-03 | 0/23 | - | 3.490 | 2.207-5.519 | - | - |

Daily volatility used: 0.0375 (60 daily changes).

### GPU2 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 17/23 | 8.851 | 8.863 | 8.801-8.925 | - | - |
| 2027-01 | 0/21 | - | 8.895 | 8.357-9.468 | - | - |
| 2027-02 | 0/20 | - | 8.895 | 8.055-9.823 | - | - |
| 2027-03 | 0/23 | - | 8.895 | 7.841-10.091 | - | - |

Daily volatility used: 0.0103 (60 daily changes).

FP-C (balance-of-month trade, needs licensed SD values): 0 settled traded decisions. No CME settlements yet; waiting.
