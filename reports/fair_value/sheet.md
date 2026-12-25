# GPU1/GPU2 balance-of-month fair value

As of 2026-12-25. Method: docs/bom_plan.md. Driftless random walk for the days not yet averaged; 90% range from the recent daily volatility. A **proxy** sheet uses our own index, not Silicon Data's: its level differs (basis risk). Research only; no orders.

### GPU1 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 19/23 | 3.630 | 3.693 | 3.636-3.751 | - | - |
| 2027-01 | 0/21 | - | 3.990 | 3.196-4.981 | - | - |
| 2027-02 | 0/20 | - | 3.990 | 2.753-5.783 | - | - |
| 2027-03 | 0/23 | - | 3.990 | 2.476-6.429 | - | - |

Daily volatility used: 0.0398 (60 daily changes).

### GPU2 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 19/23 | 8.898 | 8.966 | 8.925-9.007 | - | - |
| 2027-01 | 0/21 | - | 9.290 | 8.706-9.914 | - | - |
| 2027-02 | 0/20 | - | 9.290 | 8.334-10.356 | - | - |
| 2027-03 | 0/23 | - | 9.290 | 8.079-10.682 | - | - |

Daily volatility used: 0.0116 (60 daily changes).

FP-C (balance-of-month trade, needs licensed SD values): 0 settled traded decisions. No CME settlements yet; waiting.
