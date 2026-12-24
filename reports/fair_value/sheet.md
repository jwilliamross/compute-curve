# GPU1/GPU2 balance-of-month fair value

As of 2026-12-24. Method: docs/bom_plan.md. Driftless random walk for the days not yet averaged; 90% range from the recent daily volatility. A **proxy** sheet uses our own index, not Silicon Data's: its level differs (basis risk). Research only; no orders.

### GPU1 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 18/23 | 3.602 | 3.653 | 3.578-3.731 | - | - |
| 2027-01 | 0/21 | - | 3.840 | 3.052-4.832 | - | - |
| 2027-02 | 0/20 | - | 3.840 | 2.641-5.582 | - | - |
| 2027-03 | 0/23 | - | 3.840 | 2.381-6.194 | - | - |

Daily volatility used: 0.0395 (60 daily changes).

### GPU2 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 18/23 | 8.854 | 8.863 | 8.814-8.911 | - | - |
| 2027-01 | 0/21 | - | 8.895 | 8.377-9.446 | - | - |
| 2027-02 | 0/20 | - | 8.895 | 8.066-9.809 | - | - |
| 2027-03 | 0/23 | - | 8.895 | 7.850-10.079 | - | - |

Daily volatility used: 0.0103 (60 daily changes).

FP-C (balance-of-month trade, needs licensed SD values): 0 settled traded decisions. No CME settlements yet; waiting.
