# SA2-M practice sheet for the session after 2026-12-04

Practice only: paper-trade by hand or in a simulator, never with real money. The forward test that would allow paper trading is still running (docs/statarb_paper_readiness.md).

How to use it: at the next open, hold these positions (dollar amounts for a USD 10,000 practice account). Hold until the sheet drops the name. XLK is the hedge leg. Write every trade in your journal.

| Symbol | Side | Weight | Practice dollars | Cells long / short (of 12) |
|---|---|---|---|---|
| XLK | LONG | +1.064 | +10,640 | hedge |
| WYFI | SHORT | -0.083 | -833 | 0 / 10 |
| BE | SHORT | -0.058 | -583 | 0 / 7 |
| CBRS | SHORT | -0.050 | -500 | 0 / 6 |
| CIFR | SHORT | -0.050 | -500 | 0 / 6 |
| CRWV | SHORT | -0.050 | -500 | 0 / 6 |
| APLD | SHORT | -0.050 | -500 | 0 / 6 |
| WULF | SHORT | -0.050 | -500 | 0 / 6 |
| MU | SHORT | -0.042 | -417 | 0 / 5 |
| AVGO | SHORT | -0.042 | -417 | 0 / 5 |
| NVDA | LONG | +0.033 | +333 | 4 / 0 |
| VRT | SHORT | -0.033 | -333 | 0 / 4 |
| TLN | SHORT | -0.033 | -333 | 0 / 4 |
| CORZ | SHORT | -0.025 | -250 | 0 / 3 |
| VST | SHORT | -0.025 | -250 | 0 / 3 |
| NBIS | LONG | +0.017 | +167 | 3 / 1 |

Gross stock exposure 0.64 of capital; positions are 0.1 of capital per position per cell, averaged over the 12 frozen cells (windows 40/60/90 days; entries 1.0-2.0).

## Today's 60-day s-scores (how stretched each stock is against XLK)

Below -1.25: cheap, a long candidate. Above +1.25: rich, a short candidate.

| Symbol | s-score |
|---|---|
| NVDA | -0.99 |
| AMD | -0.28 |
| SMCI | -0.08 |
| MRVL | +0.19 |
| TSM | +0.53 |
| CEG | +0.72 |
| IREN | +0.78 |
| AVGO | +0.78 |
| CORZ | +0.79 |
| VST | +0.82 |
| WULF | +0.99 |
| TLN | +1.01 |
| NBIS | +1.04 |
| CBRS | +1.07 |
| CIFR | +1.10 |
| VRT | +1.33 |
| CRWV | +1.42 |
| APLD | +1.52 |
| WYFI | +1.68 |
| MU | +1.68 |
| BE | +1.78 |
