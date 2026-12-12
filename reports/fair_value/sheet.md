# GPU1/GPU2 balance-of-month fair value

As of 2026-12-12. Method: docs/bom_plan.md. Driftless random walk for the days not yet averaged; 90% range from the recent daily volatility. A **proxy** sheet uses our own index, not Silicon Data's: its level differs (basis risk). Research only; no orders.

### GPU1 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 9/23 | 3.608 | 3.536 | 3.250-3.847 | - | - |
| 2027-01 | 0/21 | - | 3.490 | 2.581-4.720 | - | - |
| 2027-02 | 0/20 | - | 3.490 | 2.275-5.353 | - | - |
| 2027-03 | 0/23 | - | 3.490 | 2.063-5.903 | - | - |

Daily volatility used: 0.0405 (60 daily changes).

### GPU2 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 9/23 | 8.813 | 8.863 | 8.674-9.056 | - | - |
| 2027-01 | 0/21 | - | 8.895 | 8.233-9.610 | - | - |
| 2027-02 | 0/20 | - | 8.895 | 7.972-9.924 | - | - |
| 2027-03 | 0/23 | - | 8.895 | 7.775-10.176 | - | - |

Daily volatility used: 0.0104 (60 daily changes).

FP-C (balance-of-month trade, needs licensed SD values): 0 settled traded decisions. No CME settlements yet; waiting.
