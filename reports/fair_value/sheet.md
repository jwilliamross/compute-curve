# GPU1/GPU2 balance-of-month fair value

As of 2026-12-22. Method: docs/bom_plan.md. Driftless random walk for the days not yet averaged; 90% range from the recent daily volatility. A **proxy** sheet uses our own index, not Silicon Data's: its level differs (basis risk). Research only; no orders.

### GPU1 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 16/23 | 3.572 | 3.547 | 3.436-3.661 | - | - |
| 2027-01 | 0/21 | - | 3.490 | 2.759-4.415 | - | - |
| 2027-02 | 0/20 | - | 3.490 | 2.420-5.032 | - | - |
| 2027-03 | 0/23 | - | 3.490 | 2.198-5.542 | - | - |

Daily volatility used: 0.0375 (60 daily changes).

### GPU2 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 16/23 | 8.849 | 8.863 | 8.786-8.941 | - | - |
| 2027-01 | 0/21 | - | 8.895 | 8.338-9.490 | - | - |
| 2027-02 | 0/20 | - | 8.895 | 8.042-9.838 | - | - |
| 2027-03 | 0/23 | - | 8.895 | 7.832-10.103 | - | - |

Daily volatility used: 0.0103 (60 daily changes).

FP-C (balance-of-month trade, needs licensed SD values): 0 settled traded decisions. No CME settlements yet; waiting.
