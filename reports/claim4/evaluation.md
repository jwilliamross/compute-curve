# Claim 4 evaluation: does our GPU rental index lead compute-linked equities?

Generated 2026-12-07T04:33:55.892116+00:00. Pre-registration: `docs/claim4_plan.md`. Tests and evaluations declared for claim 4: 114; variant entries project-wide: 66.

Bars: Alpaca market data API, SIP feed, adjusted for splits and dividends. Bars are not stored in the repository (D29); manifest `reports/claim4/data_manifest.json`, SHA-256 `1b696c0bd085b159...`. Index: fixed-panel history series built from gpurentalprices.com data (CC BY 4.0, "GPU rental price data by gpurentalprices.com").

This report shows aggregate statistics only. Outcome: category-balanced basket of 21 compute-linked stocks minus XLK, from the open after the signal to the close h sessions later.

## Verdict

- **No signal passed the validation gate. The paper strategy stays in shadow mode.**
- Family P (primary lead-lag): 0 of 18 tests pass after Holm and the permutation check.
- Family E (event study): 0 of 6 pass; events per GPU and horizon range from 2 to 10 (minimum for inference: 10).
- Family W (walk-forward): 0 of 18 pass; at most 55 out-of-sample forecasts (minimum: 120).
- Family S (bucket baskets, secondary): 1 of 54 pass at a false discovery rate of 10%.

## Sample and power

| horizon (sessions) | windows | first | last | MDE |rho|, alpha 0.05 | MDE |rho|, Holm first step |
|---|---|---|---|---|---|
| 1 | 75 | 2026-08-20 | 2026-12-04 | 0.32 | 0.42 |
| 5 | 71 | 2026-08-20 | 2026-11-30 | 0.33 | 0.43 |
| 20 | 56 | 2026-08-20 | 2026-11-06 | 0.37 | 0.48 |

MDE: smallest correlation detectable with 80% power (Fisher z). Windows overlap for h > 1, so the effective sample is smaller still. Realistic predictive correlations for daily returns are 0.1 or less; detecting 0.1 after Holm needs about 1,463 sessions.

## Family P: lead-lag, basket minus benchmark (primary)

Slope: excess return in % for a signal change of 0.01. rho: Pearson correlation with a 95% block-bootstrap interval. p HAC: Newey-West t-test; p Holm: adjusted over the 18 tests; p perm: circular-shift permutation.

| signal | h | n | non-zero | slope | rho | rho 95% CI | p HAC | p adj | p perm | passes | note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 75 | 35 | -0.032 | -0.023 | [-0.27, 0.17] | 0.823 | 1.000 | 0.880 | False |  |
| level_h100 | 5 | 71 | 33 | 0.408 | 0.103 | [-0.12, 0.25] | 0.162 | 1.000 | 0.397 | False |  |
| level_h100 | 20 | 56 | 23 | n/a | 0.065 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| level_b200 | 1 | 75 | 27 | -0.427 | -0.309 | [-0.46, -0.15] | 0.006 | 0.107 | 0.013 | False |  |
| level_b200 | 5 | 71 | 26 | -0.437 | -0.112 | [-0.23, 0.02] | 0.065 | 1.000 | 0.397 | False |  |
| level_b200 | 20 | 56 | 24 | n/a | -0.112 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| disp_h100 | 1 | 75 | 56 | -0.019 | -0.025 | [-0.22, 0.22] | 0.843 | 1.000 | 0.853 | False |  |
| disp_h100 | 5 | 71 | 54 | -0.240 | -0.097 | [-0.32, 0.09] | 0.248 | 1.000 | 0.254 | False |  |
| disp_h100 | 20 | 56 | 46 | n/a | -0.197 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| disp_b200 | 1 | 75 | 17 | 0.113 | 0.177 | [-0.13, 0.40] | 0.115 | 1.000 | 0.200 | False |  |
| disp_b200 | 5 | 71 | 15 | 0.108 | 0.059 | [-0.13, 0.19] | 0.319 | 1.000 | 0.651 | False |  |
| disp_b200 | 20 | 56 | 12 | n/a | 0.098 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| avail_h100 | 1 | 75 | 22 | -0.001 | -0.012 | [-0.21, 0.21] | 0.921 | 1.000 | 0.893 | False |  |
| avail_h100 | 5 | 71 | 21 | -0.008 | -0.036 | [-0.16, 0.07] | 0.435 | 1.000 | 0.524 | False |  |
| avail_h100 | 20 | 56 | 17 | n/a | -0.060 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| avail_b200 | 1 | 75 | 17 | -0.001 | -0.013 | [-0.21, 0.21] | 0.915 | 1.000 | 0.880 | False |  |
| avail_b200 | 5 | 71 | 16 | -0.008 | -0.038 | [-0.16, 0.07] | 0.381 | 1.000 | 0.556 | False |  |
| avail_b200 | 20 | 56 | 14 | n/a | -0.082 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |

## Family E: event study on index moves of 2% or more

| GPU | h | events | mean signed CAR % | 95% CI % | p sign-flip | p Holm | passes | note |
|---|---|---|---|---|---|---|---|---|
| H100 | 1 | 10 | -0.621 | [-2.15, 1.13] | 0.498 | 1.000 | False |  |
| H100 | 5 | 5 | 2.801 | n/a | 0.375 | 1.000 | False | insufficient events (5 < 10); descriptive only |
| H100 | 20 | 2 | 1.965 | n/a | 0.500 | 1.000 | False | insufficient events (2 < 10); descriptive only |
| B200 | 1 | 6 | -2.713 | n/a | 0.031 | 0.188 | False | insufficient events (6 < 10); descriptive only |
| B200 | 5 | 5 | -4.061 | n/a | 0.062 | 0.312 | False | insufficient events (5 < 10); descriptive only |
| B200 | 20 | 3 | -4.257 | n/a | 1.000 | 1.000 | False | insufficient events (3 < 10); descriptive only |

## Family W: walk-forward forecasts against naive baselines

Baselines: B0 zero excess return; B1 expanding mean. R2 OS: out-of-sample R-squared of the model relative to each baseline. CW p: Clark-West one-sided p-value; Holm over the 18 models uses the larger of the two.

| signal | h | OOS | R2 OS vs B0 | R2 OS vs B1 | CW p B0 | CW p B1 | hit rate | p Holm | passes | note |
|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 55 | -0.137 | -0.124 | 0.724 | 0.787 | 0.509 | 1.000 | False | 55 out-of-sample forecasts < 120 required |
| level_h100 | 5 | 47 | -0.032 | -0.026 | 0.253 | 0.378 | 0.745 | 1.000 | False | 47 out-of-sample forecasts < 120 required |
| level_h100 | 20 | 17 | 0.187 | -0.286 | n/a | n/a | 0.824 | n/a | False | 17 out-of-sample forecasts < 120 required |
| level_b200 | 1 | 55 | -0.075 | -0.063 | 0.031 | 0.019 | 0.564 | 0.556 | False | 55 out-of-sample forecasts < 120 required |
| level_b200 | 5 | 47 | 0.007 | 0.013 | 0.208 | 0.061 | 0.745 | 1.000 | False | 47 out-of-sample forecasts < 120 required |
| level_b200 | 20 | 17 | 0.238 | -0.207 | n/a | n/a | 0.824 | n/a | False | 17 out-of-sample forecasts < 120 required |
| disp_h100 | 1 | 55 | -0.047 | -0.035 | 0.826 | 0.953 | 0.509 | 1.000 | False | 55 out-of-sample forecasts < 120 required |
| disp_h100 | 5 | 47 | -0.017 | -0.011 | 0.344 | 0.770 | 0.681 | 1.000 | False | 47 out-of-sample forecasts < 120 required |
| disp_h100 | 20 | 17 | 0.468 | 0.159 | n/a | n/a | 0.824 | n/a | False | 17 out-of-sample forecasts < 120 required |
| disp_b200 | 1 | 55 | -0.053 | -0.041 | 0.316 | 0.302 | 0.545 | 1.000 | False | 55 out-of-sample forecasts < 120 required |
| disp_b200 | 5 | 47 | -0.012 | -0.006 | 0.290 | 0.415 | 0.702 | 1.000 | False | 47 out-of-sample forecasts < 120 required |
| disp_b200 | 20 | 17 | 0.305 | -0.100 | n/a | n/a | 0.824 | n/a | False | 17 out-of-sample forecasts < 120 required |
| avail_h100 | 1 | 55 | -0.722 | -0.702 | 0.395 | 0.447 | 0.509 | 1.000 | False | 55 out-of-sample forecasts < 120 required |
| avail_h100 | 5 | 47 | -13.891 | -13.806 | 0.556 | 0.630 | 0.660 | 1.000 | False | 47 out-of-sample forecasts < 120 required |
| avail_h100 | 20 | 17 | -44.179 | -70.501 | n/a | n/a | 0.529 | n/a | False | 17 out-of-sample forecasts < 120 required |
| avail_b200 | 1 | 55 | -0.104 | -0.092 | 0.809 | 0.853 | 0.509 | 1.000 | False | 55 out-of-sample forecasts < 120 required |
| avail_b200 | 5 | 47 | -0.001 | 0.005 | 0.243 | 0.132 | 0.681 | 1.000 | False | 47 out-of-sample forecasts < 120 required |
| avail_b200 | 20 | 17 | 0.208 | -0.253 | n/a | n/a | 0.882 | n/a | False | 17 out-of-sample forecasts < 120 required |

## Gate G3: long-short strategy on the walk-forward forecasts, net of costs

Trades only when the forecast exceeds the round-trip cost. Mean net return per window in %, by cost multiple. Costs are assumptions (docs/claim4_plan.md section 7): 15 bps per side for stocks, 3 bps for XLK, 1 bp fees on sells, borrow 5.0% a year on short stocks and 0.5% on the short benchmark.

| signal | h | windows | trades | Sharpe | 95% CI | passes | 0x | 0.5x | 1x | 2x | 4x |
|---|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 55 | 10 | -1.926 | [-5.52, 1.85] | False | -0.052 | -0.088 | -0.124 | -0.196 | -0.340 |
| level_h100 | 5 | 47 | 40 | 1.187 | [-1.92, 6.65] | False | 1.558 | 1.355 | 1.151 | 0.743 | -0.073 |
| level_h100 | 20 | 17 | 17 | 3.053 | n/a | False | 6.047 | 5.658 | 5.270 | 4.493 | 2.939 |
| level_b200 | 1 | 55 | 9 | 2.937 | [-0.86, 6.07] | False | 0.209 | 0.176 | 0.144 | 0.079 | -0.052 |
| level_b200 | 5 | 47 | 41 | 1.436 | [-1.82, 7.42] | False | 1.822 | 1.613 | 1.404 | 0.986 | 0.150 |
| level_b200 | 20 | 17 | 17 | 3.053 | n/a | False | 6.047 | 5.658 | 5.270 | 4.493 | 2.939 |
| disp_h100 | 1 | 55 | 3 | -3.650 | [-5.81, 0.00] | False | -0.170 | -0.181 | -0.192 | -0.214 | -0.257 |
| disp_h100 | 5 | 47 | 41 | 1.050 | [-2.24, 6.44] | False | 1.458 | 1.251 | 1.043 | 0.629 | -0.199 |
| disp_h100 | 20 | 17 | 17 | 3.053 | n/a | False | 6.047 | 5.658 | 5.270 | 4.493 | 2.939 |
| disp_b200 | 1 | 55 | 9 | -1.618 | [-4.76, 2.94] | False | -0.043 | -0.075 | -0.108 | -0.172 | -0.302 |
| disp_b200 | 5 | 47 | 40 | 1.375 | [-1.87, 7.21] | False | 1.752 | 1.548 | 1.344 | 0.937 | 0.121 |
| disp_b200 | 20 | 17 | 17 | 3.053 | n/a | False | 6.047 | 5.658 | 5.270 | 4.493 | 2.939 |
| avail_h100 | 1 | 55 | 11 | -2.991 | [-5.34, -0.57] | False | -0.156 | -0.195 | -0.235 | -0.314 | -0.472 |
| avail_h100 | 5 | 47 | 41 | 0.686 | [-2.11, 4.66] | False | 1.100 | 0.893 | 0.686 | 0.272 | -0.557 |
| avail_h100 | 20 | 17 | 16 | 0.328 | n/a | False | 1.411 | 1.098 | 0.785 | 0.159 | -1.093 |
| avail_b200 | 1 | 55 | 9 | -2.777 | [-5.06, -0.42] | False | -0.142 | -0.174 | -0.206 | -0.271 | -0.400 |
| avail_b200 | 5 | 47 | 41 | 1.166 | [-1.93, 6.46] | False | 1.567 | 1.359 | 1.151 | 0.735 | -0.098 |
| avail_b200 | 20 | 17 | 16 | 3.197 | n/a | False | 6.125 | 5.760 | 5.394 | 4.663 | 3.201 |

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
| neocloud | level_h100 | 1 | 75 | 35 | -0.024 | -0.010 | [-0.29, 0.22] | 0.931 | 1.000 | 0.987 | False |  |
| neocloud | level_h100 | 5 | 71 | 33 | 0.533 | 0.087 | [-0.18, 0.25] | 0.300 | 1.000 | 0.460 | False |  |
| neocloud | level_h100 | 20 | 56 | 23 | n/a | -0.018 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| neocloud | level_b200 | 1 | 75 | 27 | -0.755 | -0.327 | [-0.45, -0.19] | 0.001 | 0.036 | 0.013 | True |  |
| neocloud | level_b200 | 5 | 71 | 26 | -0.931 | -0.154 | [-0.26, -0.02] | 0.010 | 0.261 | 0.254 | False |  |
| neocloud | level_b200 | 20 | 56 | 24 | n/a | -0.174 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| neocloud | disp_h100 | 1 | 75 | 56 | -0.053 | -0.041 | [-0.21, 0.18] | 0.724 | 1.000 | 0.827 | False |  |
| neocloud | disp_h100 | 5 | 71 | 54 | -0.416 | -0.109 | [-0.34, 0.08] | 0.196 | 0.962 | 0.254 | False |  |
| neocloud | disp_h100 | 20 | 56 | 46 | n/a | -0.181 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| neocloud | disp_b200 | 1 | 75 | 17 | 0.197 | 0.186 | [-0.11, 0.40] | 0.058 | 0.644 | 0.107 | False |  |
| neocloud | disp_b200 | 5 | 71 | 15 | 0.275 | 0.098 | [-0.09, 0.23] | 0.060 | 0.644 | 0.508 | False |  |
| neocloud | disp_b200 | 20 | 56 | 12 | n/a | 0.153 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| neocloud | avail_h100 | 1 | 75 | 22 | -0.003 | -0.025 | [-0.25, 0.22] | 0.846 | 1.000 | 0.760 | False |  |
| neocloud | avail_h100 | 5 | 71 | 21 | -0.009 | -0.027 | [-0.15, 0.08] | 0.558 | 1.000 | 0.730 | False |  |
| neocloud | avail_h100 | 20 | 56 | 17 | n/a | -0.055 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| neocloud | avail_b200 | 1 | 75 | 17 | -0.004 | -0.032 | [-0.25, 0.21] | 0.803 | 1.000 | 0.707 | False |  |
| neocloud | avail_b200 | 5 | 71 | 16 | -0.010 | -0.031 | [-0.15, 0.07] | 0.490 | 1.000 | 0.683 | False |  |
| neocloud | avail_b200 | 20 | 56 | 14 | n/a | -0.073 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| gpu_semis | level_h100 | 1 | 75 | 35 | -0.032 | -0.039 | [-0.30, 0.13] | 0.701 | 1.000 | 0.800 | False |  |
| gpu_semis | level_h100 | 5 | 71 | 33 | 0.275 | 0.106 | [-0.13, 0.26] | 0.141 | 0.891 | 0.365 | False |  |
| gpu_semis | level_h100 | 20 | 56 | 23 | n/a | 0.002 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| gpu_semis | level_b200 | 1 | 75 | 27 | -0.184 | -0.228 | [-0.49, 0.01] | 0.148 | 0.891 | 0.093 | False |  |
| gpu_semis | level_b200 | 5 | 71 | 26 | -0.269 | -0.105 | [-0.24, 0.04] | 0.084 | 0.756 | 0.508 | False |  |
| gpu_semis | level_b200 | 20 | 56 | 24 | n/a | -0.170 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| gpu_semis | disp_h100 | 1 | 75 | 56 | -0.004 | -0.009 | [-0.22, 0.26] | 0.946 | 1.000 | 0.920 | False |  |
| gpu_semis | disp_h100 | 5 | 71 | 54 | -0.153 | -0.095 | [-0.31, 0.09] | 0.257 | 1.000 | 0.206 | False |  |
| gpu_semis | disp_h100 | 20 | 56 | 46 | n/a | -0.153 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| gpu_semis | disp_b200 | 1 | 75 | 17 | 0.073 | 0.196 | [-0.13, 0.48] | 0.196 | 0.962 | 0.147 | False |  |
| gpu_semis | disp_b200 | 5 | 71 | 15 | 0.073 | 0.061 | [-0.18, 0.22] | 0.436 | 1.000 | 0.635 | False |  |
| gpu_semis | disp_b200 | 20 | 56 | 12 | n/a | 0.161 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| gpu_semis | avail_h100 | 1 | 75 | 22 | 0.000 | 0.006 | [-0.20, 0.26] | 0.966 | 1.000 | 0.960 | False |  |
| gpu_semis | avail_h100 | 5 | 71 | 21 | -0.007 | -0.046 | [-0.15, 0.06] | 0.298 | 1.000 | 0.429 | False |  |
| gpu_semis | avail_h100 | 20 | 56 | 17 | n/a | -0.044 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| gpu_semis | avail_b200 | 1 | 75 | 17 | 0.001 | 0.014 | [-0.19, 0.27] | 0.917 | 1.000 | 0.907 | False |  |
| gpu_semis | avail_b200 | 5 | 71 | 16 | -0.007 | -0.052 | [-0.16, 0.06] | 0.237 | 1.000 | 0.460 | False |  |
| gpu_semis | avail_b200 | 20 | 56 | 14 | n/a | -0.065 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| power_capacity | level_h100 | 1 | 75 | 35 | -0.041 | -0.029 | [-0.17, 0.07] | 0.660 | 1.000 | 0.813 | False |  |
| power_capacity | level_h100 | 5 | 71 | 33 | 0.416 | 0.112 | [-0.04, 0.26] | 0.129 | 0.891 | 0.349 | False |  |
| power_capacity | level_h100 | 20 | 56 | 23 | n/a | 0.244 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| power_capacity | level_b200 | 1 | 75 | 27 | -0.343 | -0.248 | [-0.40, -0.09] | 0.015 | 0.261 | 0.013 | False |  |
| power_capacity | level_b200 | 5 | 71 | 26 | -0.111 | -0.030 | [-0.20, 0.10] | 0.602 | 1.000 | 0.905 | False |  |
| power_capacity | level_b200 | 20 | 56 | 24 | n/a | 0.098 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| power_capacity | disp_h100 | 1 | 75 | 56 | 0.000 | 0.000 | [-0.21, 0.26] | 0.999 | 1.000 | 0.987 | False |  |
| power_capacity | disp_h100 | 5 | 71 | 54 | -0.150 | -0.064 | [-0.28, 0.13] | 0.476 | 1.000 | 0.476 | False |  |
| power_capacity | disp_h100 | 20 | 56 | 46 | n/a | -0.189 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| power_capacity | disp_b200 | 1 | 75 | 17 | 0.068 | 0.108 | [-0.18, 0.29] | 0.310 | 1.000 | 0.427 | False |  |
| power_capacity | disp_b200 | 5 | 71 | 15 | -0.024 | -0.014 | [-0.17, 0.10] | 0.814 | 1.000 | 0.905 | False |  |
| power_capacity | disp_b200 | 20 | 56 | 12 | n/a | -0.099 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| power_capacity | avail_h100 | 1 | 75 | 22 | 0.000 | 0.002 | [-0.14, 0.19] | 0.982 | 1.000 | 1.000 | False |  |
| power_capacity | avail_h100 | 5 | 71 | 21 | -0.007 | -0.036 | [-0.19, 0.10] | 0.502 | 1.000 | 0.476 | False |  |
| power_capacity | avail_h100 | 20 | 56 | 17 | n/a | -0.062 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| power_capacity | avail_b200 | 1 | 75 | 17 | 0.000 | 0.006 | [-0.14, 0.19] | 0.958 | 1.000 | 0.920 | False |  |
| power_capacity | avail_b200 | 5 | 71 | 16 | -0.007 | -0.035 | [-0.18, 0.11] | 0.523 | 1.000 | 0.429 | False |  |
| power_capacity | avail_b200 | 20 | 56 | 14 | n/a | -0.081 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |

## Diagnostic: cross-correlogram (descriptive, not a test)

corr(signal at session t, basket excess return of session t+k). k < 0: returns realized before the signal was known; k = 0 is the predictive test.

| k | level_b200 | level_h100 |
|---|---|---|
| -5 | 0.05 [-0.10, 0.22] | -0.08 [-0.25, 0.17] |
| -4 | 0.01 [-0.09, 0.12] | -0.27 [-0.42, -0.07] |
| -3 | -0.12 [-0.27, 0.06] | -0.02 [-0.26, 0.24] |
| -2 | -0.21 [-0.38, -0.02] | -0.18 [-0.35, -0.01] |
| -1 | -0.04 [-0.38, 0.27] | -0.22 [-0.36, -0.03] |
| 0 | -0.31 [-0.46, -0.15] | -0.02 [-0.27, 0.17] |
| 1 | -0.07 [-0.29, 0.17] | 0.03 [-0.23, 0.28] |
| 2 | 0.08 [-0.07, 0.22] | 0.13 [-0.05, 0.34] |
| 3 | -0.00 [-0.21, 0.24] | 0.09 [-0.17, 0.26] |
| 4 | 0.03 [-0.08, 0.20] | 0.28 [-0.06, 0.45] |
| 5 | -0.01 [-0.13, 0.14] | 0.02 [-0.28, 0.20] |

