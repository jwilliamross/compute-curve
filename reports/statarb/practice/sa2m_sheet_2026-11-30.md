# SA2-M practice sheet for the session after 2026-11-30

Practice only: paper-trade by hand or in a simulator, never with real money. The forward test that would allow paper trading is still running (docs/statarb_paper_readiness.md).

How to use it: at the next open, hold these positions (dollar amounts for a USD 10,000 practice account). Hold until the sheet drops the name. XLK is the hedge leg. Write every trade in your journal.

| Symbol | Side | Weight | Practice dollars | Cells long / short (of 12) |
|---|---|---|---|---|
| XLK | LONG | +0.184 | +1,841 | hedge |
| WULF | SHORT | -0.050 | -500 | 0 / 6 |
| SMCI | LONG | +0.050 | +500 | 6 / 0 |
| NBIS | LONG | +0.050 | +500 | 6 / 0 |
| CIFR | SHORT | -0.042 | -417 | 0 / 5 |
| VRT | SHORT | -0.042 | -417 | 0 / 5 |
| TLN | SHORT | -0.033 | -333 | 0 / 4 |
| CBRS | SHORT | -0.025 | -250 | 0 / 3 |
| BE | SHORT | -0.025 | -250 | 0 / 3 |
| CORZ | SHORT | -0.025 | -250 | 0 / 3 |
| IREN | LONG | +0.025 | +250 | 3 / 0 |
| CEG | LONG | +0.017 | +167 | 2 / 0 |
| AMD | LONG | +0.017 | +167 | 2 / 0 |
| VST | SHORT | -0.017 | -167 | 0 / 2 |
| TSM | SHORT | -0.017 | -167 | 0 / 2 |
| CRWV | SHORT | -0.008 | -83 | 0 / 1 |
| WYFI | SHORT | -0.008 | -83 | 0 / 1 |

Gross stock exposure 0.45 of capital; positions are 0.1 of capital per position per cell, averaged over the 12 frozen cells (windows 40/60/90 days; entries 1.0-2.0).

## Today's 60-day s-scores (how stretched each stock is against XLK)

Below -1.25: cheap, a long candidate. Above +1.25: rich, a short candidate.

| Symbol | s-score |
|---|---|
| AMD | -1.47 |
| NBIS | -1.06 |
| SMCI | -0.89 |
| MRVL | -0.59 |
| IREN | -0.09 |
| NVDA | -0.08 |
| TSM | +0.17 |
| VST | +0.42 |
| CEG | +0.45 |
| MU | +0.55 |
| BE | +0.67 |
| WYFI | +0.72 |
| CIFR | +0.80 |
| CRWV | +0.88 |
| APLD | +0.88 |
| CORZ | +0.97 |
| CBRS | +0.98 |
| AVGO | +0.99 |
| TLN | +1.03 |
| WULF | +1.24 |
| VRT | +1.43 |
