# GPU1/GPU2 balance-of-month fair value

As of 2026-12-31. Method: docs/bom_plan.md. Driftless random walk for the days not yet averaged; 90% range from the recent daily volatility. A **proxy** sheet uses our own index, not Silicon Data's: its level differs (basis risk). Research only; no orders.

### GPU1 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 23/23 | 3.715 | 3.715 | 3.715-3.715 | - | - |
| 2027-01 | 0/21 | - | 3.990 | 3.250-4.899 | - | - |
| 2027-02 | 0/20 | - | 3.990 | 2.681-5.937 | - | - |
| 2027-03 | 0/23 | - | 3.990 | 2.360-6.746 | - | - |

Daily volatility used: 0.0455 (60 daily changes).

### GPU2 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 23/23 | 8.932 | 8.932 | 8.932-8.932 | - | - |
| 2027-01 | 0/21 | - | 9.029 | 8.544-9.541 | - | - |
| 2027-02 | 0/20 | - | 9.029 | 8.113-10.048 | - | - |
| 2027-03 | 0/23 | - | 9.029 | 7.839-10.399 | - | - |

Daily volatility used: 0.0122 (60 daily changes).

FP-C (balance-of-month trade, needs licensed SD values): 0 settled traded decisions. No CME settlements yet; waiting.
