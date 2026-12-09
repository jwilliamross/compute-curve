# Claim 4 evaluation: does our GPU rental index lead compute-linked equities?

Generated 2026-12-09T07:55:18.297620+00:00. Pre-registration: `docs/claim4_plan.md`. Tests and evaluations declared for claim 4: 114; variant entries project-wide: 66.

Bars: Alpaca market data API, SIP feed, adjusted for splits and dividends. Bars are not stored in the repository (D29); manifest `reports/claim4/data_manifest.json`, SHA-256 `c23f684a33574b9d...`. Index: fixed-panel history series built from gpurentalprices.com data (CC BY 4.0, "GPU rental price data by gpurentalprices.com").

This report shows aggregate statistics only. Outcome: category-balanced basket of 21 compute-linked stocks minus XLK, from the open after the signal to the close h sessions later.

## Verdict

- **No signal passed the validation gate. The paper strategy stays in shadow mode.**
- Family P (primary lead-lag): 0 of 18 tests pass after Holm and the permutation check.
- Family E (event study): 0 of 6 pass; events per GPU and horizon range from 2 to 10 (minimum for inference: 10).
- Family W (walk-forward): 0 of 18 pass; at most 57 out-of-sample forecasts (minimum: 120).
- Family S (bucket baskets, secondary): 1 of 54 pass at a false discovery rate of 10%.

## Sample and power

| horizon (sessions) | windows | first | last | MDE |rho|, alpha 0.05 | MDE |rho|, Holm first step |
|---|---|---|---|---|---|
| 1 | 77 | 2026-08-20 | 2026-12-08 | 0.31 | 0.42 |
| 5 | 73 | 2026-08-20 | 2026-12-02 | 0.32 | 0.43 |
| 20 | 58 | 2026-08-20 | 2026-11-10 | 0.36 | 0.48 |

MDE: smallest correlation detectable with 80% power (Fisher z). Windows overlap for h > 1, so the effective sample is smaller still. Realistic predictive correlations for daily returns are 0.1 or less; detecting 0.1 after Holm needs about 1,463 sessions.

## Family P: lead-lag, basket minus benchmark (primary)

Slope: excess return in % for a signal change of 0.01. rho: Pearson correlation with a 95% block-bootstrap interval. p HAC: Newey-West t-test; p Holm: adjusted over the 18 tests; p perm: circular-shift permutation.

| signal | h | n | non-zero | slope | rho | rho 95% CI | p HAC | p adj | p perm | passes | note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 77 | 36 | -0.032 | -0.023 | [-0.27, 0.15] | 0.824 | 1.000 | 0.818 | False |  |
| level_h100 | 5 | 73 | 34 | 0.400 | 0.101 | [-0.13, 0.25] | 0.165 | 1.000 | 0.415 | False |  |
| level_h100 | 20 | 58 | 24 | n/a | 0.044 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| level_b200 | 1 | 77 | 28 | -0.411 | -0.299 | [-0.46, -0.14] | 0.005 | 0.098 | 0.013 | False |  |
| level_b200 | 5 | 73 | 26 | -0.432 | -0.111 | [-0.23, 0.03] | 0.065 | 1.000 | 0.431 | False |  |
| level_b200 | 20 | 58 | 24 | n/a | -0.115 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| disp_h100 | 1 | 77 | 56 | -0.019 | -0.024 | [-0.21, 0.23] | 0.842 | 1.000 | 0.818 | False |  |
| disp_h100 | 5 | 73 | 55 | -0.136 | -0.062 | [-0.30, 0.12] | 0.484 | 1.000 | 0.492 | False |  |
| disp_h100 | 20 | 58 | 47 | n/a | -0.147 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| disp_b200 | 1 | 77 | 18 | 0.109 | 0.173 | [-0.14, 0.40] | 0.120 | 1.000 | 0.143 | False |  |
| disp_b200 | 5 | 73 | 16 | 0.125 | 0.071 | [-0.12, 0.19] | 0.224 | 1.000 | 0.585 | False |  |
| disp_b200 | 20 | 58 | 13 | n/a | 0.072 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| avail_h100 | 1 | 77 | 25 | -0.005 | -0.074 | [-0.31, 0.18] | 0.583 | 1.000 | 0.481 | False |  |
| avail_h100 | 5 | 73 | 23 | -0.019 | -0.093 | [-0.24, 0.08] | 0.236 | 1.000 | 0.108 | False |  |
| avail_h100 | 20 | 58 | 17 | n/a | -0.060 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| avail_b200 | 1 | 77 | 20 | -0.005 | -0.075 | [-0.31, 0.18] | 0.578 | 1.000 | 0.429 | False |  |
| avail_b200 | 5 | 73 | 18 | -0.019 | -0.094 | [-0.24, 0.08] | 0.217 | 1.000 | 0.123 | False |  |
| avail_b200 | 20 | 58 | 14 | n/a | -0.081 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |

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
| level_h100 | 1 | 57 | -0.130 | -0.121 | 0.701 | 0.787 | 0.526 | 1.000 | False | 57 out-of-sample forecasts < 120 required |
| level_h100 | 5 | 49 | -0.026 | -0.026 | 0.229 | 0.379 | 0.755 | 1.000 | False | 49 out-of-sample forecasts < 120 required |
| level_h100 | 20 | 19 | 0.183 | -0.240 | n/a | n/a | 0.842 | n/a | False | 19 out-of-sample forecasts < 120 required |
| level_b200 | 1 | 57 | -0.075 | -0.067 | 0.029 | 0.020 | 0.579 | 0.513 | False | 57 out-of-sample forecasts < 120 required |
| level_b200 | 5 | 49 | 0.012 | 0.013 | 0.184 | 0.060 | 0.755 | 1.000 | False | 49 out-of-sample forecasts < 120 required |
| level_b200 | 20 | 19 | 0.221 | -0.182 | n/a | n/a | 0.842 | n/a | False | 19 out-of-sample forecasts < 120 required |
| disp_h100 | 1 | 57 | -0.042 | -0.034 | 0.796 | 0.952 | 0.526 | 1.000 | False | 57 out-of-sample forecasts < 120 required |
| disp_h100 | 5 | 49 | -0.019 | -0.018 | 0.344 | 0.860 | 0.673 | 1.000 | False | 49 out-of-sample forecasts < 120 required |
| disp_h100 | 20 | 19 | 0.376 | 0.053 | n/a | n/a | 0.842 | n/a | False | 19 out-of-sample forecasts < 120 required |
| disp_b200 | 1 | 57 | -0.049 | -0.041 | 0.294 | 0.300 | 0.561 | 1.000 | False | 57 out-of-sample forecasts < 120 required |
| disp_b200 | 5 | 49 | -0.006 | -0.005 | 0.250 | 0.387 | 0.714 | 1.000 | False | 49 out-of-sample forecasts < 120 required |
| disp_b200 | 20 | 19 | 0.245 | -0.146 | n/a | n/a | 0.842 | n/a | False | 19 out-of-sample forecasts < 120 required |
| avail_h100 | 1 | 57 | -0.701 | -0.688 | 0.368 | 0.433 | 0.544 | 1.000 | False | 57 out-of-sample forecasts < 120 required |
| avail_h100 | 5 | 49 | -13.762 | -13.755 | 0.546 | 0.626 | 0.673 | 1.000 | False | 49 out-of-sample forecasts < 120 required |
| avail_h100 | 20 | 19 | -42.660 | -65.295 | n/a | n/a | 0.579 | n/a | False | 19 out-of-sample forecasts < 120 required |
| avail_b200 | 1 | 57 | -0.098 | -0.090 | 0.752 | 0.816 | 0.544 | 1.000 | False | 57 out-of-sample forecasts < 120 required |
| avail_b200 | 5 | 49 | 0.010 | 0.011 | 0.197 | 0.095 | 0.694 | 1.000 | False | 49 out-of-sample forecasts < 120 required |
| avail_b200 | 20 | 19 | 0.187 | -0.235 | n/a | n/a | 0.895 | n/a | False | 19 out-of-sample forecasts < 120 required |

## Gate G3: long-short strategy on the walk-forward forecasts, net of costs

Trades only when the forecast exceeds the round-trip cost. Mean net return per window in %, by cost multiple. Costs are assumptions (docs/claim4_plan.md section 7): 15 bps per side for stocks, 3 bps for XLK, 1 bp fees on sells, borrow 5.0% a year on short stocks and 0.5% on the short benchmark.

| signal | h | windows | trades | Sharpe | 95% CI | passes | 0x | 0.5x | 1x | 2x | 4x |
|---|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 57 | 10 | -1.892 | [-5.42, 2.08] | False | -0.050 | -0.085 | -0.119 | -0.189 | -0.328 |
| level_h100 | 5 | 49 | 42 | 1.252 | [-1.65, 6.47] | False | 1.601 | 1.396 | 1.191 | 0.780 | -0.042 |
| level_h100 | 20 | 19 | 19 | 3.098 | n/a | False | 5.867 | 5.479 | 5.090 | 4.313 | 2.760 |
| level_b200 | 1 | 57 | 10 | 2.870 | [-1.46, 6.22] | False | 0.208 | 0.173 | 0.138 | 0.068 | -0.072 |
| level_b200 | 5 | 49 | 43 | 1.495 | [-1.53, 7.21] | False | 1.855 | 1.644 | 1.434 | 1.013 | 0.172 |
| level_b200 | 20 | 19 | 19 | 3.098 | n/a | False | 5.867 | 5.479 | 5.090 | 4.313 | 2.760 |
| disp_h100 | 1 | 57 | 3 | -3.583 | [-6.11, 0.00] | False | -0.164 | -0.175 | -0.185 | -0.206 | -0.248 |
| disp_h100 | 5 | 49 | 42 | 1.032 | [-2.08, 6.11] | False | 1.412 | 1.208 | 1.005 | 0.598 | -0.216 |
| disp_h100 | 20 | 19 | 19 | 3.098 | n/a | False | 5.867 | 5.479 | 5.090 | 4.313 | 2.760 |
| disp_b200 | 1 | 57 | 10 | -1.599 | [-4.82, 2.80] | False | -0.035 | -0.070 | -0.104 | -0.174 | -0.313 |
| disp_b200 | 5 | 49 | 42 | 1.435 | [-1.59, 7.00] | False | 1.787 | 1.582 | 1.377 | 0.966 | 0.144 |
| disp_b200 | 20 | 19 | 19 | 3.098 | n/a | False | 5.867 | 5.479 | 5.090 | 4.313 | 2.760 |
| avail_h100 | 1 | 57 | 11 | -1.228 | [-4.23, 2.12] | False | -0.024 | -0.063 | -0.101 | -0.177 | -0.329 |
| avail_h100 | 5 | 49 | 43 | 0.759 | [-1.87, 4.67] | False | 1.162 | 0.953 | 0.745 | 0.328 | -0.506 |
| avail_h100 | 20 | 19 | 18 | 0.474 | n/a | False | 1.719 | 1.398 | 1.078 | 0.436 | -0.848 |
| avail_b200 | 1 | 57 | 10 | -1.504 | [-4.68, 1.84] | False | -0.053 | -0.088 | -0.122 | -0.191 | -0.330 |
| avail_b200 | 5 | 49 | 43 | 1.230 | [-1.73, 6.48] | False | 1.610 | 1.400 | 1.191 | 0.772 | -0.065 |
| avail_b200 | 20 | 19 | 18 | 3.236 | n/a | False | 5.937 | 5.569 | 5.201 | 4.465 | 2.994 |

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
| neocloud | level_h100 | 1 | 77 | 36 | -0.027 | -0.011 | [-0.30, 0.21] | 0.923 | 1.000 | 0.870 | False |  |
| neocloud | level_h100 | 5 | 73 | 34 | 0.532 | 0.087 | [-0.18, 0.25] | 0.299 | 0.848 | 0.446 | False |  |
| neocloud | level_h100 | 20 | 58 | 24 | n/a | -0.035 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| neocloud | level_b200 | 1 | 77 | 28 | -0.732 | -0.320 | [-0.44, -0.18] | 0.001 | 0.029 | 0.013 | True |  |
| neocloud | level_b200 | 5 | 73 | 26 | -0.945 | -0.156 | [-0.26, -0.03] | 0.009 | 0.237 | 0.246 | False |  |
| neocloud | level_b200 | 20 | 58 | 24 | n/a | -0.177 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| neocloud | disp_h100 | 1 | 77 | 56 | -0.053 | -0.041 | [-0.21, 0.17] | 0.724 | 1.000 | 0.662 | False |  |
| neocloud | disp_h100 | 5 | 73 | 55 | -0.353 | -0.103 | [-0.33, 0.06] | 0.198 | 0.848 | 0.246 | False |  |
| neocloud | disp_h100 | 20 | 58 | 47 | n/a | -0.136 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| neocloud | disp_b200 | 1 | 77 | 18 | 0.194 | 0.185 | [-0.13, 0.40] | 0.057 | 0.767 | 0.091 | False |  |
| neocloud | disp_b200 | 5 | 73 | 16 | 0.250 | 0.091 | [-0.10, 0.21] | 0.089 | 0.848 | 0.462 | False |  |
| neocloud | disp_b200 | 20 | 58 | 13 | n/a | 0.128 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| neocloud | avail_h100 | 1 | 77 | 25 | -0.007 | -0.063 | [-0.32, 0.21] | 0.661 | 1.000 | 0.571 | False |  |
| neocloud | avail_h100 | 5 | 73 | 23 | -0.027 | -0.086 | [-0.23, 0.09] | 0.275 | 0.848 | 0.154 | False |  |
| neocloud | avail_h100 | 20 | 58 | 17 | n/a | -0.054 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| neocloud | avail_b200 | 1 | 77 | 20 | -0.008 | -0.070 | [-0.32, 0.20] | 0.622 | 1.000 | 0.558 | False |  |
| neocloud | avail_b200 | 5 | 73 | 18 | -0.028 | -0.089 | [-0.23, 0.08] | 0.252 | 0.848 | 0.123 | False |  |
| neocloud | avail_b200 | 20 | 58 | 14 | n/a | -0.073 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| gpu_semis | level_h100 | 1 | 77 | 36 | -0.029 | -0.034 | [-0.28, 0.12] | 0.729 | 1.000 | 0.805 | False |  |
| gpu_semis | level_h100 | 5 | 73 | 34 | 0.263 | 0.100 | [-0.13, 0.26] | 0.155 | 0.848 | 0.431 | False |  |
| gpu_semis | level_h100 | 20 | 58 | 24 | n/a | -0.007 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| gpu_semis | level_b200 | 1 | 77 | 28 | -0.170 | -0.209 | [-0.48, 0.02] | 0.162 | 0.848 | 0.091 | False |  |
| gpu_semis | level_b200 | 5 | 73 | 26 | -0.252 | -0.097 | [-0.23, 0.05] | 0.101 | 0.848 | 0.569 | False |  |
| gpu_semis | level_b200 | 20 | 58 | 24 | n/a | -0.171 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| gpu_semis | disp_h100 | 1 | 77 | 56 | -0.004 | -0.008 | [-0.21, 0.26] | 0.946 | 1.000 | 0.961 | False |  |
| gpu_semis | disp_h100 | 5 | 73 | 55 | -0.021 | -0.015 | [-0.28, 0.21] | 0.890 | 1.000 | 0.862 | False |  |
| gpu_semis | disp_h100 | 20 | 58 | 47 | n/a | -0.125 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| gpu_semis | disp_b200 | 1 | 77 | 18 | 0.068 | 0.182 | [-0.15, 0.47] | 0.222 | 0.848 | 0.156 | False |  |
| gpu_semis | disp_b200 | 5 | 73 | 16 | 0.111 | 0.095 | [-0.13, 0.24] | 0.229 | 0.848 | 0.462 | False |  |
| gpu_semis | disp_b200 | 20 | 58 | 13 | n/a | 0.145 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| gpu_semis | avail_h100 | 1 | 77 | 25 | -0.004 | -0.090 | [-0.36, 0.18] | 0.533 | 1.000 | 0.286 | False |  |
| gpu_semis | avail_h100 | 5 | 73 | 23 | -0.013 | -0.095 | [-0.23, 0.06] | 0.180 | 0.848 | 0.138 | False |  |
| gpu_semis | avail_h100 | 20 | 58 | 17 | n/a | -0.044 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| gpu_semis | avail_b200 | 1 | 77 | 20 | -0.003 | -0.082 | [-0.35, 0.20] | 0.577 | 1.000 | 0.299 | False |  |
| gpu_semis | avail_b200 | 5 | 73 | 18 | -0.013 | -0.099 | [-0.24, 0.05] | 0.154 | 0.848 | 0.154 | False |  |
| gpu_semis | avail_b200 | 20 | 58 | 14 | n/a | -0.065 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| power_capacity | level_h100 | 1 | 77 | 36 | -0.040 | -0.029 | [-0.18, 0.07] | 0.661 | 1.000 | 0.779 | False |  |
| power_capacity | level_h100 | 5 | 73 | 34 | 0.406 | 0.108 | [-0.05, 0.26] | 0.134 | 0.848 | 0.369 | False |  |
| power_capacity | level_h100 | 20 | 58 | 24 | n/a | 0.212 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| power_capacity | level_b200 | 1 | 77 | 28 | -0.329 | -0.241 | [-0.39, -0.08] | 0.014 | 0.249 | 0.039 | False |  |
| power_capacity | level_b200 | 5 | 73 | 26 | -0.099 | -0.027 | [-0.20, 0.11] | 0.637 | 1.000 | 0.923 | False |  |
| power_capacity | level_b200 | 20 | 58 | 24 | n/a | 0.090 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| power_capacity | disp_h100 | 1 | 77 | 56 | 0.000 | 0.000 | [-0.22, 0.26] | 0.999 | 1.000 | 1.000 | False |  |
| power_capacity | disp_h100 | 5 | 73 | 55 | -0.033 | -0.016 | [-0.25, 0.18] | 0.868 | 1.000 | 0.908 | False |  |
| power_capacity | disp_h100 | 20 | 58 | 47 | n/a | -0.128 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| power_capacity | disp_b200 | 1 | 77 | 18 | 0.066 | 0.106 | [-0.19, 0.28] | 0.314 | 0.848 | 0.403 | False |  |
| power_capacity | disp_b200 | 5 | 73 | 16 | 0.013 | 0.008 | [-0.16, 0.14] | 0.899 | 1.000 | 0.985 | False |  |
| power_capacity | disp_b200 | 20 | 58 | 13 | n/a | -0.125 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| power_capacity | avail_h100 | 1 | 77 | 25 | -0.004 | -0.064 | [-0.25, 0.13] | 0.547 | 1.000 | 0.532 | False |  |
| power_capacity | avail_h100 | 5 | 73 | 23 | -0.016 | -0.085 | [-0.24, 0.11] | 0.272 | 0.848 | 0.123 | False |  |
| power_capacity | avail_h100 | 20 | 58 | 17 | n/a | -0.061 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| power_capacity | avail_b200 | 1 | 77 | 20 | -0.004 | -0.061 | [-0.25, 0.14] | 0.575 | 1.000 | 0.532 | False |  |
| power_capacity | avail_b200 | 5 | 73 | 18 | -0.016 | -0.084 | [-0.24, 0.12] | 0.283 | 0.848 | 0.185 | False |  |
| power_capacity | avail_b200 | 20 | 58 | 14 | n/a | -0.080 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |

## Diagnostic: cross-correlogram (descriptive, not a test)

corr(signal at session t, basket excess return of session t+k). k < 0: returns realized before the signal was known; k = 0 is the predictive test.

| k | level_b200 | level_h100 |
|---|---|---|
| -5 | 0.05 [-0.10, 0.22] | -0.07 [-0.25, 0.19] |
| -4 | 0.02 [-0.09, 0.12] | -0.26 [-0.42, -0.07] |
| -3 | -0.11 [-0.25, 0.07] | -0.03 [-0.24, 0.24] |
| -2 | -0.21 [-0.37, -0.02] | -0.18 [-0.35, -0.01] |
| -1 | -0.04 [-0.38, 0.28] | -0.22 [-0.36, -0.04] |
| 0 | -0.30 [-0.46, -0.14] | -0.02 [-0.27, 0.15] |
| 1 | -0.09 [-0.30, 0.14] | 0.01 [-0.24, 0.26] |
| 2 | 0.08 [-0.06, 0.21] | 0.13 [-0.04, 0.33] |
| 3 | 0.03 [-0.18, 0.27] | 0.12 [-0.13, 0.29] |
| 4 | 0.04 [-0.08, 0.20] | 0.27 [-0.06, 0.44] |
| 5 | -0.00 [-0.14, 0.15] | 0.02 [-0.27, 0.21] |

