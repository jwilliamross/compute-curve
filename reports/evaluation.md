# Evaluation of the three claims (real data only)

Generated 2026-12-29T04:53:37.998926+00:00. Variants declared project-wide: 66.
No synthetic data is used in this report.

## Bottom line

None of the three claims can be tested on 2026-10-05. GPU1/GPU2 are not listed (CFTC review extended to 2026-11-09), so there are no futures prices. History of the settlement index cannot be stored without a licence. Everything below except the data-availability table is descriptive.

## Data available

| product | own_headline_days | own_panel_days | settlement_index_days | settlement_trade_days | complete_published_months |
|---|---|---|---|---|---|
| GPU1 | 177 | 139 | 0 | 0 | 0 |
| GPU2 | 177 | 139 | 0 | 0 | 0 |

## Descriptive statistics of the price series held

Annualized volatility of log changes (calendar days for daily series, weeks for weekly), with a circular block-bootstrap 95% CI. `share_unchanged` is the share of periods with no change. Silicon Data reports realized volatility through 2026-08-14 of 26.2% (H100) and 30.2% (B200) for its own indices (cited, not computed here).

| series | gpu | first | last | n_obs | last_value | share_unchanged | ann_vol | ann_vol_ci_low | ann_vol_ci_high |
|---|---|---|---|---|---|---|---|---|---|
| own headline | H100 | 2026-07-06 | 2026-12-29 | 177 | 3.990 | 0.557 | 0.544 | 0.417 | 0.670 |
| own headline | B200 | 2026-07-06 | 2026-12-29 | 177 | 7.970 | 0.580 | 0.505 | 0.409 | 0.596 |
| own history panel | H100 | 2026-08-04 | 2026-12-28 | 139 | 3.990 | 0.790 | 0.601 | 0.437 | 0.742 |
| own history panel | B200 | 2026-08-04 | 2026-12-28 | 139 | 9.290 | 0.688 | 0.265 | 0.109 | 0.380 |
| Computable GPU Index (daily close) | H100 | 2026-08-30 | 2026-12-29 | 122 | 3.915 | 0.000 | 0.326 | 0.252 | 0.403 |
| Computable GPU Index (daily close) | B200 | 2026-08-30 | 2026-12-29 | 122 | 8.389 | 0.000 | 0.186 | 0.127 | 0.237 |
| GetDeploying weekly median | H100 | 2025-10-06 | 2026-12-28 | 65 | 4.080 | 0.219 | 0.243 | 0.172 | 0.300 |
| GetDeploying weekly median | B200 | 2025-10-06 | 2026-12-28 | 65 | 8.990 | 0.328 | 0.351 | 0.232 | 0.464 |

Computable GPU Index data: (c) 2026 Computable, CC BY-NC 4.0. GetDeploying data: CC BY 4.0. gpurentalprices.com data: CC BY 4.0.

## Our index versus an independent index (Computable GPU Index)

A construction cross-check, not a tracking error against the settlement index.

- H100: 113 overlapping days. Mean log difference (ours minus CGI) -0.092 [-0.113, -0.069]; RMSE 0.111; correlation of daily changes -0.15.
- B200: 113 overlapping days. Mean log difference (ours minus CGI) +0.027 [+0.010, +0.043]; RMSE 0.052; correlation of daily changes 0.10.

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

- headline, 2026-12-29: H100 USD 3.990, B200 USD 7.970 per GPU-hour; break-even ratio 2.00 (min 1.85, median 2.10, max 2.48 over 177 days). B200 is cheaper per unit of compute at the central ratio; not robust: the break-even ratio lies inside the assumed range.
- history panel, 2026-12-28: H100 USD 3.990, B200 USD 9.290 per GPU-hour; break-even ratio 2.33 (min 2.00, median 2.26, max 2.66 over 139 days). B200 is cheaper per unit of compute at the central ratio; not robust: the break-even ratio lies inside the assumed range.
- Computable GPU Index, 2026-12-29: break-even ratio 2.14. B200 is cheaper per unit of compute at the central ratio; not robust: the break-even ratio lies inside the assumed range.
- GetDeploying weekly median, 2026-12-28: break-even ratio 2.20. B200 is cheaper per unit of compute at the central ratio; not robust: the break-even ratio lies inside the assumed range.

- AR(1) vs random walk, 5-day spread change, 69 forecasts: MSE 0.004053 vs 0.004503; difference -0.000450 [-0.001293, +0.000424].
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
