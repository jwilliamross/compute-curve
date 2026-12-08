# SA2-M practice sheet for the session after 2026-12-07

Practice only: paper-trade by hand or in a simulator, never with real money. The forward test that would allow paper trading is still running (docs/statarb_paper_readiness.md).

How to use it: at the next open, hold these positions (dollar amounts for a USD 10,000 practice account). Hold until the sheet drops the name. XLK is the hedge leg. Write every trade in your journal.

| Symbol | Side | Weight | Practice dollars | Cells long / short (of 12) |
|---|---|---|---|---|
| XLK | LONG | +0.841 | +8,413 | hedge |
| WYFI | SHORT | -0.083 | -833 | 0 / 10 |
| CIFR | SHORT | -0.067 | -667 | 0 / 8 |
| BE | SHORT | -0.058 | -583 | 0 / 7 |
| NVDA | LONG | +0.058 | +583 | 7 / 0 |
| CBRS | SHORT | -0.050 | -500 | 0 / 6 |
| CRWV | SHORT | -0.050 | -500 | 0 / 6 |
| WULF | SHORT | -0.050 | -500 | 0 / 6 |
| VST | SHORT | -0.033 | -333 | 0 / 4 |
| APLD | SHORT | -0.025 | -250 | 0 / 3 |
| MU | SHORT | -0.025 | -250 | 0 / 3 |
| CORZ | SHORT | -0.025 | -250 | 0 / 3 |
| NBIS | LONG | +0.025 | +250 | 3 / 0 |
| TLN | SHORT | -0.025 | -250 | 0 / 3 |
| AVGO | SHORT | -0.025 | -250 | 0 / 3 |
| TSM | LONG | +0.017 | +167 | 2 / 0 |

Gross stock exposure 0.62 of capital; positions are 0.1 of capital per position per cell, averaged over the 12 frozen cells (windows 40/60/90 days; entries 1.0-2.0).

## Today's 60-day s-scores (how stretched each stock is against XLK)

Below -1.25: cheap, a long candidate. Above +1.25: rich, a short candidate.

| Symbol | s-score |
|---|---|
| NVDA | -1.27 |
| AMD | -0.40 |
| TSM | -0.14 |
| SMCI | +0.14 |
| MRVL | +0.19 |
| NBIS | +0.53 |
| CEG | +0.53 |
| TLN | +0.62 |
| IREN | +0.64 |
| AVGO | +0.68 |
| VRT | +0.72 |
| CORZ | +0.75 |
| WULF | +0.88 |
| CBRS | +0.95 |
| VST | +0.98 |
| MU | +1.02 |
| CIFR | +1.09 |
| APLD | +1.16 |
| CRWV | +1.27 |
| WYFI | +1.60 |
| BE | +1.60 |
