# GPU1/GPU2 balance-of-month fair value

As of 2026-11-30. Method: docs/bom_plan.md. Driftless random walk for the days not yet averaged; 90% range from the recent daily volatility. A **proxy** sheet uses our own index, not Silicon Data's: its level differs (basis risk). Research only; no orders.

### GPU1 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-11 | 21/21 | 3.606 | 3.606 | 3.606-3.606 | - | - |
| 2026-12 | 0/23 | - | 3.640 | 3.009-4.403 | - | - |
| 2027-01 | 0/21 | - | 3.640 | 2.520-5.258 | - | - |
| 2027-02 | 0/20 | - | 3.640 | 2.261-5.861 | - | - |

Daily volatility used: 0.0405 (60 daily changes).

### GPU2 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-11 | 21/21 | 8.455 | 8.455 | 8.455-8.455 | - | - |
| 2026-12 | 0/23 | - | 8.550 | 8.000-9.138 | - | - |
| 2027-01 | 0/21 | - | 8.550 | 7.519-9.722 | - | - |
| 2027-02 | 0/20 | - | 8.550 | 7.240-10.098 | - | - |

Daily volatility used: 0.0141 (60 daily changes).

FP-C (balance-of-month trade, needs licensed SD values): 0 settled traded decisions. No CME settlements yet; waiting.
