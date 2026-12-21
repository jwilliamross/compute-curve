# GPU1/GPU2 balance-of-month fair value

As of 2026-12-21. Method: docs/bom_plan.md. Driftless random walk for the days not yet averaged; 90% range from the recent daily volatility. A **proxy** sheet uses our own index, not Silicon Data's: its level differs (basis risk). Research only; no orders.

### GPU1 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 15/23 | 3.577 | 3.547 | 3.414-3.686 | - | - |
| 2027-01 | 0/21 | - | 3.490 | 2.737-4.450 | - | - |
| 2027-02 | 0/20 | - | 3.490 | 2.408-5.058 | - | - |
| 2027-03 | 0/23 | - | 3.490 | 2.189-5.565 | - | - |

Daily volatility used: 0.0375 (60 daily changes).

### GPU2 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 15/23 | 8.846 | 8.863 | 8.770-8.957 | - | - |
| 2027-01 | 0/21 | - | 8.895 | 8.319-9.511 | - | - |
| 2027-02 | 0/20 | - | 8.895 | 8.031-9.852 | - | - |
| 2027-03 | 0/23 | - | 8.895 | 7.822-10.115 | - | - |

Daily volatility used: 0.0103 (60 daily changes).

FP-C (balance-of-month trade, needs licensed SD values): 0 settled traded decisions. No CME settlements yet; waiting.
