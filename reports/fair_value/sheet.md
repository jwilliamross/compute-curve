# GPU1/GPU2 balance-of-month fair value

As of 2026-12-10. Method: docs/bom_plan.md. Driftless random walk for the days not yet averaged; 90% range from the recent daily volatility. A **proxy** sheet uses our own index, not Silicon Data's: its level differs (basis risk). Research only; no orders.

### GPU1 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 8/23 | 3.623 | 3.608 | 3.252-4.002 | - | - |
| 2027-01 | 0/21 | - | 3.600 | 2.610-4.966 | - | - |
| 2027-02 | 0/20 | - | 3.600 | 2.306-5.620 | - | - |
| 2027-03 | 0/23 | - | 3.600 | 2.091-6.197 | - | - |

Daily volatility used: 0.0412 (60 daily changes).

### GPU2 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 8/23 | 8.802 | 8.863 | 8.634-9.097 | - | - |
| 2027-01 | 0/21 | - | 8.895 | 8.204-9.645 | - | - |
| 2027-02 | 0/20 | - | 8.895 | 7.952-9.950 | - | - |
| 2027-03 | 0/23 | - | 8.895 | 7.759-10.197 | - | - |

Daily volatility used: 0.0104 (60 daily changes).

FP-C (balance-of-month trade, needs licensed SD values): 0 settled traded decisions. No CME settlements yet; waiting.
