# GPU1/GPU2 balance-of-month fair value

As of 2026-12-20. Method: docs/bom_plan.md. Driftless random walk for the days not yet averaged; 90% range from the recent daily volatility. A **proxy** sheet uses our own index, not Silicon Data's: its level differs (basis risk). Research only; no orders.

### GPU1 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 14/23 | 3.584 | 3.547 | 3.408-3.691 | - | - |
| 2027-01 | 0/21 | - | 3.490 | 2.737-4.450 | - | - |
| 2027-02 | 0/20 | - | 3.490 | 2.408-5.058 | - | - |
| 2027-03 | 0/23 | - | 3.490 | 2.189-5.565 | - | - |

Daily volatility used: 0.0375 (60 daily changes).

### GPU2 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 14/23 | 8.842 | 8.863 | 8.766-8.961 | - | - |
| 2027-01 | 0/21 | - | 8.895 | 8.319-9.511 | - | - |
| 2027-02 | 0/20 | - | 8.895 | 8.030-9.853 | - | - |
| 2027-03 | 0/23 | - | 8.895 | 7.822-10.115 | - | - |

Daily volatility used: 0.0103 (60 daily changes).

FP-C (balance-of-month trade, needs licensed SD values): 0 settled traded decisions. No CME settlements yet; waiting.
