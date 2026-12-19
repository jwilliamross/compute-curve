# SA2-M practice sheet for the session after 2026-12-18

Practice only: paper-trade by hand or in a simulator, never with real money. The forward test that would allow paper trading is still running (docs/statarb_paper_readiness.md).

How to use it: at the next open, hold these positions (dollar amounts for a USD 10,000 practice account). Hold until the sheet drops the name. XLK is the hedge leg. Write every trade in your journal.

| Symbol | Side | Weight | Practice dollars | Cells long / short (of 12) |
|---|---|---|---|---|
| XLK | LONG | +0.467 | +4,671 | hedge |
| CBRS | SHORT | -0.092 | -917 | 0 / 11 |
| AVGO | SHORT | -0.067 | -667 | 0 / 8 |
| TSM | LONG | +0.050 | +500 | 6 / 0 |
| WYFI | SHORT | -0.050 | -500 | 0 / 6 |
| CIFR | SHORT | -0.042 | -417 | 0 / 5 |
| NVDA | LONG | +0.042 | +417 | 5 / 0 |
| CRWV | SHORT | -0.042 | -417 | 0 / 5 |
| MU | SHORT | -0.033 | -333 | 0 / 4 |
| VST | SHORT | -0.025 | -250 | 0 / 3 |
| MRVL | SHORT | -0.025 | -250 | 0 / 3 |
| APLD | LONG | +0.025 | +250 | 3 / 0 |
| VRT | LONG | +0.017 | +167 | 3 / 1 |
| WULF | LONG | +0.017 | +167 | 2 / 0 |
| CORZ | LONG | +0.017 | +167 | 2 / 0 |
| TLN | SHORT | -0.017 | -167 | 1 / 3 |
| SMCI | SHORT | -0.008 | -83 | 0 / 1 |
| NBIS | SHORT | -0.008 | -83 | 0 / 1 |

Gross stock exposure 0.58 of capital; positions are 0.1 of capital per position per cell, averaged over the 12 frozen cells (windows 40/60/90 days; entries 1.0-2.0).

## Today's 60-day s-scores (how stretched each stock is against XLK)

Below -1.25: cheap, a long candidate. Above +1.25: rich, a short candidate.

| Symbol | s-score |
|---|---|
| TSM | -1.16 |
| NVDA | -1.11 |
| TLN | -1.03 |
| VST | -0.27 |
| APLD | -0.07 |
| VRT | +0.01 |
| CEG | +0.03 |
| WULF | +0.33 |
| CORZ | +0.35 |
| MRVL | +0.61 |
| BE | +0.65 |
| AMD | +0.65 |
| MU | +0.89 |
| SMCI | +0.97 |
| NBIS | +1.04 |
| AVGO | +1.20 |
| IREN | +1.31 |
| CRWV | +1.48 |
| WYFI | +1.53 |
| CIFR | +1.55 |
| CBRS | +1.95 |
