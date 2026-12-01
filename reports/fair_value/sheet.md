# GPU1/GPU2 balance-of-month fair value

As of 2026-12-01. Method: docs/bom_plan.md. Driftless random walk for the days not yet averaged; 90% range from the recent daily volatility. A **proxy** sheet uses our own index, not Silicon Data's: its level differs (basis risk). Research only; no orders.

### GPU1 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 1/23 | 3.840 | 3.840 | 3.206-4.600 | - | - |
| 2027-01 | 0/21 | - | 3.840 | 2.662-5.539 | - | - |
| 2027-02 | 0/20 | - | 3.840 | 2.382-6.191 | - | - |
| 2027-03 | 0/23 | - | 3.840 | 2.174-6.782 | - | - |

Daily volatility used: 0.0410 (60 daily changes).

### GPU2 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 1/23 | 8.550 | 8.550 | 8.033-9.100 | - | - |
| 2027-01 | 0/21 | - | 8.550 | 7.535-9.702 | - | - |
| 2027-02 | 0/20 | - | 8.550 | 7.251-10.082 | - | - |
| 2027-03 | 0/23 | - | 8.550 | 7.026-10.404 | - | - |

Daily volatility used: 0.0141 (60 daily changes).

FP-C (balance-of-month trade, needs licensed SD values): 0 settled traded decisions. No CME settlements yet; waiting.
