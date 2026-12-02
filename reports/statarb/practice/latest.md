# SA2-M practice sheet for the session after 2026-12-01

Practice only: paper-trade by hand or in a simulator, never with real money. The forward test that would allow paper trading is still running (docs/statarb_paper_readiness.md).

How to use it: at the next open, hold these positions (dollar amounts for a USD 10,000 practice account). Hold until the sheet drops the name. XLK is the hedge leg. Write every trade in your journal.

| Symbol | Side | Weight | Practice dollars | Cells long / short (of 12) |
|---|---|---|---|---|
| XLK | LONG | +0.724 | +7,241 | hedge |
| WULF | SHORT | -0.067 | -667 | 0 / 8 |
| VRT | SHORT | -0.067 | -667 | 0 / 8 |
| BE | SHORT | -0.058 | -583 | 0 / 7 |
| CBRS | SHORT | -0.050 | -500 | 0 / 6 |
| CIFR | SHORT | -0.042 | -417 | 0 / 5 |
| CRWV | SHORT | -0.033 | -333 | 0 / 4 |
| WYFI | SHORT | -0.033 | -333 | 0 / 4 |
| TLN | SHORT | -0.033 | -333 | 0 / 4 |
| APLD | SHORT | -0.025 | -250 | 0 / 3 |
| TSM | SHORT | -0.025 | -250 | 0 / 3 |
| SMCI | LONG | +0.025 | +250 | 3 / 0 |
| CORZ | SHORT | -0.025 | -250 | 0 / 3 |
| IREN | LONG | +0.025 | +250 | 3 / 0 |
| NBIS | LONG | +0.025 | +250 | 3 / 0 |
| VST | SHORT | -0.025 | -250 | 0 / 3 |
| CEG | LONG | +0.017 | +167 | 2 / 0 |
| AMD | LONG | +0.017 | +167 | 2 / 0 |
| AVGO | SHORT | -0.017 | -167 | 0 / 2 |
| MU | SHORT | -0.008 | -83 | 0 / 1 |

Gross stock exposure 0.62 of capital; positions are 0.1 of capital per position per cell, averaged over the 12 frozen cells (windows 40/60/90 days; entries 1.0-2.0).

## Today's 60-day s-scores (how stretched each stock is against XLK)

Below -1.25: cheap, a long candidate. Above +1.25: rich, a short candidate.

| Symbol | s-score |
|---|---|
| AMD | -0.89 |
| MRVL | -0.50 |
| NBIS | -0.18 |
| NVDA | -0.17 |
| SMCI | +0.03 |
| IREN | +0.43 |
| VST | +0.76 |
| TSM | +0.82 |
| CEG | +0.91 |
| CORZ | +1.02 |
| CIFR | +1.08 |
| TLN | +1.10 |
| MU | +1.28 |
| WYFI | +1.30 |
| CBRS | +1.32 |
| AVGO | +1.41 |
| APLD | +1.46 |
| CRWV | +1.48 |
| BE | +1.58 |
| WULF | +1.69 |
| VRT | +2.03 |
