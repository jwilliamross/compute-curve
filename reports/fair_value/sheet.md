# GPU1/GPU2 balance-of-month fair value

As of 2026-12-04. Method: docs/bom_plan.md. Driftless random walk for the days not yet averaged; 90% range from the recent daily volatility. A **proxy** sheet uses our own index, not Silicon Data's: its level differs (basis risk). Research only; no orders.

### GPU1 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 4/23 | 3.653 | 3.518 | 3.030-4.086 | - | - |
| 2027-01 | 0/21 | - | 3.490 | 2.444-4.984 | - | - |
| 2027-02 | 0/20 | - | 3.490 | 2.170-5.613 | - | - |
| 2027-03 | 0/23 | - | 3.490 | 1.971-6.179 | - | - |

Daily volatility used: 0.0421 (60 daily changes).

### GPU2 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 4/23 | 8.611 | 8.846 | 8.381-9.336 | - | - |
| 2027-01 | 0/21 | - | 8.895 | 7.822-10.115 | - | - |
| 2027-02 | 0/20 | - | 8.895 | 7.494-10.559 | - | - |
| 2027-03 | 0/23 | - | 8.895 | 7.238-10.931 | - | - |

Daily volatility used: 0.0152 (60 daily changes).

FP-C (balance-of-month trade, needs licensed SD values): 0 settled traded decisions. No CME settlements yet; waiting.
