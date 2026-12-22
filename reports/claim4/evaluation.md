# Claim 4 evaluation: does our GPU rental index lead compute-linked equities?

Generated 2026-12-22T04:08:48.023034+00:00. Pre-registration: `docs/claim4_plan.md`. Tests and evaluations declared for claim 4: 114; variant entries project-wide: 66.

Bars: Alpaca market data API, SIP feed, adjusted for splits and dividends. Bars are not stored in the repository (D29); manifest `reports/claim4/data_manifest.json`, SHA-256 `b1d57de66f58c46c...`. Index: fixed-panel history series built from gpurentalprices.com data (CC BY 4.0, "GPU rental price data by gpurentalprices.com").

This report shows aggregate statistics only. Outcome: category-balanced basket of 21 compute-linked stocks minus XLK, from the open after the signal to the close h sessions later.

## Verdict

- **No signal passed the validation gate. The paper strategy stays in shadow mode.**
- Family P (primary lead-lag): 0 of 18 tests pass after Holm and the permutation check.
- Family E (event study): 0 of 6 pass; events per GPU and horizon range from 2 to 10 (minimum for inference: 10).
- Family W (walk-forward): 0 of 18 pass; at most 66 out-of-sample forecasts (minimum: 120).
- Family S (bucket baskets, secondary): 2 of 54 pass at a false discovery rate of 10%.

## Sample and power

| horizon (sessions) | windows | first | last | MDE |rho|, alpha 0.05 | MDE |rho|, Holm first step |
|---|---|---|---|---|---|
| 1 | 86 | 2026-08-20 | 2026-12-21 | 0.30 | 0.40 |
| 5 | 82 | 2026-08-20 | 2026-12-15 | 0.31 | 0.41 |
| 20 | 67 | 2026-08-20 | 2026-11-23 | 0.34 | 0.45 |

MDE: smallest correlation detectable with 80% power (Fisher z). Windows overlap for h > 1, so the effective sample is smaller still. Realistic predictive correlations for daily returns are 0.1 or less; detecting 0.1 after Holm needs about 1,463 sessions.

## Family P: lead-lag, basket minus benchmark (primary)

Slope: excess return in % for a signal change of 0.01. rho: Pearson correlation with a 95% block-bootstrap interval. p HAC: Newey-West t-test; p Holm: adjusted over the 18 tests; p perm: circular-shift permutation.

| signal | h | n | non-zero | slope | rho | rho 95% CI | p HAC | p adj | p perm | passes | note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 86 | 42 | -0.077 | -0.052 | [-0.29, 0.13] | 0.622 | 1.000 | 0.733 | False |  |
| level_h100 | 5 | 82 | 39 | 0.315 | 0.078 | [-0.15, 0.23] | 0.298 | 1.000 | 0.459 | False |  |
| level_h100 | 20 | 67 | 30 | 0.308 | 0.068 | [-0.19, 0.20] | 0.161 | 1.000 | 0.172 | False |  |
| level_b200 | 1 | 86 | 28 | -0.416 | -0.282 | [-0.42, -0.14] | 0.004 | 0.080 | 0.012 | False |  |
| level_b200 | 5 | 82 | 28 | -0.422 | -0.107 | [-0.21, 0.01] | 0.043 | 0.643 | 0.486 | False |  |
| level_b200 | 20 | 67 | 26 | -0.391 | -0.090 | [-0.26, 0.18] | 0.422 | 1.000 | 0.483 | False |  |
| disp_h100 | 1 | 86 | 59 | 0.066 | 0.086 | [-0.14, 0.34] | 0.498 | 1.000 | 0.372 | False |  |
| disp_h100 | 5 | 82 | 58 | -0.110 | -0.052 | [-0.25, 0.12] | 0.507 | 1.000 | 0.446 | False |  |
| disp_h100 | 20 | 67 | 52 | -0.384 | -0.139 | [-0.27, 0.05] | 0.008 | 0.144 | 0.069 | False |  |
| disp_b200 | 1 | 86 | 18 | 0.110 | 0.162 | [-0.12, 0.36] | 0.112 | 1.000 | 0.140 | False |  |
| disp_b200 | 5 | 82 | 18 | 0.125 | 0.069 | [-0.10, 0.17] | 0.186 | 1.000 | 0.554 | False |  |
| disp_b200 | 20 | 67 | 15 | 0.088 | 0.044 | [-0.26, 0.25] | 0.695 | 1.000 | 0.621 | False |  |
| avail_h100 | 1 | 86 | 29 | -0.005 | -0.068 | [-0.29, 0.17] | 0.600 | 1.000 | 0.558 | False |  |
| avail_h100 | 5 | 82 | 27 | -0.024 | -0.123 | [-0.25, 0.03] | 0.081 | 0.988 | 0.135 | False |  |
| avail_h100 | 20 | 67 | 21 | -0.013 | -0.054 | [-0.14, 0.05] | 0.065 | 0.911 | 0.448 | False |  |
| avail_b200 | 1 | 86 | 24 | -0.005 | -0.069 | [-0.29, 0.17] | 0.595 | 1.000 | 0.570 | False |  |
| avail_b200 | 5 | 82 | 22 | -0.024 | -0.126 | [-0.25, 0.02] | 0.076 | 0.988 | 0.149 | False |  |
| avail_b200 | 20 | 67 | 16 | -0.016 | -0.066 | [-0.14, 0.17] | 0.033 | 0.521 | 0.414 | False |  |

## Family E: event study on index moves of 2% or more

| GPU | h | events | mean signed CAR % | 95% CI % | p sign-flip | p Holm | passes | note |
|---|---|---|---|---|---|---|---|---|
| H100 | 1 | 10 | -0.621 | [-2.15, 1.13] | 0.498 | 1.000 | False |  |
| H100 | 5 | 6 | 3.194 | n/a | 0.188 | 0.938 | False | insufficient events (6 < 10); descriptive only |
| H100 | 20 | 2 | 1.964 | n/a | 0.500 | 1.000 | False | insufficient events (2 < 10); descriptive only |
| B200 | 1 | 7 | -2.376 | n/a | 0.016 | 0.094 | False | insufficient events (7 < 10); descriptive only |
| B200 | 5 | 6 | -2.523 | n/a | 0.312 | 1.000 | False | insufficient events (6 < 10); descriptive only |
| B200 | 20 | 3 | -4.257 | n/a | 1.000 | 1.000 | False | insufficient events (3 < 10); descriptive only |

## Family W: walk-forward forecasts against naive baselines

Baselines: B0 zero excess return; B1 expanding mean. R2 OS: out-of-sample R-squared of the model relative to each baseline. CW p: Clark-West one-sided p-value; Holm over the 18 models uses the larger of the two.

| signal | h | OOS | R2 OS vs B0 | R2 OS vs B1 | CW p B0 | CW p B1 | hit rate | p Holm | passes | note |
|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 66 | -0.114 | -0.100 | 0.720 | 0.771 | 0.500 | 1.000 | False | 66 out-of-sample forecasts < 120 required |
| level_h100 | 5 | 58 | -0.048 | -0.028 | 0.281 | 0.444 | 0.707 | 1.000 | False | 58 out-of-sample forecasts < 120 required |
| level_h100 | 20 | 28 | -0.476 | -0.400 | n/a | n/a | 0.750 | n/a | False | 28 out-of-sample forecasts < 120 required |
| level_b200 | 1 | 66 | -0.066 | -0.053 | 0.032 | 0.019 | 0.530 | 0.581 | False | 66 out-of-sample forecasts < 120 required |
| level_b200 | 5 | 58 | -0.007 | 0.012 | 0.220 | 0.051 | 0.707 | 1.000 | False | 58 out-of-sample forecasts < 120 required |
| level_b200 | 20 | 28 | -0.171 | -0.111 | n/a | n/a | 0.786 | n/a | False | 28 out-of-sample forecasts < 120 required |
| disp_h100 | 1 | 66 | -0.038 | -0.025 | 0.804 | 0.911 | 0.500 | 1.000 | False | 66 out-of-sample forecasts < 120 required |
| disp_h100 | 5 | 58 | -0.036 | -0.017 | 0.366 | 0.792 | 0.638 | 1.000 | False | 58 out-of-sample forecasts < 120 required |
| disp_h100 | 20 | 28 | -0.025 | 0.028 | n/a | n/a | 0.786 | n/a | False | 28 out-of-sample forecasts < 120 required |
| disp_b200 | 1 | 66 | -0.047 | -0.034 | 0.320 | 0.297 | 0.530 | 1.000 | False | 66 out-of-sample forecasts < 120 required |
| disp_b200 | 5 | 58 | -0.023 | -0.004 | 0.289 | 0.368 | 0.672 | 1.000 | False | 58 out-of-sample forecasts < 120 required |
| disp_b200 | 20 | 28 | -0.154 | -0.095 | n/a | n/a | 0.786 | n/a | False | 28 out-of-sample forecasts < 120 required |
| avail_h100 | 1 | 66 | -0.602 | -0.583 | 0.426 | 0.464 | 0.500 | 1.000 | False | 66 out-of-sample forecasts < 120 required |
| avail_h100 | 5 | 58 | -12.052 | -11.808 | 0.545 | 0.617 | 0.638 | 1.000 | False | 58 out-of-sample forecasts < 120 required |
| avail_h100 | 20 | 28 | -33.424 | -31.646 | n/a | n/a | 0.607 | n/a | False | 28 out-of-sample forecasts < 120 required |
| avail_b200 | 1 | 66 | -0.094 | -0.080 | 0.811 | 0.833 | 0.515 | 1.000 | False | 66 out-of-sample forecasts < 120 required |
| avail_b200 | 5 | 58 | -0.000 | 0.019 | 0.200 | 0.042 | 0.655 | 1.000 | False | 58 out-of-sample forecasts < 120 required |
| avail_b200 | 20 | 28 | -0.175 | -0.114 | n/a | n/a | 0.821 | n/a | False | 28 out-of-sample forecasts < 120 required |

## Gate G3: long-short strategy on the walk-forward forecasts, net of costs

Trades only when the forecast exceeds the round-trip cost. Mean net return per window in %, by cost multiple. Costs are assumptions (docs/claim4_plan.md section 7): 15 bps per side for stocks, 3 bps for XLK, 1 bp fees on sells, borrow 5.0% a year on short stocks and 0.5% on the short benchmark.

| signal | h | windows | trades | Sharpe | 95% CI | passes | 0x | 0.5x | 1x | 2x | 4x |
|---|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 66 | 10 | -1.759 | [-5.07, 1.77] | False | -0.043 | -0.073 | -0.103 | -0.163 | -0.283 |
| level_h100 | 5 | 58 | 51 | 0.825 | [-1.83, 4.94] | False | 1.203 | 0.993 | 0.782 | 0.361 | -0.482 |
| level_h100 | 20 | 28 | 28 | 1.596 | n/a | False | 3.786 | 3.404 | 3.022 | 2.258 | 0.730 |
| level_b200 | 1 | 66 | 10 | 2.659 | [-1.16, 5.79] | False | 0.179 | 0.149 | 0.119 | 0.059 | -0.062 |
| level_b200 | 5 | 58 | 52 | 1.032 | [-1.72, 5.37] | False | 1.417 | 1.202 | 0.988 | 0.558 | -0.301 |
| level_b200 | 20 | 28 | 28 | 2.088 | n/a | False | 4.479 | 4.090 | 3.702 | 2.925 | 1.371 |
| disp_h100 | 1 | 66 | 4 | -2.224 | [-5.23, 2.78] | False | -0.094 | -0.106 | -0.118 | -0.143 | -0.191 |
| disp_h100 | 5 | 58 | 51 | 0.647 | [-2.09, 4.77] | False | 1.043 | 0.834 | 0.625 | 0.207 | -0.630 |
| disp_h100 | 20 | 28 | 28 | 2.088 | n/a | False | 4.479 | 4.090 | 3.702 | 2.925 | 1.371 |
| disp_b200 | 1 | 66 | 10 | -1.489 | [-4.53, 2.16] | False | -0.030 | -0.060 | -0.090 | -0.150 | -0.270 |
| disp_b200 | 5 | 58 | 51 | 0.982 | [-1.72, 5.20] | False | 1.361 | 1.150 | 0.939 | 0.518 | -0.325 |
| disp_b200 | 20 | 28 | 28 | 2.088 | n/a | False | 4.479 | 4.090 | 3.702 | 2.925 | 1.371 |
| avail_h100 | 1 | 66 | 11 | -1.145 | [-3.87, 2.06] | False | -0.021 | -0.054 | -0.087 | -0.153 | -0.285 |
| avail_h100 | 5 | 58 | 51 | 0.508 | [-1.93, 3.73] | False | 0.909 | 0.699 | 0.490 | 0.072 | -0.765 |
| avail_h100 | 20 | 28 | 27 | 0.464 | n/a | False | 1.664 | 1.322 | 0.979 | 0.294 | -1.077 |
| avail_b200 | 1 | 66 | 10 | -1.401 | [-4.16, 1.92] | False | -0.046 | -0.076 | -0.106 | -0.165 | -0.285 |
| avail_b200 | 5 | 58 | 51 | 0.906 | [-1.71, 4.82] | False | 1.287 | 1.077 | 0.867 | 0.447 | -0.393 |
| avail_b200 | 20 | 28 | 27 | 2.151 | n/a | False | 4.526 | 4.152 | 3.777 | 3.028 | 1.530 |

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
| neocloud | level_h100 | 1 | 86 | 42 | -0.112 | -0.045 | [-0.33, 0.17] | 0.711 | 0.784 | 0.744 | False |  |
| neocloud | level_h100 | 5 | 82 | 39 | 0.318 | 0.051 | [-0.22, 0.23] | 0.567 | 0.727 | 0.595 | False |  |
| neocloud | level_h100 | 20 | 67 | 30 | 0.124 | 0.017 | [-0.26, 0.14] | 0.773 | 0.820 | 0.621 | False |  |
| neocloud | level_b200 | 1 | 86 | 28 | -0.734 | -0.300 | [-0.42, -0.18] | 0.000 | 0.017 | 0.023 | True |  |
| neocloud | level_b200 | 5 | 82 | 28 | -0.967 | -0.157 | [-0.24, -0.04] | 0.002 | 0.044 | 0.176 | False |  |
| neocloud | level_b200 | 20 | 67 | 26 | -1.009 | -0.147 | [-0.30, 0.10] | 0.176 | 0.474 | 0.241 | False |  |
| neocloud | disp_h100 | 1 | 86 | 59 | 0.103 | 0.081 | [-0.13, 0.34] | 0.523 | 0.725 | 0.419 | False |  |
| neocloud | disp_h100 | 5 | 82 | 58 | -0.261 | -0.079 | [-0.27, 0.09] | 0.288 | 0.535 | 0.176 | False |  |
| neocloud | disp_h100 | 20 | 67 | 52 | -0.571 | -0.130 | [-0.24, 0.02] | 0.010 | 0.111 | 0.034 | False |  |
| neocloud | disp_b200 | 1 | 86 | 18 | 0.194 | 0.173 | [-0.10, 0.36] | 0.055 | 0.227 | 0.116 | False |  |
| neocloud | disp_b200 | 5 | 82 | 18 | 0.275 | 0.097 | [-0.07, 0.21] | 0.044 | 0.227 | 0.432 | False |  |
| neocloud | disp_b200 | 20 | 67 | 15 | 0.303 | 0.095 | [-0.19, 0.28] | 0.329 | 0.556 | 0.276 | False |  |
| neocloud | avail_h100 | 1 | 86 | 29 | -0.006 | -0.055 | [-0.29, 0.22] | 0.690 | 0.776 | 0.640 | False |  |
| neocloud | avail_h100 | 5 | 82 | 27 | -0.029 | -0.096 | [-0.22, 0.05] | 0.153 | 0.458 | 0.203 | False |  |
| neocloud | avail_h100 | 20 | 67 | 21 | -0.019 | -0.049 | [-0.16, 0.03] | 0.022 | 0.153 | 0.586 | False |  |
| neocloud | avail_b200 | 1 | 86 | 24 | -0.007 | -0.061 | [-0.30, 0.21] | 0.655 | 0.752 | 0.616 | False |  |
| neocloud | avail_b200 | 5 | 82 | 22 | -0.030 | -0.101 | [-0.22, 0.04] | 0.132 | 0.420 | 0.176 | False |  |
| neocloud | avail_b200 | 20 | 67 | 16 | -0.022 | -0.058 | [-0.13, 0.14] | 0.010 | 0.111 | 0.586 | False |  |
| gpu_semis | level_h100 | 1 | 86 | 42 | -0.021 | -0.023 | [-0.22, 0.12] | 0.790 | 0.820 | 0.884 | False |  |
| gpu_semis | level_h100 | 5 | 82 | 39 | 0.330 | 0.113 | [-0.08, 0.26] | 0.085 | 0.307 | 0.351 | False |  |
| gpu_semis | level_h100 | 20 | 67 | 30 | 0.149 | 0.036 | [-0.21, 0.21] | 0.534 | 0.725 | 0.517 | False |  |
| gpu_semis | level_b200 | 1 | 86 | 28 | -0.187 | -0.208 | [-0.43, -0.01] | 0.117 | 0.395 | 0.081 | False |  |
| gpu_semis | level_b200 | 5 | 82 | 28 | -0.197 | -0.068 | [-0.19, 0.09] | 0.253 | 0.535 | 0.703 | False |  |
| gpu_semis | level_b200 | 20 | 67 | 26 | -0.507 | -0.129 | [-0.30, 0.15] | 0.286 | 0.535 | 0.414 | False |  |
| gpu_semis | disp_h100 | 1 | 86 | 59 | -0.004 | -0.008 | [-0.19, 0.21] | 0.939 | 0.948 | 0.907 | False |  |
| gpu_semis | disp_h100 | 5 | 82 | 58 | -0.079 | -0.051 | [-0.28, 0.16] | 0.579 | 0.727 | 0.419 | False |  |
| gpu_semis | disp_h100 | 20 | 67 | 52 | -0.266 | -0.106 | [-0.23, 0.06] | 0.023 | 0.153 | 0.172 | False |  |
| gpu_semis | disp_b200 | 1 | 86 | 18 | 0.070 | 0.169 | [-0.12, 0.41] | 0.184 | 0.474 | 0.140 | False |  |
| gpu_semis | disp_b200 | 5 | 82 | 18 | 0.072 | 0.054 | [-0.15, 0.18] | 0.403 | 0.605 | 0.770 | False |  |
| gpu_semis | disp_b200 | 20 | 67 | 15 | 0.202 | 0.110 | [-0.17, 0.29] | 0.234 | 0.535 | 0.414 | False |  |
| gpu_semis | avail_h100 | 1 | 86 | 29 | -0.004 | -0.085 | [-0.34, 0.20] | 0.537 | 0.725 | 0.349 | False |  |
| gpu_semis | avail_h100 | 5 | 82 | 27 | -0.028 | -0.200 | [-0.38, -0.02] | 0.052 | 0.227 | 0.014 | False |  |
| gpu_semis | avail_h100 | 20 | 67 | 21 | -0.008 | -0.037 | [-0.12, 0.06] | 0.166 | 0.472 | 0.483 | False |  |
| gpu_semis | avail_b200 | 1 | 86 | 24 | -0.003 | -0.079 | [-0.33, 0.21] | 0.573 | 0.727 | 0.384 | False |  |
| gpu_semis | avail_b200 | 5 | 82 | 22 | -0.028 | -0.199 | [-0.37, -0.02] | 0.051 | 0.227 | 0.014 | False |  |
| gpu_semis | avail_b200 | 20 | 67 | 16 | -0.011 | -0.050 | [-0.14, 0.18] | 0.082 | 0.307 | 0.586 | False |  |
| power_capacity | level_h100 | 1 | 86 | 42 | -0.098 | -0.064 | [-0.21, 0.05] | 0.396 | 0.605 | 0.593 | False |  |
| power_capacity | level_h100 | 5 | 82 | 39 | 0.298 | 0.080 | [-0.11, 0.24] | 0.282 | 0.535 | 0.432 | False |  |
| power_capacity | level_h100 | 20 | 67 | 30 | 0.651 | 0.172 | [0.00, 0.31] | 0.001 | 0.017 | 0.034 | True |  |
| power_capacity | level_b200 | 1 | 86 | 28 | -0.327 | -0.215 | [-0.35, -0.07] | 0.014 | 0.127 | 0.058 | False |  |
| power_capacity | level_b200 | 5 | 82 | 28 | -0.102 | -0.028 | [-0.18, 0.09] | 0.602 | 0.739 | 0.824 | False |  |
| power_capacity | level_b200 | 20 | 67 | 26 | 0.343 | 0.094 | [-0.09, 0.35] | 0.437 | 0.638 | 0.517 | False |  |
| power_capacity | disp_h100 | 1 | 86 | 59 | 0.100 | 0.126 | [-0.13, 0.38] | 0.355 | 0.580 | 0.209 | False |  |
| power_capacity | disp_h100 | 5 | 82 | 58 | 0.011 | 0.006 | [-0.20, 0.19] | 0.948 | 0.948 | 0.946 | False |  |
| power_capacity | disp_h100 | 20 | 67 | 52 | -0.316 | -0.136 | [-0.29, 0.07] | 0.037 | 0.222 | 0.069 | False |  |
| power_capacity | disp_b200 | 1 | 86 | 18 | 0.066 | 0.095 | [-0.16, 0.25] | 0.316 | 0.551 | 0.360 | False |  |
| power_capacity | disp_b200 | 5 | 82 | 18 | 0.028 | 0.017 | [-0.13, 0.14] | 0.777 | 0.820 | 0.865 | False |  |
| power_capacity | disp_b200 | 20 | 67 | 15 | -0.240 | -0.142 | [-0.42, 0.10] | 0.283 | 0.535 | 0.483 | False |  |
| power_capacity | avail_h100 | 1 | 86 | 29 | -0.004 | -0.058 | [-0.28, 0.16] | 0.632 | 0.752 | 0.570 | False |  |
| power_capacity | avail_h100 | 5 | 82 | 27 | -0.014 | -0.080 | [-0.22, 0.09] | 0.270 | 0.535 | 0.297 | False |  |
| power_capacity | avail_h100 | 20 | 67 | 21 | -0.012 | -0.059 | [-0.20, 0.20] | 0.370 | 0.588 | 0.379 | False |  |
| power_capacity | avail_b200 | 1 | 86 | 24 | -0.004 | -0.056 | [-0.28, 0.17] | 0.651 | 0.752 | 0.593 | False |  |
| power_capacity | avail_b200 | 5 | 82 | 22 | -0.014 | -0.080 | [-0.22, 0.10] | 0.274 | 0.535 | 0.243 | False |  |
| power_capacity | avail_b200 | 20 | 67 | 16 | -0.014 | -0.072 | [-0.21, 0.23] | 0.316 | 0.551 | 0.310 | False |  |

## Diagnostic: cross-correlogram (descriptive, not a test)

corr(signal at session t, basket excess return of session t+k). k < 0: returns realized before the signal was known; k = 0 is the predictive test.

| k | level_b200 | level_h100 |
|---|---|---|
| -5 | 0.04 [-0.10, 0.21] | -0.08 [-0.24, 0.15] |
| -4 | 0.01 [-0.08, 0.10] | -0.23 [-0.38, -0.02] |
| -3 | -0.11 [-0.24, 0.05] | -0.05 [-0.26, 0.17] |
| -2 | -0.20 [-0.35, -0.03] | -0.15 [-0.31, 0.02] |
| -1 | -0.04 [-0.37, 0.23] | -0.18 [-0.33, -0.00] |
| 0 | -0.28 [-0.42, -0.14] | -0.05 [-0.29, 0.13] |
| 1 | -0.09 [-0.28, 0.11] | 0.00 [-0.23, 0.22] |
| 2 | 0.10 [-0.04, 0.25] | 0.12 [-0.03, 0.30] |
| 3 | 0.02 [-0.17, 0.24] | 0.12 [-0.10, 0.28] |
| 4 | -0.05 [-0.26, 0.13] | 0.17 [-0.20, 0.39] |
| 5 | 0.00 [-0.11, 0.14] | 0.06 [-0.21, 0.25] |

