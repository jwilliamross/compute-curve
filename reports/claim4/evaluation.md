# Claim 4 evaluation: does our GPU rental index lead compute-linked equities?

Generated 2026-12-18T02:41:59.979871+00:00. Pre-registration: `docs/claim4_plan.md`. Tests and evaluations declared for claim 4: 114; variant entries project-wide: 66.

Bars: Alpaca market data API, SIP feed, adjusted for splits and dividends. Bars are not stored in the repository (D29); manifest `reports/claim4/data_manifest.json`, SHA-256 `e0b4fe2e617d51de...`. Index: fixed-panel history series built from gpurentalprices.com data (CC BY 4.0, "GPU rental price data by gpurentalprices.com").

This report shows aggregate statistics only. Outcome: category-balanced basket of 21 compute-linked stocks minus XLK, from the open after the signal to the close h sessions later.

## Verdict

- **No signal passed the validation gate. The paper strategy stays in shadow mode.**
- Family P (primary lead-lag): 0 of 18 tests pass after Holm and the permutation check.
- Family E (event study): 0 of 6 pass; events per GPU and horizon range from 2 to 10 (minimum for inference: 10).
- Family W (walk-forward): 0 of 18 pass; at most 64 out-of-sample forecasts (minimum: 120).
- Family S (bucket baskets, secondary): 1 of 54 pass at a false discovery rate of 10%.

## Sample and power

| horizon (sessions) | windows | first | last | MDE |rho|, alpha 0.05 | MDE |rho|, Holm first step |
|---|---|---|---|---|---|
| 1 | 84 | 2026-08-20 | 2026-12-17 | 0.30 | 0.40 |
| 5 | 80 | 2026-08-20 | 2026-12-11 | 0.31 | 0.41 |
| 20 | 65 | 2026-08-20 | 2026-11-19 | 0.34 | 0.45 |

MDE: smallest correlation detectable with 80% power (Fisher z). Windows overlap for h > 1, so the effective sample is smaller still. Realistic predictive correlations for daily returns are 0.1 or less; detecting 0.1 after Holm needs about 1,463 sessions.

## Family P: lead-lag, basket minus benchmark (primary)

Slope: excess return in % for a signal change of 0.01. rho: Pearson correlation with a 95% block-bootstrap interval. p HAC: Newey-West t-test; p Holm: adjusted over the 18 tests; p perm: circular-shift permutation.

| signal | h | n | non-zero | slope | rho | rho 95% CI | p HAC | p adj | p perm | passes | note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 84 | 41 | -0.073 | -0.050 | [-0.30, 0.13] | 0.639 | 1.000 | 0.750 | False |  |
| level_h100 | 5 | 80 | 38 | 0.452 | 0.116 | [-0.08, 0.26] | 0.111 | 1.000 | 0.250 | False |  |
| level_h100 | 20 | 65 | 28 | 0.370 | 0.082 | [-0.20, 0.26] | 0.172 | 1.000 | 0.296 | False |  |
| level_b200 | 1 | 84 | 28 | -0.416 | -0.288 | [-0.43, -0.14] | 0.004 | 0.081 | 0.012 | False |  |
| level_b200 | 5 | 80 | 28 | -0.386 | -0.102 | [-0.21, 0.02] | 0.062 | 0.924 | 0.347 | False |  |
| level_b200 | 20 | 65 | 25 | -0.522 | -0.127 | [-0.29, 0.17] | 0.277 | 1.000 | 0.407 | False |  |
| disp_h100 | 1 | 84 | 58 | 0.045 | 0.058 | [-0.17, 0.31] | 0.656 | 1.000 | 0.571 | False |  |
| disp_h100 | 5 | 80 | 57 | -0.207 | -0.099 | [-0.30, 0.05] | 0.224 | 1.000 | 0.278 | False |  |
| disp_h100 | 20 | 65 | 50 | -0.363 | -0.140 | [-0.30, 0.05] | 0.013 | 0.217 | 0.037 | False |  |
| disp_b200 | 1 | 84 | 18 | 0.110 | 0.166 | [-0.13, 0.36] | 0.112 | 1.000 | 0.202 | False |  |
| disp_b200 | 5 | 80 | 18 | 0.121 | 0.069 | [-0.09, 0.18] | 0.212 | 1.000 | 0.556 | False |  |
| disp_b200 | 20 | 65 | 14 | 0.119 | 0.063 | [-0.27, 0.26] | 0.584 | 1.000 | 0.630 | False |  |
| avail_h100 | 1 | 84 | 28 | -0.003 | -0.037 | [-0.26, 0.21] | 0.781 | 1.000 | 0.762 | False |  |
| avail_h100 | 5 | 80 | 27 | -0.024 | -0.129 | [-0.27, 0.02] | 0.080 | 1.000 | 0.111 | False |  |
| avail_h100 | 20 | 65 | 19 | -0.012 | -0.055 | [-0.15, 0.07] | 0.078 | 1.000 | 0.370 | False |  |
| avail_b200 | 1 | 84 | 23 | -0.003 | -0.038 | [-0.26, 0.21] | 0.776 | 1.000 | 0.774 | False |  |
| avail_b200 | 5 | 80 | 22 | -0.024 | -0.131 | [-0.27, 0.02] | 0.076 | 1.000 | 0.125 | False |  |
| avail_b200 | 20 | 65 | 15 | -0.017 | -0.078 | [-0.17, 0.07] | 0.033 | 0.527 | 0.296 | False |  |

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
| level_h100 | 1 | 64 | -0.119 | -0.105 | 0.718 | 0.774 | 0.500 | 1.000 | False | 64 out-of-sample forecasts < 120 required |
| level_h100 | 5 | 56 | -0.014 | -0.022 | 0.189 | 0.351 | 0.732 | 1.000 | False | 56 out-of-sample forecasts < 120 required |
| level_h100 | 20 | 26 | -0.174 | -0.563 | n/a | n/a | 0.808 | n/a | False | 26 out-of-sample forecasts < 120 required |
| level_b200 | 1 | 64 | -0.069 | -0.056 | 0.031 | 0.019 | 0.547 | 0.566 | False | 64 out-of-sample forecasts < 120 required |
| level_b200 | 5 | 56 | 0.019 | 0.011 | 0.153 | 0.064 | 0.732 | 1.000 | False | 56 out-of-sample forecasts < 120 required |
| level_b200 | 20 | 26 | 0.166 | -0.111 | n/a | n/a | 0.846 | n/a | False | 26 out-of-sample forecasts < 120 required |
| disp_h100 | 1 | 64 | -0.044 | -0.031 | 0.841 | 0.953 | 0.500 | 1.000 | False | 64 out-of-sample forecasts < 120 required |
| disp_h100 | 5 | 56 | -0.001 | -0.009 | 0.256 | 0.538 | 0.661 | 1.000 | False | 56 out-of-sample forecasts < 120 required |
| disp_h100 | 20 | 26 | 0.276 | 0.036 | n/a | n/a | 0.846 | n/a | False | 26 out-of-sample forecasts < 120 required |
| disp_b200 | 1 | 64 | -0.049 | -0.036 | 0.316 | 0.297 | 0.531 | 1.000 | False | 64 out-of-sample forecasts < 120 required |
| disp_b200 | 5 | 56 | 0.004 | -0.005 | 0.207 | 0.376 | 0.696 | 1.000 | False | 56 out-of-sample forecasts < 120 required |
| disp_b200 | 20 | 26 | 0.159 | -0.120 | n/a | n/a | 0.846 | n/a | False | 26 out-of-sample forecasts < 120 required |
| avail_h100 | 1 | 64 | -0.636 | -0.617 | 0.436 | 0.481 | 0.500 | 1.000 | False | 64 out-of-sample forecasts < 120 required |
| avail_h100 | 5 | 56 | -13.072 | -13.190 | 0.526 | 0.617 | 0.661 | 1.000 | False | 56 out-of-sample forecasts < 120 required |
| avail_h100 | 20 | 26 | -36.470 | -48.892 | n/a | n/a | 0.654 | n/a | False | 26 out-of-sample forecasts < 120 required |
| avail_b200 | 1 | 64 | -0.101 | -0.088 | 0.823 | 0.852 | 0.500 | 1.000 | False | 64 out-of-sample forecasts < 120 required |
| avail_b200 | 5 | 56 | 0.028 | 0.020 | 0.137 | 0.044 | 0.679 | 1.000 | False | 56 out-of-sample forecasts < 120 required |
| avail_b200 | 20 | 26 | 0.118 | -0.175 | n/a | n/a | 0.885 | n/a | False | 26 out-of-sample forecasts < 120 required |

## Gate G3: long-short strategy on the walk-forward forecasts, net of costs

Trades only when the forecast exceeds the round-trip cost. Mean net return per window in %, by cost multiple. Costs are assumptions (docs/claim4_plan.md section 7): 15 bps per side for stocks, 3 bps for XLK, 1 bp fees on sells, borrow 5.0% a year on short stocks and 0.5% on the short benchmark.

| signal | h | windows | trades | Sharpe | 95% CI | passes | 0x | 0.5x | 1x | 2x | 4x |
|---|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 64 | 10 | -1.786 | [-5.33, 1.88] | False | -0.044 | -0.075 | -0.106 | -0.168 | -0.292 |
| level_h100 | 5 | 56 | 49 | 1.318 | [-1.43, 5.66] | False | 1.618 | 1.408 | 1.199 | 0.779 | -0.059 |
| level_h100 | 20 | 26 | 26 | 2.306 | n/a | False | 4.672 | 4.290 | 3.909 | 3.146 | 1.619 |
| level_b200 | 1 | 64 | 10 | 2.707 | [-1.30, 5.84] | False | 0.185 | 0.154 | 0.123 | 0.061 | -0.064 |
| level_b200 | 5 | 56 | 50 | 1.539 | [-1.27, 6.23] | False | 1.839 | 1.625 | 1.412 | 0.984 | 0.128 |
| level_b200 | 20 | 26 | 26 | 3.070 | n/a | False | 5.418 | 5.030 | 4.641 | 3.864 | 2.311 |
| disp_h100 | 1 | 64 | 3 | -3.375 | [-5.73, 0.00] | False | -0.146 | -0.156 | -0.165 | -0.184 | -0.221 |
| disp_h100 | 5 | 56 | 49 | 1.114 | [-1.81, 5.43] | False | 1.452 | 1.244 | 1.036 | 0.620 | -0.212 |
| disp_h100 | 20 | 26 | 26 | 3.070 | n/a | False | 5.418 | 5.030 | 4.641 | 3.864 | 2.311 |
| disp_b200 | 1 | 64 | 10 | -1.510 | [-4.42, 2.28] | False | -0.031 | -0.062 | -0.093 | -0.155 | -0.279 |
| disp_b200 | 5 | 56 | 49 | 1.484 | [-1.33, 6.05] | False | 1.781 | 1.571 | 1.361 | 0.942 | 0.103 |
| disp_b200 | 20 | 26 | 26 | 3.070 | n/a | False | 5.418 | 5.030 | 4.641 | 3.864 | 2.311 |
| avail_h100 | 1 | 64 | 11 | -1.159 | [-3.89, 2.03] | False | -0.022 | -0.056 | -0.090 | -0.158 | -0.293 |
| avail_h100 | 5 | 56 | 49 | 0.963 | [-1.49, 4.56] | False | 1.313 | 1.105 | 0.896 | 0.480 | -0.352 |
| avail_h100 | 20 | 26 | 25 | 0.843 | n/a | False | 2.387 | 2.048 | 1.709 | 1.031 | -0.326 |
| avail_b200 | 1 | 64 | 10 | -1.420 | [-4.28, 1.77] | False | -0.047 | -0.078 | -0.109 | -0.170 | -0.294 |
| avail_b200 | 5 | 56 | 49 | 1.401 | [-1.37, 5.81] | False | 1.704 | 1.495 | 1.287 | 0.869 | 0.033 |
| avail_b200 | 20 | 26 | 25 | 3.178 | n/a | False | 5.469 | 5.096 | 4.722 | 3.975 | 2.481 |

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
| neocloud | level_h100 | 1 | 84 | 41 | -0.104 | -0.043 | [-0.34, 0.18] | 0.728 | 0.859 | 0.774 | False |  |
| neocloud | level_h100 | 5 | 80 | 38 | 0.547 | 0.090 | [-0.15, 0.24] | 0.263 | 0.506 | 0.375 | False |  |
| neocloud | level_h100 | 20 | 65 | 28 | 0.227 | 0.032 | [-0.27, 0.20] | 0.665 | 0.835 | 0.630 | False |  |
| neocloud | level_b200 | 1 | 84 | 28 | -0.735 | -0.309 | [-0.42, -0.17] | 0.000 | 0.012 | 0.012 | True |  |
| neocloud | level_b200 | 5 | 80 | 28 | -0.911 | -0.154 | [-0.26, -0.04] | 0.004 | 0.072 | 0.153 | False |  |
| neocloud | level_b200 | 20 | 65 | 25 | -1.211 | -0.186 | [-0.33, 0.09] | 0.108 | 0.344 | 0.185 | False |  |
| neocloud | disp_h100 | 1 | 84 | 58 | 0.055 | 0.043 | [-0.17, 0.29] | 0.732 | 0.859 | 0.702 | False |  |
| neocloud | disp_h100 | 5 | 80 | 57 | -0.406 | -0.125 | [-0.32, 0.02] | 0.096 | 0.322 | 0.181 | False |  |
| neocloud | disp_h100 | 20 | 65 | 50 | -0.528 | -0.129 | [-0.26, 0.02] | 0.018 | 0.154 | 0.037 | False |  |
| neocloud | disp_b200 | 1 | 84 | 18 | 0.194 | 0.178 | [-0.10, 0.37] | 0.055 | 0.210 | 0.131 | False |  |
| neocloud | disp_b200 | 5 | 80 | 18 | 0.269 | 0.099 | [-0.07, 0.21] | 0.052 | 0.210 | 0.417 | False |  |
| neocloud | disp_b200 | 20 | 65 | 14 | 0.349 | 0.117 | [-0.20, 0.29] | 0.243 | 0.504 | 0.296 | False |  |
| neocloud | avail_h100 | 1 | 84 | 28 | -0.002 | -0.020 | [-0.26, 0.24] | 0.885 | 0.902 | 0.798 | False |  |
| neocloud | avail_h100 | 5 | 80 | 27 | -0.029 | -0.101 | [-0.24, 0.04] | 0.150 | 0.366 | 0.125 | False |  |
| neocloud | avail_h100 | 20 | 65 | 19 | -0.018 | -0.050 | [-0.15, 0.05] | 0.020 | 0.154 | 0.444 | False |  |
| neocloud | avail_b200 | 1 | 84 | 23 | -0.003 | -0.027 | [-0.26, 0.24] | 0.849 | 0.899 | 0.798 | False |  |
| neocloud | avail_b200 | 5 | 80 | 22 | -0.030 | -0.106 | [-0.24, 0.04] | 0.130 | 0.366 | 0.125 | False |  |
| neocloud | avail_b200 | 20 | 65 | 15 | -0.024 | -0.070 | [-0.15, 0.06] | 0.006 | 0.088 | 0.444 | False |  |
| gpu_semis | level_h100 | 1 | 84 | 41 | -0.021 | -0.023 | [-0.24, 0.12] | 0.793 | 0.883 | 0.881 | False |  |
| gpu_semis | level_h100 | 5 | 80 | 38 | 0.422 | 0.150 | [-0.05, 0.30] | 0.049 | 0.210 | 0.181 | False |  |
| gpu_semis | level_h100 | 20 | 65 | 28 | 0.136 | 0.033 | [-0.22, 0.24] | 0.623 | 0.801 | 0.630 | False |  |
| gpu_semis | level_b200 | 1 | 84 | 28 | -0.187 | -0.208 | [-0.43, -0.01] | 0.117 | 0.351 | 0.143 | False |  |
| gpu_semis | level_b200 | 5 | 80 | 28 | -0.169 | -0.061 | [-0.18, 0.11] | 0.315 | 0.520 | 0.653 | False |  |
| gpu_semis | level_b200 | 20 | 65 | 25 | -0.657 | -0.177 | [-0.32, 0.13] | 0.156 | 0.366 | 0.370 | False |  |
| gpu_semis | disp_h100 | 1 | 84 | 58 | -0.004 | -0.008 | [-0.20, 0.21] | 0.945 | 0.945 | 0.952 | False |  |
| gpu_semis | disp_h100 | 5 | 80 | 57 | -0.169 | -0.111 | [-0.33, 0.09] | 0.329 | 0.522 | 0.181 | False |  |
| gpu_semis | disp_h100 | 20 | 65 | 50 | -0.251 | -0.108 | [-0.25, 0.07] | 0.033 | 0.210 | 0.148 | False |  |
| gpu_semis | disp_b200 | 1 | 84 | 18 | 0.070 | 0.169 | [-0.12, 0.41] | 0.184 | 0.398 | 0.190 | False |  |
| gpu_semis | disp_b200 | 5 | 80 | 18 | 0.069 | 0.054 | [-0.14, 0.18] | 0.432 | 0.630 | 0.597 | False |  |
| gpu_semis | disp_b200 | 20 | 65 | 14 | 0.235 | 0.139 | [-0.17, 0.29] | 0.138 | 0.366 | 0.333 | False |  |
| gpu_semis | avail_h100 | 1 | 84 | 28 | -0.004 | -0.085 | [-0.35, 0.20] | 0.547 | 0.739 | 0.357 | False |  |
| gpu_semis | avail_h100 | 5 | 80 | 27 | -0.028 | -0.210 | [-0.40, -0.03] | 0.053 | 0.210 | 0.014 | False |  |
| gpu_semis | avail_h100 | 20 | 65 | 19 | -0.008 | -0.038 | [-0.14, 0.08] | 0.169 | 0.381 | 0.667 | False |  |
| gpu_semis | avail_b200 | 1 | 84 | 23 | -0.003 | -0.078 | [-0.34, 0.21] | 0.584 | 0.769 | 0.345 | False |  |
| gpu_semis | avail_b200 | 5 | 80 | 22 | -0.028 | -0.209 | [-0.40, -0.03] | 0.052 | 0.210 | 0.014 | False |  |
| gpu_semis | avail_b200 | 20 | 65 | 15 | -0.012 | -0.063 | [-0.18, 0.07] | 0.066 | 0.238 | 0.519 | False |  |
| power_capacity | level_h100 | 1 | 84 | 41 | -0.093 | -0.062 | [-0.23, 0.05] | 0.415 | 0.623 | 0.619 | False |  |
| power_capacity | level_h100 | 5 | 80 | 38 | 0.388 | 0.105 | [-0.05, 0.26] | 0.154 | 0.366 | 0.250 | False |  |
| power_capacity | level_h100 | 20 | 65 | 28 | 0.748 | 0.187 | [0.00, 0.34] | 0.000 | 0.009 | 0.074 | False |  |
| power_capacity | level_b200 | 1 | 84 | 28 | -0.326 | -0.219 | [-0.37, -0.07] | 0.015 | 0.154 | 0.083 | False |  |
| power_capacity | level_b200 | 5 | 80 | 28 | -0.079 | -0.022 | [-0.19, 0.10] | 0.689 | 0.845 | 0.778 | False |  |
| power_capacity | level_b200 | 20 | 65 | 25 | 0.303 | 0.083 | [-0.10, 0.36] | 0.499 | 0.691 | 0.593 | False |  |
| power_capacity | disp_h100 | 1 | 84 | 58 | 0.082 | 0.103 | [-0.15, 0.37] | 0.461 | 0.655 | 0.298 | False |  |
| power_capacity | disp_h100 | 5 | 80 | 57 | -0.046 | -0.023 | [-0.23, 0.15] | 0.779 | 0.883 | 0.736 | False |  |
| power_capacity | disp_h100 | 20 | 65 | 50 | -0.309 | -0.134 | [-0.29, 0.09] | 0.042 | 0.210 | 0.111 | False |  |
| power_capacity | disp_b200 | 1 | 84 | 18 | 0.066 | 0.097 | [-0.18, 0.26] | 0.318 | 0.520 | 0.488 | False |  |
| power_capacity | disp_b200 | 5 | 80 | 18 | 0.025 | 0.015 | [-0.14, 0.15] | 0.801 | 0.883 | 0.903 | False |  |
| power_capacity | disp_b200 | 20 | 65 | 14 | -0.229 | -0.137 | [-0.43, 0.10] | 0.307 | 0.520 | 0.519 | False |  |
| power_capacity | avail_h100 | 1 | 84 | 28 | -0.002 | -0.023 | [-0.23, 0.19] | 0.848 | 0.899 | 0.821 | False |  |
| power_capacity | avail_h100 | 5 | 80 | 27 | -0.014 | -0.082 | [-0.23, 0.08] | 0.266 | 0.506 | 0.264 | False |  |
| power_capacity | avail_h100 | 20 | 65 | 19 | -0.012 | -0.059 | [-0.20, 0.20] | 0.383 | 0.591 | 0.222 | False |  |
| power_capacity | avail_b200 | 1 | 84 | 23 | -0.001 | -0.021 | [-0.23, 0.20] | 0.866 | 0.900 | 0.821 | False |  |
| power_capacity | avail_b200 | 5 | 80 | 22 | -0.014 | -0.082 | [-0.23, 0.09] | 0.272 | 0.506 | 0.278 | False |  |
| power_capacity | avail_b200 | 20 | 65 | 15 | -0.015 | -0.077 | [-0.22, 0.20] | 0.300 | 0.520 | 0.222 | False |  |

## Diagnostic: cross-correlogram (descriptive, not a test)

corr(signal at session t, basket excess return of session t+k). k < 0: returns realized before the signal was known; k = 0 is the predictive test.

| k | level_b200 | level_h100 |
|---|---|---|
| -5 | 0.04 [-0.10, 0.22] | -0.08 [-0.24, 0.14] |
| -4 | 0.01 [-0.08, 0.11] | -0.23 [-0.40, -0.01] |
| -3 | -0.11 [-0.25, 0.05] | -0.05 [-0.27, 0.19] |
| -2 | -0.20 [-0.36, -0.04] | -0.15 [-0.31, 0.01] |
| -1 | -0.04 [-0.36, 0.24] | -0.19 [-0.33, 0.00] |
| 0 | -0.29 [-0.43, -0.14] | -0.05 [-0.30, 0.13] |
| 1 | -0.09 [-0.29, 0.11] | 0.00 [-0.25, 0.22] |
| 2 | 0.10 [-0.03, 0.24] | 0.13 [-0.03, 0.31] |
| 3 | 0.02 [-0.18, 0.24] | 0.12 [-0.11, 0.28] |
| 4 | -0.05 [-0.28, 0.14] | 0.20 [-0.20, 0.40] |
| 5 | 0.00 [-0.11, 0.13] | 0.03 [-0.23, 0.20] |

