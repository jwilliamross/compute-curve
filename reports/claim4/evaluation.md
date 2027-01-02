# Claim 4 evaluation: does our GPU rental index lead compute-linked equities?

Generated 2027-01-02T03:41:39.327317+00:00. Pre-registration: `docs/claim4_plan.md`. Tests and evaluations declared for claim 4: 114; variant entries project-wide: 66.

Bars: Alpaca market data API, SIP feed, adjusted for splits and dividends. Bars are not stored in the repository (D29); manifest `reports/claim4/data_manifest.json`, SHA-256 `6bf03c450287b9f3...`. Index: fixed-panel history series built from gpurentalprices.com data (CC BY 4.0, "GPU rental price data by gpurentalprices.com").

This report shows aggregate statistics only. Outcome: category-balanced basket of 21 compute-linked stocks minus XLK, from the open after the signal to the close h sessions later.

## Verdict

- **No signal passed the validation gate. The paper strategy stays in shadow mode.**
- Family P (primary lead-lag): 0 of 18 tests pass after Holm and the permutation check.
- Family E (event study): 0 of 6 pass; events per GPU and horizon range from 2 to 12 (minimum for inference: 10).
- Family W (walk-forward): 0 of 18 pass; at most 73 out-of-sample forecasts (minimum: 120).
- Family S (bucket baskets, secondary): 2 of 54 pass at a false discovery rate of 10%.

## Sample and power

| horizon (sessions) | windows | first | last | MDE |rho|, alpha 0.05 | MDE |rho|, Holm first step |
|---|---|---|---|---|---|
| 1 | 93 | 2026-08-20 | 2026-12-31 | 0.29 | 0.38 |
| 5 | 89 | 2026-08-20 | 2026-12-24 | 0.29 | 0.39 |
| 20 | 74 | 2026-08-20 | 2026-12-03 | 0.32 | 0.43 |

MDE: smallest correlation detectable with 80% power (Fisher z). Windows overlap for h > 1, so the effective sample is smaller still. Realistic predictive correlations for daily returns are 0.1 or less; detecting 0.1 after Holm needs about 1,463 sessions.

## Family P: lead-lag, basket minus benchmark (primary)

Slope: excess return in % for a signal change of 0.01. rho: Pearson correlation with a 95% block-bootstrap interval. p HAC: Newey-West t-test; p Holm: adjusted over the 18 tests; p perm: circular-shift permutation.

| signal | h | n | non-zero | slope | rho | rho 95% CI | p HAC | p adj | p perm | passes | note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 93 | 45 | 0.056 | 0.045 | [-0.22, 0.23] | 0.605 | 1.000 | 0.677 | False |  |
| level_h100 | 5 | 89 | 44 | 0.189 | 0.052 | [-0.15, 0.19] | 0.504 | 1.000 | 0.679 | False |  |
| level_h100 | 20 | 74 | 35 | 0.524 | 0.108 | [-0.17, 0.24] | 0.022 | 0.359 | 0.139 | False |  |
| level_b200 | 1 | 93 | 28 | -0.416 | -0.274 | [-0.41, -0.13] | 0.004 | 0.073 | 0.011 | False |  |
| level_b200 | 5 | 89 | 28 | -0.410 | -0.104 | [-0.21, 0.00] | 0.045 | 0.680 | 0.383 | False |  |
| level_b200 | 20 | 74 | 27 | -0.449 | -0.094 | [-0.26, 0.18] | 0.320 | 1.000 | 0.667 | False |  |
| disp_h100 | 1 | 93 | 64 | 0.031 | 0.042 | [-0.17, 0.28] | 0.723 | 1.000 | 0.645 | False |  |
| disp_h100 | 5 | 89 | 61 | -0.059 | -0.030 | [-0.21, 0.12] | 0.702 | 1.000 | 0.728 | False |  |
| disp_h100 | 20 | 74 | 56 | -0.363 | -0.135 | [-0.22, 0.02] | 0.001 | 0.017 | 0.083 | False |  |
| disp_b200 | 1 | 93 | 21 | 0.121 | 0.180 | [-0.08, 0.36] | 0.055 | 0.775 | 0.086 | False |  |
| disp_b200 | 5 | 89 | 19 | 0.097 | 0.055 | [-0.10, 0.16] | 0.309 | 1.000 | 0.556 | False |  |
| disp_b200 | 20 | 74 | 17 | 0.062 | 0.028 | [-0.19, 0.23] | 0.763 | 1.000 | 0.833 | False |  |
| avail_h100 | 1 | 93 | 32 | -0.003 | -0.038 | [-0.26, 0.20] | 0.761 | 1.000 | 0.731 | False |  |
| avail_h100 | 5 | 89 | 30 | -0.023 | -0.123 | [-0.24, 0.00] | 0.068 | 0.825 | 0.074 | False |  |
| avail_h100 | 20 | 74 | 24 | -0.023 | -0.097 | [-0.31, 0.01] | 0.129 | 1.000 | 0.139 | False |  |
| avail_b200 | 1 | 93 | 26 | -0.003 | -0.050 | [-0.26, 0.19] | 0.694 | 1.000 | 0.667 | False |  |
| avail_b200 | 5 | 89 | 25 | -0.023 | -0.125 | [-0.25, 0.00] | 0.063 | 0.825 | 0.062 | False |  |
| avail_b200 | 20 | 74 | 19 | -0.025 | -0.106 | [-0.29, 0.00] | 0.074 | 0.825 | 0.028 | False |  |

## Family E: event study on index moves of 2% or more

| GPU | h | events | mean signed CAR % | 95% CI % | p sign-flip | p Holm | passes | note |
|---|---|---|---|---|---|---|---|---|
| H100 | 1 | 12 | -0.171 | [-1.72, 1.31] | 0.833 | 1.000 | False |  |
| H100 | 5 | 7 | 2.183 | n/a | 0.281 | 1.000 | False | insufficient events (7 < 10); descriptive only |
| H100 | 20 | 2 | 1.965 | n/a | 0.500 | 1.000 | False | insufficient events (2 < 10); descriptive only |
| B200 | 1 | 7 | -2.376 | n/a | 0.016 | 0.094 | False | insufficient events (7 < 10); descriptive only |
| B200 | 5 | 6 | -2.523 | n/a | 0.312 | 1.000 | False | insufficient events (6 < 10); descriptive only |
| B200 | 20 | 4 | -0.728 | n/a | 1.000 | 1.000 | False | insufficient events (4 < 10); descriptive only |

## Family W: walk-forward forecasts against naive baselines

Baselines: B0 zero excess return; B1 expanding mean. R2 OS: out-of-sample R-squared of the model relative to each baseline. CW p: Clark-West one-sided p-value; Holm over the 18 models uses the larger of the two.

| signal | h | OOS | R2 OS vs B0 | R2 OS vs B1 | CW p B0 | CW p B1 | hit rate | p Holm | passes | note |
|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 73 | -0.113 | -0.099 | 0.758 | 0.810 | 0.507 | 1.000 | False | 73 out-of-sample forecasts < 120 required |
| level_h100 | 5 | 65 | -0.043 | -0.034 | 0.255 | 0.493 | 0.708 | 1.000 | False | 65 out-of-sample forecasts < 120 required |
| level_h100 | 20 | 35 | -0.904 | -0.274 | n/a | n/a | 0.686 | n/a | False | 35 out-of-sample forecasts < 120 required |
| level_b200 | 1 | 73 | -0.062 | -0.049 | 0.034 | 0.019 | 0.521 | 0.609 | False | 73 out-of-sample forecasts < 120 required |
| level_b200 | 5 | 65 | 0.003 | 0.011 | 0.185 | 0.056 | 0.723 | 1.000 | False | 65 out-of-sample forecasts < 120 required |
| level_b200 | 20 | 35 | -0.556 | -0.042 | n/a | n/a | 0.714 | n/a | False | 35 out-of-sample forecasts < 120 required |
| disp_h100 | 1 | 73 | -0.044 | -0.031 | 0.861 | 0.960 | 0.493 | 1.000 | False | 73 out-of-sample forecasts < 120 required |
| disp_h100 | 5 | 65 | -0.030 | -0.021 | 0.332 | 0.865 | 0.646 | 1.000 | False | 65 out-of-sample forecasts < 120 required |
| disp_h100 | 20 | 35 | -0.453 | 0.027 | n/a | n/a | 0.714 | n/a | False | 35 out-of-sample forecasts < 120 required |
| disp_b200 | 1 | 73 | -0.036 | -0.023 | 0.268 | 0.230 | 0.548 | 1.000 | False | 73 out-of-sample forecasts < 120 required |
| disp_b200 | 5 | 65 | -0.015 | -0.006 | 0.252 | 0.413 | 0.692 | 1.000 | False | 65 out-of-sample forecasts < 120 required |
| disp_b200 | 20 | 35 | -0.591 | -0.065 | n/a | n/a | 0.714 | n/a | False | 35 out-of-sample forecasts < 120 required |
| avail_h100 | 1 | 73 | -0.565 | -0.545 | 0.452 | 0.491 | 0.507 | 1.000 | False | 73 out-of-sample forecasts < 120 required |
| avail_h100 | 5 | 65 | -11.822 | -11.712 | 0.531 | 0.615 | 0.646 | 1.000 | False | 65 out-of-sample forecasts < 120 required |
| avail_h100 | 20 | 35 | -25.715 | -16.878 | n/a | n/a | 0.571 | n/a | False | 35 out-of-sample forecasts < 120 required |
| avail_b200 | 1 | 73 | -0.091 | -0.077 | 0.827 | 0.849 | 0.521 | 1.000 | False | 73 out-of-sample forecasts < 120 required |
| avail_b200 | 5 | 65 | 0.010 | 0.019 | 0.161 | 0.037 | 0.662 | 1.000 | False | 65 out-of-sample forecasts < 120 required |
| avail_b200 | 20 | 35 | -0.570 | -0.050 | n/a | n/a | 0.743 | n/a | False | 35 out-of-sample forecasts < 120 required |

## Gate G3: long-short strategy on the walk-forward forecasts, net of costs

Trades only when the forecast exceeds the round-trip cost. Mean net return per window in %, by cost multiple. Costs are assumptions (docs/claim4_plan.md section 7): 15 bps per side for stocks, 3 bps for XLK, 1 bp fees on sells, borrow 5.0% a year on short stocks and 0.5% on the short benchmark.

| signal | h | windows | trades | Sharpe | 95% CI | passes | 0x | 0.5x | 1x | 2x | 4x |
|---|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 73 | 11 | -2.197 | [-5.10, 1.23] | False | -0.069 | -0.099 | -0.129 | -0.189 | -0.308 |
| level_h100 | 5 | 65 | 58 | 0.861 | [-1.76, 4.70] | False | 1.203 | 0.989 | 0.776 | 0.350 | -0.502 |
| level_h100 | 20 | 35 | 35 | 0.805 | n/a | False | 2.476 | 2.093 | 1.709 | 0.943 | -0.590 |
| level_b200 | 1 | 73 | 10 | 2.527 | [-1.32, 5.63] | False | 0.162 | 0.135 | 0.107 | 0.053 | -0.056 |
| level_b200 | 5 | 65 | 59 | 1.189 | [-1.57, 5.39] | False | 1.513 | 1.295 | 1.078 | 0.643 | -0.227 |
| level_b200 | 20 | 35 | 35 | 1.089 | n/a | False | 3.030 | 2.642 | 2.253 | 1.477 | -0.077 |
| disp_h100 | 1 | 73 | 5 | -2.651 | [-5.33, 1.14] | False | -0.115 | -0.129 | -0.143 | -0.170 | -0.225 |
| disp_h100 | 5 | 65 | 57 | 0.755 | [-2.02, 4.49] | False | 1.107 | 0.898 | 0.690 | 0.272 | -0.563 |
| disp_h100 | 20 | 35 | 35 | 1.089 | n/a | False | 3.030 | 2.642 | 2.253 | 1.477 | -0.077 |
| disp_b200 | 1 | 73 | 11 | -0.953 | [-3.86, 2.80] | False | 0.003 | -0.027 | -0.057 | -0.116 | -0.235 |
| disp_b200 | 5 | 65 | 57 | 1.085 | [-1.66, 5.16] | False | 1.402 | 1.192 | 0.982 | 0.562 | -0.279 |
| disp_b200 | 20 | 35 | 35 | 1.089 | n/a | False | 3.030 | 2.642 | 2.253 | 1.477 | -0.077 |
| avail_h100 | 1 | 73 | 12 | -1.494 | [-4.29, 1.45] | False | -0.046 | -0.078 | -0.111 | -0.176 | -0.306 |
| avail_h100 | 5 | 65 | 57 | 0.682 | [-1.76, 3.94] | False | 1.042 | 0.834 | 0.625 | 0.207 | -0.628 |
| avail_h100 | 20 | 35 | 34 | 0.034 | n/a | False | 0.779 | 0.427 | 0.075 | -0.628 | -2.036 |
| avail_b200 | 1 | 73 | 10 | -1.333 | [-4.14, 1.81] | False | -0.041 | -0.069 | -0.096 | -0.150 | -0.258 |
| avail_b200 | 5 | 65 | 57 | 1.060 | [-1.61, 4.95] | False | 1.380 | 1.170 | 0.961 | 0.542 | -0.296 |
| avail_b200 | 20 | 35 | 34 | 1.122 | n/a | False | 3.068 | 2.691 | 2.314 | 1.559 | 0.050 |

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
| neocloud | level_h100 | 1 | 93 | 45 | 0.138 | 0.067 | [-0.25, 0.27] | 0.504 | 0.736 | 0.602 | False |  |
| neocloud | level_h100 | 5 | 89 | 44 | 0.228 | 0.040 | [-0.18, 0.19] | 0.629 | 0.809 | 0.691 | False |  |
| neocloud | level_h100 | 20 | 74 | 35 | 0.473 | 0.062 | [-0.24, 0.19] | 0.260 | 0.502 | 0.306 | False |  |
| neocloud | level_b200 | 1 | 93 | 28 | -0.732 | -0.288 | [-0.40, -0.16] | 0.000 | 0.012 | 0.011 | True |  |
| neocloud | level_b200 | 5 | 89 | 28 | -0.942 | -0.152 | [-0.25, -0.05] | 0.003 | 0.034 | 0.123 | False |  |
| neocloud | level_b200 | 20 | 74 | 27 | -1.091 | -0.145 | [-0.29, 0.10] | 0.087 | 0.362 | 0.500 | False |  |
| neocloud | disp_h100 | 1 | 93 | 64 | 0.021 | 0.016 | [-0.19, 0.25] | 0.888 | 0.928 | 0.882 | False |  |
| neocloud | disp_h100 | 5 | 89 | 61 | -0.180 | -0.058 | [-0.24, 0.09] | 0.442 | 0.681 | 0.432 | False |  |
| neocloud | disp_h100 | 20 | 74 | 56 | -0.556 | -0.132 | [-0.20, -0.01] | 0.001 | 0.013 | 0.111 | False |  |
| neocloud | disp_b200 | 1 | 93 | 21 | 0.234 | 0.207 | [-0.03, 0.38] | 0.013 | 0.103 | 0.032 | False |  |
| neocloud | disp_b200 | 5 | 89 | 19 | 0.246 | 0.089 | [-0.06, 0.20] | 0.064 | 0.289 | 0.346 | False |  |
| neocloud | disp_b200 | 20 | 74 | 17 | 0.242 | 0.070 | [-0.15, 0.26] | 0.405 | 0.661 | 0.667 | False |  |
| neocloud | avail_h100 | 1 | 93 | 32 | -0.003 | -0.026 | [-0.27, 0.23] | 0.844 | 0.912 | 0.860 | False |  |
| neocloud | avail_h100 | 5 | 89 | 30 | -0.028 | -0.098 | [-0.21, 0.02] | 0.130 | 0.377 | 0.099 | False |  |
| neocloud | avail_h100 | 20 | 74 | 24 | -0.032 | -0.086 | [-0.29, -0.01] | 0.120 | 0.377 | 0.139 | False |  |
| neocloud | avail_b200 | 1 | 93 | 26 | -0.005 | -0.039 | [-0.27, 0.22] | 0.767 | 0.882 | 0.774 | False |  |
| neocloud | avail_b200 | 5 | 89 | 25 | -0.029 | -0.102 | [-0.22, 0.02] | 0.112 | 0.377 | 0.123 | False |  |
| neocloud | avail_b200 | 20 | 74 | 19 | -0.035 | -0.094 | [-0.26, -0.02] | 0.064 | 0.289 | 0.111 | False |  |
| gpu_semis | level_h100 | 1 | 93 | 45 | 0.006 | 0.008 | [-0.18, 0.13] | 0.911 | 0.928 | 0.946 | False |  |
| gpu_semis | level_h100 | 5 | 89 | 44 | 0.181 | 0.068 | [-0.12, 0.23] | 0.388 | 0.654 | 0.556 | False |  |
| gpu_semis | level_h100 | 20 | 74 | 35 | 0.303 | 0.070 | [-0.19, 0.22] | 0.221 | 0.458 | 0.361 | False |  |
| gpu_semis | level_b200 | 1 | 93 | 28 | -0.187 | -0.204 | [-0.43, -0.01] | 0.115 | 0.377 | 0.075 | False |  |
| gpu_semis | level_b200 | 5 | 89 | 28 | -0.182 | -0.063 | [-0.18, 0.10] | 0.287 | 0.517 | 0.580 | False |  |
| gpu_semis | level_b200 | 20 | 74 | 27 | -0.594 | -0.139 | [-0.30, 0.13] | 0.135 | 0.377 | 0.528 | False |  |
| gpu_semis | disp_h100 | 1 | 93 | 64 | -0.006 | -0.012 | [-0.18, 0.19] | 0.905 | 0.928 | 0.914 | False |  |
| gpu_semis | disp_h100 | 5 | 89 | 61 | -0.041 | -0.028 | [-0.23, 0.15] | 0.745 | 0.882 | 0.642 | False |  |
| gpu_semis | disp_h100 | 20 | 74 | 56 | -0.269 | -0.112 | [-0.19, 0.03] | 0.004 | 0.045 | 0.083 | False |  |
| gpu_semis | disp_b200 | 1 | 93 | 21 | 0.065 | 0.158 | [-0.10, 0.40] | 0.199 | 0.457 | 0.118 | False |  |
| gpu_semis | disp_b200 | 5 | 89 | 19 | 0.041 | 0.032 | [-0.16, 0.16] | 0.652 | 0.819 | 0.827 | False |  |
| gpu_semis | disp_b200 | 20 | 74 | 17 | 0.170 | 0.086 | [-0.13, 0.27] | 0.287 | 0.517 | 0.667 | False |  |
| gpu_semis | avail_h100 | 1 | 93 | 32 | -0.003 | -0.069 | [-0.31, 0.18] | 0.602 | 0.792 | 0.419 | False |  |
| gpu_semis | avail_h100 | 5 | 89 | 30 | -0.025 | -0.184 | [-0.35, -0.01] | 0.056 | 0.289 | 0.012 | False |  |
| gpu_semis | avail_h100 | 20 | 74 | 24 | -0.013 | -0.062 | [-0.26, 0.02] | 0.220 | 0.458 | 0.278 | False |  |
| gpu_semis | avail_b200 | 1 | 93 | 26 | -0.003 | -0.071 | [-0.32, 0.20] | 0.601 | 0.792 | 0.387 | False |  |
| gpu_semis | avail_b200 | 5 | 89 | 25 | -0.025 | -0.183 | [-0.35, -0.02] | 0.055 | 0.289 | 0.012 | False |  |
| gpu_semis | avail_b200 | 20 | 74 | 19 | -0.016 | -0.073 | [-0.25, 0.00] | 0.125 | 0.377 | 0.222 | False |  |
| power_capacity | level_h100 | 1 | 93 | 45 | 0.023 | 0.018 | [-0.18, 0.17] | 0.809 | 0.896 | 0.871 | False |  |
| power_capacity | level_h100 | 5 | 89 | 44 | 0.157 | 0.046 | [-0.13, 0.19] | 0.527 | 0.748 | 0.691 | False |  |
| power_capacity | level_h100 | 20 | 74 | 35 | 0.796 | 0.203 | [0.03, 0.34] | 0.000 | 0.001 | 0.028 | True |  |
| power_capacity | level_b200 | 1 | 93 | 28 | -0.328 | -0.211 | [-0.35, -0.07] | 0.013 | 0.103 | 0.043 | False |  |
| power_capacity | level_b200 | 5 | 89 | 28 | -0.107 | -0.029 | [-0.19, 0.08] | 0.581 | 0.792 | 0.790 | False |  |
| power_capacity | level_b200 | 20 | 74 | 27 | 0.340 | 0.088 | [-0.07, 0.35] | 0.462 | 0.692 | 0.583 | False |  |
| power_capacity | disp_h100 | 1 | 93 | 64 | 0.079 | 0.102 | [-0.14, 0.35] | 0.416 | 0.661 | 0.301 | False |  |
| power_capacity | disp_h100 | 5 | 89 | 61 | 0.046 | 0.025 | [-0.16, 0.19] | 0.760 | 0.882 | 0.753 | False |  |
| power_capacity | disp_h100 | 20 | 74 | 56 | -0.264 | -0.122 | [-0.24, 0.05] | 0.020 | 0.136 | 0.083 | False |  |
| power_capacity | disp_b200 | 1 | 93 | 21 | 0.064 | 0.093 | [-0.14, 0.25] | 0.299 | 0.521 | 0.387 | False |  |
| power_capacity | disp_b200 | 5 | 89 | 19 | 0.005 | 0.003 | [-0.14, 0.12] | 0.959 | 0.959 | 0.963 | False |  |
| power_capacity | disp_b200 | 20 | 74 | 17 | -0.226 | -0.127 | [-0.35, 0.08] | 0.260 | 0.502 | 0.306 | False |  |
| power_capacity | avail_h100 | 1 | 93 | 32 | -0.002 | -0.028 | [-0.23, 0.19] | 0.813 | 0.896 | 0.871 | False |  |
| power_capacity | avail_h100 | 5 | 89 | 30 | -0.015 | -0.089 | [-0.22, 0.07] | 0.200 | 0.457 | 0.222 | False |  |
| power_capacity | avail_h100 | 20 | 74 | 24 | -0.024 | -0.124 | [-0.34, 0.07] | 0.167 | 0.429 | 0.056 | False |  |
| power_capacity | avail_b200 | 1 | 93 | 26 | -0.003 | -0.040 | [-0.24, 0.18] | 0.741 | 0.882 | 0.720 | False |  |
| power_capacity | avail_b200 | 5 | 89 | 25 | -0.015 | -0.090 | [-0.22, 0.07] | 0.203 | 0.457 | 0.198 | False |  |
| power_capacity | avail_b200 | 20 | 74 | 19 | -0.025 | -0.131 | [-0.34, 0.07] | 0.140 | 0.377 | 0.056 | False |  |

## Diagnostic: cross-correlogram (descriptive, not a test)

corr(signal at session t, basket excess return of session t+k). k < 0: returns realized before the signal was known; k = 0 is the predictive test.

| k | level_b200 | level_h100 |
|---|---|---|
| -5 | 0.04 [-0.10, 0.20] | 0.02 [-0.19, 0.22] |
| -4 | 0.01 [-0.08, 0.10] | -0.18 [-0.35, 0.00] |
| -3 | -0.11 [-0.23, 0.05] | -0.11 [-0.29, 0.12] |
| -2 | -0.19 [-0.35, -0.03] | -0.08 [-0.28, 0.09] |
| -1 | -0.04 [-0.33, 0.23] | -0.04 [-0.28, 0.21] |
| 0 | -0.27 [-0.41, -0.13] | 0.05 [-0.22, 0.23] |
| 1 | -0.08 [-0.27, 0.10] | -0.00 [-0.20, 0.17] |
| 2 | 0.10 [-0.03, 0.24] | -0.00 [-0.21, 0.25] |
| 3 | 0.02 [-0.16, 0.23] | 0.03 [-0.16, 0.23] |
| 4 | -0.05 [-0.27, 0.12] | 0.14 [-0.18, 0.35] |
| 5 | 0.00 [-0.11, 0.13] | 0.05 [-0.19, 0.23] |

