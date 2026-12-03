# GPU1/GPU2 balance-of-month fair value

As of 2026-12-03. Method: docs/bom_plan.md. Driftless random walk for the days not yet averaged; 90% range from the recent daily volatility. A **proxy** sheet uses our own index, not Silicon Data's: its level differs (basis risk). Research only; no orders.

### GPU1 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 3/23 | 3.707 | 3.649 | 3.110-4.280 | - | - |
| 2027-01 | 0/21 | - | 3.640 | 2.541-5.214 | - | - |
| 2027-02 | 0/20 | - | 3.640 | 2.262-5.857 | - | - |
| 2027-03 | 0/23 | - | 3.640 | 2.059-6.436 | - | - |

Daily volatility used: 0.0417 (60 daily changes).

### GPU2 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 3/23 | 8.517 | 8.502 | 8.052-8.977 | - | - |
| 2027-01 | 0/21 | - | 8.500 | 7.520-9.607 | - | - |
| 2027-02 | 0/20 | - | 8.500 | 7.228-9.995 | - | - |
| 2027-03 | 0/23 | - | 8.500 | 7.000-10.322 | - | - |

Daily volatility used: 0.0142 (60 daily changes).

FP-C (balance-of-month trade, needs licensed SD values): 0 settled traded decisions. No CME settlements yet; waiting.
