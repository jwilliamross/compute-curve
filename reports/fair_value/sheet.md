# GPU1/GPU2 balance-of-month fair value

As of 2027-01-01. Method: docs/bom_plan.md. Driftless random walk for the days not yet averaged; 90% range from the recent daily volatility. A **proxy** sheet uses our own index, not Silicon Data's: its level differs (basis risk). Research only; no orders.

### GPU1 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2027-01 | 1/21 | 3.990 | 3.990 | 3.296-4.830 | - | - |
| 2027-02 | 0/20 | - | 3.990 | 2.701-5.895 | - | - |
| 2027-03 | 0/23 | - | 3.990 | 2.373-6.709 | - | - |
| 2027-04 | 0/22 | - | 3.990 | 2.125-7.494 | - | - |

Daily volatility used: 0.0455 (60 daily changes).

### GPU2 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2027-01 | 1/21 | 8.668 | 8.668 | 8.193-9.169 | - | - |
| 2027-02 | 0/20 | - | 8.668 | 7.726-9.723 | - | - |
| 2027-03 | 0/23 | - | 8.668 | 7.438-10.101 | - | - |
| 2027-04 | 0/22 | - | 8.668 | 7.199-10.435 | - | - |

Daily volatility used: 0.0134 (60 daily changes).

FP-C (balance-of-month trade, needs licensed SD values): 0 settled traded decisions. No CME settlements yet; waiting.
