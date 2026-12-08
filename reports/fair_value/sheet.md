# GPU1/GPU2 balance-of-month fair value

As of 2026-12-08. Method: docs/bom_plan.md. Driftless random walk for the days not yet averaged; 90% range from the recent daily volatility. A **proxy** sheet uses our own index, not Silicon Data's: its level differs (basis risk). Research only; no orders.

### GPU1 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 6/23 | 3.598 | 3.518 | 3.098-3.995 | - | - |
| 2027-01 | 0/21 | - | 3.490 | 2.478-4.916 | - | - |
| 2027-02 | 0/20 | - | 3.490 | 2.192-5.557 | - | - |
| 2027-03 | 0/23 | - | 3.490 | 1.988-6.128 | - | - |

Daily volatility used: 0.0421 (60 daily changes).

### GPU2 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 6/23 | 8.838 | 9.172 | 8.740-9.626 | - | - |
| 2027-01 | 0/21 | - | 9.290 | 8.156-10.581 | - | - |
| 2027-02 | 0/20 | - | 9.290 | 7.785-11.085 | - | - |
| 2027-03 | 0/23 | - | 9.290 | 7.501-11.505 | - | - |

Daily volatility used: 0.0160 (60 daily changes).

FP-C (balance-of-month trade, needs licensed SD values): 0 settled traded decisions. No CME settlements yet; waiting.
