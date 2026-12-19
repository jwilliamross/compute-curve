# GPU1/GPU2 balance-of-month fair value

As of 2026-12-19. Method: docs/bom_plan.md. Driftless random walk for the days not yet averaged; 90% range from the recent daily volatility. A **proxy** sheet uses our own index, not Silicon Data's: its level differs (basis risk). Research only; no orders.

### GPU1 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 14/23 | 3.584 | 3.645 | 3.506-3.789 | - | - |
| 2027-01 | 0/21 | - | 3.740 | 2.954-4.734 | - | - |
| 2027-02 | 0/20 | - | 3.740 | 2.609-5.361 | - | - |
| 2027-03 | 0/23 | - | 3.740 | 2.378-5.881 | - | - |

Daily volatility used: 0.0364 (60 daily changes).

### GPU2 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 14/23 | 8.842 | 8.863 | 8.766-8.961 | - | - |
| 2027-01 | 0/21 | - | 8.895 | 8.319-9.511 | - | - |
| 2027-02 | 0/20 | - | 8.895 | 8.030-9.853 | - | - |
| 2027-03 | 0/23 | - | 8.895 | 7.822-10.116 | - | - |

Daily volatility used: 0.0103 (60 daily changes).

FP-C (balance-of-month trade, needs licensed SD values): 0 settled traded decisions. No CME settlements yet; waiting.
