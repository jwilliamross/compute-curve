# GPU1/GPU2 balance-of-month fair value

As of 2026-12-16. Method: docs/bom_plan.md. Driftless random walk for the days not yet averaged; 90% range from the recent daily volatility. A **proxy** sheet uses our own index, not Silicon Data's: its level differs (basis risk). Research only; no orders.

### GPU1 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 12/23 | 3.578 | 3.536 | 3.327-3.759 | - | - |
| 2027-01 | 0/21 | - | 3.490 | 2.668-4.565 | - | - |
| 2027-02 | 0/20 | - | 3.490 | 2.361-5.158 | - | - |
| 2027-03 | 0/23 | - | 3.490 | 2.150-5.664 | - | - |

Daily volatility used: 0.0379 (60 daily changes).

### GPU2 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 12/23 | 8.833 | 8.863 | 8.716-9.012 | - | - |
| 2027-01 | 0/21 | - | 8.895 | 8.265-9.573 | - | - |
| 2027-02 | 0/20 | - | 8.895 | 7.993-9.898 | - | - |
| 2027-03 | 0/23 | - | 8.895 | 7.792-10.155 | - | - |

Daily volatility used: 0.0104 (60 daily changes).

FP-C (balance-of-month trade, needs licensed SD values): 0 settled traded decisions. No CME settlements yet; waiting.
