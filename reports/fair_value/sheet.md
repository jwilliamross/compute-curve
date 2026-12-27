# GPU1/GPU2 balance-of-month fair value

As of 2026-12-27. Method: docs/bom_plan.md. Driftless random walk for the days not yet averaged; 90% range from the recent daily volatility. A **proxy** sheet uses our own index, not Silicon Data's: its level differs (basis risk). Research only; no orders.

### GPU1 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 19/23 | 3.630 | 3.693 | 3.645-3.741 | - | - |
| 2027-01 | 0/21 | - | 3.990 | 3.228-4.933 | - | - |
| 2027-02 | 0/20 | - | 3.990 | 2.769-5.749 | - | - |
| 2027-03 | 0/23 | - | 3.990 | 2.487-6.400 | - | - |

Daily volatility used: 0.0398 (60 daily changes).

### GPU2 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 19/23 | 8.898 | 8.966 | 8.932-9.000 | - | - |
| 2027-01 | 0/21 | - | 9.290 | 8.730-9.885 | - | - |
| 2027-02 | 0/20 | - | 9.290 | 8.347-10.339 | - | - |
| 2027-03 | 0/23 | - | 9.290 | 8.089-10.669 | - | - |

Daily volatility used: 0.0117 (60 daily changes).

FP-C (balance-of-month trade, needs licensed SD values): 0 settled traded decisions. No CME settlements yet; waiting.
