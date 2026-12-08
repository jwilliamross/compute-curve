# Claim 4 evaluation: does our GPU rental index lead compute-linked equities?

Generated 2026-12-08T08:33:17.101637+00:00. Pre-registration: `docs/claim4_plan.md`. Tests and evaluations declared for claim 4: 114; variant entries project-wide: 66.

Bars: Alpaca market data API, SIP feed, adjusted for splits and dividends. Bars are not stored in the repository (D29); manifest `reports/claim4/data_manifest.json`, SHA-256 `ae0a1519f7c2bae1...`. Index: fixed-panel history series built from gpurentalprices.com data (CC BY 4.0, "GPU rental price data by gpurentalprices.com").

This report shows aggregate statistics only. Outcome: category-balanced basket of 21 compute-linked stocks minus XLK, from the open after the signal to the close h sessions later.

## Verdict

- **No signal passed the validation gate. The paper strategy stays in shadow mode.**
- Family P (primary lead-lag): 0 of 18 tests pass after Holm and the permutation check.
- Family E (event study): 0 of 6 pass; events per GPU and horizon range from 2 to 10 (minimum for inference: 10).
- Family W (walk-forward): 0 of 18 pass; at most 56 out-of-sample forecasts (minimum: 120).
- Family S (bucket baskets, secondary): 1 of 54 pass at a false discovery rate of 10%.

## Sample and power

| horizon (sessions) | windows | first | last | MDE |rho|, alpha 0.05 | MDE |rho|, Holm first step |
|---|---|---|---|---|---|
| 1 | 76 | 2026-08-20 | 2026-12-07 | 0.32 | 0.42 |
| 5 | 72 | 2026-08-20 | 2026-12-01 | 0.33 | 0.43 |
| 20 | 57 | 2026-08-20 | 2026-11-09 | 0.36 | 0.48 |

MDE: smallest correlation detectable with 80% power (Fisher z). Windows overlap for h > 1, so the effective sample is smaller still. Realistic predictive correlations for daily returns are 0.1 or less; detecting 0.1 after Holm needs about 1,463 sessions.

## Family P: lead-lag, basket minus benchmark (primary)

Slope: excess return in % for a signal change of 0.01. rho: Pearson correlation with a 95% block-bootstrap interval. p HAC: Newey-West t-test; p Holm: adjusted over the 18 tests; p perm: circular-shift permutation.

| signal | h | n | non-zero | slope | rho | rho 95% CI | p HAC | p adj | p perm | passes | note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 76 | 36 | -0.033 | -0.024 | [-0.26, 0.16] | 0.818 | 1.000 | 0.882 | False |  |
| level_h100 | 5 | 72 | 33 | 0.408 | 0.103 | [-0.12, 0.26] | 0.162 | 1.000 | 0.359 | False |  |
| level_h100 | 20 | 57 | 24 | n/a | 0.045 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| level_b200 | 1 | 76 | 28 | -0.415 | -0.305 | [-0.46, -0.15] | 0.005 | 0.086 | 0.013 | False |  |
| level_b200 | 5 | 72 | 26 | -0.438 | -0.112 | [-0.23, 0.01] | 0.064 | 1.000 | 0.484 | False |  |
| level_b200 | 20 | 57 | 24 | n/a | -0.114 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| disp_h100 | 1 | 76 | 56 | -0.019 | -0.025 | [-0.23, 0.24] | 0.843 | 1.000 | 0.829 | False |  |
| disp_h100 | 5 | 72 | 54 | -0.240 | -0.097 | [-0.30, 0.09] | 0.248 | 1.000 | 0.250 | False |  |
| disp_h100 | 20 | 57 | 47 | n/a | -0.147 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| disp_b200 | 1 | 76 | 18 | 0.110 | 0.176 | [-0.14, 0.41] | 0.115 | 1.000 | 0.118 | False |  |
| disp_b200 | 5 | 72 | 15 | 0.108 | 0.059 | [-0.14, 0.19] | 0.318 | 1.000 | 0.688 | False |  |
| disp_b200 | 20 | 57 | 13 | n/a | 0.071 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| avail_h100 | 1 | 76 | 23 | -0.001 | -0.013 | [-0.22, 0.21] | 0.918 | 1.000 | 0.921 | False |  |
| avail_h100 | 5 | 72 | 21 | -0.008 | -0.036 | [-0.16, 0.08] | 0.435 | 1.000 | 0.484 | False |  |
| avail_h100 | 20 | 57 | 17 | n/a | -0.060 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| avail_b200 | 1 | 76 | 18 | -0.001 | -0.014 | [-0.22, 0.20] | 0.910 | 1.000 | 0.921 | False |  |
| avail_b200 | 5 | 72 | 16 | -0.008 | -0.038 | [-0.16, 0.07] | 0.381 | 1.000 | 0.500 | False |  |
| avail_b200 | 20 | 57 | 14 | n/a | -0.081 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |

## Family E: event study on index moves of 2% or more

| GPU | h | events | mean signed CAR % | 95% CI % | p sign-flip | p Holm | passes | note |
|---|---|---|---|---|---|---|---|---|
| H100 | 1 | 10 | -0.621 | [-2.15, 1.13] | 0.498 | 1.000 | False |  |
| H100 | 5 | 5 | 2.801 | n/a | 0.375 | 1.000 | False | insufficient events (5 < 10); descriptive only |
| H100 | 20 | 2 | 1.965 | n/a | 0.500 | 1.000 | False | insufficient events (2 < 10); descriptive only |
| B200 | 1 | 7 | -2.377 | n/a | 0.016 | 0.094 | False | insufficient events (7 < 10); descriptive only |
| B200 | 5 | 5 | -4.061 | n/a | 0.062 | 0.312 | False | insufficient events (5 < 10); descriptive only |
| B200 | 20 | 3 | -4.257 | n/a | 1.000 | 1.000 | False | insufficient events (3 < 10); descriptive only |

## Family W: walk-forward forecasts against naive baselines

Baselines: B0 zero excess return; B1 expanding mean. R2 OS: out-of-sample R-squared of the model relative to each baseline. CW p: Clark-West one-sided p-value; Holm over the 18 models uses the larger of the two.

| signal | h | OOS | R2 OS vs B0 | R2 OS vs B1 | CW p B0 | CW p B1 | hit rate | p Holm | passes | note |
|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 56 | -0.137 | -0.124 | 0.721 | 0.787 | 0.518 | 1.000 | False | 56 out-of-sample forecasts < 120 required |
| level_h100 | 5 | 48 | -0.033 | -0.026 | 0.251 | 0.378 | 0.750 | 1.000 | False | 48 out-of-sample forecasts < 120 required |
| level_h100 | 20 | 18 | 0.168 | -0.244 | n/a | n/a | 0.833 | n/a | False | 18 out-of-sample forecasts < 120 required |
| level_b200 | 1 | 56 | -0.077 | -0.065 | 0.029 | 0.019 | 0.571 | 0.521 | False | 56 out-of-sample forecasts < 120 required |
| level_b200 | 5 | 48 | 0.006 | 0.013 | 0.206 | 0.059 | 0.750 | 1.000 | False | 48 out-of-sample forecasts < 120 required |
| level_b200 | 20 | 18 | 0.206 | -0.188 | n/a | n/a | 0.833 | n/a | False | 18 out-of-sample forecasts < 120 required |
| disp_h100 | 1 | 56 | -0.046 | -0.035 | 0.822 | 0.953 | 0.518 | 1.000 | False | 56 out-of-sample forecasts < 120 required |
| disp_h100 | 5 | 48 | -0.018 | -0.011 | 0.339 | 0.770 | 0.688 | 1.000 | False | 48 out-of-sample forecasts < 120 required |
| disp_h100 | 20 | 18 | 0.367 | 0.053 | n/a | n/a | 0.833 | n/a | False | 18 out-of-sample forecasts < 120 required |
| disp_b200 | 1 | 56 | -0.053 | -0.042 | 0.307 | 0.298 | 0.554 | 1.000 | False | 56 out-of-sample forecasts < 120 required |
| disp_b200 | 5 | 48 | -0.013 | -0.006 | 0.287 | 0.415 | 0.708 | 1.000 | False | 48 out-of-sample forecasts < 120 required |
| disp_b200 | 20 | 18 | 0.233 | -0.147 | n/a | n/a | 0.833 | n/a | False | 18 out-of-sample forecasts < 120 required |
| avail_h100 | 1 | 56 | -0.721 | -0.702 | 0.393 | 0.447 | 0.518 | 1.000 | False | 56 out-of-sample forecasts < 120 required |
| avail_h100 | 5 | 48 | -13.890 | -13.789 | 0.555 | 0.630 | 0.667 | 1.000 | False | 48 out-of-sample forecasts < 120 required |
| avail_h100 | 20 | 18 | -43.976 | -66.280 | n/a | n/a | 0.556 | n/a | False | 18 out-of-sample forecasts < 120 required |
| avail_b200 | 1 | 56 | -0.104 | -0.092 | 0.807 | 0.853 | 0.518 | 1.000 | False | 56 out-of-sample forecasts < 120 required |
| avail_b200 | 5 | 48 | -0.002 | 0.005 | 0.241 | 0.133 | 0.688 | 1.000 | False | 48 out-of-sample forecasts < 120 required |
| avail_b200 | 20 | 18 | 0.172 | -0.238 | n/a | n/a | 0.889 | n/a | False | 18 out-of-sample forecasts < 120 required |

## Gate G3: long-short strategy on the walk-forward forecasts, net of costs

Trades only when the forecast exceeds the round-trip cost. Mean net return per window in %, by cost multiple. Costs are assumptions (docs/claim4_plan.md section 7): 15 bps per side for stocks, 3 bps for XLK, 1 bp fees on sells, borrow 5.0% a year on short stocks and 0.5% on the short benchmark.

| signal | h | windows | trades | Sharpe | 95% CI | passes | 0x | 0.5x | 1x | 2x | 4x |
|---|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 56 | 10 | -1.909 | [-5.58, 2.16] | False | -0.051 | -0.086 | -0.122 | -0.192 | -0.334 |
| level_h100 | 5 | 48 | 41 | 1.179 | [-1.84, 6.54] | False | 1.540 | 1.335 | 1.131 | 0.721 | -0.097 |
| level_h100 | 20 | 18 | 18 | 3.003 | n/a | False | 5.854 | 5.465 | 5.077 | 4.300 | 2.746 |
| level_b200 | 1 | 56 | 10 | 2.896 | [-1.20, 6.10] | False | 0.211 | 0.176 | 0.140 | 0.069 | -0.073 |
| level_b200 | 5 | 48 | 42 | 1.425 | [-1.66, 7.18] | False | 1.798 | 1.589 | 1.379 | 0.960 | 0.121 |
| level_b200 | 20 | 18 | 18 | 3.003 | n/a | False | 5.854 | 5.465 | 5.077 | 4.300 | 2.746 |
| disp_h100 | 1 | 56 | 3 | -3.616 | [-6.17, 0.00] | False | -0.167 | -0.178 | -0.189 | -0.210 | -0.253 |
| disp_h100 | 5 | 48 | 42 | 1.043 | [-2.10, 6.25] | False | 1.441 | 1.234 | 1.026 | 0.610 | -0.221 |
| disp_h100 | 20 | 18 | 18 | 3.003 | n/a | False | 5.854 | 5.465 | 5.077 | 4.300 | 2.746 |
| disp_b200 | 1 | 56 | 10 | -1.613 | [-4.84, 2.65] | False | -0.036 | -0.071 | -0.106 | -0.177 | -0.319 |
| disp_b200 | 5 | 48 | 41 | 1.365 | [-1.71, 6.97] | False | 1.730 | 1.525 | 1.321 | 0.911 | 0.093 |
| disp_b200 | 20 | 18 | 18 | 3.003 | n/a | False | 5.854 | 5.465 | 5.077 | 4.300 | 2.746 |
| avail_h100 | 1 | 56 | 11 | -2.964 | [-5.20, -0.52] | False | -0.153 | -0.192 | -0.230 | -0.308 | -0.463 |
| avail_h100 | 5 | 48 | 42 | 0.683 | [-2.01, 4.51] | False | 1.091 | 0.884 | 0.676 | 0.260 | -0.571 |
| avail_h100 | 20 | 18 | 17 | 0.363 | n/a | False | 1.476 | 1.158 | 0.841 | 0.207 | -1.062 |
| avail_b200 | 1 | 56 | 9 | -2.752 | [-5.00, -0.29] | False | -0.139 | -0.171 | -0.203 | -0.266 | -0.393 |
| avail_b200 | 5 | 48 | 42 | 1.158 | [-1.82, 6.34] | False | 1.548 | 1.340 | 1.131 | 0.713 | -0.121 |
| avail_b200 | 20 | 18 | 17 | 3.140 | n/a | False | 5.928 | 5.561 | 5.194 | 4.460 | 2.993 |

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
| neocloud | level_h100 | 1 | 76 | 36 | -0.029 | -0.012 | [-0.30, 0.22] | 0.918 | 1.000 | 0.921 | False |  |
| neocloud | level_h100 | 5 | 72 | 33 | 0.529 | 0.086 | [-0.18, 0.25] | 0.302 | 1.000 | 0.469 | False |  |
| neocloud | level_h100 | 20 | 57 | 24 | n/a | -0.034 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| neocloud | level_b200 | 1 | 76 | 28 | -0.739 | -0.325 | [-0.45, -0.19] | 0.000 | 0.025 | 0.013 | True |  |
| neocloud | level_b200 | 5 | 72 | 26 | -0.943 | -0.155 | [-0.26, -0.03] | 0.009 | 0.231 | 0.219 | False |  |
| neocloud | level_b200 | 20 | 57 | 24 | n/a | -0.176 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| neocloud | disp_h100 | 1 | 76 | 56 | -0.053 | -0.041 | [-0.22, 0.19] | 0.724 | 1.000 | 0.684 | False |  |
| neocloud | disp_h100 | 5 | 72 | 54 | -0.417 | -0.109 | [-0.33, 0.08] | 0.196 | 1.000 | 0.172 | False |  |
| neocloud | disp_h100 | 20 | 57 | 47 | n/a | -0.136 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| neocloud | disp_b200 | 1 | 76 | 18 | 0.194 | 0.186 | [-0.11, 0.40] | 0.054 | 0.632 | 0.092 | False |  |
| neocloud | disp_b200 | 5 | 72 | 15 | 0.275 | 0.097 | [-0.10, 0.22] | 0.059 | 0.632 | 0.500 | False |  |
| neocloud | disp_b200 | 20 | 57 | 13 | n/a | 0.128 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| neocloud | avail_h100 | 1 | 76 | 23 | -0.003 | -0.027 | [-0.26, 0.22] | 0.837 | 1.000 | 0.763 | False |  |
| neocloud | avail_h100 | 5 | 72 | 21 | -0.009 | -0.027 | [-0.15, 0.08] | 0.560 | 1.000 | 0.625 | False |  |
| neocloud | avail_h100 | 20 | 57 | 17 | n/a | -0.054 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| neocloud | avail_b200 | 1 | 76 | 18 | -0.004 | -0.034 | [-0.26, 0.20] | 0.790 | 1.000 | 0.684 | False |  |
| neocloud | avail_b200 | 5 | 72 | 16 | -0.010 | -0.031 | [-0.15, 0.08] | 0.491 | 1.000 | 0.594 | False |  |
| neocloud | avail_b200 | 20 | 57 | 14 | n/a | -0.073 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| gpu_semis | level_h100 | 1 | 76 | 36 | -0.030 | -0.036 | [-0.29, 0.13] | 0.718 | 1.000 | 0.829 | False |  |
| gpu_semis | level_h100 | 5 | 72 | 33 | 0.276 | 0.107 | [-0.13, 0.26] | 0.141 | 0.896 | 0.391 | False |  |
| gpu_semis | level_h100 | 20 | 57 | 24 | n/a | -0.007 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| gpu_semis | level_b200 | 1 | 76 | 28 | -0.174 | -0.219 | [-0.48, 0.01] | 0.149 | 0.896 | 0.053 | False |  |
| gpu_semis | level_b200 | 5 | 72 | 26 | -0.263 | -0.103 | [-0.23, 0.04] | 0.088 | 0.793 | 0.531 | False |  |
| gpu_semis | level_b200 | 20 | 57 | 24 | n/a | -0.171 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| gpu_semis | disp_h100 | 1 | 76 | 56 | -0.004 | -0.009 | [-0.22, 0.27] | 0.946 | 1.000 | 0.947 | False |  |
| gpu_semis | disp_h100 | 5 | 72 | 54 | -0.153 | -0.094 | [-0.30, 0.09] | 0.258 | 1.000 | 0.234 | False |  |
| gpu_semis | disp_h100 | 20 | 57 | 47 | n/a | -0.125 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| gpu_semis | disp_b200 | 1 | 76 | 18 | 0.069 | 0.188 | [-0.14, 0.48] | 0.213 | 1.000 | 0.132 | False |  |
| gpu_semis | disp_b200 | 5 | 72 | 15 | 0.073 | 0.061 | [-0.19, 0.21] | 0.440 | 1.000 | 0.719 | False |  |
| gpu_semis | disp_b200 | 20 | 57 | 13 | n/a | 0.145 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| gpu_semis | avail_h100 | 1 | 76 | 23 | 0.000 | 0.007 | [-0.21, 0.25] | 0.956 | 1.000 | 0.934 | False |  |
| gpu_semis | avail_h100 | 5 | 72 | 21 | -0.007 | -0.046 | [-0.15, 0.06] | 0.295 | 1.000 | 0.406 | False |  |
| gpu_semis | avail_h100 | 20 | 57 | 17 | n/a | -0.044 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| gpu_semis | avail_b200 | 1 | 76 | 18 | 0.001 | 0.016 | [-0.20, 0.27] | 0.902 | 1.000 | 0.842 | False |  |
| gpu_semis | avail_b200 | 5 | 72 | 16 | -0.007 | -0.052 | [-0.16, 0.06] | 0.235 | 1.000 | 0.422 | False |  |
| gpu_semis | avail_b200 | 20 | 57 | 14 | n/a | -0.065 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| power_capacity | level_h100 | 1 | 76 | 36 | -0.041 | -0.029 | [-0.17, 0.07] | 0.655 | 1.000 | 0.776 | False |  |
| power_capacity | level_h100 | 5 | 72 | 33 | 0.417 | 0.112 | [-0.04, 0.27] | 0.130 | 0.896 | 0.344 | False |  |
| power_capacity | level_h100 | 20 | 57 | 24 | n/a | 0.214 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| power_capacity | level_b200 | 1 | 76 | 28 | -0.333 | -0.244 | [-0.39, -0.09] | 0.013 | 0.231 | 0.039 | False |  |
| power_capacity | level_b200 | 5 | 72 | 26 | -0.108 | -0.029 | [-0.21, 0.10] | 0.609 | 1.000 | 0.969 | False |  |
| power_capacity | level_b200 | 20 | 57 | 24 | n/a | 0.093 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| power_capacity | disp_h100 | 1 | 76 | 56 | 0.000 | 0.000 | [-0.22, 0.26] | 0.999 | 1.000 | 1.000 | False |  |
| power_capacity | disp_h100 | 5 | 72 | 54 | -0.150 | -0.064 | [-0.27, 0.13] | 0.477 | 1.000 | 0.484 | False |  |
| power_capacity | disp_h100 | 20 | 57 | 47 | n/a | -0.128 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| power_capacity | disp_b200 | 1 | 76 | 18 | 0.067 | 0.107 | [-0.18, 0.29] | 0.309 | 1.000 | 0.395 | False |  |
| power_capacity | disp_b200 | 5 | 72 | 15 | -0.025 | -0.014 | [-0.17, 0.11] | 0.814 | 1.000 | 0.891 | False |  |
| power_capacity | disp_b200 | 20 | 57 | 13 | n/a | -0.126 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| power_capacity | avail_h100 | 1 | 76 | 23 | 0.000 | 0.002 | [-0.15, 0.17] | 0.984 | 1.000 | 0.987 | False |  |
| power_capacity | avail_h100 | 5 | 72 | 21 | -0.007 | -0.036 | [-0.18, 0.10] | 0.502 | 1.000 | 0.453 | False |  |
| power_capacity | avail_h100 | 20 | 57 | 17 | n/a | -0.061 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| power_capacity | avail_b200 | 1 | 76 | 18 | 0.000 | 0.005 | [-0.15, 0.18] | 0.962 | 1.000 | 0.947 | False |  |
| power_capacity | avail_b200 | 5 | 72 | 16 | -0.007 | -0.035 | [-0.18, 0.11] | 0.523 | 1.000 | 0.422 | False |  |
| power_capacity | avail_b200 | 20 | 57 | 14 | n/a | -0.080 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |

## Diagnostic: cross-correlogram (descriptive, not a test)

corr(signal at session t, basket excess return of session t+k). k < 0: returns realized before the signal was known; k = 0 is the predictive test.

| k | level_b200 | level_h100 |
|---|---|---|
| -5 | 0.05 [-0.11, 0.22] | -0.08 [-0.26, 0.17] |
| -4 | 0.01 [-0.09, 0.12] | -0.27 [-0.43, -0.07] |
| -3 | -0.12 [-0.26, 0.06] | -0.02 [-0.23, 0.24] |
| -2 | -0.21 [-0.38, -0.03] | -0.18 [-0.35, -0.02] |
| -1 | -0.04 [-0.39, 0.27] | -0.22 [-0.36, -0.03] |
| 0 | -0.30 [-0.46, -0.15] | -0.02 [-0.26, 0.16] |
| 1 | -0.06 [-0.29, 0.17] | 0.03 [-0.23, 0.29] |
| 2 | 0.08 [-0.06, 0.22] | 0.13 [-0.05, 0.32] |
| 3 | -0.00 [-0.21, 0.24] | 0.09 [-0.17, 0.26] |
| 4 | 0.03 [-0.08, 0.20] | 0.28 [-0.06, 0.45] |
| 5 | -0.00 [-0.14, 0.15] | 0.02 [-0.27, 0.21] |

