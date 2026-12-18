# SA2-M practice sheet for the session after 2026-12-17

Practice only: paper-trade by hand or in a simulator, never with real money. The forward test that would allow paper trading is still running (docs/statarb_paper_readiness.md).

How to use it: at the next open, hold these positions (dollar amounts for a USD 10,000 practice account). Hold until the sheet drops the name. XLK is the hedge leg. Write every trade in your journal.

| Symbol | Side | Weight | Practice dollars | Cells long / short (of 12) |
|---|---|---|---|---|
| XLK | LONG | +0.464 | +4,644 | hedge |
| CBRS | SHORT | -0.092 | -917 | 0 / 11 |
| AVGO | SHORT | -0.067 | -667 | 0 / 8 |
| TSM | LONG | +0.050 | +500 | 6 / 0 |
| MU | SHORT | -0.050 | -500 | 0 / 6 |
| WYFI | SHORT | -0.050 | -500 | 0 / 6 |
| CIFR | SHORT | -0.042 | -417 | 0 / 5 |
| NVDA | LONG | +0.042 | +417 | 5 / 0 |
| VST | SHORT | -0.025 | -250 | 0 / 3 |
| MRVL | SHORT | -0.025 | -250 | 0 / 3 |
| APLD | LONG | +0.025 | +250 | 3 / 0 |
| BE | SHORT | -0.025 | -250 | 0 / 3 |
| WULF | LONG | +0.017 | +167 | 2 / 0 |
| CORZ | LONG | +0.017 | +167 | 2 / 0 |
| SMCI | LONG | +0.017 | +167 | 3 / 1 |
| CRWV | SHORT | -0.017 | -167 | 0 / 2 |
| TLN | SHORT | -0.017 | -167 | 1 / 3 |
| NBIS | LONG | +0.008 | +83 | 1 / 0 |
| VRT | SHORT | -0.008 | -83 | 0 / 1 |

Gross stock exposure 0.59 of capital; positions are 0.1 of capital per position per cell, averaged over the 12 frozen cells (windows 40/60/90 days; entries 1.0-2.0).

## Today's 60-day s-scores (how stretched each stock is against XLK)

Below -1.25: cheap, a long candidate. Above +1.25: rich, a short candidate.

| Symbol | s-score |
|---|---|
| TLN | -1.28 |
| NVDA | -1.12 |
| TSM | -0.94 |
| VST | -0.40 |
| APLD | -0.16 |
| CEG | +0.07 |
| CORZ | +0.15 |
| WULF | +0.17 |
| VRT | +0.20 |
| NBIS | +0.38 |
| SMCI | +0.76 |
| AMD | +0.78 |
| MRVL | +0.81 |
| BE | +0.87 |
| IREN | +0.93 |
| CRWV | +1.24 |
| AVGO | +1.53 |
| CIFR | +1.57 |
| WYFI | +1.67 |
| MU | +1.80 |
| CBRS | +2.11 |
