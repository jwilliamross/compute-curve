# GPU1/GPU2 balance-of-month fair value

As of 2026-12-02. Method: docs/bom_plan.md. Driftless random walk for the days not yet averaged; 90% range from the recent daily volatility. A **proxy** sheet uses our own index, not Silicon Data's: its level differs (basis risk). Research only; no orders.

### GPU1 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 2/23 | 3.740 | 3.649 | 3.074-4.331 | - | - |
| 2027-01 | 0/21 | - | 3.640 | 2.525-5.248 | - | - |
| 2027-02 | 0/20 | - | 3.640 | 2.251-5.886 | - | - |
| 2027-03 | 0/23 | - | 3.640 | 2.050-6.462 | - | - |

Daily volatility used: 0.0417 (60 daily changes).

### GPU2 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 2/23 | 8.525 | 8.502 | 8.020-9.014 | - | - |
| 2027-01 | 0/21 | - | 8.500 | 7.504-9.628 | - | - |
| 2027-02 | 0/20 | - | 8.500 | 7.216-10.012 | - | - |
| 2027-03 | 0/23 | - | 8.500 | 6.990-10.336 | - | - |

Daily volatility used: 0.0142 (60 daily changes).

FP-C (balance-of-month trade, needs licensed SD values): 0 settled traded decisions. No CME settlements yet; waiting.
