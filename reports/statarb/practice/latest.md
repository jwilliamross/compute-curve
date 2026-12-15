# SA2-M practice sheet for the session after 2026-12-14

Practice only: paper-trade by hand or in a simulator, never with real money. The forward test that would allow paper trading is still running (docs/statarb_paper_readiness.md).

How to use it: at the next open, hold these positions (dollar amounts for a USD 10,000 practice account). Hold until the sheet drops the name. XLK is the hedge leg. Write every trade in your journal.

| Symbol | Side | Weight | Practice dollars | Cells long / short (of 12) |
|---|---|---|---|---|
| XLK | LONG | +0.413 | +4,134 | hedge |
| WYFI | SHORT | -0.083 | -833 | 0 / 10 |
| NVDA | LONG | +0.067 | +667 | 8 / 0 |
| AVGO | SHORT | -0.067 | -667 | 0 / 8 |
| CIFR | SHORT | -0.058 | -583 | 0 / 7 |
| TSM | LONG | +0.050 | +500 | 6 / 0 |
| CBRS | SHORT | -0.042 | -417 | 0 / 5 |
| MU | SHORT | -0.042 | -417 | 0 / 5 |
| VST | SHORT | -0.025 | -250 | 0 / 3 |
| APLD | LONG | +0.025 | +250 | 3 / 0 |
| BE | SHORT | -0.025 | -250 | 0 / 3 |
| TLN | SHORT | -0.025 | -250 | 0 / 3 |
| SMCI | LONG | +0.025 | +250 | 3 / 0 |
| CORZ | SHORT | -0.025 | -250 | 0 / 3 |
| WULF | LONG | +0.017 | +167 | 2 / 0 |
| MRVL | SHORT | -0.017 | -167 | 0 / 2 |
| IREN | LONG | +0.008 | +83 | 2 / 1 |
| NBIS | LONG | +0.008 | +83 | 1 / 0 |

Gross stock exposure 0.61 of capital; positions are 0.1 of capital per position per cell, averaged over the 12 frozen cells (windows 40/60/90 days; entries 1.0-2.0).

## Today's 60-day s-scores (how stretched each stock is against XLK)

Below -1.25: cheap, a long candidate. Above +1.25: rich, a short candidate.

| Symbol | s-score |
|---|---|
| NVDA | -1.03 |
| TSM | -0.68 |
| CEG | -0.58 |
| SMCI | -0.40 |
| TLN | -0.39 |
| AMD | +0.07 |
| APLD | +0.25 |
| VST | +0.30 |
| WULF | +0.30 |
| NBIS | +0.48 |
| CORZ | +0.49 |
| CRWV | +0.50 |
| MRVL | +0.69 |
| VRT | +0.71 |
| IREN | +1.04 |
| BE | +1.07 |
| CIFR | +1.50 |
| WYFI | +1.50 |
| CBRS | +1.50 |
| MU | +1.87 |
| AVGO | +2.09 |
