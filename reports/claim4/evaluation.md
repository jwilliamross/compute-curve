# Claim 4 evaluation: does our GPU rental index lead compute-linked equities?

Generated 2026-12-01T12:09:56.843176+00:00. Pre-registration: `docs/claim4_plan.md`. Tests and evaluations declared for claim 4: 114; variant entries project-wide: 66.

Bars: Alpaca market data API, SIP feed, adjusted for splits and dividends. Bars are not stored in the repository (D29); manifest `reports/claim4/data_manifest.json`, SHA-256 `728799bb6585dc86...`. Index: fixed-panel history series built from gpurentalprices.com data (CC BY 4.0, "GPU rental price data by gpurentalprices.com").

This report shows aggregate statistics only. Outcome: category-balanced basket of 21 compute-linked stocks minus XLK, from the open after the signal to the close h sessions later.

## Verdict

- **No signal passed the validation gate. The paper strategy stays in shadow mode.**
- Family P (primary lead-lag): 0 of 18 tests pass after Holm and the permutation check.
- Family E (event study): 0 of 6 pass; events per GPU and horizon range from 1 to 9 (minimum for inference: 10).
- Family W (walk-forward): 0 of 18 pass; at most 51 out-of-sample forecasts (minimum: 120).
- Family S (bucket baskets, secondary): 1 of 54 pass at a false discovery rate of 10%.

## Sample and power

| horizon (sessions) | windows | first | last | MDE |rho|, alpha 0.05 | MDE |rho|, Holm first step |
|---|---|---|---|---|---|
| 1 | 71 | 2026-08-20 | 2026-11-30 | 0.33 | 0.43 |
| 5 | 67 | 2026-08-20 | 2026-11-23 | 0.34 | 0.45 |
| 20 | 52 | 2026-08-20 | 2026-11-02 | 0.38 | 0.50 |

MDE: smallest correlation detectable with 80% power (Fisher z). Windows overlap for h > 1, so the effective sample is smaller still. Realistic predictive correlations for daily returns are 0.1 or less; detecting 0.1 after Holm needs about 1,463 sessions.

## Family P: lead-lag, basket minus benchmark (primary)

Slope: excess return in % for a signal change of 0.01. rho: Pearson correlation with a 95% block-bootstrap interval. p HAC: Newey-West t-test; p Holm: adjusted over the 18 tests; p perm: circular-shift permutation.

| signal | h | n | non-zero | slope | rho | rho 95% CI | p HAC | p adj | p perm | passes | note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 71 | 33 | -0.005 | -0.004 | [-0.27, 0.18] | 0.970 | 1.000 | 0.958 | False |  |
| level_h100 | 5 | 67 | 30 | 0.147 | 0.045 | [-0.18, 0.21] | 0.525 | 1.000 | 0.678 | False |  |
| level_h100 | 20 | 52 | 20 | n/a | -0.139 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| level_b200 | 1 | 71 | 26 | -0.399 | -0.295 | [-0.48, -0.13] | 0.011 | 0.205 | 0.014 | False |  |
| level_b200 | 5 | 67 | 26 | -0.309 | -0.099 | [-0.26, 0.07] | 0.197 | 1.000 | 0.356 | False |  |
| level_b200 | 20 | 52 | 23 | n/a | -0.247 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| disp_h100 | 1 | 71 | 54 | 0.045 | 0.053 | [-0.13, 0.26] | 0.615 | 1.000 | 0.648 | False |  |
| disp_h100 | 5 | 67 | 52 | -0.219 | -0.110 | [-0.36, 0.12] | 0.273 | 1.000 | 0.153 | False |  |
| disp_h100 | 20 | 52 | 44 | n/a | -0.072 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| disp_b200 | 1 | 71 | 15 | 0.147 | 0.234 | [-0.06, 0.43] | 0.013 | 0.223 | 0.085 | False |  |
| disp_b200 | 5 | 67 | 15 | 0.103 | 0.071 | [-0.18, 0.23] | 0.399 | 1.000 | 0.525 | False |  |
| disp_b200 | 20 | 52 | 11 | n/a | 0.204 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| avail_h100 | 1 | 71 | 21 | -0.004 | -0.049 | [-0.25, 0.20] | 0.700 | 1.000 | 0.676 | False |  |
| avail_h100 | 5 | 67 | 21 | -0.008 | -0.044 | [-0.19, 0.09] | 0.405 | 1.000 | 0.390 | False |  |
| avail_h100 | 20 | 52 | 15 | n/a | -0.018 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| avail_b200 | 1 | 71 | 16 | -0.003 | -0.044 | [-0.25, 0.20] | 0.735 | 1.000 | 0.704 | False |  |
| avail_b200 | 5 | 67 | 16 | -0.008 | -0.046 | [-0.19, 0.09] | 0.367 | 1.000 | 0.508 | False |  |
| avail_b200 | 20 | 52 | 13 | n/a | -0.026 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |

## Family E: event study on index moves of 2% or more

| GPU | h | events | mean signed CAR % | 95% CI % | p sign-flip | p Holm | passes | note |
|---|---|---|---|---|---|---|---|---|
| H100 | 1 | 9 | -0.426 | n/a | 0.672 | 1.000 | False | insufficient events (9 < 10); descriptive only |
| H100 | 5 | 5 | 2.801 | n/a | 0.375 | 1.000 | False | insufficient events (5 < 10); descriptive only |
| H100 | 20 | 1 | 2.018 | n/a | 1.000 | 1.000 | False | insufficient events (1 < 10); descriptive only |
| B200 | 1 | 5 | -2.780 | n/a | 0.062 | 0.375 | False | insufficient events (5 < 10); descriptive only |
| B200 | 5 | 5 | -4.061 | n/a | 0.062 | 0.375 | False | insufficient events (5 < 10); descriptive only |
| B200 | 20 | 2 | -7.052 | n/a | 1.000 | 1.000 | False | insufficient events (2 < 10); descriptive only |

## Family W: walk-forward forecasts against naive baselines

Baselines: B0 zero excess return; B1 expanding mean. R2 OS: out-of-sample R-squared of the model relative to each baseline. CW p: Clark-West one-sided p-value; Holm over the 18 models uses the larger of the two.

| signal | h | OOS | R2 OS vs B0 | R2 OS vs B1 | CW p B0 | CW p B1 | hit rate | p Holm | passes | note |
|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 51 | -0.140 | -0.141 | 0.656 | 0.785 | 0.529 | 1.000 | False | 51 out-of-sample forecasts < 120 required |
| level_h100 | 5 | 43 | 0.128 | -0.061 | 0.020 | 0.434 | 0.814 | 1.000 | False | 43 out-of-sample forecasts < 120 required |
| level_h100 | 20 | 13 | 0.873 | 0.034 | n/a | n/a | 1.000 | n/a | False | 13 out-of-sample forecasts < 120 required |
| level_b200 | 1 | 51 | -0.093 | -0.095 | 0.039 | 0.035 | 0.569 | 0.698 | False | 51 out-of-sample forecasts < 120 required |
| level_b200 | 5 | 43 | 0.187 | 0.011 | 0.001 | 0.107 | 0.814 | 1.000 | False | 43 out-of-sample forecasts < 120 required |
| level_b200 | 20 | 13 | 0.885 | 0.125 | n/a | n/a | 1.000 | n/a | False | 13 out-of-sample forecasts < 120 required |
| disp_h100 | 1 | 51 | -0.015 | -0.017 | 0.579 | 0.900 | 0.529 | 1.000 | False | 51 out-of-sample forecasts < 120 required |
| disp_h100 | 5 | 43 | 0.158 | -0.024 | 0.013 | 0.868 | 0.744 | 1.000 | False | 43 out-of-sample forecasts < 120 required |
| disp_h100 | 20 | 13 | 0.840 | -0.212 | n/a | n/a | 1.000 | n/a | False | 13 out-of-sample forecasts < 120 required |
| disp_b200 | 1 | 51 | -0.014 | -0.015 | 0.146 | 0.158 | 0.549 | 1.000 | False | 51 out-of-sample forecasts < 120 required |
| disp_b200 | 5 | 43 | 0.167 | -0.013 | 0.004 | 0.418 | 0.767 | 1.000 | False | 43 out-of-sample forecasts < 120 required |
| disp_b200 | 20 | 13 | 0.875 | 0.052 | n/a | n/a | 1.000 | n/a | False | 13 out-of-sample forecasts < 120 required |
| avail_h100 | 1 | 51 | -0.794 | -0.796 | 0.319 | 0.425 | 0.529 | 1.000 | False | 51 out-of-sample forecasts < 120 required |
| avail_h100 | 5 | 43 | -21.860 | -26.808 | 0.482 | 0.630 | 0.721 | 1.000 | False | 43 out-of-sample forecasts < 120 required |
| avail_h100 | 20 | 13 | -47.825 | -369.622 | n/a | n/a | 0.615 | n/a | False | 13 out-of-sample forecasts < 120 required |
| avail_b200 | 1 | 51 | -0.100 | -0.101 | 0.733 | 0.838 | 0.529 | 1.000 | False | 51 out-of-sample forecasts < 120 required |
| avail_b200 | 5 | 43 | 0.186 | 0.010 | 0.006 | 0.131 | 0.744 | 1.000 | False | 43 out-of-sample forecasts < 120 required |
| avail_b200 | 20 | 13 | 0.601 | -2.028 | n/a | n/a | 1.000 | n/a | False | 13 out-of-sample forecasts < 120 required |

## Gate G3: long-short strategy on the walk-forward forecasts, net of costs

Trades only when the forecast exceeds the round-trip cost. Mean net return per window in %, by cost multiple. Costs are assumptions (docs/claim4_plan.md section 7): 15 bps per side for stocks, 3 bps for XLK, 1 bp fees on sells, borrow 5.0% a year on short stocks and 0.5% on the short benchmark.

| signal | h | windows | trades | Sharpe | 95% CI | passes | 0x | 0.5x | 1x | 2x | 4x |
|---|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 51 | 10 | -2.000 | [-5.70, 2.00] | False | -0.056 | -0.095 | -0.133 | -0.211 | -0.367 |
| level_h100 | 5 | 43 | 36 | 3.844 | [0.51, 8.36] | True | 3.020 | 2.819 | 2.618 | 2.217 | 1.415 |
| level_h100 | 20 | 13 | 13 | 8.619 | n/a | False | 8.734 | 8.345 | 7.957 | 7.180 | 5.626 |
| level_b200 | 1 | 51 | 8 | 2.412 | [-2.35, 6.13] | False | 0.178 | 0.147 | 0.116 | 0.053 | -0.072 |
| level_b200 | 5 | 43 | 37 | 4.241 | [0.77, 9.33] | True | 3.308 | 3.102 | 2.896 | 2.483 | 1.659 |
| level_b200 | 20 | 13 | 13 | 8.619 | n/a | False | 8.734 | 8.345 | 7.957 | 7.180 | 5.626 |
| disp_h100 | 1 | 51 | 1 | -2.223 | [-3.93, 0.00] | False | -0.050 | -0.054 | -0.058 | -0.066 | -0.082 |
| disp_h100 | 5 | 43 | 37 | 3.452 | [0.21, 8.23] | True | 2.909 | 2.705 | 2.501 | 2.093 | 1.277 |
| disp_h100 | 20 | 13 | 13 | 8.619 | n/a | False | 8.734 | 8.345 | 7.957 | 7.180 | 5.626 |
| disp_b200 | 1 | 51 | 8 | -0.396 | [-4.13, 3.67] | False | 0.040 | 0.009 | -0.022 | -0.084 | -0.208 |
| disp_b200 | 5 | 43 | 36 | 4.129 | [0.70, 9.14] | True | 3.231 | 3.031 | 2.830 | 2.429 | 1.627 |
| disp_b200 | 20 | 13 | 13 | 8.619 | n/a | False | 8.734 | 8.345 | 7.957 | 7.180 | 5.626 |
| avail_h100 | 1 | 51 | 10 | -2.540 | [-4.89, -0.01] | False | -0.121 | -0.160 | -0.199 | -0.276 | -0.431 |
| avail_h100 | 5 | 43 | 37 | 2.821 | [0.17, 6.24] | True | 2.519 | 2.315 | 2.110 | 1.702 | 0.886 |
| avail_h100 | 20 | 13 | 13 | 0.751 | n/a | False | 2.569 | 2.250 | 1.930 | 1.290 | 0.011 |
| avail_b200 | 1 | 51 | 9 | -2.885 | [-5.28, -0.40] | False | -0.153 | -0.188 | -0.223 | -0.292 | -0.431 |
| avail_b200 | 5 | 43 | 37 | 3.696 | [0.57, 8.13] | True | 3.029 | 2.824 | 2.618 | 2.208 | 1.388 |
| avail_b200 | 20 | 13 | 13 | 8.619 | n/a | False | 8.734 | 8.345 | 7.957 | 7.180 | 5.626 |

## Gate

| pair | G1 | G2 | G3 | G4 | validated |
|---|---|---|---|---|---|
| level_h100|h1 | False | False | False | False | False |
| level_h100|h5 | False | False | True | False | False |
| level_h100|h20 | False | False | False | False | False |
| level_b200|h1 | False | False | False | False | False |
| level_b200|h5 | False | False | True | False | False |
| level_b200|h20 | False | False | False | False | False |
| disp_h100|h1 | False | False | False | False | False |
| disp_h100|h5 | False | False | True | False | False |
| disp_h100|h20 | False | False | False | False | False |
| disp_b200|h1 | False | False | False | False | False |
| disp_b200|h5 | False | False | True | False | False |
| disp_b200|h20 | False | False | False | False | False |
| avail_h100|h1 | False | False | False | False | False |
| avail_h100|h5 | False | False | True | False | False |
| avail_h100|h20 | False | False | False | False | False |
| avail_b200|h1 | False | False | False | False | False |
| avail_b200|h5 | False | False | True | False | False |
| avail_b200|h20 | False | False | False | False | False |

## Family S: bucket baskets (secondary; cannot open the gate)

p adj: Benjamini-Hochberg over the 54 tests.

| target | signal | h | n | non-zero | slope | rho | rho 95% CI | p HAC | p adj | p perm | passes | note |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| neocloud | level_h100 | 1 | 71 | 33 | 0.059 | 0.026 | [-0.27, 0.25] | 0.812 | 1.000 | 0.831 | False |  |
| neocloud | level_h100 | 5 | 67 | 30 | 0.069 | 0.014 | [-0.23, 0.18] | 0.873 | 1.000 | 0.949 | False |  |
| neocloud | level_h100 | 20 | 52 | 20 | n/a | -0.186 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| neocloud | level_b200 | 1 | 71 | 26 | -0.669 | -0.302 | [-0.45, -0.17] | 0.001 | 0.046 | 0.028 | True |  |
| neocloud | level_b200 | 5 | 67 | 26 | -0.725 | -0.154 | [-0.29, 0.03] | 0.046 | 0.625 | 0.169 | False |  |
| neocloud | level_b200 | 20 | 52 | 23 | n/a | -0.273 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| neocloud | disp_h100 | 1 | 71 | 54 | 0.022 | 0.016 | [-0.16, 0.20] | 0.871 | 1.000 | 0.845 | False |  |
| neocloud | disp_h100 | 5 | 67 | 52 | -0.407 | -0.135 | [-0.39, 0.10] | 0.183 | 1.000 | 0.085 | False |  |
| neocloud | disp_h100 | 20 | 52 | 44 | n/a | -0.089 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| neocloud | disp_b200 | 1 | 71 | 15 | 0.246 | 0.239 | [-0.05, 0.42] | 0.002 | 0.049 | 0.099 | False |  |
| neocloud | disp_b200 | 5 | 67 | 15 | 0.267 | 0.122 | [-0.14, 0.27] | 0.094 | 0.807 | 0.203 | False |  |
| neocloud | disp_b200 | 20 | 52 | 11 | n/a | 0.226 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| neocloud | avail_h100 | 1 | 71 | 21 | -0.011 | -0.086 | [-0.29, 0.15] | 0.498 | 1.000 | 0.479 | False |  |
| neocloud | avail_h100 | 5 | 67 | 21 | -0.009 | -0.034 | [-0.17, 0.11] | 0.528 | 1.000 | 0.644 | False |  |
| neocloud | avail_h100 | 20 | 52 | 15 | n/a | -0.030 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| neocloud | avail_b200 | 1 | 71 | 16 | -0.010 | -0.083 | [-0.29, 0.16] | 0.520 | 1.000 | 0.479 | False |  |
| neocloud | avail_b200 | 5 | 67 | 16 | -0.010 | -0.038 | [-0.18, 0.10] | 0.467 | 1.000 | 0.627 | False |  |
| neocloud | avail_b200 | 20 | 52 | 13 | n/a | -0.039 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| gpu_semis | level_h100 | 1 | 71 | 33 | -0.023 | -0.029 | [-0.30, 0.14] | 0.785 | 1.000 | 0.887 | False |  |
| gpu_semis | level_h100 | 5 | 67 | 30 | 0.143 | 0.062 | [-0.20, 0.24] | 0.465 | 1.000 | 0.593 | False |  |
| gpu_semis | level_h100 | 20 | 52 | 20 | n/a | -0.142 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| gpu_semis | level_b200 | 1 | 71 | 26 | -0.174 | -0.216 | [-0.52, 0.03] | 0.194 | 1.000 | 0.099 | False |  |
| gpu_semis | level_b200 | 5 | 67 | 26 | -0.203 | -0.092 | [-0.25, 0.07] | 0.201 | 1.000 | 0.542 | False |  |
| gpu_semis | level_b200 | 20 | 52 | 23 | n/a | -0.273 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| gpu_semis | disp_h100 | 1 | 71 | 54 | 0.028 | 0.055 | [-0.16, 0.32] | 0.658 | 1.000 | 0.592 | False |  |
| gpu_semis | disp_h100 | 5 | 67 | 52 | -0.135 | -0.096 | [-0.34, 0.11] | 0.304 | 1.000 | 0.186 | False |  |
| gpu_semis | disp_h100 | 20 | 52 | 44 | n/a | -0.061 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| gpu_semis | disp_b200 | 1 | 71 | 15 | 0.091 | 0.242 | [-0.10, 0.52] | 0.105 | 0.807 | 0.070 | False |  |
| gpu_semis | disp_b200 | 5 | 67 | 15 | 0.071 | 0.069 | [-0.23, 0.25] | 0.482 | 1.000 | 0.627 | False |  |
| gpu_semis | disp_b200 | 20 | 52 | 11 | n/a | 0.236 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| gpu_semis | avail_h100 | 1 | 71 | 21 | -0.001 | -0.016 | [-0.24, 0.27] | 0.905 | 1.000 | 0.901 | False |  |
| gpu_semis | avail_h100 | 5 | 67 | 21 | -0.007 | -0.053 | [-0.16, 0.06] | 0.261 | 1.000 | 0.339 | False |  |
| gpu_semis | avail_h100 | 20 | 52 | 15 | n/a | -0.017 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| gpu_semis | avail_b200 | 1 | 71 | 16 | -0.000 | -0.004 | [-0.23, 0.28] | 0.980 | 1.000 | 0.972 | False |  |
| gpu_semis | avail_b200 | 5 | 67 | 16 | -0.007 | -0.059 | [-0.17, 0.06] | 0.214 | 1.000 | 0.373 | False |  |
| gpu_semis | avail_b200 | 20 | 52 | 13 | n/a | -0.028 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| power_capacity | level_h100 | 1 | 71 | 33 | -0.052 | -0.037 | [-0.19, 0.07] | 0.601 | 1.000 | 0.761 | False |  |
| power_capacity | level_h100 | 5 | 67 | 30 | 0.230 | 0.072 | [-0.08, 0.24] | 0.273 | 1.000 | 0.508 | False |  |
| power_capacity | level_h100 | 20 | 52 | 20 | n/a | 0.033 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| power_capacity | level_b200 | 1 | 71 | 26 | -0.355 | -0.256 | [-0.40, -0.09] | 0.020 | 0.353 | 0.056 | False |  |
| power_capacity | level_b200 | 5 | 67 | 26 | 0.000 | 0.000 | [-0.22, 0.16] | 0.999 | 1.000 | 1.000 | False |  |
| power_capacity | level_b200 | 20 | 52 | 23 | n/a | -0.040 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| power_capacity | disp_h100 | 1 | 71 | 54 | 0.086 | 0.098 | [-0.09, 0.30] | 0.357 | 1.000 | 0.338 | False |  |
| power_capacity | disp_h100 | 5 | 67 | 52 | -0.116 | -0.059 | [-0.31, 0.17] | 0.579 | 1.000 | 0.542 | False |  |
| power_capacity | disp_h100 | 20 | 52 | 44 | n/a | -0.014 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| power_capacity | disp_b200 | 1 | 71 | 15 | 0.104 | 0.162 | [-0.08, 0.31] | 0.062 | 0.670 | 0.239 | False |  |
| power_capacity | disp_b200 | 5 | 67 | 15 | -0.028 | -0.020 | [-0.21, 0.15] | 0.817 | 1.000 | 0.864 | False |  |
| power_capacity | disp_b200 | 20 | 52 | 11 | n/a | 0.016 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| power_capacity | avail_h100 | 1 | 71 | 21 | 0.000 | 0.003 | [-0.17, 0.21] | 0.975 | 1.000 | 0.972 | False |  |
| power_capacity | avail_h100 | 5 | 67 | 21 | -0.007 | -0.043 | [-0.20, 0.14] | 0.502 | 1.000 | 0.475 | False |  |
| power_capacity | avail_h100 | 20 | 52 | 15 | n/a | 0.016 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| power_capacity | avail_b200 | 1 | 71 | 16 | 0.001 | 0.007 | [-0.16, 0.22] | 0.951 | 1.000 | 0.944 | False |  |
| power_capacity | avail_b200 | 5 | 67 | 16 | -0.007 | -0.041 | [-0.20, 0.14] | 0.541 | 1.000 | 0.492 | False |  |
| power_capacity | avail_b200 | 20 | 52 | 13 | n/a | 0.016 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |

## Diagnostic: cross-correlogram (descriptive, not a test)

corr(signal at session t, basket excess return of session t+k). k < 0: returns realized before the signal was known; k = 0 is the predictive test.

| k | level_b200 | level_h100 |
|---|---|---|
| -5 | 0.03 [-0.12, 0.19] | -0.08 [-0.25, 0.19] |
| -4 | -0.01 [-0.11, 0.10] | -0.31 [-0.45, -0.15] |
| -3 | -0.11 [-0.23, 0.03] | 0.01 [-0.17, 0.26] |
| -2 | -0.22 [-0.40, -0.03] | -0.18 [-0.35, 0.02] |
| -1 | 0.04 [-0.28, 0.32] | -0.18 [-0.33, 0.03] |
| 0 | -0.30 [-0.48, -0.13] | -0.00 [-0.27, 0.18] |
| 1 | -0.08 [-0.31, 0.16] | 0.00 [-0.27, 0.26] |
| 2 | 0.10 [-0.06, 0.24] | 0.11 [-0.06, 0.35] |
| 3 | 0.01 [-0.20, 0.25] | 0.04 [-0.22, 0.22] |
| 4 | 0.05 [-0.09, 0.26] | 0.28 [-0.11, 0.47] |
| 5 | -0.03 [-0.15, 0.13] | 0.01 [-0.35, 0.22] |

