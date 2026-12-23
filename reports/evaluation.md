# Evaluation of the three claims (real data only)

Generated 2026-12-23T03:37:18.479946+00:00. Variants declared project-wide: 66.
No synthetic data is used in this report.

## Bottom line

None of the three claims can be tested on 2026-10-05. GPU1/GPU2 are not listed (CFTC review extended to 2026-11-09), so there are no futures prices. History of the settlement index cannot be stored without a licence. Everything below except the data-availability table is descriptive.

## Data available

| product | own_headline_days | own_panel_days | settlement_index_days | settlement_trade_days | complete_published_months |
|---|---|---|---|---|---|
| GPU1 | 171 | 133 | 0 | 0 | 0 |
| GPU2 | 171 | 133 | 0 | 0 | 0 |

## Descriptive statistics of the price series held

Annualized volatility of log changes (calendar days for daily series, weeks for weekly), with a circular block-bootstrap 95% CI. `share_unchanged` is the share of periods with no change. Silicon Data reports realized volatility through 2026-08-14 of 26.2% (H100) and 30.2% (B200) for its own indices (cited, not computed here).

| series | gpu | first | last | n_obs | last_value | share_unchanged | ann_vol | ann_vol_ci_low | ann_vol_ci_high |
|---|---|---|---|---|---|---|---|---|---|
| own headline | H100 | 2026-07-06 | 2026-12-23 | 171 | 3.990 | 0.571 | 0.537 | 0.409 | 0.657 |
| own headline | B200 | 2026-07-06 | 2026-12-23 | 171 | 8.240 | 0.571 | 0.516 | 0.415 | 0.610 |
| own history panel | H100 | 2026-08-04 | 2026-12-22 | 133 | 3.490 | 0.795 | 0.591 | 0.412 | 0.742 |
| own history panel | B200 | 2026-08-04 | 2026-12-22 | 133 | 8.895 | 0.682 | 0.261 | 0.086 | 0.381 |
| Computable GPU Index (daily close) | H100 | 2026-08-30 | 2026-12-23 | 116 | 3.935 | 0.000 | 0.334 | 0.260 | 0.414 |
| Computable GPU Index (daily close) | B200 | 2026-08-30 | 2026-12-23 | 116 | 8.604 | 0.000 | 0.187 | 0.127 | 0.240 |
| GetDeploying weekly median | H100 | 2025-10-06 | 2026-12-21 | 64 | 4.218 | 0.206 | 0.246 | 0.178 | 0.304 |
| GetDeploying weekly median | B200 | 2025-10-06 | 2026-12-21 | 64 | 8.627 | 0.317 | 0.353 | 0.231 | 0.462 |

Computable GPU Index data: (c) 2026 Computable, CC BY-NC 4.0. GetDeploying data: CC BY 4.0. gpurentalprices.com data: CC BY 4.0.

## Our index versus an independent index (Computable GPU Index)

A construction cross-check, not a tracking error against the settlement index.

- H100: 107 overlapping days. Mean log difference (ours minus CGI) -0.097 [-0.117, -0.075]; RMSE 0.114; correlation of daily changes -0.15.
- B200: 107 overlapping days. Mean log difference (ours minus CGI) +0.023 [+0.006, +0.040]; RMSE 0.049; correlation of daily changes 0.13.

## Our index versus the settlement index

- GPU1 (H100): insufficient overlap (0 days with both our index and the published index; need 20). No tracking error reported.
- GPU2 (B200): insufficient overlap (0 days with both our index and the published index; need 20). No tracking error reported.

## Claim 1: nowcast edge

- GPU1: insufficient data. 0 complete months of published index history with our index alongside; the pre-registered minimum is 6.
- GPU2: insufficient data. 0 complete months of published index history with our index alongside; the pre-registered minimum is 6.

## Claim 2: model edge (term structure)

- GPU1: spot-only fit skipped: 0 published index days, minimum 180.
- GPU1: model-versus-market test needs futures settlements and realized final settlements. Available: 0 settlement days, minimum 180. Not testable yet.
- GPU2: spot-only fit skipped: 0 published index days, minimum 180.
- GPU2: model-versus-market test needs futures settlements and realized final settlements. Available: 0 settlement days, minimum 180. Not testable yet.

## Claim 3: survivability after costs

Backtests on real futures history require CME settlements; see `reports/backtest_real.md`.

### Relative value (descriptive)

Assumed B200/H100 throughput ratio 2.5 (range 1.8-3.0; docs/relative_value.md).

- headline, 2026-12-23: H100 USD 3.990, B200 USD 8.240 per GPU-hour; break-even ratio 2.07 (min 1.85, median 2.10, max 2.48 over 171 days). B200 is cheaper per unit of compute at the central ratio; not robust: the break-even ratio lies inside the assumed range.
- history panel, 2026-12-22: H100 USD 3.490, B200 USD 8.895 per GPU-hour; break-even ratio 2.55 (min 2.00, median 2.24, max 2.66 over 133 days). B200 is dearer per unit of compute at the central ratio; not robust: the break-even ratio lies inside the assumed range.
- Computable GPU Index, 2026-12-23: break-even ratio 2.19. B200 is cheaper per unit of compute at the central ratio; not robust: the break-even ratio lies inside the assumed range.
- GetDeploying weekly median, 2026-12-21: break-even ratio 2.05. B200 is cheaper per unit of compute at the central ratio; not robust: the break-even ratio lies inside the assumed range.

- AR(1) vs random walk, 5-day spread change, 63 forecasts: MSE 0.004220 vs 0.004401; difference -0.000180 [-0.001014, +0.000687].
- This tests the spot spread. A tradable test needs futures settlements.

## Cost assumptions

| Assumption | Value | Status |
|---|---|---|
| Half-spread | 5.0 ticks per side | assumption |
| Slippage | 2.0 ticks per side | assumption |
| Broker + clearing | USD 2.50 per contract per side | assumption |
| GPU1 exchange fee | USD 5.50 per contract per side (non-member Globex) | verified (CFTC filing) |
| GPU1 cash-settlement fee | USD 1.35 per contract | verified (CFTC filing) |
| GPU1 tick | USD 0.01/GPU-h = USD 7.30/contract | verified (CFTC filing) |
| GPU1 contract size | 730 GPU-hours | verified (CFTC filing) |
| GPU1 initial margin | USD 400 per contract | assumption |
| GPU1 listing status | not listed: CFTC 40.3 review extended to 2026-11-09 | as of 2026-10-05 |
| GPU2 exchange fee | USD 5.50 per contract per side (non-member Globex) | verified (CFTC filing) |
| GPU2 cash-settlement fee | USD 1.35 per contract | verified (CFTC filing) |
| GPU2 tick | USD 0.01/GPU-h = USD 7.30/contract | verified (CFTC filing) |
| GPU2 contract size | 730 GPU-hours | verified (CFTC filing) |
| GPU2 initial margin | USD 900 per contract | assumption |
| GPU2 listing status | not listed: CFTC 40.3 review extended to 2026-11-09 | as of 2026-10-05 |

## Validation status used by the paper account

- nowcast: not validated (shadow mode)
- relative_value: not validated (shadow mode)
