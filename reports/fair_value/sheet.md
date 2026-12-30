# GPU1/GPU2 balance-of-month fair value

As of 2026-12-30. Method: docs/bom_plan.md. Driftless random walk for the days not yet averaged; 90% range from the recent daily volatility. A **proxy** sheet uses our own index, not Silicon Data's: its level differs (basis risk). Research only; no orders.

### GPU1 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 22/23 | 3.725 | 3.759 | 3.748-3.771 | - | - |
| 2027-01 | 0/21 | - | 4.500 | 3.668-5.520 | - | - |
| 2027-02 | 0/20 | - | 4.500 | 3.082-6.570 | - | - |
| 2027-03 | 0/23 | - | 4.500 | 2.740-7.391 | - | - |

Daily volatility used: 0.0426 (60 daily changes).

### GPU2 (proxy: our own index)

| Month | Days averaged | Realised avg | Fair value | 90% range | Market | Market - FV |
|---|---|---|---|---|---|---|
| 2026-12 | 22/23 | 8.927 | 8.932 | 8.924-8.940 | - | - |
| 2027-01 | 0/21 | - | 9.029 | 8.512-9.578 | - | - |
| 2027-02 | 0/20 | - | 9.029 | 8.094-10.071 | - | - |
| 2027-03 | 0/23 | - | 9.029 | 7.824-10.420 | - | - |

Daily volatility used: 0.0123 (60 daily changes).

FP-C (balance-of-month trade, needs licensed SD values): 0 settled traded decisions. No CME settlements yet; waiting.
