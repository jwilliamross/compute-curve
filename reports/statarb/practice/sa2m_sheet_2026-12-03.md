# SA2-M practice sheet for the session after 2026-12-03

Practice only: paper-trade by hand or in a simulator, never with real money. The forward test that would allow paper trading is still running (docs/statarb_paper_readiness.md).

How to use it: at the next open, hold these positions (dollar amounts for a USD 10,000 practice account). Hold until the sheet drops the name. XLK is the hedge leg. Write every trade in your journal.

| Symbol | Side | Weight | Practice dollars | Cells long / short (of 12) |
|---|---|---|---|---|
| XLK | LONG | +1.168 | +11,683 | hedge |
| WYFI | SHORT | -0.075 | -750 | 0 / 9 |
| VRT | SHORT | -0.067 | -667 | 0 / 8 |
| BE | SHORT | -0.058 | -583 | 0 / 7 |
| CBRS | SHORT | -0.050 | -500 | 0 / 6 |
| CRWV | SHORT | -0.050 | -500 | 0 / 6 |
| APLD | SHORT | -0.050 | -500 | 0 / 6 |
| WULF | SHORT | -0.050 | -500 | 0 / 6 |
| CIFR | SHORT | -0.042 | -417 | 0 / 5 |
| AVGO | SHORT | -0.042 | -417 | 0 / 5 |
| VST | SHORT | -0.033 | -333 | 0 / 4 |
| TLN | SHORT | -0.033 | -333 | 0 / 4 |
| MU | SHORT | -0.025 | -250 | 0 / 3 |
| CORZ | SHORT | -0.025 | -250 | 0 / 3 |
| IREN | SHORT | -0.017 | -167 | 0 / 2 |
| NBIS | LONG | +0.017 | +167 | 3 / 1 |
| TSM | SHORT | -0.017 | -167 | 0 / 2 |
| SMCI | SHORT | -0.008 | -83 | 2 / 3 |
| NVDA | LONG | +0.008 | +83 | 1 / 0 |

Gross stock exposure 0.67 of capital; positions are 0.1 of capital per position per cell, averaged over the 12 frozen cells (windows 40/60/90 days; entries 1.0-2.0).

## Today's 60-day s-scores (how stretched each stock is against XLK)

Below -1.25: cheap, a long candidate. Above +1.25: rich, a short candidate.

| Symbol | s-score |
|---|---|
| NVDA | -0.84 |
| AMD | -0.15 |
| SMCI | -0.12 |
| MRVL | +0.01 |
| TSM | +0.43 |
| CORZ | +0.81 |
| IREN | +0.81 |
| VST | +0.90 |
| CIFR | +0.95 |
| CEG | +1.10 |
| TLN | +1.21 |
| WULF | +1.28 |
| AVGO | +1.29 |
| NBIS | +1.31 |
| CBRS | +1.36 |
| VRT | +1.40 |
| BE | +1.60 |
| APLD | +1.67 |
| WYFI | +1.68 |
| MU | +1.70 |
| CRWV | +1.77 |
