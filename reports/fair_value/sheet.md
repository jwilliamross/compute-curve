# GPU1/GPU2 balance-of-month fair value

As of 2026-12-11. Method: docs/bom_plan.md. Driftless random walk for the days not yet averaged; 90% range from the recent daily volatility. A **proxy** sheet uses our own index, not Silicon Data's: its level differs (basis risk). Research only; no orders.

### GPU1 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 9/23 | 3.608 | 3.536 | 3.224-3.878 | - | - |
| 2027-01 | 0/21 | - | 3.490 | 2.562-4.754 | - | - |
| 2027-02 | 0/20 | - | 3.490 | 2.264-5.381 | - | - |
| 2027-03 | 0/23 | - | 3.490 | 2.055-5.928 | - | - |

Daily volatility used: 0.0405 (60 daily changes).

### GPU2 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 9/23 | 8.813 | 8.863 | 8.656-9.075 | - | - |
| 2027-01 | 0/21 | - | 8.895 | 8.218-9.628 | - | - |
| 2027-02 | 0/20 | - | 8.895 | 7.962-9.937 | - | - |
| 2027-03 | 0/23 | - | 8.895 | 7.767-10.187 | - | - |

Daily volatility used: 0.0104 (60 daily changes).

FP-C (balance-of-month trade, needs licensed SD values): 0 settled traded decisions. No CME settlements yet; waiting.
