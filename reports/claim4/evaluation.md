# Claim 4 evaluation: does our GPU rental index lead compute-linked equities?

Generated 2026-12-29T04:54:50.642550+00:00. Pre-registration: `docs/claim4_plan.md`. Tests and evaluations declared for claim 4: 114; variant entries project-wide: 66.

Bars: Alpaca market data API, SIP feed, adjusted for splits and dividends. Bars are not stored in the repository (D29); manifest `reports/claim4/data_manifest.json`, SHA-256 `7e54731d1cef9db9...`. Index: fixed-panel history series built from gpurentalprices.com data (CC BY 4.0, "GPU rental price data by gpurentalprices.com").

This report shows aggregate statistics only. Outcome: category-balanced basket of 21 compute-linked stocks minus XLK, from the open after the signal to the close h sessions later.

## Verdict

- **No signal passed the validation gate. The paper strategy stays in shadow mode.**
- Family P (primary lead-lag): 0 of 18 tests pass after Holm and the permutation check.
- Family E (event study): 0 of 6 pass; events per GPU and horizon range from 2 to 12 (minimum for inference: 10).
- Family W (walk-forward): 0 of 18 pass; at most 70 out-of-sample forecasts (minimum: 120).
- Family S (bucket baskets, secondary): 2 of 54 pass at a false discovery rate of 10%.

## Sample and power

| horizon (sessions) | windows | first | last | MDE |rho|, alpha 0.05 | MDE |rho|, Holm first step |
|---|---|---|---|---|---|
| 1 | 90 | 2026-08-20 | 2026-12-28 | 0.29 | 0.39 |
| 5 | 86 | 2026-08-20 | 2026-12-21 | 0.30 | 0.40 |
| 20 | 71 | 2026-08-20 | 2026-11-30 | 0.33 | 0.43 |

MDE: smallest correlation detectable with 80% power (Fisher z). Windows overlap for h > 1, so the effective sample is smaller still. Realistic predictive correlations for daily returns are 0.1 or less; detecting 0.1 after Holm needs about 1,463 sessions.

## Family P: lead-lag, basket minus benchmark (primary)

Slope: excess return in % for a signal change of 0.01. rho: Pearson correlation with a 95% block-bootstrap interval. p HAC: Newey-West t-test; p Holm: adjusted over the 18 tests; p perm: circular-shift permutation.

| signal | h | n | non-zero | slope | rho | rho 95% CI | p HAC | p adj | p perm | passes | note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 90 | 45 | 0.052 | 0.043 | [-0.21, 0.22] | 0.628 | 1.000 | 0.700 | False |  |
| level_h100 | 5 | 86 | 42 | 0.312 | 0.078 | [-0.15, 0.22] | 0.305 | 1.000 | 0.564 | False |  |
| level_h100 | 20 | 71 | 33 | 0.498 | 0.100 | [-0.18, 0.22] | 0.021 | 0.331 | 0.121 | False |  |
| level_b200 | 1 | 90 | 28 | -0.423 | -0.282 | [-0.42, -0.14] | 0.004 | 0.064 | 0.011 | False |  |
| level_b200 | 5 | 86 | 28 | -0.417 | -0.105 | [-0.21, -0.00] | 0.043 | 0.643 | 0.397 | False |  |
| level_b200 | 20 | 71 | 26 | -0.519 | -0.106 | [-0.26, 0.13] | 0.245 | 1.000 | 0.515 | False |  |
| disp_h100 | 1 | 90 | 62 | 0.033 | 0.045 | [-0.17, 0.28] | 0.706 | 1.000 | 0.644 | False |  |
| disp_h100 | 5 | 86 | 59 | -0.076 | -0.037 | [-0.23, 0.13] | 0.646 | 1.000 | 0.551 | False |  |
| disp_h100 | 20 | 71 | 54 | -0.417 | -0.134 | [-0.25, 0.03] | 0.006 | 0.108 | 0.030 | False |  |
| disp_b200 | 1 | 90 | 20 | 0.117 | 0.175 | [-0.08, 0.36] | 0.065 | 0.848 | 0.111 | False |  |
| disp_b200 | 5 | 86 | 18 | 0.124 | 0.068 | [-0.08, 0.17] | 0.188 | 1.000 | 0.538 | False |  |
| disp_b200 | 20 | 71 | 15 | 0.093 | 0.041 | [-0.21, 0.24] | 0.669 | 1.000 | 0.758 | False |  |
| avail_h100 | 1 | 90 | 31 | -0.003 | -0.040 | [-0.25, 0.20] | 0.754 | 1.000 | 0.722 | False |  |
| avail_h100 | 5 | 86 | 29 | -0.022 | -0.121 | [-0.24, 0.02] | 0.072 | 0.848 | 0.090 | False |  |
| avail_h100 | 20 | 71 | 23 | -0.022 | -0.086 | [-0.23, 0.02] | 0.106 | 1.000 | 0.091 | False |  |
| avail_b200 | 1 | 90 | 26 | -0.003 | -0.051 | [-0.26, 0.19] | 0.692 | 1.000 | 0.633 | False |  |
| avail_b200 | 5 | 86 | 24 | -0.023 | -0.123 | [-0.25, 0.01] | 0.067 | 0.848 | 0.090 | False |  |
| avail_b200 | 20 | 71 | 18 | -0.024 | -0.096 | [-0.21, 0.01] | 0.054 | 0.751 | 0.091 | False |  |

## Family E: event study on index moves of 2% or more

| GPU | h | events | mean signed CAR % | 95% CI % | p sign-flip | p Holm | passes | note |
|---|---|---|---|---|---|---|---|---|
| H100 | 1 | 12 | -0.171 | [-1.72, 1.31] | 0.833 | 1.000 | False |  |
| H100 | 5 | 6 | 3.194 | n/a | 0.188 | 0.938 | False | insufficient events (6 < 10); descriptive only |
| H100 | 20 | 2 | 1.964 | n/a | 0.500 | 1.000 | False | insufficient events (2 < 10); descriptive only |
| B200 | 1 | 7 | -2.376 | n/a | 0.016 | 0.094 | False | insufficient events (7 < 10); descriptive only |
| B200 | 5 | 6 | -2.523 | n/a | 0.312 | 1.000 | False | insufficient events (6 < 10); descriptive only |
| B200 | 20 | 3 | -4.257 | n/a | 1.000 | 1.000 | False | insufficient events (3 < 10); descriptive only |

## Family W: walk-forward forecasts against naive baselines

Baselines: B0 zero excess return; B1 expanding mean. R2 OS: out-of-sample R-squared of the model relative to each baseline. CW p: Clark-West one-sided p-value; Holm over the 18 models uses the larger of the two.

| signal | h | OOS | R2 OS vs B0 | R2 OS vs B1 | CW p B0 | CW p B1 | hit rate | p Holm | passes | note |
|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 70 | -0.120 | -0.102 | 0.781 | 0.812 | 0.486 | 1.000 | False | 70 out-of-sample forecasts < 120 required |
| level_h100 | 5 | 62 | -0.043 | -0.029 | 0.259 | 0.448 | 0.710 | 1.000 | False | 62 out-of-sample forecasts < 120 required |
| level_h100 | 20 | 32 | -0.980 | -0.276 | n/a | n/a | 0.656 | n/a | False | 32 out-of-sample forecasts < 120 required |
| level_b200 | 1 | 70 | -0.064 | -0.047 | 0.033 | 0.017 | 0.529 | 0.599 | False | 70 out-of-sample forecasts < 120 required |
| level_b200 | 5 | 62 | -0.003 | 0.012 | 0.202 | 0.052 | 0.710 | 1.000 | False | 62 out-of-sample forecasts < 120 required |
| level_b200 | 20 | 32 | -0.620 | -0.044 | n/a | n/a | 0.688 | n/a | False | 32 out-of-sample forecasts < 120 required |
| disp_h100 | 1 | 70 | -0.048 | -0.031 | 0.882 | 0.959 | 0.471 | 1.000 | False | 70 out-of-sample forecasts < 120 required |
| disp_h100 | 5 | 62 | -0.035 | -0.020 | 0.355 | 0.848 | 0.629 | 1.000 | False | 62 out-of-sample forecasts < 120 required |
| disp_h100 | 20 | 32 | -0.514 | 0.024 | n/a | n/a | 0.688 | n/a | False | 32 out-of-sample forecasts < 120 required |
| disp_b200 | 1 | 70 | -0.043 | -0.027 | 0.301 | 0.247 | 0.529 | 1.000 | False | 70 out-of-sample forecasts < 120 required |
| disp_b200 | 5 | 62 | -0.018 | -0.004 | 0.265 | 0.369 | 0.677 | 1.000 | False | 62 out-of-sample forecasts < 120 required |
| disp_b200 | 20 | 32 | -0.637 | -0.055 | n/a | n/a | 0.688 | n/a | False | 32 out-of-sample forecasts < 120 required |
| avail_h100 | 1 | 70 | -0.585 | -0.560 | 0.471 | 0.490 | 0.486 | 1.000 | False | 70 out-of-sample forecasts < 120 required |
| avail_h100 | 5 | 62 | -11.935 | -11.751 | 0.538 | 0.616 | 0.629 | 1.000 | False | 62 out-of-sample forecasts < 120 required |
| avail_h100 | 20 | 32 | -27.367 | -17.280 | n/a | n/a | 0.531 | n/a | False | 32 out-of-sample forecasts < 120 required |
| avail_b200 | 1 | 70 | -0.097 | -0.079 | 0.845 | 0.849 | 0.500 | 1.000 | False | 70 out-of-sample forecasts < 120 required |
| avail_b200 | 5 | 62 | 0.004 | 0.018 | 0.180 | 0.039 | 0.645 | 1.000 | False | 62 out-of-sample forecasts < 120 required |
| avail_b200 | 20 | 32 | -0.632 | -0.052 | n/a | n/a | 0.719 | n/a | False | 32 out-of-sample forecasts < 120 required |

## Gate G3: long-short strategy on the walk-forward forecasts, net of costs

Trades only when the forecast exceeds the round-trip cost. Mean net return per window in %, by cost multiple. Costs are assumptions (docs/claim4_plan.md section 7): 15 bps per side for stocks, 3 bps for XLK, 1 bp fees on sells, borrow 5.0% a year on short stocks and 0.5% on the short benchmark.

| signal | h | windows | trades | Sharpe | 95% CI | passes | 0x | 0.5x | 1x | 2x | 4x |
|---|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 70 | 11 | -2.243 | [-5.36, 1.04] | False | -0.072 | -0.103 | -0.135 | -0.197 | -0.322 |
| level_h100 | 5 | 62 | 55 | 0.898 | [-1.84, 4.80] | False | 1.250 | 1.037 | 0.825 | 0.400 | -0.450 |
| level_h100 | 20 | 32 | 32 | 0.646 | n/a | False | 2.179 | 1.796 | 1.413 | 0.647 | -0.884 |
| level_b200 | 1 | 70 | 10 | 2.581 | [-1.48, 5.53] | False | 0.169 | 0.141 | 0.112 | 0.055 | -0.059 |
| level_b200 | 5 | 62 | 56 | 1.097 | [-1.69, 5.13] | False | 1.450 | 1.234 | 1.017 | 0.584 | -0.281 |
| level_b200 | 20 | 32 | 32 | 0.940 | n/a | False | 2.785 | 2.396 | 2.008 | 1.231 | -0.323 |
| disp_h100 | 1 | 70 | 5 | -2.708 | [-5.44, 1.16] | False | -0.120 | -0.135 | -0.149 | -0.177 | -0.235 |
| disp_h100 | 5 | 62 | 54 | 0.653 | [-2.12, 4.47] | False | 1.025 | 0.818 | 0.610 | 0.196 | -0.633 |
| disp_h100 | 20 | 32 | 32 | 0.940 | n/a | False | 2.785 | 2.396 | 2.008 | 1.231 | -0.323 |
| disp_b200 | 1 | 70 | 11 | -0.973 | [-3.95, 2.87] | False | 0.003 | -0.028 | -0.059 | -0.121 | -0.245 |
| disp_b200 | 5 | 62 | 55 | 1.048 | [-1.76, 5.06] | False | 1.397 | 1.184 | 0.972 | 0.547 | -0.303 |
| disp_b200 | 20 | 32 | 32 | 0.940 | n/a | False | 2.785 | 2.396 | 2.008 | 1.231 | -0.323 |
| avail_h100 | 1 | 70 | 12 | -1.526 | [-4.20, 1.40] | False | -0.048 | -0.082 | -0.116 | -0.183 | -0.319 |
| avail_h100 | 5 | 62 | 54 | 0.579 | [-1.83, 3.79] | False | 0.957 | 0.750 | 0.542 | 0.128 | -0.701 |
| avail_h100 | 20 | 32 | 31 | -0.166 | n/a | False | 0.322 | -0.026 | -0.374 | -1.071 | -2.465 |
| avail_b200 | 1 | 70 | 10 | -1.361 | [-4.07, 1.61] | False | -0.043 | -0.071 | -0.100 | -0.156 | -0.269 |
| avail_b200 | 5 | 62 | 54 | 0.965 | [-1.71, 4.75] | False | 1.311 | 1.103 | 0.895 | 0.479 | -0.353 |
| avail_b200 | 20 | 32 | 31 | 0.975 | n/a | False | 2.826 | 2.450 | 2.074 | 1.321 | -0.184 |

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
| neocloud | level_h100 | 1 | 90 | 45 | 0.131 | 0.065 | [-0.24, 0.28] | 0.524 | 0.745 | 0.544 | False |  |
| neocloud | level_h100 | 5 | 86 | 42 | 0.321 | 0.051 | [-0.22, 0.21] | 0.563 | 0.753 | 0.654 | False |  |
| neocloud | level_h100 | 20 | 71 | 33 | 0.429 | 0.055 | [-0.24, 0.16] | 0.290 | 0.492 | 0.303 | False |  |
| neocloud | level_b200 | 1 | 90 | 28 | -0.746 | -0.297 | [-0.41, -0.18] | 0.000 | 0.009 | 0.011 | True |  |
| neocloud | level_b200 | 5 | 86 | 28 | -0.952 | -0.154 | [-0.25, -0.05] | 0.002 | 0.044 | 0.218 | False |  |
| neocloud | level_b200 | 20 | 71 | 26 | -1.200 | -0.156 | [-0.30, 0.06] | 0.070 | 0.293 | 0.273 | False |  |
| neocloud | disp_h100 | 1 | 90 | 62 | 0.024 | 0.019 | [-0.19, 0.26] | 0.870 | 0.921 | 0.811 | False |  |
| neocloud | disp_h100 | 5 | 86 | 59 | -0.189 | -0.059 | [-0.24, 0.11] | 0.461 | 0.673 | 0.449 | False |  |
| neocloud | disp_h100 | 20 | 71 | 54 | -0.616 | -0.126 | [-0.22, 0.01] | 0.008 | 0.103 | 0.030 | False |  |
| neocloud | disp_b200 | 1 | 90 | 20 | 0.228 | 0.204 | [-0.05, 0.39] | 0.016 | 0.122 | 0.056 | False |  |
| neocloud | disp_b200 | 5 | 86 | 18 | 0.273 | 0.096 | [-0.06, 0.21] | 0.045 | 0.260 | 0.410 | False |  |
| neocloud | disp_b200 | 20 | 71 | 15 | 0.310 | 0.087 | [-0.15, 0.27] | 0.286 | 0.492 | 0.485 | False |  |
| neocloud | avail_h100 | 1 | 90 | 31 | -0.003 | -0.027 | [-0.27, 0.23] | 0.837 | 0.904 | 0.844 | False |  |
| neocloud | avail_h100 | 5 | 86 | 29 | -0.028 | -0.097 | [-0.21, 0.03] | 0.130 | 0.370 | 0.179 | False |  |
| neocloud | avail_h100 | 20 | 71 | 23 | -0.031 | -0.078 | [-0.21, -0.00] | 0.097 | 0.328 | 0.182 | False |  |
| neocloud | avail_b200 | 1 | 90 | 26 | -0.005 | -0.040 | [-0.28, 0.21] | 0.765 | 0.885 | 0.722 | False |  |
| neocloud | avail_b200 | 5 | 86 | 24 | -0.029 | -0.101 | [-0.22, 0.03] | 0.112 | 0.335 | 0.167 | False |  |
| neocloud | avail_b200 | 20 | 71 | 18 | -0.034 | -0.086 | [-0.19, -0.01] | 0.048 | 0.260 | 0.152 | False |  |
| gpu_semis | level_h100 | 1 | 90 | 45 | 0.004 | 0.006 | [-0.17, 0.13] | 0.935 | 0.938 | 0.956 | False |  |
| gpu_semis | level_h100 | 5 | 86 | 42 | 0.328 | 0.112 | [-0.08, 0.26] | 0.087 | 0.328 | 0.449 | False |  |
| gpu_semis | level_h100 | 20 | 71 | 33 | 0.314 | 0.071 | [-0.19, 0.22] | 0.225 | 0.435 | 0.152 | False |  |
| gpu_semis | level_b200 | 1 | 90 | 28 | -0.191 | -0.209 | [-0.43, -0.02] | 0.108 | 0.335 | 0.089 | False |  |
| gpu_semis | level_b200 | 5 | 86 | 28 | -0.192 | -0.066 | [-0.18, 0.10] | 0.261 | 0.486 | 0.705 | False |  |
| gpu_semis | level_b200 | 20 | 71 | 26 | -0.614 | -0.140 | [-0.30, 0.11] | 0.144 | 0.388 | 0.455 | False |  |
| gpu_semis | disp_h100 | 1 | 90 | 62 | -0.004 | -0.008 | [-0.18, 0.20] | 0.938 | 0.938 | 0.922 | False |  |
| gpu_semis | disp_h100 | 5 | 86 | 59 | -0.052 | -0.035 | [-0.24, 0.16] | 0.708 | 0.869 | 0.667 | False |  |
| gpu_semis | disp_h100 | 20 | 71 | 54 | -0.300 | -0.108 | [-0.21, 0.05] | 0.016 | 0.122 | 0.061 | False |  |
| gpu_semis | disp_b200 | 1 | 90 | 20 | 0.063 | 0.155 | [-0.12, 0.39] | 0.214 | 0.435 | 0.200 | False |  |
| gpu_semis | disp_b200 | 5 | 86 | 18 | 0.071 | 0.053 | [-0.13, 0.17] | 0.408 | 0.618 | 0.718 | False |  |
| gpu_semis | disp_b200 | 20 | 71 | 15 | 0.206 | 0.101 | [-0.13, 0.27] | 0.198 | 0.435 | 0.515 | False |  |
| gpu_semis | avail_h100 | 1 | 90 | 31 | -0.003 | -0.071 | [-0.32, 0.20] | 0.597 | 0.753 | 0.456 | False |  |
| gpu_semis | avail_h100 | 5 | 86 | 29 | -0.024 | -0.180 | [-0.34, -0.01] | 0.061 | 0.275 | 0.013 | False |  |
| gpu_semis | avail_h100 | 20 | 71 | 23 | -0.015 | -0.067 | [-0.21, 0.02] | 0.173 | 0.424 | 0.121 | False |  |
| gpu_semis | avail_b200 | 1 | 90 | 26 | -0.003 | -0.072 | [-0.32, 0.20] | 0.600 | 0.753 | 0.411 | False |  |
| gpu_semis | avail_b200 | 5 | 86 | 24 | -0.024 | -0.179 | [-0.34, -0.01] | 0.060 | 0.275 | 0.013 | False |  |
| gpu_semis | avail_b200 | 20 | 71 | 18 | -0.017 | -0.078 | [-0.21, 0.00] | 0.097 | 0.328 | 0.121 | False |  |
| power_capacity | level_h100 | 1 | 90 | 45 | 0.020 | 0.016 | [-0.17, 0.16] | 0.833 | 0.904 | 0.911 | False |  |
| power_capacity | level_h100 | 5 | 86 | 42 | 0.287 | 0.077 | [-0.11, 0.22] | 0.301 | 0.492 | 0.526 | False |  |
| power_capacity | level_h100 | 20 | 71 | 33 | 0.750 | 0.188 | [0.02, 0.31] | 0.000 | 0.003 | 0.030 | True |  |
| power_capacity | level_b200 | 1 | 90 | 28 | -0.334 | -0.217 | [-0.36, -0.08] | 0.012 | 0.122 | 0.033 | False |  |
| power_capacity | level_b200 | 5 | 86 | 28 | -0.108 | -0.030 | [-0.19, 0.07] | 0.577 | 0.753 | 0.859 | False |  |
| power_capacity | level_b200 | 20 | 71 | 26 | 0.258 | 0.065 | [-0.11, 0.30] | 0.565 | 0.753 | 0.727 | False |  |
| power_capacity | disp_h100 | 1 | 90 | 62 | 0.080 | 0.104 | [-0.14, 0.36] | 0.412 | 0.618 | 0.378 | False |  |
| power_capacity | disp_h100 | 5 | 86 | 59 | 0.013 | 0.007 | [-0.18, 0.18] | 0.937 | 0.938 | 0.885 | False |  |
| power_capacity | disp_h100 | 20 | 71 | 54 | -0.337 | -0.135 | [-0.28, 0.06] | 0.027 | 0.183 | 0.091 | False |  |
| power_capacity | disp_b200 | 1 | 90 | 20 | 0.060 | 0.087 | [-0.15, 0.25] | 0.340 | 0.540 | 0.456 | False |  |
| power_capacity | disp_b200 | 5 | 86 | 18 | 0.029 | 0.017 | [-0.11, 0.14] | 0.770 | 0.885 | 0.885 | False |  |
| power_capacity | disp_b200 | 20 | 71 | 15 | -0.237 | -0.129 | [-0.39, 0.08] | 0.292 | 0.492 | 0.333 | False |  |
| power_capacity | avail_h100 | 1 | 90 | 31 | -0.002 | -0.029 | [-0.25, 0.19] | 0.808 | 0.904 | 0.789 | False |  |
| power_capacity | avail_h100 | 5 | 86 | 29 | -0.015 | -0.086 | [-0.22, 0.07] | 0.215 | 0.435 | 0.231 | False |  |
| power_capacity | avail_h100 | 20 | 71 | 23 | -0.019 | -0.093 | [-0.25, 0.12] | 0.197 | 0.435 | 0.091 | False |  |
| power_capacity | avail_b200 | 1 | 90 | 26 | -0.003 | -0.041 | [-0.26, 0.19] | 0.740 | 0.885 | 0.722 | False |  |
| power_capacity | avail_b200 | 5 | 86 | 24 | -0.015 | -0.086 | [-0.22, 0.07] | 0.219 | 0.435 | 0.205 | False |  |
| power_capacity | avail_b200 | 20 | 71 | 18 | -0.021 | -0.103 | [-0.25, 0.12] | 0.157 | 0.404 | 0.091 | False |  |

## Diagnostic: cross-correlogram (descriptive, not a test)

corr(signal at session t, basket excess return of session t+k). k < 0: returns realized before the signal was known; k = 0 is the predictive test.

| k | level_b200 | level_h100 |
|---|---|---|
| -5 | 0.04 [-0.10, 0.20] | 0.01 [-0.19, 0.21] |
| -4 | 0.00 [-0.08, 0.09] | -0.19 [-0.36, -0.00] |
| -3 | -0.12 [-0.24, 0.05] | -0.12 [-0.31, 0.09] |
| -2 | -0.20 [-0.35, -0.03] | -0.08 [-0.27, 0.09] |
| -1 | -0.05 [-0.36, 0.22] | -0.05 [-0.28, 0.21] |
| 0 | -0.28 [-0.42, -0.14] | 0.04 [-0.21, 0.22] |
| 1 | -0.09 [-0.28, 0.11] | 0.04 [-0.19, 0.23] |
| 2 | 0.09 [-0.05, 0.24] | 0.12 [-0.02, 0.30] |
| 3 | 0.01 [-0.18, 0.22] | 0.11 [-0.10, 0.27] |
| 4 | -0.05 [-0.28, 0.11] | 0.17 [-0.21, 0.37] |
| 5 | -0.00 [-0.11, 0.13] | 0.05 [-0.20, 0.22] |

