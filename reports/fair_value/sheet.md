# GPU1/GPU2 balance-of-month fair value

As of 2026-12-05. Method: docs/bom_plan.md. Driftless random walk for the days not yet averaged; 90% range from the recent daily volatility. A **proxy** sheet uses our own index, not Silicon Data's: its level differs (basis risk). Research only; no orders.

### GPU1 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 4/23 | 3.653 | 3.518 | 3.061-4.044 | - | - |
| 2027-01 | 0/21 | - | 3.490 | 2.461-4.950 | - | - |
| 2027-02 | 0/20 | - | 3.490 | 2.181-5.585 | - | - |
| 2027-03 | 0/23 | - | 3.490 | 1.979-6.154 | - | - |

Daily volatility used: 0.0421 (60 daily changes).

### GPU2 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 4/23 | 8.611 | 8.846 | 8.412-9.302 | - | - |
| 2027-01 | 0/21 | - | 8.895 | 7.841-10.090 | - | - |
| 2027-02 | 0/20 | - | 8.895 | 7.507-10.539 | - | - |
| 2027-03 | 0/23 | - | 8.895 | 7.249-10.914 | - | - |

Daily volatility used: 0.0152 (60 daily changes).

FP-C (balance-of-month trade, needs licensed SD values): 0 settled traded decisions. No CME settlements yet; waiting.
