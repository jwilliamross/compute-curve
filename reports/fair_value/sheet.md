# GPU1/GPU2 balance-of-month fair value

As of 2026-12-09. Method: docs/bom_plan.md. Driftless random walk for the days not yet averaged; 90% range from the recent daily volatility. A **proxy** sheet uses our own index, not Silicon Data's: its level differs (basis risk). Research only; no orders.

### GPU1 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 7/23 | 3.626 | 3.531 | 3.139-3.972 | - | - |
| 2027-01 | 0/21 | - | 3.490 | 2.486-4.900 | - | - |
| 2027-02 | 0/20 | - | 3.490 | 2.192-5.556 | - | - |
| 2027-03 | 0/23 | - | 3.490 | 1.984-6.140 | - | - |

Daily volatility used: 0.0425 (60 daily changes).

### GPU2 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 7/23 | 8.789 | 8.863 | 8.452-9.294 | - | - |
| 2027-01 | 0/21 | - | 8.895 | 7.757-10.201 | - | - |
| 2027-02 | 0/20 | - | 8.895 | 7.372-10.732 | - | - |
| 2027-03 | 0/23 | - | 8.895 | 7.081-11.173 | - | - |

Daily volatility used: 0.0172 (60 daily changes).

FP-C (balance-of-month trade, needs licensed SD values): 0 settled traded decisions. No CME settlements yet; waiting.
