# GPU1/GPU2 balance-of-month fair value

As of 2027-01-02. Method: docs/bom_plan.md. Driftless random walk for the days not yet averaged; 90% range from the recent daily volatility. A **proxy** sheet uses our own index, not Silicon Data's: its level differs (basis risk). Research only; no orders.

### GPU1 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2027-01 | 1/21 | 3.990 | 3.990 | 3.337-4.770 | - | - |
| 2027-02 | 0/20 | - | 3.990 | 2.720-5.853 | - | - |
| 2027-03 | 0/23 | - | 3.990 | 2.386-6.673 | - | - |
| 2027-04 | 0/22 | - | 3.990 | 2.134-7.460 | - | - |

Daily volatility used: 0.0455 (60 daily changes).

### GPU2 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2027-01 | 1/21 | 8.668 | 8.668 | 8.224-9.135 | - | - |
| 2027-02 | 0/20 | - | 8.668 | 7.743-9.702 | - | - |
| 2027-03 | 0/23 | - | 8.668 | 7.450-10.084 | - | - |
| 2027-04 | 0/22 | - | 8.668 | 7.209-10.420 | - | - |

Daily volatility used: 0.0134 (60 daily changes).

FP-C (balance-of-month trade, needs licensed SD values): 0 settled traded decisions. No CME settlements yet; waiting.
