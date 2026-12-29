# GPU1/GPU2 balance-of-month fair value

As of 2026-12-29. Method: docs/bom_plan.md. Driftless random walk for the days not yet averaged; 90% range from the recent daily volatility. A **proxy** sheet uses our own index, not Silicon Data's: its level differs (basis risk). Research only; no orders.

### GPU1 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 21/23 | 3.664 | 3.693 | 3.669-3.716 | - | - |
| 2027-01 | 0/21 | - | 3.990 | 3.261-4.882 | - | - |
| 2027-02 | 0/20 | - | 3.990 | 2.785-5.715 | - | - |
| 2027-03 | 0/23 | - | 3.990 | 2.499-6.371 | - | - |

Daily volatility used: 0.0398 (60 daily changes).

### GPU2 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 21/23 | 8.935 | 8.966 | 8.949-8.983 | - | - |
| 2027-01 | 0/21 | - | 9.290 | 8.757-9.856 | - | - |
| 2027-02 | 0/20 | - | 9.290 | 8.362-10.321 | - | - |
| 2027-03 | 0/23 | - | 9.290 | 8.100-10.655 | - | - |

Daily volatility used: 0.0117 (60 daily changes).

FP-C (balance-of-month trade, needs licensed SD values): 0 settled traded decisions. No CME settlements yet; waiting.
