# SA2-M practice sheet for the session after 2026-12-11

Practice only: paper-trade by hand or in a simulator, never with real money. The forward test that would allow paper trading is still running (docs/statarb_paper_readiness.md).

How to use it: at the next open, hold these positions (dollar amounts for a USD 10,000 practice account). Hold until the sheet drops the name. XLK is the hedge leg. Write every trade in your journal.

| Symbol | Side | Weight | Practice dollars | Cells long / short (of 12) |
|---|---|---|---|---|
| XLK | LONG | +0.398 | +3,980 | hedge |
| WYFI | SHORT | -0.083 | -833 | 0 / 10 |
| NVDA | LONG | +0.067 | +667 | 8 / 0 |
| AVGO | SHORT | -0.067 | -667 | 0 / 8 |
| CIFR | SHORT | -0.058 | -583 | 0 / 7 |
| TSM | LONG | +0.050 | +500 | 6 / 0 |
| MU | SHORT | -0.042 | -417 | 0 / 5 |
| CBRS | SHORT | -0.033 | -333 | 0 / 4 |
| VST | SHORT | -0.025 | -250 | 0 / 3 |
| BE | SHORT | -0.025 | -250 | 0 / 3 |
| TLN | SHORT | -0.025 | -250 | 0 / 3 |
| SMCI | LONG | +0.025 | +250 | 3 / 0 |
| CORZ | SHORT | -0.025 | -250 | 0 / 3 |
| APLD | LONG | +0.017 | +167 | 2 / 0 |
| IREN | LONG | +0.017 | +167 | 2 / 0 |
| WULF | LONG | +0.008 | +83 | 1 / 0 |
| MRVL | SHORT | -0.008 | -83 | 0 / 1 |
| NBIS | LONG | +0.008 | +83 | 1 / 0 |

Gross stock exposure 0.58 of capital; positions are 0.1 of capital per position per cell, averaged over the 12 frozen cells (windows 40/60/90 days; entries 1.0-2.0).

## Today's 60-day s-scores (how stretched each stock is against XLK)

Below -1.25: cheap, a long candidate. Above +1.25: rich, a short candidate.

| Symbol | s-score |
|---|---|
| NVDA | -1.01 |
| CEG | -0.74 |
| TSM | -0.62 |
| TLN | -0.51 |
| SMCI | -0.19 |
| AMD | -0.13 |
| NBIS | -0.09 |
| APLD | +0.19 |
| VST | +0.25 |
| CRWV | +0.41 |
| WULF | +0.46 |
| VRT | +0.54 |
| CORZ | +0.60 |
| MRVL | +0.60 |
| IREN | +0.68 |
| BE | +1.01 |
| WYFI | +1.32 |
| CBRS | +1.47 |
| CIFR | +1.53 |
| MU | +1.87 |
| AVGO | +2.03 |
