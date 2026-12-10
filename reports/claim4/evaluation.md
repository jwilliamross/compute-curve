# Claim 4 evaluation: does our GPU rental index lead compute-linked equities?

Generated 2026-12-10T11:32:52.556464+00:00. Pre-registration: `docs/claim4_plan.md`. Tests and evaluations declared for claim 4: 114; variant entries project-wide: 66.

Bars: Alpaca market data API, SIP feed, adjusted for splits and dividends. Bars are not stored in the repository (D29); manifest `reports/claim4/data_manifest.json`, SHA-256 `59106082c7fd9d3a...`. Index: fixed-panel history series built from gpurentalprices.com data (CC BY 4.0, "GPU rental price data by gpurentalprices.com").

This report shows aggregate statistics only. Outcome: category-balanced basket of 21 compute-linked stocks minus XLK, from the open after the signal to the close h sessions later.

## Verdict

- **No signal passed the validation gate. The paper strategy stays in shadow mode.**
- Family P (primary lead-lag): 0 of 18 tests pass after Holm and the permutation check.
- Family E (event study): 0 of 6 pass; events per GPU and horizon range from 2 to 10 (minimum for inference: 10).
- Family W (walk-forward): 0 of 18 pass; at most 58 out-of-sample forecasts (minimum: 120).
- Family S (bucket baskets, secondary): 1 of 54 pass at a false discovery rate of 10%.

## Sample and power

| horizon (sessions) | windows | first | last | MDE |rho|, alpha 0.05 | MDE |rho|, Holm first step |
|---|---|---|---|---|---|
| 1 | 78 | 2026-08-20 | 2026-12-09 | 0.31 | 0.42 |
| 5 | 74 | 2026-08-20 | 2026-12-03 | 0.32 | 0.43 |
| 20 | 59 | 2026-08-20 | 2026-11-11 | 0.36 | 0.47 |

MDE: smallest correlation detectable with 80% power (Fisher z). Windows overlap for h > 1, so the effective sample is smaller still. Realistic predictive correlations for daily returns are 0.1 or less; detecting 0.1 after Holm needs about 1,463 sessions.

## Family P: lead-lag, basket minus benchmark (primary)

Slope: excess return in % for a signal change of 0.01. rho: Pearson correlation with a 95% block-bootstrap interval. p HAC: Newey-West t-test; p Holm: adjusted over the 18 tests; p perm: circular-shift permutation.

| signal | h | n | non-zero | slope | rho | rho 95% CI | p HAC | p adj | p perm | passes | note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 78 | 37 | -0.026 | -0.018 | [-0.26, 0.15] | 0.854 | 1.000 | 0.897 | False |  |
| level_h100 | 5 | 74 | 35 | 0.435 | 0.112 | [-0.10, 0.26] | 0.138 | 1.000 | 0.364 | False |  |
| level_h100 | 20 | 59 | 25 | n/a | 0.049 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| level_b200 | 1 | 78 | 28 | -0.416 | -0.299 | [-0.45, -0.15] | 0.005 | 0.085 | 0.013 | False |  |
| level_b200 | 5 | 74 | 27 | -0.352 | -0.093 | [-0.21, 0.04] | 0.096 | 1.000 | 0.561 | False |  |
| level_b200 | 20 | 59 | 24 | n/a | -0.116 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| disp_h100 | 1 | 78 | 56 | -0.019 | -0.024 | [-0.22, 0.23] | 0.843 | 1.000 | 0.846 | False |  |
| disp_h100 | 5 | 74 | 56 | -0.162 | -0.076 | [-0.29, 0.08] | 0.342 | 1.000 | 0.212 | False |  |
| disp_h100 | 20 | 59 | 47 | n/a | -0.147 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| disp_b200 | 1 | 78 | 18 | 0.110 | 0.172 | [-0.13, 0.38] | 0.114 | 1.000 | 0.167 | False |  |
| disp_b200 | 5 | 74 | 17 | 0.106 | 0.060 | [-0.12, 0.18] | 0.300 | 1.000 | 0.636 | False |  |
| disp_b200 | 20 | 59 | 13 | n/a | 0.072 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| avail_h100 | 1 | 78 | 26 | -0.007 | -0.095 | [-0.32, 0.15] | 0.474 | 1.000 | 0.321 | False |  |
| avail_h100 | 5 | 74 | 24 | -0.021 | -0.110 | [-0.24, 0.06] | 0.172 | 1.000 | 0.136 | False |  |
| avail_h100 | 20 | 59 | 17 | n/a | -0.060 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| avail_b200 | 1 | 78 | 21 | -0.007 | -0.096 | [-0.32, 0.15] | 0.470 | 1.000 | 0.269 | False |  |
| avail_b200 | 5 | 74 | 19 | -0.021 | -0.110 | [-0.25, 0.06] | 0.166 | 1.000 | 0.121 | False |  |
| avail_b200 | 20 | 59 | 14 | n/a | -0.081 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |

## Family E: event study on index moves of 2% or more

| GPU | h | events | mean signed CAR % | 95% CI % | p sign-flip | p Holm | passes | note |
|---|---|---|---|---|---|---|---|---|
| H100 | 1 | 10 | -0.621 | [-2.15, 1.13] | 0.498 | 1.000 | False |  |
| H100 | 5 | 6 | 3.193 | n/a | 0.188 | 0.938 | False | insufficient events (6 < 10); descriptive only |
| H100 | 20 | 2 | 1.965 | n/a | 0.500 | 1.000 | False | insufficient events (2 < 10); descriptive only |
| B200 | 1 | 7 | -2.377 | n/a | 0.016 | 0.094 | False | insufficient events (7 < 10); descriptive only |
| B200 | 5 | 6 | -2.525 | n/a | 0.312 | 1.000 | False | insufficient events (6 < 10); descriptive only |
| B200 | 20 | 3 | -4.257 | n/a | 1.000 | 1.000 | False | insufficient events (3 < 10); descriptive only |

## Family W: walk-forward forecasts against naive baselines

Baselines: B0 zero excess return; B1 expanding mean. R2 OS: out-of-sample R-squared of the model relative to each baseline. CW p: Clark-West one-sided p-value; Holm over the 18 models uses the larger of the two.

| signal | h | OOS | R2 OS vs B0 | R2 OS vs B1 | CW p B0 | CW p B1 | hit rate | p Holm | passes | note |
|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 58 | -0.131 | -0.117 | 0.728 | 0.788 | 0.517 | 1.000 | False | 58 out-of-sample forecasts < 120 required |
| level_h100 | 5 | 50 | -0.019 | -0.025 | 0.207 | 0.371 | 0.760 | 1.000 | False | 50 out-of-sample forecasts < 120 required |
| level_h100 | 20 | 20 | 0.136 | -0.354 | n/a | n/a | 0.850 | n/a | False | 20 out-of-sample forecasts < 120 required |
| level_b200 | 1 | 58 | -0.074 | -0.061 | 0.030 | 0.019 | 0.569 | 0.536 | False | 58 out-of-sample forecasts < 120 required |
| level_b200 | 5 | 50 | 0.014 | 0.008 | 0.178 | 0.083 | 0.760 | 1.000 | False | 50 out-of-sample forecasts < 120 required |
| level_b200 | 20 | 20 | 0.248 | -0.179 | n/a | n/a | 0.850 | n/a | False | 20 out-of-sample forecasts < 120 required |
| disp_h100 | 1 | 58 | -0.045 | -0.033 | 0.828 | 0.952 | 0.517 | 1.000 | False | 58 out-of-sample forecasts < 120 required |
| disp_h100 | 5 | 50 | -0.008 | -0.015 | 0.289 | 0.731 | 0.680 | 1.000 | False | 50 out-of-sample forecasts < 120 required |
| disp_h100 | 20 | 20 | 0.395 | 0.052 | n/a | n/a | 0.850 | n/a | False | 20 out-of-sample forecasts < 120 required |
| disp_b200 | 1 | 58 | -0.052 | -0.039 | 0.312 | 0.298 | 0.552 | 1.000 | False | 58 out-of-sample forecasts < 120 required |
| disp_b200 | 5 | 50 | -0.000 | -0.007 | 0.233 | 0.411 | 0.720 | 1.000 | False | 50 out-of-sample forecasts < 120 required |
| disp_b200 | 20 | 20 | 0.270 | -0.145 | n/a | n/a | 0.850 | n/a | False | 20 out-of-sample forecasts < 120 required |
| avail_h100 | 1 | 58 | -0.680 | -0.661 | 0.370 | 0.409 | 0.534 | 1.000 | False | 58 out-of-sample forecasts < 120 required |
| avail_h100 | 5 | 50 | -13.606 | -13.694 | 0.535 | 0.623 | 0.680 | 1.000 | False | 50 out-of-sample forecasts < 120 required |
| avail_h100 | 20 | 20 | -40.976 | -64.794 | n/a | n/a | 0.600 | n/a | False | 20 out-of-sample forecasts < 120 required |
| avail_b200 | 1 | 58 | -0.095 | -0.083 | 0.754 | 0.787 | 0.534 | 1.000 | False | 58 out-of-sample forecasts < 120 required |
| avail_b200 | 5 | 50 | 0.020 | 0.014 | 0.160 | 0.072 | 0.700 | 1.000 | False | 50 out-of-sample forecasts < 120 required |
| avail_b200 | 20 | 20 | 0.213 | -0.233 | n/a | n/a | 0.900 | n/a | False | 20 out-of-sample forecasts < 120 required |

## Gate G3: long-short strategy on the walk-forward forecasts, net of costs

Trades only when the forecast exceeds the round-trip cost. Mean net return per window in %, by cost multiple. Costs are assumptions (docs/claim4_plan.md section 7): 15 bps per side for stocks, 3 bps for XLK, 1 bp fees on sells, borrow 5.0% a year on short stocks and 0.5% on the short benchmark.

| signal | h | windows | trades | Sharpe | 95% CI | passes | 0x | 0.5x | 1x | 2x | 4x |
|---|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 58 | 10 | -1.876 | [-5.42, 2.04] | False | -0.049 | -0.083 | -0.117 | -0.186 | -0.322 |
| level_h100 | 5 | 50 | 43 | 1.336 | [-1.61, 6.46] | False | 1.673 | 1.466 | 1.260 | 0.848 | 0.024 |
| level_h100 | 20 | 20 | 20 | 3.219 | n/a | False | 5.931 | 5.542 | 5.154 | 4.377 | 2.823 |
| level_b200 | 1 | 58 | 10 | 2.845 | [-1.54, 6.18] | False | 0.204 | 0.170 | 0.136 | 0.067 | -0.070 |
| level_b200 | 5 | 50 | 44 | 1.575 | [-1.44, 7.17] | False | 1.921 | 1.710 | 1.499 | 1.077 | 0.234 |
| level_b200 | 20 | 20 | 20 | 3.219 | n/a | False | 5.931 | 5.542 | 5.154 | 4.377 | 2.823 |
| disp_h100 | 1 | 58 | 3 | -3.551 | [-6.05, 0.00] | False | -0.161 | -0.172 | -0.182 | -0.203 | -0.244 |
| disp_h100 | 5 | 50 | 43 | 1.116 | [-1.89, 5.92] | False | 1.487 | 1.283 | 1.078 | 0.670 | -0.147 |
| disp_h100 | 20 | 20 | 20 | 3.219 | n/a | False | 5.931 | 5.542 | 5.154 | 4.377 | 2.823 |
| disp_b200 | 1 | 58 | 10 | -1.585 | [-4.79, 2.55] | False | -0.034 | -0.068 | -0.103 | -0.171 | -0.308 |
| disp_b200 | 5 | 50 | 43 | 1.516 | [-1.45, 6.88] | False | 1.855 | 1.649 | 1.443 | 1.031 | 0.206 |
| disp_b200 | 20 | 20 | 20 | 3.219 | n/a | False | 5.931 | 5.542 | 5.154 | 4.377 | 2.823 |
| avail_h100 | 1 | 58 | 11 | -1.217 | [-4.04, 2.09] | False | -0.024 | -0.061 | -0.099 | -0.174 | -0.324 |
| avail_h100 | 5 | 50 | 44 | 0.846 | [-1.71, 4.62] | False | 1.242 | 1.033 | 0.824 | 0.406 | -0.431 |
| avail_h100 | 20 | 20 | 19 | 0.600 | n/a | False | 1.990 | 1.666 | 1.342 | 0.693 | -0.604 |
| avail_b200 | 1 | 58 | 10 | -1.491 | [-4.49, 1.82] | False | -0.052 | -0.086 | -0.120 | -0.188 | -0.324 |
| avail_b200 | 5 | 50 | 44 | 1.312 | [-1.54, 6.33] | False | 1.680 | 1.471 | 1.261 | 0.841 | 0.001 |
| avail_b200 | 20 | 20 | 19 | 3.358 | n/a | False | 5.997 | 5.628 | 5.259 | 4.521 | 3.045 |

## Gate

| pair | G1 | G2 | G3 | G4 | validated |
|---|---|---|---|---|---|
| level_h100|h1 | False | False | False | False | False |
| level_h100|h5 | False | False | False | False | False |
| level_h100|h20 | False | False | False | False | False |
| level_b200|h1 | False | False | False | False | False |
| level_b200|h5 | False | False | False | False | False |
| level_b200|h20 | False | False | False | False | False |
| disp_h100|h1 | False | False | False | False | False |
| disp_h100|h5 | False | False | False | False | False |
| disp_h100|h20 | False | False | False | False | False |
| disp_b200|h1 | False | False | False | False | False |
| disp_b200|h5 | False | False | False | False | False |
| disp_b200|h20 | False | False | False | False | False |
| avail_h100|h1 | False | False | False | False | False |
| avail_h100|h5 | False | False | False | False | False |
| avail_h100|h20 | False | False | False | False | False |
| avail_b200|h1 | False | False | False | False | False |
| avail_b200|h5 | False | False | False | False | False |
| avail_b200|h20 | False | False | False | False | False |

## Family S: bucket baskets (secondary; cannot open the gate)

p adj: Benjamini-Hochberg over the 54 tests.

| target | signal | h | n | non-zero | slope | rho | rho 95% CI | p HAC | p adj | p perm | passes | note |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| neocloud | level_h100 | 1 | 78 | 37 | -0.022 | -0.009 | [-0.29, 0.21] | 0.936 | 1.000 | 0.923 | False |  |
| neocloud | level_h100 | 5 | 74 | 35 | 0.553 | 0.092 | [-0.16, 0.25] | 0.272 | 0.816 | 0.424 | False |  |
| neocloud | level_h100 | 20 | 59 | 25 | n/a | -0.021 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| neocloud | level_b200 | 1 | 78 | 28 | -0.736 | -0.321 | [-0.44, -0.19] | 0.000 | 0.025 | 0.013 | True |  |
| neocloud | level_b200 | 5 | 74 | 27 | -0.846 | -0.143 | [-0.25, -0.02] | 0.007 | 0.200 | 0.318 | False |  |
| neocloud | level_b200 | 20 | 59 | 24 | n/a | -0.177 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| neocloud | disp_h100 | 1 | 78 | 56 | -0.053 | -0.041 | [-0.21, 0.18] | 0.724 | 1.000 | 0.679 | False |  |
| neocloud | disp_h100 | 5 | 74 | 56 | -0.359 | -0.109 | [-0.32, 0.04] | 0.149 | 0.732 | 0.121 | False |  |
| neocloud | disp_h100 | 20 | 59 | 47 | n/a | -0.136 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| neocloud | disp_b200 | 1 | 78 | 18 | 0.194 | 0.185 | [-0.11, 0.39] | 0.055 | 0.726 | 0.077 | False |  |
| neocloud | disp_b200 | 5 | 74 | 17 | 0.231 | 0.085 | [-0.11, 0.21] | 0.121 | 0.726 | 0.500 | False |  |
| neocloud | disp_b200 | 20 | 59 | 13 | n/a | 0.128 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| neocloud | avail_h100 | 1 | 78 | 26 | -0.008 | -0.073 | [-0.33, 0.20] | 0.606 | 1.000 | 0.462 | False |  |
| neocloud | avail_h100 | 5 | 74 | 24 | -0.027 | -0.093 | [-0.23, 0.07] | 0.234 | 0.787 | 0.167 | False |  |
| neocloud | avail_h100 | 20 | 59 | 17 | n/a | -0.054 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| neocloud | avail_b200 | 1 | 78 | 21 | -0.009 | -0.080 | [-0.32, 0.19] | 0.567 | 1.000 | 0.449 | False |  |
| neocloud | avail_b200 | 5 | 74 | 19 | -0.028 | -0.095 | [-0.23, 0.07] | 0.219 | 0.787 | 0.106 | False |  |
| neocloud | avail_b200 | 20 | 59 | 14 | n/a | -0.073 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| gpu_semis | level_h100 | 1 | 78 | 37 | -0.022 | -0.025 | [-0.26, 0.12] | 0.784 | 1.000 | 0.833 | False |  |
| gpu_semis | level_h100 | 5 | 74 | 35 | 0.307 | 0.119 | [-0.10, 0.27] | 0.104 | 0.726 | 0.409 | False |  |
| gpu_semis | level_h100 | 20 | 59 | 25 | n/a | -0.009 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| gpu_semis | level_b200 | 1 | 78 | 28 | -0.176 | -0.206 | [-0.46, 0.01] | 0.145 | 0.732 | 0.077 | False |  |
| gpu_semis | level_b200 | 5 | 74 | 27 | -0.179 | -0.070 | [-0.21, 0.09] | 0.248 | 0.787 | 0.697 | False |  |
| gpu_semis | level_b200 | 20 | 59 | 24 | n/a | -0.170 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| gpu_semis | disp_h100 | 1 | 78 | 56 | -0.004 | -0.008 | [-0.21, 0.24] | 0.947 | 1.000 | 0.974 | False |  |
| gpu_semis | disp_h100 | 5 | 74 | 56 | -0.058 | -0.041 | [-0.26, 0.14] | 0.654 | 1.000 | 0.621 | False |  |
| gpu_semis | disp_h100 | 20 | 59 | 47 | n/a | -0.125 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| gpu_semis | disp_b200 | 1 | 78 | 18 | 0.069 | 0.175 | [-0.13, 0.44] | 0.208 | 0.787 | 0.154 | False |  |
| gpu_semis | disp_b200 | 5 | 74 | 17 | 0.091 | 0.078 | [-0.14, 0.22] | 0.302 | 0.821 | 0.591 | False |  |
| gpu_semis | disp_b200 | 20 | 59 | 13 | n/a | 0.145 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| gpu_semis | avail_h100 | 1 | 78 | 26 | -0.005 | -0.127 | [-0.38, 0.15] | 0.373 | 0.959 | 0.167 | False |  |
| gpu_semis | avail_h100 | 5 | 74 | 24 | -0.016 | -0.126 | [-0.26, 0.03] | 0.108 | 0.726 | 0.106 | False |  |
| gpu_semis | avail_h100 | 20 | 59 | 17 | n/a | -0.044 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| gpu_semis | avail_b200 | 1 | 78 | 21 | -0.005 | -0.119 | [-0.37, 0.16] | 0.408 | 0.959 | 0.179 | False |  |
| gpu_semis | avail_b200 | 5 | 74 | 19 | -0.016 | -0.127 | [-0.26, 0.02] | 0.100 | 0.726 | 0.091 | False |  |
| gpu_semis | avail_b200 | 20 | 59 | 14 | n/a | -0.065 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| power_capacity | level_h100 | 1 | 78 | 37 | -0.034 | -0.024 | [-0.17, 0.07] | 0.708 | 1.000 | 0.744 | False |  |
| power_capacity | level_h100 | 5 | 74 | 35 | 0.444 | 0.121 | [-0.03, 0.27] | 0.119 | 0.726 | 0.333 | False |  |
| power_capacity | level_h100 | 20 | 59 | 25 | n/a | 0.206 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| power_capacity | level_b200 | 1 | 78 | 28 | -0.335 | -0.241 | [-0.39, -0.09] | 0.012 | 0.219 | 0.026 | False |  |
| power_capacity | level_b200 | 5 | 74 | 27 | -0.033 | -0.009 | [-0.16, 0.12] | 0.863 | 1.000 | 0.955 | False |  |
| power_capacity | level_b200 | 20 | 59 | 24 | n/a | 0.088 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| power_capacity | disp_h100 | 1 | 78 | 56 | 0.000 | 0.000 | [-0.22, 0.25] | 0.999 | 1.000 | 1.000 | False |  |
| power_capacity | disp_h100 | 5 | 74 | 56 | -0.069 | -0.034 | [-0.25, 0.13] | 0.689 | 1.000 | 0.742 | False |  |
| power_capacity | disp_h100 | 20 | 59 | 47 | n/a | -0.128 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| power_capacity | disp_b200 | 1 | 78 | 18 | 0.067 | 0.105 | [-0.18, 0.28] | 0.304 | 0.821 | 0.423 | False |  |
| power_capacity | disp_b200 | 5 | 74 | 17 | -0.005 | -0.003 | [-0.16, 0.12] | 0.961 | 1.000 | 1.000 | False |  |
| power_capacity | disp_b200 | 20 | 59 | 13 | n/a | -0.125 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| power_capacity | avail_h100 | 1 | 78 | 26 | -0.006 | -0.087 | [-0.27, 0.11] | 0.408 | 0.959 | 0.410 | False |  |
| power_capacity | avail_h100 | 5 | 74 | 24 | -0.019 | -0.106 | [-0.25, 0.08] | 0.184 | 0.787 | 0.121 | False |  |
| power_capacity | avail_h100 | 20 | 59 | 17 | n/a | -0.061 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| power_capacity | avail_b200 | 1 | 78 | 21 | -0.006 | -0.084 | [-0.27, 0.12] | 0.436 | 0.981 | 0.462 | False |  |
| power_capacity | avail_b200 | 5 | 74 | 19 | -0.018 | -0.103 | [-0.25, 0.09] | 0.204 | 0.787 | 0.106 | False |  |
| power_capacity | avail_b200 | 20 | 59 | 14 | n/a | -0.080 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |

## Diagnostic: cross-correlogram (descriptive, not a test)

corr(signal at session t, basket excess return of session t+k). k < 0: returns realized before the signal was known; k = 0 is the predictive test.

| k | level_b200 | level_h100 |
|---|---|---|
| -5 | 0.05 [-0.10, 0.22] | -0.08 [-0.26, 0.16] |
| -4 | 0.01 [-0.08, 0.11] | -0.26 [-0.41, -0.07] |
| -3 | -0.12 [-0.26, 0.05] | -0.04 [-0.26, 0.20] |
| -2 | -0.21 [-0.37, -0.03] | -0.16 [-0.33, 0.03] |
| -1 | -0.04 [-0.37, 0.27] | -0.22 [-0.35, -0.04] |
| 0 | -0.30 [-0.45, -0.15] | -0.02 [-0.26, 0.15] |
| 1 | -0.09 [-0.30, 0.13] | 0.01 [-0.25, 0.24] |
| 2 | 0.11 [-0.03, 0.26] | 0.14 [-0.01, 0.35] |
| 3 | 0.02 [-0.18, 0.26] | 0.11 [-0.13, 0.29] |
| 4 | -0.01 [-0.17, 0.16] | 0.23 [-0.13, 0.42] |
| 5 | -0.01 [-0.13, 0.15] | 0.02 [-0.26, 0.21] |

