# Claim 4 evaluation: does our GPU rental index lead compute-linked equities?

Generated 2026-12-11T12:19:33.059262+00:00. Pre-registration: `docs/claim4_plan.md`. Tests and evaluations declared for claim 4: 114; variant entries project-wide: 66.

Bars: Alpaca market data API, SIP feed, adjusted for splits and dividends. Bars are not stored in the repository (D29); manifest `reports/claim4/data_manifest.json`, SHA-256 `bc0f6140a2918f3d...`. Index: fixed-panel history series built from gpurentalprices.com data (CC BY 4.0, "GPU rental price data by gpurentalprices.com").

This report shows aggregate statistics only. Outcome: category-balanced basket of 21 compute-linked stocks minus XLK, from the open after the signal to the close h sessions later.

## Verdict

- **No signal passed the validation gate. The paper strategy stays in shadow mode.**
- Family P (primary lead-lag): 0 of 18 tests pass after Holm and the permutation check.
- Family E (event study): 0 of 6 pass; events per GPU and horizon range from 2 to 10 (minimum for inference: 10).
- Family W (walk-forward): 0 of 18 pass; at most 59 out-of-sample forecasts (minimum: 120).
- Family S (bucket baskets, secondary): 1 of 54 pass at a false discovery rate of 10%.

## Sample and power

| horizon (sessions) | windows | first | last | MDE |rho|, alpha 0.05 | MDE |rho|, Holm first step |
|---|---|---|---|---|---|
| 1 | 79 | 2026-08-20 | 2026-12-10 | 0.31 | 0.41 |
| 5 | 75 | 2026-08-20 | 2026-12-04 | 0.32 | 0.42 |
| 20 | 60 | 2026-08-20 | 2026-11-12 | 0.35 | 0.47 |

MDE: smallest correlation detectable with 80% power (Fisher z). Windows overlap for h > 1, so the effective sample is smaller still. Realistic predictive correlations for daily returns are 0.1 or less; detecting 0.1 after Holm needs about 1,463 sessions.

## Family P: lead-lag, basket minus benchmark (primary)

Slope: excess return in % for a signal change of 0.01. rho: Pearson correlation with a 95% block-bootstrap interval. p HAC: Newey-West t-test; p Holm: adjusted over the 18 tests; p perm: circular-shift permutation.

| signal | h | n | non-zero | slope | rho | rho 95% CI | p HAC | p adj | p perm | passes | note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 79 | 37 | -0.026 | -0.018 | [-0.25, 0.15] | 0.854 | 1.000 | 0.835 | False |  |
| level_h100 | 5 | 75 | 35 | 0.436 | 0.112 | [-0.11, 0.26] | 0.139 | 1.000 | 0.403 | False |  |
| level_h100 | 20 | 60 | 26 | 0.334 | 0.048 | [-0.20, 0.21] | 0.621 | 1.000 | 0.682 | False |  |
| level_b200 | 1 | 79 | 28 | -0.415 | -0.298 | [-0.45, -0.14] | 0.005 | 0.085 | 0.013 | False |  |
| level_b200 | 5 | 75 | 27 | -0.345 | -0.090 | [-0.22, 0.04] | 0.106 | 1.000 | 0.507 | False |  |
| level_b200 | 20 | 60 | 24 | -0.470 | -0.117 | [-0.28, 0.18] | 0.355 | 1.000 | 0.500 | False |  |
| disp_h100 | 1 | 79 | 56 | -0.019 | -0.024 | [-0.21, 0.23] | 0.843 | 1.000 | 0.848 | False |  |
| disp_h100 | 5 | 75 | 56 | -0.162 | -0.076 | [-0.30, 0.08] | 0.340 | 1.000 | 0.254 | False |  |
| disp_h100 | 20 | 60 | 47 | -0.377 | -0.147 | [-0.28, 0.06] | 0.016 | 0.273 | 0.045 | False |  |
| disp_b200 | 1 | 79 | 18 | 0.110 | 0.172 | [-0.12, 0.38] | 0.114 | 1.000 | 0.114 | False |  |
| disp_b200 | 5 | 75 | 17 | 0.105 | 0.060 | [-0.12, 0.18] | 0.305 | 1.000 | 0.612 | False |  |
| disp_b200 | 20 | 60 | 13 | 0.135 | 0.072 | [-0.21, 0.26] | 0.523 | 1.000 | 0.455 | False |  |
| avail_h100 | 1 | 79 | 26 | -0.007 | -0.095 | [-0.33, 0.15] | 0.474 | 1.000 | 0.291 | False |  |
| avail_h100 | 5 | 75 | 24 | -0.021 | -0.109 | [-0.25, 0.06] | 0.172 | 1.000 | 0.104 | False |  |
| avail_h100 | 20 | 60 | 17 | -0.013 | -0.060 | [-0.18, 0.06] | 0.084 | 1.000 | 0.318 | False |  |
| avail_b200 | 1 | 79 | 21 | -0.007 | -0.096 | [-0.33, 0.15] | 0.470 | 1.000 | 0.241 | False |  |
| avail_b200 | 5 | 75 | 19 | -0.021 | -0.109 | [-0.25, 0.05] | 0.166 | 1.000 | 0.090 | False |  |
| avail_b200 | 20 | 60 | 14 | -0.017 | -0.081 | [-0.17, 0.04] | 0.046 | 0.735 | 0.273 | False |  |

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
| level_h100 | 1 | 59 | -0.130 | -0.117 | 0.725 | 0.788 | 0.525 | 1.000 | False | 59 out-of-sample forecasts < 120 required |
| level_h100 | 5 | 51 | -0.012 | -0.025 | 0.190 | 0.370 | 0.765 | 1.000 | False | 51 out-of-sample forecasts < 120 required |
| level_h100 | 20 | 21 | 0.139 | -0.348 | n/a | n/a | 0.857 | n/a | False | 21 out-of-sample forecasts < 120 required |
| level_b200 | 1 | 59 | -0.074 | -0.062 | 0.030 | 0.019 | 0.576 | 0.538 | False | 59 out-of-sample forecasts < 120 required |
| level_b200 | 5 | 51 | 0.020 | 0.008 | 0.162 | 0.088 | 0.765 | 1.000 | False | 51 out-of-sample forecasts < 120 required |
| level_b200 | 20 | 21 | 0.251 | -0.171 | n/a | n/a | 0.857 | n/a | False | 21 out-of-sample forecasts < 120 required |
| disp_h100 | 1 | 59 | -0.045 | -0.033 | 0.825 | 0.952 | 0.525 | 1.000 | False | 59 out-of-sample forecasts < 120 required |
| disp_h100 | 5 | 51 | -0.002 | -0.014 | 0.267 | 0.733 | 0.686 | 1.000 | False | 51 out-of-sample forecasts < 120 required |
| disp_h100 | 20 | 21 | 0.393 | 0.051 | n/a | n/a | 0.857 | n/a | False | 21 out-of-sample forecasts < 120 required |
| disp_b200 | 1 | 59 | -0.051 | -0.039 | 0.310 | 0.298 | 0.559 | 1.000 | False | 59 out-of-sample forecasts < 120 required |
| disp_b200 | 5 | 51 | 0.006 | -0.006 | 0.213 | 0.411 | 0.725 | 1.000 | False | 51 out-of-sample forecasts < 120 required |
| disp_b200 | 20 | 21 | 0.270 | -0.142 | n/a | n/a | 0.857 | n/a | False | 21 out-of-sample forecasts < 120 required |
| avail_h100 | 1 | 59 | -0.679 | -0.660 | 0.367 | 0.409 | 0.542 | 1.000 | False | 59 out-of-sample forecasts < 120 required |
| avail_h100 | 5 | 51 | -13.413 | -13.597 | 0.529 | 0.623 | 0.686 | 1.000 | False | 51 out-of-sample forecasts < 120 required |
| avail_h100 | 20 | 21 | -40.155 | -63.390 | n/a | n/a | 0.619 | n/a | False | 21 out-of-sample forecasts < 120 required |
| avail_b200 | 1 | 59 | -0.095 | -0.083 | 0.751 | 0.787 | 0.542 | 1.000 | False | 59 out-of-sample forecasts < 120 required |
| avail_b200 | 5 | 51 | 0.026 | 0.014 | 0.146 | 0.072 | 0.706 | 1.000 | False | 51 out-of-sample forecasts < 120 required |
| avail_b200 | 20 | 21 | 0.215 | -0.228 | n/a | n/a | 0.905 | n/a | False | 21 out-of-sample forecasts < 120 required |

## Gate G3: long-short strategy on the walk-forward forecasts, net of costs

Trades only when the forecast exceeds the round-trip cost. Mean net return per window in %, by cost multiple. Costs are assumptions (docs/claim4_plan.md section 7): 15 bps per side for stocks, 3 bps for XLK, 1 bp fees on sells, borrow 5.0% a year on short stocks and 0.5% on the short benchmark.

| signal | h | windows | trades | Sharpe | 95% CI | passes | 0x | 0.5x | 1x | 2x | 4x |
|---|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 59 | 10 | -1.860 | [-5.29, 2.24] | False | -0.048 | -0.082 | -0.115 | -0.183 | -0.317 |
| level_h100 | 5 | 51 | 44 | 1.431 | [-1.44, 6.55] | False | 1.755 | 1.548 | 1.342 | 0.928 | 0.101 |
| level_h100 | 20 | 21 | 21 | 3.278 | n/a | False | 5.894 | 5.506 | 5.118 | 4.341 | 2.787 |
| level_b200 | 1 | 59 | 10 | 2.821 | [-1.62, 6.11] | False | 0.201 | 0.167 | 0.133 | 0.066 | -0.069 |
| level_b200 | 5 | 51 | 45 | 1.667 | [-1.31, 7.27] | False | 1.998 | 1.787 | 1.575 | 1.153 | 0.307 |
| level_b200 | 20 | 21 | 21 | 3.278 | n/a | False | 5.894 | 5.506 | 5.118 | 4.341 | 2.787 |
| disp_h100 | 1 | 59 | 3 | -3.520 | [-6.00, 0.00] | False | -0.159 | -0.169 | -0.179 | -0.199 | -0.240 |
| disp_h100 | 5 | 51 | 44 | 1.211 | [-1.76, 5.95] | False | 1.573 | 1.368 | 1.163 | 0.753 | -0.067 |
| disp_h100 | 20 | 21 | 21 | 3.278 | n/a | False | 5.894 | 5.506 | 5.118 | 4.341 | 2.787 |
| disp_b200 | 1 | 59 | 10 | -1.572 | [-4.73, 2.54] | False | -0.034 | -0.067 | -0.101 | -0.168 | -0.302 |
| disp_b200 | 5 | 51 | 44 | 1.608 | [-1.36, 7.04] | False | 1.934 | 1.727 | 1.520 | 1.107 | 0.280 |
| disp_b200 | 20 | 21 | 21 | 3.278 | n/a | False | 5.894 | 5.506 | 5.118 | 4.341 | 2.787 |
| avail_h100 | 1 | 59 | 11 | -1.207 | [-4.01, 2.03] | False | -0.024 | -0.060 | -0.097 | -0.171 | -0.318 |
| avail_h100 | 5 | 51 | 45 | 0.943 | [-1.65, 4.77] | False | 1.333 | 1.123 | 0.914 | 0.494 | -0.344 |
| avail_h100 | 20 | 21 | 20 | 0.679 | n/a | False | 2.142 | 1.814 | 1.487 | 0.832 | -0.477 |
| avail_b200 | 1 | 59 | 10 | -1.479 | [-4.48, 1.72] | False | -0.051 | -0.085 | -0.118 | -0.185 | -0.319 |
| avail_b200 | 5 | 51 | 45 | 1.406 | [-1.45, 6.33] | False | 1.763 | 1.552 | 1.342 | 0.921 | 0.079 |
| avail_b200 | 20 | 21 | 20 | 3.416 | n/a | False | 5.958 | 5.588 | 5.218 | 4.478 | 2.999 |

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
| neocloud | level_h100 | 1 | 79 | 37 | -0.023 | -0.010 | [-0.28, 0.20] | 0.935 | 0.976 | 0.949 | False |  |
| neocloud | level_h100 | 5 | 75 | 35 | 0.556 | 0.092 | [-0.17, 0.25] | 0.270 | 0.487 | 0.433 | False |  |
| neocloud | level_h100 | 20 | 60 | 26 | -0.239 | -0.022 | [-0.27, 0.18] | 0.851 | 0.957 | 0.636 | False |  |
| neocloud | level_b200 | 1 | 79 | 28 | -0.737 | -0.321 | [-0.44, -0.19] | 0.000 | 0.012 | 0.013 | True |  |
| neocloud | level_b200 | 5 | 75 | 27 | -0.834 | -0.141 | [-0.25, -0.01] | 0.009 | 0.117 | 0.343 | False |  |
| neocloud | level_b200 | 20 | 60 | 24 | -1.125 | -0.179 | [-0.33, 0.09] | 0.167 | 0.430 | 0.227 | False |  |
| neocloud | disp_h100 | 1 | 79 | 56 | -0.053 | -0.041 | [-0.22, 0.18] | 0.724 | 0.850 | 0.747 | False |  |
| neocloud | disp_h100 | 5 | 75 | 56 | -0.360 | -0.108 | [-0.34, 0.05] | 0.148 | 0.430 | 0.149 | False |  |
| neocloud | disp_h100 | 20 | 60 | 47 | -0.549 | -0.136 | [-0.24, 0.03] | 0.022 | 0.166 | 0.045 | False |  |
| neocloud | disp_b200 | 1 | 79 | 18 | 0.194 | 0.185 | [-0.10, 0.39] | 0.055 | 0.296 | 0.089 | False |  |
| neocloud | disp_b200 | 5 | 75 | 17 | 0.230 | 0.084 | [-0.10, 0.21] | 0.124 | 0.417 | 0.478 | False |  |
| neocloud | disp_b200 | 20 | 60 | 13 | 0.378 | 0.128 | [-0.16, 0.29] | 0.210 | 0.453 | 0.136 | False |  |
| neocloud | avail_h100 | 1 | 79 | 26 | -0.008 | -0.073 | [-0.33, 0.19] | 0.606 | 0.779 | 0.405 | False |  |
| neocloud | avail_h100 | 5 | 75 | 24 | -0.027 | -0.093 | [-0.23, 0.07] | 0.235 | 0.455 | 0.119 | False |  |
| neocloud | avail_h100 | 20 | 60 | 17 | -0.019 | -0.054 | [-0.20, 0.03] | 0.017 | 0.151 | 0.500 | False |  |
| neocloud | avail_b200 | 1 | 79 | 21 | -0.009 | -0.080 | [-0.33, 0.19] | 0.567 | 0.747 | 0.392 | False |  |
| neocloud | avail_b200 | 5 | 75 | 19 | -0.028 | -0.095 | [-0.23, 0.06] | 0.220 | 0.455 | 0.104 | False |  |
| neocloud | avail_b200 | 20 | 60 | 14 | -0.024 | -0.073 | [-0.14, 0.01] | 0.007 | 0.117 | 0.409 | False |  |
| gpu_semis | level_h100 | 1 | 79 | 37 | -0.022 | -0.025 | [-0.26, 0.12] | 0.786 | 0.903 | 0.873 | False |  |
| gpu_semis | level_h100 | 5 | 75 | 35 | 0.308 | 0.119 | [-0.11, 0.27] | 0.104 | 0.416 | 0.448 | False |  |
| gpu_semis | level_h100 | 20 | 60 | 26 | -0.053 | -0.009 | [-0.23, 0.28] | 0.947 | 0.976 | 1.000 | False |  |
| gpu_semis | level_b200 | 1 | 79 | 28 | -0.176 | -0.206 | [-0.46, 0.01] | 0.146 | 0.430 | 0.101 | False |  |
| gpu_semis | level_b200 | 5 | 75 | 27 | -0.176 | -0.069 | [-0.21, 0.09] | 0.260 | 0.484 | 0.657 | False |  |
| gpu_semis | level_b200 | 20 | 60 | 24 | -0.601 | -0.171 | [-0.33, 0.14] | 0.236 | 0.455 | 0.545 | False |  |
| gpu_semis | disp_h100 | 1 | 79 | 56 | -0.004 | -0.008 | [-0.20, 0.25] | 0.947 | 0.976 | 0.924 | False |  |
| gpu_semis | disp_h100 | 5 | 75 | 56 | -0.058 | -0.041 | [-0.28, 0.14] | 0.654 | 0.821 | 0.582 | False |  |
| gpu_semis | disp_h100 | 20 | 60 | 47 | -0.284 | -0.125 | [-0.27, 0.08] | 0.030 | 0.202 | 0.136 | False |  |
| gpu_semis | disp_b200 | 1 | 79 | 18 | 0.069 | 0.175 | [-0.13, 0.45] | 0.209 | 0.453 | 0.139 | False |  |
| gpu_semis | disp_b200 | 5 | 75 | 17 | 0.091 | 0.078 | [-0.16, 0.22] | 0.305 | 0.501 | 0.567 | False |  |
| gpu_semis | disp_b200 | 20 | 60 | 13 | 0.240 | 0.145 | [-0.19, 0.29] | 0.163 | 0.430 | 0.318 | False |  |
| gpu_semis | avail_h100 | 1 | 79 | 26 | -0.005 | -0.127 | [-0.38, 0.17] | 0.373 | 0.565 | 0.152 | False |  |
| gpu_semis | avail_h100 | 5 | 75 | 24 | -0.016 | -0.125 | [-0.26, 0.02] | 0.108 | 0.416 | 0.119 | False |  |
| gpu_semis | avail_h100 | 20 | 60 | 17 | -0.008 | -0.044 | [-0.14, 0.05] | 0.152 | 0.430 | 0.682 | False |  |
| gpu_semis | avail_b200 | 1 | 79 | 21 | -0.005 | -0.119 | [-0.38, 0.17] | 0.408 | 0.581 | 0.203 | False |  |
| gpu_semis | avail_b200 | 5 | 75 | 19 | -0.016 | -0.127 | [-0.26, 0.01] | 0.099 | 0.416 | 0.090 | False |  |
| gpu_semis | avail_b200 | 20 | 60 | 14 | -0.012 | -0.065 | [-0.17, 0.03] | 0.076 | 0.375 | 0.545 | False |  |
| power_capacity | level_h100 | 1 | 79 | 37 | -0.034 | -0.024 | [-0.16, 0.07] | 0.711 | 0.850 | 0.848 | False |  |
| power_capacity | level_h100 | 5 | 75 | 35 | 0.446 | 0.121 | [-0.05, 0.27] | 0.121 | 0.417 | 0.299 | False |  |
| power_capacity | level_h100 | 20 | 60 | 26 | 1.295 | 0.205 | [-0.01, 0.31] | 0.000 | 0.001 | 0.136 | False |  |
| power_capacity | level_b200 | 1 | 79 | 28 | -0.334 | -0.240 | [-0.38, -0.09] | 0.012 | 0.134 | 0.013 | False |  |
| power_capacity | level_b200 | 5 | 75 | 27 | -0.027 | -0.007 | [-0.17, 0.12] | 0.889 | 0.976 | 0.955 | False |  |
| power_capacity | level_b200 | 20 | 60 | 24 | 0.316 | 0.087 | [-0.09, 0.38] | 0.480 | 0.648 | 0.500 | False |  |
| power_capacity | disp_h100 | 1 | 79 | 56 | 0.000 | 0.000 | [-0.22, 0.25] | 0.999 | 0.999 | 1.000 | False |  |
| power_capacity | disp_h100 | 5 | 75 | 56 | -0.069 | -0.034 | [-0.26, 0.14] | 0.689 | 0.845 | 0.672 | False |  |
| power_capacity | disp_h100 | 20 | 60 | 47 | -0.299 | -0.127 | [-0.25, 0.10] | 0.049 | 0.296 | 0.136 | False |  |
| power_capacity | disp_b200 | 1 | 79 | 18 | 0.067 | 0.105 | [-0.17, 0.28] | 0.306 | 0.501 | 0.367 | False |  |
| power_capacity | disp_b200 | 5 | 75 | 17 | -0.005 | -0.003 | [-0.16, 0.12] | 0.958 | 0.976 | 1.000 | False |  |
| power_capacity | disp_b200 | 20 | 60 | 13 | -0.213 | -0.124 | [-0.36, 0.13] | 0.317 | 0.503 | 0.455 | False |  |
| power_capacity | avail_h100 | 1 | 79 | 26 | -0.006 | -0.087 | [-0.28, 0.11] | 0.409 | 0.581 | 0.304 | False |  |
| power_capacity | avail_h100 | 5 | 75 | 24 | -0.019 | -0.105 | [-0.25, 0.08] | 0.185 | 0.453 | 0.119 | False |  |
| power_capacity | avail_h100 | 20 | 60 | 17 | -0.012 | -0.061 | [-0.22, 0.21] | 0.376 | 0.565 | 0.273 | False |  |
| power_capacity | avail_b200 | 1 | 79 | 21 | -0.006 | -0.084 | [-0.28, 0.12] | 0.436 | 0.604 | 0.354 | False |  |
| power_capacity | avail_b200 | 5 | 75 | 19 | -0.018 | -0.102 | [-0.25, 0.09] | 0.205 | 0.453 | 0.119 | False |  |
| power_capacity | avail_b200 | 20 | 60 | 14 | -0.016 | -0.080 | [-0.24, 0.21] | 0.301 | 0.501 | 0.227 | False |  |

## Diagnostic: cross-correlogram (descriptive, not a test)

corr(signal at session t, basket excess return of session t+k). k < 0: returns realized before the signal was known; k = 0 is the predictive test.

| k | level_b200 | level_h100 |
|---|---|---|
| -5 | 0.05 [-0.10, 0.22] | -0.08 [-0.25, 0.16] |
| -4 | 0.01 [-0.09, 0.12] | -0.24 [-0.41, -0.04] |
| -3 | -0.12 [-0.26, 0.06] | -0.06 [-0.29, 0.18] |
| -2 | -0.21 [-0.38, -0.03] | -0.15 [-0.32, 0.02] |
| -1 | -0.04 [-0.37, 0.26] | -0.22 [-0.36, -0.05] |
| 0 | -0.30 [-0.45, -0.14] | -0.02 [-0.25, 0.15] |
| 1 | -0.09 [-0.30, 0.13] | 0.01 [-0.24, 0.24] |
| 2 | 0.11 [-0.03, 0.27] | 0.14 [-0.02, 0.34] |
| 3 | 0.02 [-0.18, 0.24] | 0.11 [-0.13, 0.29] |
| 4 | -0.00 [-0.17, 0.15] | 0.23 [-0.14, 0.42] |
| 5 | -0.00 [-0.12, 0.13] | 0.02 [-0.25, 0.22] |

