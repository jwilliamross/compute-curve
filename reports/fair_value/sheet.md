# GPU1/GPU2 balance-of-month fair value

As of 2026-12-15. Method: docs/bom_plan.md. Driftless random walk for the days not yet averaged; 90% range from the recent daily volatility. A **proxy** sheet uses our own index, not Silicon Data's: its level differs (basis risk). Research only; no orders.

### GPU1 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 11/23 | 3.586 | 3.536 | 3.284-3.807 | - | - |
| 2027-01 | 0/21 | - | 3.490 | 2.600-4.685 | - | - |
| 2027-02 | 0/20 | - | 3.490 | 2.287-5.325 | - | - |
| 2027-03 | 0/23 | - | 3.490 | 2.072-5.878 | - | - |

Daily volatility used: 0.0405 (60 daily changes).

### GPU2 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 11/23 | 8.828 | 8.863 | 8.697-9.032 | - | - |
| 2027-01 | 0/21 | - | 8.895 | 8.249-9.592 | - | - |
| 2027-02 | 0/20 | - | 8.895 | 7.983-9.912 | - | - |
| 2027-03 | 0/23 | - | 8.895 | 7.783-10.166 | - | - |

Daily volatility used: 0.0104 (60 daily changes).

FP-C (balance-of-month trade, needs licensed SD values): 0 settled traded decisions. No CME settlements yet; waiting.
