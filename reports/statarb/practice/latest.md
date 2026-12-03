# SA2-M practice sheet for the session after 2026-12-02

Practice only: paper-trade by hand or in a simulator, never with real money. The forward test that would allow paper trading is still running (docs/statarb_paper_readiness.md).

How to use it: at the next open, hold these positions (dollar amounts for a USD 10,000 practice account). Hold until the sheet drops the name. XLK is the hedge leg. Write every trade in your journal.

| Symbol | Side | Weight | Practice dollars | Cells long / short (of 12) |
|---|---|---|---|---|
| XLK | LONG | +1.038 | +10,378 | hedge |
| WULF | SHORT | -0.067 | -667 | 0 / 8 |
| VRT | SHORT | -0.067 | -667 | 0 / 8 |
| BE | SHORT | -0.058 | -583 | 0 / 7 |
| WYFI | SHORT | -0.058 | -583 | 0 / 7 |
| CBRS | SHORT | -0.050 | -500 | 0 / 6 |
| CRWV | SHORT | -0.050 | -500 | 0 / 6 |
| APLD | SHORT | -0.050 | -500 | 0 / 6 |
| CIFR | SHORT | -0.042 | -417 | 0 / 5 |
| AVGO | SHORT | -0.042 | -417 | 0 / 5 |
| TLN | SHORT | -0.025 | -250 | 0 / 3 |
| CORZ | SHORT | -0.025 | -250 | 0 / 3 |
| NBIS | LONG | +0.025 | +250 | 3 / 0 |
| VST | SHORT | -0.025 | -250 | 0 / 3 |
| IREN | SHORT | -0.017 | -167 | 0 / 2 |
| AMD | LONG | +0.017 | +167 | 2 / 0 |
| TSM | SHORT | -0.017 | -167 | 0 / 2 |
| SMCI | LONG | +0.008 | +83 | 3 / 2 |
| MU | SHORT | -0.008 | -83 | 0 / 1 |

Gross stock exposure 0.65 of capital; positions are 0.1 of capital per position per cell, averaged over the 12 frozen cells (windows 40/60/90 days; entries 1.0-2.0).

## Today's 60-day s-scores (how stretched each stock is against XLK)

Below -1.25: cheap, a long candidate. Above +1.25: rich, a short candidate.

| Symbol | s-score |
|---|---|
| AMD | -0.56 |
| NVDA | -0.50 |
| MRVL | -0.16 |
| SMCI | +0.35 |
| NBIS | +0.68 |
| TSM | +0.88 |
| CIFR | +1.06 |
| IREN | +1.11 |
| MU | +1.14 |
| CORZ | +1.18 |
| TLN | +1.20 |
| VST | +1.21 |
| CEG | +1.24 |
| CBRS | +1.32 |
| AVGO | +1.39 |
| VRT | +1.47 |
| WULF | +1.54 |
| WYFI | +1.67 |
| BE | +1.86 |
| APLD | +1.91 |
| CRWV | +1.92 |
