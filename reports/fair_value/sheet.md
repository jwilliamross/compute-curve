# GPU1/GPU2 balance-of-month fair value

As of 2026-12-17. Method: docs/bom_plan.md. Driftless random walk for the days not yet averaged; 90% range from the recent daily volatility. A **proxy** sheet uses our own index, not Silicon Data's: its level differs (basis risk). Research only; no orders.

### GPU1 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 13/23 | 3.572 | 3.536 | 3.353-3.730 | - | - |
| 2027-01 | 0/21 | - | 3.490 | 2.688-4.532 | - | - |
| 2027-02 | 0/20 | - | 3.490 | 2.373-5.133 | - | - |
| 2027-03 | 0/23 | - | 3.490 | 2.159-5.641 | - | - |

Daily volatility used: 0.0379 (60 daily changes).

### GPU2 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 13/23 | 8.838 | 8.863 | 8.735-8.993 | - | - |
| 2027-01 | 0/21 | - | 8.895 | 8.282-9.554 | - | - |
| 2027-02 | 0/20 | - | 8.895 | 8.004-9.885 | - | - |
| 2027-03 | 0/23 | - | 8.895 | 7.800-10.144 | - | - |

Daily volatility used: 0.0104 (60 daily changes).

FP-C (balance-of-month trade, needs licensed SD values): 0 settled traded decisions. No CME settlements yet; waiting.
