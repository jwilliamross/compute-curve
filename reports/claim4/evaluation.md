# Claim 4 evaluation: does our GPU rental index lead compute-linked equities?

Generated 2026-12-24T03:42:19.829622+00:00. Pre-registration: `docs/claim4_plan.md`. Tests and evaluations declared for claim 4: 114; variant entries project-wide: 66.

Bars: Alpaca market data API, SIP feed, adjusted for splits and dividends. Bars are not stored in the repository (D29); manifest `reports/claim4/data_manifest.json`, SHA-256 `bde6ecb4abd7a7c7...`. Index: fixed-panel history series built from gpurentalprices.com data (CC BY 4.0, "GPU rental price data by gpurentalprices.com").

This report shows aggregate statistics only. Outcome: category-balanced basket of 21 compute-linked stocks minus XLK, from the open after the signal to the close h sessions later.

## Verdict

- **No signal passed the validation gate. The paper strategy stays in shadow mode.**
- Family P (primary lead-lag): 0 of 18 tests pass after Holm and the permutation check.
- Family E (event study): 0 of 6 pass; events per GPU and horizon range from 2 to 10 (minimum for inference: 10).
- Family W (walk-forward): 0 of 18 pass; at most 68 out-of-sample forecasts (minimum: 120).
- Family S (bucket baskets, secondary): 2 of 54 pass at a false discovery rate of 10%.

## Sample and power

| horizon (sessions) | windows | first | last | MDE |rho|, alpha 0.05 | MDE |rho|, Holm first step |
|---|---|---|---|---|---|
| 1 | 88 | 2026-08-20 | 2026-12-23 | 0.29 | 0.39 |
| 5 | 84 | 2026-08-20 | 2026-12-17 | 0.30 | 0.40 |
| 20 | 69 | 2026-08-20 | 2026-11-25 | 0.33 | 0.44 |

MDE: smallest correlation detectable with 80% power (Fisher z). Windows overlap for h > 1, so the effective sample is smaller still. Realistic predictive correlations for daily returns are 0.1 or less; detecting 0.1 after Holm needs about 1,463 sessions.

## Family P: lead-lag, basket minus benchmark (primary)

Slope: excess return in % for a signal change of 0.01. rho: Pearson correlation with a 95% block-bootstrap interval. p HAC: Newey-West t-test; p Holm: adjusted over the 18 tests; p perm: circular-shift permutation.

| signal | h | n | non-zero | slope | rho | rho 95% CI | p HAC | p adj | p perm | passes | note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 88 | 43 | -0.077 | -0.051 | [-0.29, 0.11] | 0.622 | 1.000 | 0.705 | False |  |
| level_h100 | 5 | 84 | 41 | 0.311 | 0.077 | [-0.14, 0.22] | 0.306 | 1.000 | 0.566 | False |  |
| level_h100 | 20 | 69 | 31 | 0.266 | 0.055 | [-0.19, 0.18] | 0.221 | 1.000 | 0.323 | False |  |
| level_b200 | 1 | 88 | 28 | -0.418 | -0.281 | [-0.42, -0.14] | 0.004 | 0.075 | 0.011 | False |  |
| level_b200 | 5 | 84 | 28 | -0.423 | -0.107 | [-0.21, -0.00] | 0.041 | 0.664 | 0.500 | False |  |
| level_b200 | 20 | 69 | 26 | -0.459 | -0.098 | [-0.26, 0.15] | 0.316 | 1.000 | 0.452 | False |  |
| disp_h100 | 1 | 88 | 60 | 0.053 | 0.070 | [-0.15, 0.32] | 0.564 | 1.000 | 0.511 | False |  |
| disp_h100 | 5 | 84 | 58 | -0.110 | -0.052 | [-0.26, 0.10] | 0.507 | 1.000 | 0.395 | False |  |
| disp_h100 | 20 | 69 | 53 | -0.491 | -0.165 | [-0.30, 0.04] | 0.012 | 0.202 | 0.032 | False |  |
| disp_b200 | 1 | 88 | 18 | 0.110 | 0.161 | [-0.12, 0.36] | 0.110 | 1.000 | 0.193 | False |  |
| disp_b200 | 5 | 84 | 18 | 0.125 | 0.069 | [-0.08, 0.16] | 0.185 | 1.000 | 0.566 | False |  |
| disp_b200 | 20 | 69 | 15 | 0.091 | 0.042 | [-0.23, 0.24] | 0.680 | 1.000 | 0.710 | False |  |
| avail_h100 | 1 | 88 | 29 | -0.005 | -0.067 | [-0.28, 0.17] | 0.600 | 1.000 | 0.568 | False |  |
| avail_h100 | 5 | 84 | 28 | -0.023 | -0.123 | [-0.25, 0.01] | 0.084 | 1.000 | 0.171 | False |  |
| avail_h100 | 20 | 69 | 23 | -0.022 | -0.090 | [-0.23, 0.03] | 0.109 | 1.000 | 0.129 | False |  |
| avail_b200 | 1 | 88 | 24 | -0.005 | -0.068 | [-0.28, 0.17] | 0.596 | 1.000 | 0.523 | False |  |
| avail_b200 | 5 | 84 | 23 | -0.024 | -0.126 | [-0.25, 0.01] | 0.078 | 1.000 | 0.132 | False |  |
| avail_b200 | 20 | 69 | 18 | -0.024 | -0.100 | [-0.22, 0.02] | 0.056 | 0.846 | 0.129 | False |  |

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
| level_h100 | 1 | 68 | -0.112 | -0.098 | 0.728 | 0.771 | 0.500 | 1.000 | False | 68 out-of-sample forecasts < 120 required |
| level_h100 | 5 | 60 | -0.048 | -0.029 | 0.275 | 0.448 | 0.700 | 1.000 | False | 60 out-of-sample forecasts < 120 required |
| level_h100 | 20 | 30 | -0.683 | -0.267 | n/a | n/a | 0.700 | n/a | False | 30 out-of-sample forecasts < 120 required |
| level_b200 | 1 | 68 | -0.065 | -0.051 | 0.033 | 0.019 | 0.529 | 0.592 | False | 68 out-of-sample forecasts < 120 required |
| level_b200 | 5 | 60 | -0.006 | 0.012 | 0.215 | 0.050 | 0.700 | 1.000 | False | 60 out-of-sample forecasts < 120 required |
| level_b200 | 20 | 30 | -0.415 | -0.065 | n/a | n/a | 0.733 | n/a | False | 30 out-of-sample forecasts < 120 required |
| disp_h100 | 1 | 68 | -0.042 | -0.028 | 0.841 | 0.936 | 0.485 | 1.000 | False | 68 out-of-sample forecasts < 120 required |
| disp_h100 | 5 | 60 | -0.036 | -0.017 | 0.358 | 0.795 | 0.633 | 1.000 | False | 60 out-of-sample forecasts < 120 required |
| disp_h100 | 20 | 30 | -0.279 | 0.038 | n/a | n/a | 0.733 | n/a | False | 30 out-of-sample forecasts < 120 required |
| disp_b200 | 1 | 68 | -0.047 | -0.033 | 0.327 | 0.296 | 0.529 | 1.000 | False | 68 out-of-sample forecasts < 120 required |
| disp_b200 | 5 | 60 | -0.023 | -0.004 | 0.282 | 0.368 | 0.667 | 1.000 | False | 60 out-of-sample forecasts < 120 required |
| disp_b200 | 20 | 30 | -0.418 | -0.067 | n/a | n/a | 0.733 | n/a | False | 30 out-of-sample forecasts < 120 required |
| avail_h100 | 1 | 68 | -0.590 | -0.569 | 0.433 | 0.464 | 0.500 | 1.000 | False | 68 out-of-sample forecasts < 120 required |
| avail_h100 | 5 | 60 | -12.036 | -11.796 | 0.542 | 0.617 | 0.633 | 1.000 | False | 60 out-of-sample forecasts < 120 required |
| avail_h100 | 20 | 30 | -29.218 | -21.744 | n/a | n/a | 0.567 | n/a | False | 30 out-of-sample forecasts < 120 required |
| avail_b200 | 1 | 68 | -0.093 | -0.079 | 0.818 | 0.833 | 0.515 | 1.000 | False | 68 out-of-sample forecasts < 120 required |
| avail_b200 | 5 | 60 | -0.000 | 0.018 | 0.190 | 0.041 | 0.650 | 1.000 | False | 60 out-of-sample forecasts < 120 required |
| avail_b200 | 20 | 30 | -0.415 | -0.065 | n/a | n/a | 0.767 | n/a | False | 30 out-of-sample forecasts < 120 required |

## Gate G3: long-short strategy on the walk-forward forecasts, net of costs

Trades only when the forecast exceeds the round-trip cost. Mean net return per window in %, by cost multiple. Costs are assumptions (docs/claim4_plan.md section 7): 15 bps per side for stocks, 3 bps for XLK, 1 bp fees on sells, borrow 5.0% a year on short stocks and 0.5% on the short benchmark.

| signal | h | windows | trades | Sharpe | 95% CI | passes | 0x | 0.5x | 1x | 2x | 4x |
|---|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 68 | 10 | -1.733 | [-5.04, 1.79] | False | -0.042 | -0.071 | -0.100 | -0.158 | -0.275 |
| level_h100 | 5 | 60 | 53 | 0.829 | [-1.92, 4.86] | False | 1.196 | 0.984 | 0.773 | 0.349 | -0.497 |
| level_h100 | 20 | 30 | 30 | 1.010 | n/a | False | 2.893 | 2.510 | 2.128 | 1.363 | -0.167 |
| level_b200 | 1 | 68 | 10 | 2.619 | [-1.26, 5.68] | False | 0.174 | 0.145 | 0.115 | 0.057 | -0.060 |
| level_b200 | 5 | 60 | 54 | 1.032 | [-1.78, 5.27] | False | 1.403 | 1.187 | 0.971 | 0.540 | -0.323 |
| level_b200 | 20 | 30 | 30 | 1.360 | n/a | False | 3.539 | 3.151 | 2.762 | 1.985 | 0.432 |
| disp_h100 | 1 | 68 | 4 | -2.191 | [-5.15, 2.74] | False | -0.091 | -0.103 | -0.115 | -0.138 | -0.185 |
| disp_h100 | 5 | 60 | 53 | 0.653 | [-2.11, 4.45] | False | 1.041 | 0.831 | 0.621 | 0.200 | -0.640 |
| disp_h100 | 20 | 30 | 30 | 1.360 | n/a | False | 3.539 | 3.151 | 2.762 | 1.985 | 0.432 |
| disp_b200 | 1 | 68 | 10 | -1.467 | [-4.28, 2.17] | False | -0.029 | -0.059 | -0.088 | -0.146 | -0.262 |
| disp_b200 | 5 | 60 | 53 | 0.983 | [-1.80, 5.13] | False | 1.348 | 1.136 | 0.924 | 0.501 | -0.345 |
| disp_b200 | 20 | 30 | 30 | 1.360 | n/a | False | 3.539 | 3.151 | 2.762 | 1.985 | 0.432 |
| avail_h100 | 1 | 68 | 11 | -1.128 | [-3.90, 2.03] | False | -0.021 | -0.053 | -0.085 | -0.148 | -0.276 |
| avail_h100 | 5 | 60 | 53 | 0.517 | [-1.94, 3.74] | False | 0.911 | 0.701 | 0.491 | 0.070 | -0.770 |
| avail_h100 | 20 | 30 | 29 | 0.099 | n/a | False | 0.913 | 0.567 | 0.221 | -0.470 | -1.853 |
| avail_b200 | 1 | 68 | 10 | -1.380 | [-4.20, 1.87] | False | -0.045 | -0.074 | -0.103 | -0.161 | -0.277 |
| avail_b200 | 5 | 60 | 53 | 0.908 | [-1.79, 4.66] | False | 1.276 | 1.066 | 0.855 | 0.433 | -0.411 |
| avail_b200 | 20 | 30 | 29 | 1.402 | n/a | False | 3.584 | 3.208 | 2.833 | 2.082 | 0.580 |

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
| neocloud | level_h100 | 1 | 88 | 43 | -0.111 | -0.044 | [-0.33, 0.16] | 0.712 | 0.785 | 0.727 | False |  |
| neocloud | level_h100 | 5 | 84 | 41 | 0.318 | 0.051 | [-0.21, 0.21] | 0.568 | 0.752 | 0.684 | False |  |
| neocloud | level_h100 | 20 | 69 | 31 | 0.063 | 0.008 | [-0.25, 0.14] | 0.883 | 0.917 | 0.871 | False |  |
| neocloud | level_b200 | 1 | 88 | 28 | -0.733 | -0.297 | [-0.41, -0.17] | 0.000 | 0.024 | 0.011 | True |  |
| neocloud | level_b200 | 5 | 84 | 28 | -0.964 | -0.156 | [-0.24, -0.05] | 0.002 | 0.042 | 0.184 | False |  |
| neocloud | level_b200 | 20 | 69 | 26 | -1.108 | -0.151 | [-0.30, 0.07] | 0.110 | 0.350 | 0.290 | False |  |
| neocloud | disp_h100 | 1 | 88 | 60 | 0.072 | 0.058 | [-0.15, 0.30] | 0.632 | 0.752 | 0.636 | False |  |
| neocloud | disp_h100 | 5 | 84 | 58 | -0.261 | -0.079 | [-0.28, 0.08] | 0.287 | 0.507 | 0.250 | False |  |
| neocloud | disp_h100 | 20 | 69 | 53 | -0.726 | -0.156 | [-0.27, 0.01] | 0.014 | 0.151 | 0.032 | False |  |
| neocloud | disp_b200 | 1 | 88 | 18 | 0.194 | 0.171 | [-0.10, 0.37] | 0.055 | 0.246 | 0.159 | False |  |
| neocloud | disp_b200 | 5 | 84 | 18 | 0.274 | 0.097 | [-0.06, 0.20] | 0.044 | 0.246 | 0.408 | False |  |
| neocloud | disp_b200 | 20 | 69 | 15 | 0.307 | 0.090 | [-0.17, 0.27] | 0.306 | 0.507 | 0.387 | False |  |
| neocloud | avail_h100 | 1 | 88 | 29 | -0.006 | -0.054 | [-0.28, 0.21] | 0.690 | 0.776 | 0.659 | False |  |
| neocloud | avail_h100 | 5 | 84 | 28 | -0.030 | -0.101 | [-0.22, 0.03] | 0.141 | 0.401 | 0.276 | False |  |
| neocloud | avail_h100 | 20 | 69 | 23 | -0.031 | -0.082 | [-0.22, 0.01] | 0.097 | 0.350 | 0.129 | False |  |
| neocloud | avail_b200 | 1 | 88 | 24 | -0.007 | -0.060 | [-0.29, 0.20] | 0.655 | 0.752 | 0.648 | False |  |
| neocloud | avail_b200 | 5 | 84 | 23 | -0.031 | -0.105 | [-0.23, 0.03] | 0.123 | 0.368 | 0.237 | False |  |
| neocloud | avail_b200 | 20 | 69 | 18 | -0.034 | -0.090 | [-0.20, -0.01] | 0.047 | 0.246 | 0.161 | False |  |
| gpu_semis | level_h100 | 1 | 88 | 43 | -0.022 | -0.024 | [-0.23, 0.12] | 0.785 | 0.831 | 0.864 | False |  |
| gpu_semis | level_h100 | 5 | 84 | 41 | 0.324 | 0.111 | [-0.07, 0.26] | 0.091 | 0.350 | 0.408 | False |  |
| gpu_semis | level_h100 | 20 | 69 | 31 | 0.111 | 0.025 | [-0.21, 0.18] | 0.622 | 0.752 | 0.613 | False |  |
| gpu_semis | level_b200 | 1 | 88 | 28 | -0.190 | -0.209 | [-0.43, -0.01] | 0.110 | 0.350 | 0.091 | False |  |
| gpu_semis | level_b200 | 5 | 84 | 28 | -0.199 | -0.069 | [-0.19, 0.10] | 0.246 | 0.507 | 0.658 | False |  |
| gpu_semis | level_b200 | 20 | 69 | 26 | -0.569 | -0.134 | [-0.30, 0.13] | 0.194 | 0.455 | 0.452 | False |  |
| gpu_semis | disp_h100 | 1 | 88 | 60 | -0.003 | -0.007 | [-0.19, 0.20] | 0.946 | 0.948 | 0.989 | False |  |
| gpu_semis | disp_h100 | 5 | 84 | 58 | -0.079 | -0.051 | [-0.28, 0.13] | 0.579 | 0.752 | 0.421 | False |  |
| gpu_semis | disp_h100 | 20 | 69 | 53 | -0.362 | -0.134 | [-0.25, 0.06] | 0.021 | 0.190 | 0.032 | False |  |
| gpu_semis | disp_b200 | 1 | 88 | 18 | 0.070 | 0.168 | [-0.12, 0.40] | 0.178 | 0.437 | 0.114 | False |  |
| gpu_semis | disp_b200 | 5 | 84 | 18 | 0.072 | 0.054 | [-0.15, 0.17] | 0.401 | 0.601 | 0.658 | False |  |
| gpu_semis | disp_b200 | 20 | 69 | 15 | 0.204 | 0.103 | [-0.15, 0.28] | 0.212 | 0.458 | 0.419 | False |  |
| gpu_semis | avail_h100 | 1 | 88 | 29 | -0.004 | -0.084 | [-0.34, 0.19] | 0.537 | 0.752 | 0.364 | False |  |
| gpu_semis | avail_h100 | 5 | 84 | 28 | -0.027 | -0.195 | [-0.36, -0.02] | 0.053 | 0.246 | 0.026 | False |  |
| gpu_semis | avail_h100 | 20 | 69 | 23 | -0.015 | -0.070 | [-0.22, 0.02] | 0.173 | 0.437 | 0.226 | False |  |
| gpu_semis | avail_b200 | 1 | 88 | 24 | -0.003 | -0.078 | [-0.34, 0.21] | 0.573 | 0.752 | 0.443 | False |  |
| gpu_semis | avail_b200 | 5 | 84 | 23 | -0.027 | -0.194 | [-0.36, -0.02] | 0.052 | 0.246 | 0.026 | False |  |
| gpu_semis | avail_b200 | 20 | 69 | 18 | -0.017 | -0.080 | [-0.22, 0.01] | 0.097 | 0.350 | 0.226 | False |  |
| power_capacity | level_h100 | 1 | 88 | 43 | -0.099 | -0.063 | [-0.22, 0.04] | 0.396 | 0.601 | 0.545 | False |  |
| power_capacity | level_h100 | 5 | 84 | 41 | 0.292 | 0.079 | [-0.12, 0.22] | 0.292 | 0.507 | 0.526 | False |  |
| power_capacity | level_h100 | 20 | 69 | 31 | 0.623 | 0.158 | [0.01, 0.29] | 0.002 | 0.042 | 0.032 | True |  |
| power_capacity | level_b200 | 1 | 88 | 28 | -0.330 | -0.216 | [-0.35, -0.07] | 0.013 | 0.151 | 0.091 | False |  |
| power_capacity | level_b200 | 5 | 84 | 28 | -0.104 | -0.028 | [-0.19, 0.08] | 0.592 | 0.752 | 0.842 | False |  |
| power_capacity | level_b200 | 20 | 69 | 26 | 0.300 | 0.079 | [-0.10, 0.32] | 0.496 | 0.725 | 0.516 | False |  |
| power_capacity | disp_h100 | 1 | 88 | 60 | 0.090 | 0.117 | [-0.13, 0.38] | 0.374 | 0.594 | 0.284 | False |  |
| power_capacity | disp_h100 | 5 | 84 | 58 | 0.011 | 0.006 | [-0.21, 0.18] | 0.948 | 0.948 | 0.947 | False |  |
| power_capacity | disp_h100 | 20 | 69 | 53 | -0.385 | -0.159 | [-0.32, 0.07] | 0.027 | 0.207 | 0.032 | False |  |
| power_capacity | disp_b200 | 1 | 88 | 18 | 0.067 | 0.094 | [-0.16, 0.25] | 0.310 | 0.507 | 0.455 | False |  |
| power_capacity | disp_b200 | 5 | 84 | 18 | 0.028 | 0.017 | [-0.12, 0.14] | 0.774 | 0.831 | 0.882 | False |  |
| power_capacity | disp_b200 | 20 | 69 | 15 | -0.239 | -0.135 | [-0.40, 0.10] | 0.287 | 0.507 | 0.387 | False |  |
| power_capacity | avail_h100 | 1 | 88 | 29 | -0.004 | -0.058 | [-0.28, 0.16] | 0.633 | 0.752 | 0.648 | False |  |
| power_capacity | avail_h100 | 5 | 84 | 28 | -0.013 | -0.076 | [-0.22, 0.09] | 0.298 | 0.507 | 0.395 | False |  |
| power_capacity | avail_h100 | 20 | 69 | 23 | -0.019 | -0.096 | [-0.27, 0.13] | 0.204 | 0.458 | 0.097 | False |  |
| power_capacity | avail_b200 | 1 | 88 | 24 | -0.004 | -0.055 | [-0.28, 0.17] | 0.651 | 0.752 | 0.636 | False |  |
| power_capacity | avail_b200 | 5 | 84 | 23 | -0.013 | -0.076 | [-0.22, 0.09] | 0.301 | 0.507 | 0.382 | False |  |
| power_capacity | avail_b200 | 20 | 69 | 18 | -0.021 | -0.106 | [-0.27, 0.13] | 0.166 | 0.437 | 0.097 | False |  |

## Diagnostic: cross-correlogram (descriptive, not a test)

corr(signal at session t, basket excess return of session t+k). k < 0: returns realized before the signal was known; k = 0 is the predictive test.

| k | level_b200 | level_h100 |
|---|---|---|
| -5 | 0.04 [-0.10, 0.21] | -0.06 [-0.22, 0.13] |
| -4 | 0.01 [-0.08, 0.10] | -0.14 [-0.35, 0.13] |
| -3 | -0.11 [-0.25, 0.05] | -0.10 [-0.32, 0.12] |
| -2 | -0.20 [-0.35, -0.02] | -0.16 [-0.30, -0.01] |
| -1 | -0.04 [-0.35, 0.24] | -0.11 [-0.29, 0.12] |
| 0 | -0.28 [-0.42, -0.14] | -0.05 [-0.29, 0.11] |
| 1 | -0.09 [-0.28, 0.11] | 0.00 [-0.24, 0.21] |
| 2 | 0.10 [-0.05, 0.24] | 0.12 [-0.03, 0.30] |
| 3 | 0.02 [-0.17, 0.23] | 0.12 [-0.10, 0.28] |
| 4 | -0.05 [-0.26, 0.12] | 0.17 [-0.19, 0.38] |
| 5 | 0.00 [-0.11, 0.13] | 0.06 [-0.21, 0.23] |

