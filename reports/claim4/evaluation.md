# Claim 4 evaluation: does our GPU rental index lead compute-linked equities?

Generated 2026-12-15T17:01:29.208068+00:00. Pre-registration: `docs/claim4_plan.md`. Tests and evaluations declared for claim 4: 114; variant entries project-wide: 66.

Bars: Alpaca market data API, SIP feed, adjusted for splits and dividends. Bars are not stored in the repository (D29); manifest `reports/claim4/data_manifest.json`, SHA-256 `ec7b080eeb0bd611...`. Index: fixed-panel history series built from gpurentalprices.com data (CC BY 4.0, "GPU rental price data by gpurentalprices.com").

This report shows aggregate statistics only. Outcome: category-balanced basket of 21 compute-linked stocks minus XLK, from the open after the signal to the close h sessions later.

## Verdict

- **No signal passed the validation gate. The paper strategy stays in shadow mode.**
- Family P (primary lead-lag): 0 of 18 tests pass after Holm and the permutation check.
- Family E (event study): 0 of 6 pass; events per GPU and horizon range from 2 to 10 (minimum for inference: 10).
- Family W (walk-forward): 0 of 18 pass; at most 61 out-of-sample forecasts (minimum: 120).
- Family S (bucket baskets, secondary): 1 of 54 pass at a false discovery rate of 10%.

## Sample and power

| horizon (sessions) | windows | first | last | MDE |rho|, alpha 0.05 | MDE |rho|, Holm first step |
|---|---|---|---|---|---|
| 1 | 81 | 2026-08-20 | 2026-12-14 | 0.31 | 0.41 |
| 5 | 77 | 2026-08-20 | 2026-12-08 | 0.31 | 0.42 |
| 20 | 62 | 2026-08-20 | 2026-11-16 | 0.35 | 0.46 |

MDE: smallest correlation detectable with 80% power (Fisher z). Windows overlap for h > 1, so the effective sample is smaller still. Realistic predictive correlations for daily returns are 0.1 or less; detecting 0.1 after Holm needs about 1,463 sessions.

## Family P: lead-lag, basket minus benchmark (primary)

Slope: excess return in % for a signal change of 0.01. rho: Pearson correlation with a 95% block-bootstrap interval. p HAC: Newey-West t-test; p Holm: adjusted over the 18 tests; p perm: circular-shift permutation.

| signal | h | n | non-zero | slope | rho | rho 95% CI | p HAC | p adj | p perm | passes | note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 81 | 39 | -0.065 | -0.045 | [-0.28, 0.14] | 0.671 | 1.000 | 0.716 | False |  |
| level_h100 | 5 | 77 | 36 | 0.414 | 0.107 | [-0.11, 0.26] | 0.154 | 1.000 | 0.333 | False |  |
| level_h100 | 20 | 62 | 27 | 0.219 | 0.049 | [-0.20, 0.23] | 0.461 | 1.000 | 0.542 | False |  |
| level_b200 | 1 | 81 | 28 | -0.409 | -0.287 | [-0.44, -0.13] | 0.006 | 0.099 | 0.025 | False |  |
| level_b200 | 5 | 77 | 28 | -0.367 | -0.097 | [-0.21, 0.01] | 0.081 | 1.000 | 0.377 | False |  |
| level_b200 | 20 | 62 | 25 | -0.478 | -0.119 | [-0.29, 0.19] | 0.342 | 1.000 | 0.458 | False |  |
| disp_h100 | 1 | 81 | 57 | 0.024 | 0.031 | [-0.19, 0.28] | 0.812 | 1.000 | 0.864 | False |  |
| disp_h100 | 5 | 77 | 56 | -0.162 | -0.076 | [-0.28, 0.08] | 0.339 | 1.000 | 0.362 | False |  |
| disp_h100 | 20 | 62 | 49 | -0.389 | -0.154 | [-0.32, 0.06] | 0.011 | 0.189 | 0.042 | False |  |
| disp_b200 | 1 | 81 | 18 | 0.109 | 0.167 | [-0.13, 0.37] | 0.121 | 1.000 | 0.160 | False |  |
| disp_b200 | 5 | 77 | 18 | 0.119 | 0.069 | [-0.11, 0.18] | 0.229 | 1.000 | 0.522 | False |  |
| disp_b200 | 20 | 62 | 14 | 0.118 | 0.064 | [-0.28, 0.26] | 0.593 | 1.000 | 0.542 | False |  |
| avail_h100 | 1 | 81 | 27 | -0.003 | -0.042 | [-0.27, 0.21] | 0.760 | 1.000 | 0.753 | False |  |
| avail_h100 | 5 | 77 | 25 | -0.020 | -0.104 | [-0.25, 0.06] | 0.181 | 1.000 | 0.072 | False |  |
| avail_h100 | 20 | 62 | 18 | -0.013 | -0.059 | [-0.17, 0.06] | 0.079 | 1.000 | 0.417 | False |  |
| avail_b200 | 1 | 81 | 22 | -0.003 | -0.043 | [-0.27, 0.21] | 0.755 | 1.000 | 0.753 | False |  |
| avail_b200 | 5 | 77 | 20 | -0.020 | -0.106 | [-0.25, 0.06] | 0.171 | 1.000 | 0.072 | False |  |
| avail_b200 | 20 | 62 | 15 | -0.017 | -0.080 | [-0.17, 0.06] | 0.039 | 0.629 | 0.333 | False |  |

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
| level_h100 | 1 | 61 | -0.117 | -0.109 | 0.689 | 0.778 | 0.525 | 1.000 | False | 61 out-of-sample forecasts < 120 required |
| level_h100 | 5 | 53 | -0.004 | -0.026 | 0.174 | 0.383 | 0.774 | 1.000 | False | 53 out-of-sample forecasts < 120 required |
| level_h100 | 20 | 23 | 0.045 | -0.596 | n/a | n/a | 0.826 | n/a | False | 23 out-of-sample forecasts < 120 required |
| level_b200 | 1 | 61 | -0.069 | -0.061 | 0.030 | 0.021 | 0.574 | 0.531 | False | 61 out-of-sample forecasts < 120 required |
| level_b200 | 5 | 53 | 0.030 | 0.010 | 0.135 | 0.070 | 0.774 | 1.000 | False | 53 out-of-sample forecasts < 120 required |
| level_b200 | 20 | 23 | 0.304 | -0.164 | n/a | n/a | 0.870 | n/a | False | 23 out-of-sample forecasts < 120 required |
| disp_h100 | 1 | 61 | -0.041 | -0.034 | 0.818 | 0.967 | 0.525 | 1.000 | False | 61 out-of-sample forecasts < 120 required |
| disp_h100 | 5 | 53 | 0.007 | -0.014 | 0.241 | 0.735 | 0.698 | 1.000 | False | 53 out-of-sample forecasts < 120 required |
| disp_h100 | 20 | 23 | 0.435 | 0.055 | n/a | n/a | 0.870 | n/a | False | 23 out-of-sample forecasts < 120 required |
| disp_b200 | 1 | 61 | -0.045 | -0.037 | 0.292 | 0.300 | 0.557 | 1.000 | False | 61 out-of-sample forecasts < 120 required |
| disp_b200 | 5 | 53 | 0.016 | -0.005 | 0.184 | 0.379 | 0.736 | 1.000 | False | 53 out-of-sample forecasts < 120 required |
| disp_b200 | 20 | 23 | 0.313 | -0.149 | n/a | n/a | 0.870 | n/a | False | 23 out-of-sample forecasts < 120 required |
| avail_h100 | 1 | 61 | -0.645 | -0.634 | 0.408 | 0.479 | 0.525 | 1.000 | False | 61 out-of-sample forecasts < 120 required |
| avail_h100 | 5 | 53 | -13.203 | -13.505 | 0.523 | 0.623 | 0.698 | 1.000 | False | 53 out-of-sample forecasts < 120 required |
| avail_h100 | 20 | 23 | -36.764 | -62.126 | n/a | n/a | 0.652 | n/a | False | 23 out-of-sample forecasts < 120 required |
| avail_b200 | 1 | 61 | -0.097 | -0.090 | 0.796 | 0.851 | 0.525 | 1.000 | False | 61 out-of-sample forecasts < 120 required |
| avail_b200 | 5 | 53 | 0.034 | 0.013 | 0.130 | 0.075 | 0.717 | 1.000 | False | 53 out-of-sample forecasts < 120 required |
| avail_b200 | 20 | 23 | 0.268 | -0.223 | n/a | n/a | 0.913 | n/a | False | 23 out-of-sample forecasts < 120 required |

## Gate G3: long-short strategy on the walk-forward forecasts, net of costs

Trades only when the forecast exceeds the round-trip cost. Mean net return per window in %, by cost multiple. Costs are assumptions (docs/claim4_plan.md section 7): 15 bps per side for stocks, 3 bps for XLK, 1 bp fees on sells, borrow 5.0% a year on short stocks and 0.5% on the short benchmark.

| signal | h | windows | trades | Sharpe | 95% CI | passes | 0x | 0.5x | 1x | 2x | 4x |
|---|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 61 | 10 | -1.829 | [-5.19, 1.99] | False | -0.047 | -0.079 | -0.112 | -0.177 | -0.306 |
| level_h100 | 5 | 53 | 46 | 1.561 | [-1.38, 6.72] | False | 1.855 | 1.647 | 1.439 | 1.023 | 0.191 |
| level_h100 | 20 | 23 | 23 | 2.548 | n/a | False | 5.186 | 4.805 | 4.425 | 3.664 | 2.141 |
| level_b200 | 1 | 61 | 10 | 2.773 | [-1.61, 6.01] | False | 0.194 | 0.162 | 0.129 | 0.064 | -0.067 |
| level_b200 | 5 | 53 | 47 | 1.791 | [-1.24, 7.34] | False | 2.089 | 1.876 | 1.664 | 1.239 | 0.389 |
| level_b200 | 20 | 23 | 23 | 3.487 | n/a | False | 6.030 | 5.641 | 5.253 | 4.476 | 2.922 |
| disp_h100 | 1 | 61 | 3 | -3.459 | [-5.88, 0.00] | False | -0.153 | -0.163 | -0.173 | -0.193 | -0.232 |
| disp_h100 | 5 | 53 | 46 | 1.341 | [-1.68, 6.33] | False | 1.680 | 1.473 | 1.267 | 0.855 | 0.030 |
| disp_h100 | 20 | 23 | 23 | 3.487 | n/a | False | 6.030 | 5.641 | 5.253 | 4.476 | 2.922 |
| disp_b200 | 1 | 61 | 10 | -1.546 | [-4.71, 2.76] | False | -0.033 | -0.065 | -0.098 | -0.163 | -0.292 |
| disp_b200 | 5 | 53 | 46 | 1.734 | [-1.28, 7.23] | False | 2.027 | 1.819 | 1.611 | 1.195 | 0.363 |
| disp_b200 | 20 | 23 | 23 | 3.487 | n/a | False | 6.030 | 5.641 | 5.253 | 4.476 | 2.922 |
| avail_h100 | 1 | 61 | 11 | -1.187 | [-3.92, 2.18] | False | -0.023 | -0.058 | -0.094 | -0.165 | -0.308 |
| avail_h100 | 5 | 53 | 47 | 1.077 | [-1.63, 5.02] | False | 1.449 | 1.238 | 1.027 | 0.605 | -0.238 |
| avail_h100 | 20 | 23 | 22 | 0.907 | n/a | False | 2.603 | 2.271 | 1.938 | 1.273 | -0.058 |
| avail_b200 | 1 | 61 | 10 | -1.454 | [-4.27, 1.98] | False | -0.049 | -0.082 | -0.114 | -0.179 | -0.308 |
| avail_b200 | 5 | 53 | 47 | 1.533 | [-1.43, 6.45] | False | 1.862 | 1.651 | 1.439 | 1.016 | 0.169 |
| avail_b200 | 20 | 23 | 22 | 3.627 | n/a | False | 6.088 | 5.716 | 5.345 | 4.602 | 3.116 |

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
| neocloud | level_h100 | 1 | 81 | 39 | -0.093 | -0.039 | [-0.32, 0.19] | 0.752 | 0.900 | 0.704 | False |  |
| neocloud | level_h100 | 5 | 77 | 36 | 0.503 | 0.083 | [-0.18, 0.24] | 0.318 | 0.512 | 0.449 | False |  |
| neocloud | level_h100 | 20 | 62 | 27 | -0.020 | -0.003 | [-0.27, 0.17] | 0.971 | 0.976 | 1.000 | False |  |
| neocloud | level_b200 | 1 | 81 | 28 | -0.726 | -0.308 | [-0.43, -0.17] | 0.001 | 0.016 | 0.025 | True |  |
| neocloud | level_b200 | 5 | 77 | 28 | -0.890 | -0.152 | [-0.25, -0.04] | 0.006 | 0.083 | 0.203 | False |  |
| neocloud | level_b200 | 20 | 62 | 25 | -1.138 | -0.180 | [-0.33, 0.11] | 0.158 | 0.405 | 0.167 | False |  |
| neocloud | disp_h100 | 1 | 81 | 57 | 0.023 | 0.018 | [-0.18, 0.26] | 0.886 | 0.955 | 0.889 | False |  |
| neocloud | disp_h100 | 5 | 77 | 56 | -0.360 | -0.108 | [-0.31, 0.04] | 0.145 | 0.405 | 0.217 | False |  |
| neocloud | disp_h100 | 20 | 62 | 49 | -0.568 | -0.143 | [-0.28, 0.04] | 0.014 | 0.123 | 0.042 | False |  |
| neocloud | disp_b200 | 1 | 81 | 18 | 0.193 | 0.179 | [-0.10, 0.37] | 0.059 | 0.288 | 0.099 | False |  |
| neocloud | disp_b200 | 5 | 77 | 18 | 0.266 | 0.099 | [-0.08, 0.22] | 0.056 | 0.288 | 0.377 | False |  |
| neocloud | disp_b200 | 20 | 62 | 14 | 0.348 | 0.121 | [-0.20, 0.29] | 0.259 | 0.512 | 0.333 | False |  |
| neocloud | avail_h100 | 1 | 81 | 27 | -0.002 | -0.018 | [-0.27, 0.26] | 0.901 | 0.955 | 0.901 | False |  |
| neocloud | avail_h100 | 5 | 77 | 25 | -0.025 | -0.084 | [-0.22, 0.08] | 0.266 | 0.512 | 0.116 | False |  |
| neocloud | avail_h100 | 20 | 62 | 18 | -0.019 | -0.054 | [-0.17, 0.04] | 0.016 | 0.123 | 0.500 | False |  |
| neocloud | avail_b200 | 1 | 81 | 22 | -0.003 | -0.024 | [-0.27, 0.25] | 0.865 | 0.955 | 0.877 | False |  |
| neocloud | avail_b200 | 5 | 77 | 20 | -0.026 | -0.089 | [-0.23, 0.08] | 0.236 | 0.490 | 0.145 | False |  |
| neocloud | avail_b200 | 20 | 62 | 15 | -0.024 | -0.072 | [-0.15, 0.05] | 0.006 | 0.083 | 0.500 | False |  |
| gpu_semis | level_h100 | 1 | 81 | 39 | -0.010 | -0.011 | [-0.22, 0.14] | 0.902 | 0.955 | 0.914 | False |  |
| gpu_semis | level_h100 | 5 | 77 | 36 | 0.331 | 0.127 | [-0.09, 0.28] | 0.082 | 0.331 | 0.304 | False |  |
| gpu_semis | level_h100 | 20 | 62 | 27 | -0.079 | -0.020 | [-0.22, 0.24] | 0.767 | 0.900 | 0.875 | False |  |
| gpu_semis | level_b200 | 1 | 81 | 28 | -0.177 | -0.206 | [-0.46, 0.00] | 0.141 | 0.405 | 0.111 | False |  |
| gpu_semis | level_b200 | 5 | 77 | 28 | -0.125 | -0.050 | [-0.19, 0.14] | 0.481 | 0.673 | 0.696 | False |  |
| gpu_semis | level_b200 | 20 | 62 | 25 | -0.607 | -0.172 | [-0.33, 0.16] | 0.225 | 0.485 | 0.417 | False |  |
| gpu_semis | disp_h100 | 1 | 81 | 57 | -0.017 | -0.035 | [-0.23, 0.21] | 0.764 | 0.900 | 0.802 | False |  |
| gpu_semis | disp_h100 | 5 | 77 | 56 | -0.058 | -0.040 | [-0.26, 0.14] | 0.655 | 0.855 | 0.565 | False |  |
| gpu_semis | disp_h100 | 20 | 62 | 49 | -0.285 | -0.128 | [-0.29, 0.08] | 0.023 | 0.152 | 0.042 | False |  |
| gpu_semis | disp_b200 | 1 | 81 | 18 | 0.069 | 0.175 | [-0.13, 0.44] | 0.205 | 0.485 | 0.173 | False |  |
| gpu_semis | disp_b200 | 5 | 77 | 18 | 0.064 | 0.055 | [-0.17, 0.20] | 0.486 | 0.673 | 0.609 | False |  |
| gpu_semis | disp_b200 | 20 | 62 | 14 | 0.234 | 0.145 | [-0.19, 0.29] | 0.154 | 0.405 | 0.375 | False |  |
| gpu_semis | avail_h100 | 1 | 81 | 27 | -0.006 | -0.148 | [-0.40, 0.13] | 0.290 | 0.512 | 0.136 | False |  |
| gpu_semis | avail_h100 | 5 | 77 | 25 | -0.017 | -0.132 | [-0.28, 0.02] | 0.092 | 0.331 | 0.029 | False |  |
| gpu_semis | avail_h100 | 20 | 62 | 18 | -0.009 | -0.044 | [-0.17, 0.06] | 0.148 | 0.405 | 0.583 | False |  |
| gpu_semis | avail_b200 | 1 | 81 | 22 | -0.006 | -0.140 | [-0.39, 0.14] | 0.319 | 0.512 | 0.136 | False |  |
| gpu_semis | avail_b200 | 5 | 77 | 20 | -0.017 | -0.131 | [-0.28, 0.01] | 0.090 | 0.331 | 0.043 | False |  |
| gpu_semis | avail_b200 | 20 | 62 | 15 | -0.012 | -0.066 | [-0.19, 0.07] | 0.069 | 0.311 | 0.500 | False |  |
| power_capacity | level_h100 | 1 | 81 | 39 | -0.091 | -0.061 | [-0.22, 0.05] | 0.425 | 0.637 | 0.580 | False |  |
| power_capacity | level_h100 | 5 | 77 | 36 | 0.407 | 0.110 | [-0.05, 0.27] | 0.144 | 0.405 | 0.290 | False |  |
| power_capacity | level_h100 | 20 | 62 | 27 | 0.757 | 0.186 | [-0.01, 0.36] | 0.001 | 0.016 | 0.125 | False |  |
| power_capacity | level_b200 | 1 | 81 | 28 | -0.323 | -0.220 | [-0.36, -0.06] | 0.016 | 0.123 | 0.074 | False |  |
| power_capacity | level_b200 | 5 | 77 | 28 | -0.085 | -0.024 | [-0.18, 0.10] | 0.665 | 0.855 | 0.725 | False |  |
| power_capacity | level_b200 | 20 | 62 | 25 | 0.311 | 0.085 | [-0.09, 0.35] | 0.483 | 0.673 | 0.583 | False |  |
| power_capacity | disp_h100 | 1 | 81 | 57 | 0.066 | 0.081 | [-0.17, 0.33] | 0.567 | 0.765 | 0.407 | False |  |
| power_capacity | disp_h100 | 5 | 77 | 56 | -0.069 | -0.034 | [-0.24, 0.14] | 0.688 | 0.864 | 0.667 | False |  |
| power_capacity | disp_h100 | 20 | 62 | 49 | -0.313 | -0.136 | [-0.29, 0.09] | 0.040 | 0.239 | 0.083 | False |  |
| power_capacity | disp_b200 | 1 | 81 | 18 | 0.066 | 0.097 | [-0.17, 0.26] | 0.322 | 0.512 | 0.519 | False |  |
| power_capacity | disp_b200 | 5 | 77 | 18 | 0.026 | 0.016 | [-0.13, 0.14] | 0.795 | 0.913 | 0.855 | False |  |
| power_capacity | disp_b200 | 20 | 62 | 14 | -0.229 | -0.137 | [-0.42, 0.11] | 0.306 | 0.512 | 0.458 | False |  |
| power_capacity | avail_h100 | 1 | 81 | 27 | -0.000 | -0.006 | [-0.21, 0.22] | 0.959 | 0.976 | 0.975 | False |  |
| power_capacity | avail_h100 | 5 | 77 | 25 | -0.017 | -0.096 | [-0.25, 0.09] | 0.213 | 0.485 | 0.116 | False |  |
| power_capacity | avail_h100 | 20 | 62 | 18 | -0.012 | -0.060 | [-0.22, 0.21] | 0.380 | 0.587 | 0.250 | False |  |
| power_capacity | avail_b200 | 1 | 81 | 22 | -0.000 | -0.004 | [-0.22, 0.23] | 0.976 | 0.976 | 0.963 | False |  |
| power_capacity | avail_b200 | 5 | 77 | 20 | -0.017 | -0.096 | [-0.25, 0.09] | 0.222 | 0.485 | 0.087 | False |  |
| power_capacity | avail_b200 | 20 | 62 | 15 | -0.015 | -0.077 | [-0.24, 0.21] | 0.303 | 0.512 | 0.250 | False |  |

## Diagnostic: cross-correlogram (descriptive, not a test)

corr(signal at session t, basket excess return of session t+k). k < 0: returns realized before the signal was known; k = 0 is the predictive test.

| k | level_b200 | level_h100 |
|---|---|---|
| -5 | 0.05 [-0.10, 0.21] | -0.08 [-0.25, 0.15] |
| -4 | 0.02 [-0.08, 0.12] | -0.23 [-0.39, -0.03] |
| -3 | -0.11 [-0.25, 0.07] | -0.05 [-0.27, 0.18] |
| -2 | -0.20 [-0.36, -0.02] | -0.15 [-0.32, 0.03] |
| -1 | -0.04 [-0.36, 0.25] | -0.18 [-0.33, 0.03] |
| 0 | -0.29 [-0.44, -0.13] | -0.04 [-0.28, 0.14] |
| 1 | -0.08 [-0.29, 0.13] | 0.02 [-0.23, 0.25] |
| 2 | 0.11 [-0.02, 0.26] | 0.13 [-0.03, 0.32] |
| 3 | 0.02 [-0.17, 0.24] | 0.11 [-0.12, 0.28] |
| 4 | -0.04 [-0.27, 0.13] | 0.20 [-0.18, 0.41] |
| 5 | 0.01 [-0.10, 0.15] | 0.03 [-0.24, 0.20] |

