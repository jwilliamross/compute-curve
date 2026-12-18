# GPU1/GPU2 balance-of-month fair value

As of 2026-12-18. Method: docs/bom_plan.md. Driftless random walk for the days not yet averaged; 90% range from the recent daily volatility. A **proxy** sheet uses our own index, not Silicon Data's: its level differs (basis risk). Research only; no orders.

### GPU1 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 14/23 | 3.566 | 3.536 | 3.389-3.690 | - | - |
| 2027-01 | 0/21 | - | 3.490 | 2.757-4.418 | - | - |
| 2027-02 | 0/20 | - | 3.490 | 2.450-4.972 | - | - |
| 2027-03 | 0/23 | - | 3.490 | 2.242-5.433 | - | - |

Daily volatility used: 0.0353 (60 daily changes).

### GPU2 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 14/23 | 8.842 | 8.863 | 8.752-8.975 | - | - |
| 2027-01 | 0/21 | - | 8.895 | 8.299-9.534 | - | - |
| 2027-02 | 0/20 | - | 8.895 | 8.016-9.871 | - | - |
| 2027-03 | 0/23 | - | 8.895 | 7.809-10.132 | - | - |

Daily volatility used: 0.0104 (60 daily changes).

FP-C (balance-of-month trade, needs licensed SD values): 0 settled traded decisions. No CME settlements yet; waiting.
