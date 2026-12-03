# Claim 4 evaluation: does our GPU rental index lead compute-linked equities?

Generated 2026-12-03T22:18:26.709384+00:00. Pre-registration: `docs/claim4_plan.md`. Tests and evaluations declared for claim 4: 114; variant entries project-wide: 66.

Bars: Alpaca market data API, SIP feed, adjusted for splits and dividends. Bars are not stored in the repository (D29); manifest `reports/claim4/data_manifest.json`, SHA-256 `569b74813b07421e...`. Index: fixed-panel history series built from gpurentalprices.com data (CC BY 4.0, "GPU rental price data by gpurentalprices.com").

This report shows aggregate statistics only. Outcome: category-balanced basket of 21 compute-linked stocks minus XLK, from the open after the signal to the close h sessions later.

## Verdict

- **No signal passed the validation gate. The paper strategy stays in shadow mode.**
- Family P (primary lead-lag): 0 of 18 tests pass after Holm and the permutation check.
- Family E (event study): 0 of 6 pass; events per GPU and horizon range from 1 to 10 (minimum for inference: 10).
- Family W (walk-forward): 0 of 18 pass; at most 54 out-of-sample forecasts (minimum: 120).
- Family S (bucket baskets, secondary): 1 of 54 pass at a false discovery rate of 10%.

## Sample and power

| horizon (sessions) | windows | first | last | MDE |rho|, alpha 0.05 | MDE |rho|, Holm first step |
|---|---|---|---|---|---|
| 1 | 74 | 2026-08-20 | 2026-12-03 | 0.32 | 0.43 |
| 5 | 70 | 2026-08-20 | 2026-11-27 | 0.33 | 0.44 |
| 20 | 55 | 2026-08-20 | 2026-11-05 | 0.37 | 0.49 |

MDE: smallest correlation detectable with 80% power (Fisher z). Windows overlap for h > 1, so the effective sample is smaller still. Realistic predictive correlations for daily returns are 0.1 or less; detecting 0.1 after Holm needs about 1,463 sessions.

## Family P: lead-lag, basket minus benchmark (primary)

Slope: excess return in % for a signal change of 0.01. rho: Pearson correlation with a 95% block-bootstrap interval. p HAC: Newey-West t-test; p Holm: adjusted over the 18 tests; p perm: circular-shift permutation.

| signal | h | n | non-zero | slope | rho | rho 95% CI | p HAC | p adj | p perm | passes | note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 74 | 35 | -0.033 | -0.024 | [-0.28, 0.16] | 0.820 | 1.000 | 0.905 | False |  |
| level_h100 | 5 | 70 | 32 | 0.409 | 0.106 | [-0.13, 0.27] | 0.167 | 1.000 | 0.339 | False |  |
| level_h100 | 20 | 55 | 22 | n/a | -0.068 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| level_b200 | 1 | 74 | 27 | -0.431 | -0.313 | [-0.47, -0.15] | 0.006 | 0.099 | 0.014 | False |  |
| level_b200 | 5 | 70 | 26 | -0.413 | -0.108 | [-0.23, 0.02] | 0.076 | 1.000 | 0.419 | False |  |
| level_b200 | 20 | 55 | 24 | n/a | -0.108 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| disp_h100 | 1 | 74 | 56 | -0.019 | -0.025 | [-0.22, 0.22] | 0.843 | 1.000 | 0.797 | False |  |
| disp_h100 | 5 | 70 | 54 | -0.238 | -0.099 | [-0.33, 0.10] | 0.250 | 1.000 | 0.258 | False |  |
| disp_h100 | 20 | 55 | 46 | n/a | -0.201 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| disp_b200 | 1 | 74 | 17 | 0.113 | 0.179 | [-0.14, 0.40] | 0.112 | 1.000 | 0.162 | False |  |
| disp_b200 | 5 | 70 | 15 | 0.107 | 0.060 | [-0.14, 0.19] | 0.333 | 1.000 | 0.661 | False |  |
| disp_b200 | 20 | 55 | 12 | n/a | 0.100 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| avail_h100 | 1 | 74 | 22 | -0.001 | -0.013 | [-0.21, 0.21] | 0.919 | 1.000 | 0.919 | False |  |
| avail_h100 | 5 | 70 | 21 | -0.008 | -0.036 | [-0.16, 0.07] | 0.429 | 1.000 | 0.516 | False |  |
| avail_h100 | 20 | 55 | 17 | n/a | -0.061 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| avail_b200 | 1 | 74 | 17 | -0.001 | -0.014 | [-0.21, 0.22] | 0.912 | 1.000 | 0.824 | False |  |
| avail_b200 | 5 | 70 | 16 | -0.008 | -0.039 | [-0.16, 0.07] | 0.377 | 1.000 | 0.565 | False |  |
| avail_b200 | 20 | 55 | 14 | n/a | -0.083 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |

## Family E: event study on index moves of 2% or more

| GPU | h | events | mean signed CAR % | 95% CI % | p sign-flip | p Holm | passes | note |
|---|---|---|---|---|---|---|---|---|
| H100 | 1 | 10 | -0.621 | [-2.15, 1.13] | 0.498 | 1.000 | False |  |
| H100 | 5 | 5 | 2.801 | n/a | 0.375 | 1.000 | False | insufficient events (5 < 10); descriptive only |
| H100 | 20 | 1 | 2.018 | n/a | 1.000 | 1.000 | False | insufficient events (1 < 10); descriptive only |
| B200 | 1 | 6 | -2.713 | n/a | 0.031 | 0.188 | False | insufficient events (6 < 10); descriptive only |
| B200 | 5 | 5 | -4.061 | n/a | 0.062 | 0.312 | False | insufficient events (5 < 10); descriptive only |
| B200 | 20 | 3 | -4.257 | n/a | 1.000 | 1.000 | False | insufficient events (3 < 10); descriptive only |

## Family W: walk-forward forecasts against naive baselines

Baselines: B0 zero excess return; B1 expanding mean. R2 OS: out-of-sample R-squared of the model relative to each baseline. CW p: Clark-West one-sided p-value; Holm over the 18 models uses the larger of the two.

| signal | h | OOS | R2 OS vs B0 | R2 OS vs B1 | CW p B0 | CW p B1 | hit rate | p Holm | passes | note |
|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 54 | -0.142 | -0.126 | 0.737 | 0.787 | 0.500 | 1.000 | False | 54 out-of-sample forecasts < 120 required |
| level_h100 | 5 | 46 | -0.008 | -0.028 | 0.181 | 0.379 | 0.761 | 1.000 | False | 46 out-of-sample forecasts < 120 required |
| level_h100 | 20 | 16 | 0.433 | -0.073 | n/a | n/a | 0.875 | n/a | False | 16 out-of-sample forecasts < 120 required |
| level_b200 | 1 | 54 | -0.077 | -0.062 | 0.031 | 0.018 | 0.556 | 0.563 | False | 54 out-of-sample forecasts < 120 required |
| level_b200 | 5 | 46 | 0.032 | 0.012 | 0.130 | 0.068 | 0.761 | 1.000 | False | 46 out-of-sample forecasts < 120 required |
| level_b200 | 20 | 16 | 0.335 | -0.258 | n/a | n/a | 0.875 | n/a | False | 16 out-of-sample forecasts < 120 required |
| disp_h100 | 1 | 54 | -0.050 | -0.035 | 0.841 | 0.952 | 0.500 | 1.000 | False | 54 out-of-sample forecasts < 120 required |
| disp_h100 | 5 | 46 | 0.008 | -0.012 | 0.253 | 0.774 | 0.696 | 1.000 | False | 46 out-of-sample forecasts < 120 required |
| disp_h100 | 20 | 16 | 0.572 | 0.191 | n/a | n/a | 0.875 | n/a | False | 16 out-of-sample forecasts < 120 required |
| disp_b200 | 1 | 54 | -0.056 | -0.041 | 0.325 | 0.301 | 0.537 | 1.000 | False | 54 out-of-sample forecasts < 120 required |
| disp_b200 | 5 | 46 | 0.013 | -0.007 | 0.201 | 0.415 | 0.717 | 1.000 | False | 46 out-of-sample forecasts < 120 required |
| disp_b200 | 20 | 16 | 0.409 | -0.118 | n/a | n/a | 0.875 | n/a | False | 16 out-of-sample forecasts < 120 required |
| avail_h100 | 1 | 54 | -0.738 | -0.713 | 0.407 | 0.447 | 0.500 | 1.000 | False | 54 out-of-sample forecasts < 120 required |
| avail_h100 | 5 | 46 | -14.595 | -14.907 | 0.542 | 0.630 | 0.674 | 1.000 | False | 46 out-of-sample forecasts < 120 required |
| avail_h100 | 20 | 16 | -44.209 | -84.562 | n/a | n/a | 0.562 | n/a | False | 16 out-of-sample forecasts < 120 required |
| avail_b200 | 1 | 54 | -0.109 | -0.093 | 0.821 | 0.853 | 0.500 | 1.000 | False | 54 out-of-sample forecasts < 120 required |
| avail_b200 | 5 | 46 | 0.025 | 0.005 | 0.166 | 0.132 | 0.696 | 1.000 | False | 46 out-of-sample forecasts < 120 required |
| avail_b200 | 20 | 16 | 0.312 | -0.303 | n/a | n/a | 0.938 | n/a | False | 16 out-of-sample forecasts < 120 required |

## Gate G3: long-short strategy on the walk-forward forecasts, net of costs

Trades only when the forecast exceeds the round-trip cost. Mean net return per window in %, by cost multiple. Costs are assumptions (docs/claim4_plan.md section 7): 15 bps per side for stocks, 3 bps for XLK, 1 bp fees on sells, borrow 5.0% a year on short stocks and 0.5% on the short benchmark.

| signal | h | windows | trades | Sharpe | 95% CI | passes | 0x | 0.5x | 1x | 2x | 4x |
|---|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 54 | 10 | -1.944 | [-5.58, 1.83] | False | -0.053 | -0.089 | -0.126 | -0.199 | -0.346 |
| level_h100 | 5 | 46 | 39 | 1.514 | [-1.55, 7.05] | False | 1.833 | 1.630 | 1.427 | 1.020 | 0.208 |
| level_h100 | 20 | 16 | 16 | 3.433 | n/a | False | 6.544 | 6.156 | 5.767 | 4.990 | 3.437 |
| level_b200 | 1 | 54 | 9 | 2.964 | [-0.96, 6.01] | False | 0.213 | 0.179 | 0.146 | 0.080 | -0.053 |
| level_b200 | 5 | 46 | 40 | 1.775 | [-1.40, 8.06] | False | 2.102 | 1.894 | 1.686 | 1.269 | 0.436 |
| level_b200 | 20 | 16 | 16 | 3.433 | n/a | False | 6.544 | 6.156 | 5.767 | 4.990 | 3.437 |
| disp_h100 | 1 | 54 | 3 | -3.684 | [-6.29, 0.00] | False | -0.173 | -0.184 | -0.196 | -0.218 | -0.262 |
| disp_h100 | 5 | 46 | 40 | 1.359 | [-1.85, 6.99] | False | 1.730 | 1.523 | 1.317 | 0.904 | 0.079 |
| disp_h100 | 20 | 16 | 16 | 3.433 | n/a | False | 6.544 | 6.156 | 5.767 | 4.990 | 3.437 |
| disp_b200 | 1 | 54 | 9 | -1.632 | [-4.90, 2.79] | False | -0.044 | -0.077 | -0.110 | -0.176 | -0.308 |
| disp_b200 | 5 | 46 | 39 | 1.710 | [-1.44, 7.77] | False | 2.031 | 1.828 | 1.625 | 1.218 | 0.406 |
| disp_b200 | 20 | 16 | 16 | 3.433 | n/a | False | 6.544 | 6.156 | 5.767 | 4.990 | 3.437 |
| avail_h100 | 1 | 54 | 11 | -3.019 | [-5.39, -0.55] | False | -0.158 | -0.199 | -0.239 | -0.319 | -0.480 |
| avail_h100 | 5 | 46 | 40 | 0.974 | [-1.71, 4.79] | False | 1.365 | 1.158 | 0.952 | 0.539 | -0.287 |
| avail_h100 | 20 | 16 | 15 | 0.408 | n/a | False | 1.619 | 1.311 | 1.002 | 0.386 | -0.848 |
| avail_b200 | 1 | 54 | 9 | -2.803 | [-5.25, -0.29] | False | -0.145 | -0.177 | -0.210 | -0.276 | -0.407 |
| avail_b200 | 5 | 46 | 40 | 1.485 | [-1.45, 6.90] | False | 1.841 | 1.634 | 1.427 | 1.012 | 0.182 |
| avail_b200 | 20 | 16 | 15 | 3.611 | n/a | False | 6.627 | 6.263 | 5.899 | 5.171 | 3.714 |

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
| neocloud | level_h100 | 1 | 74 | 35 | -0.026 | -0.011 | [-0.31, 0.21] | 0.927 | 1.000 | 0.905 | False |  |
| neocloud | level_h100 | 5 | 70 | 32 | 0.536 | 0.091 | [-0.19, 0.26] | 0.302 | 1.000 | 0.387 | False |  |
| neocloud | level_h100 | 20 | 55 | 22 | n/a | -0.136 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| neocloud | level_b200 | 1 | 74 | 27 | -0.762 | -0.333 | [-0.46, -0.20] | 0.001 | 0.033 | 0.014 | True |  |
| neocloud | level_b200 | 5 | 70 | 26 | -0.883 | -0.152 | [-0.26, -0.02] | 0.012 | 0.248 | 0.242 | False |  |
| neocloud | level_b200 | 20 | 55 | 24 | n/a | -0.171 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| neocloud | disp_h100 | 1 | 74 | 56 | -0.053 | -0.042 | [-0.22, 0.17] | 0.724 | 1.000 | 0.703 | False |  |
| neocloud | disp_h100 | 5 | 70 | 54 | -0.413 | -0.112 | [-0.35, 0.09] | 0.196 | 0.964 | 0.242 | False |  |
| neocloud | disp_h100 | 20 | 55 | 46 | n/a | -0.183 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| neocloud | disp_b200 | 1 | 74 | 17 | 0.198 | 0.188 | [-0.12, 0.39] | 0.056 | 0.695 | 0.122 | False |  |
| neocloud | disp_b200 | 5 | 70 | 15 | 0.273 | 0.101 | [-0.11, 0.22] | 0.064 | 0.695 | 0.371 | False |  |
| neocloud | disp_b200 | 20 | 55 | 12 | n/a | 0.155 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| neocloud | avail_h100 | 1 | 74 | 22 | -0.003 | -0.026 | [-0.26, 0.22] | 0.843 | 1.000 | 0.743 | False |  |
| neocloud | avail_h100 | 5 | 70 | 21 | -0.009 | -0.028 | [-0.15, 0.08] | 0.551 | 1.000 | 0.694 | False |  |
| neocloud | avail_h100 | 20 | 55 | 17 | n/a | -0.055 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| neocloud | avail_b200 | 1 | 74 | 17 | -0.004 | -0.033 | [-0.26, 0.22] | 0.800 | 1.000 | 0.716 | False |  |
| neocloud | avail_b200 | 5 | 70 | 16 | -0.010 | -0.032 | [-0.15, 0.08] | 0.483 | 1.000 | 0.645 | False |  |
| neocloud | avail_b200 | 20 | 55 | 14 | n/a | -0.073 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| gpu_semis | level_h100 | 1 | 74 | 35 | -0.032 | -0.040 | [-0.30, 0.13] | 0.698 | 1.000 | 0.919 | False |  |
| gpu_semis | level_h100 | 5 | 70 | 32 | 0.275 | 0.107 | [-0.13, 0.27] | 0.142 | 0.866 | 0.355 | False |  |
| gpu_semis | level_h100 | 20 | 55 | 22 | n/a | -0.095 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| gpu_semis | level_b200 | 1 | 74 | 27 | -0.186 | -0.230 | [-0.50, 0.01] | 0.144 | 0.866 | 0.095 | False |  |
| gpu_semis | level_b200 | 5 | 70 | 26 | -0.263 | -0.103 | [-0.23, 0.04] | 0.091 | 0.820 | 0.500 | False |  |
| gpu_semis | level_b200 | 20 | 55 | 24 | n/a | -0.167 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| gpu_semis | disp_h100 | 1 | 74 | 56 | -0.004 | -0.009 | [-0.22, 0.25] | 0.947 | 1.000 | 0.932 | False |  |
| gpu_semis | disp_h100 | 5 | 70 | 54 | -0.153 | -0.095 | [-0.31, 0.10] | 0.258 | 1.000 | 0.226 | False |  |
| gpu_semis | disp_h100 | 20 | 55 | 46 | n/a | -0.155 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| gpu_semis | disp_b200 | 1 | 74 | 17 | 0.073 | 0.197 | [-0.14, 0.48] | 0.193 | 0.964 | 0.122 | False |  |
| gpu_semis | disp_b200 | 5 | 70 | 15 | 0.073 | 0.062 | [-0.18, 0.22] | 0.441 | 1.000 | 0.629 | False |  |
| gpu_semis | disp_b200 | 20 | 55 | 12 | n/a | 0.162 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| gpu_semis | avail_h100 | 1 | 74 | 22 | 0.000 | 0.005 | [-0.21, 0.26] | 0.968 | 1.000 | 0.959 | False |  |
| gpu_semis | avail_h100 | 5 | 70 | 21 | -0.007 | -0.046 | [-0.15, 0.06] | 0.294 | 1.000 | 0.452 | False |  |
| gpu_semis | avail_h100 | 20 | 55 | 17 | n/a | -0.044 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| gpu_semis | avail_b200 | 1 | 74 | 17 | 0.001 | 0.014 | [-0.20, 0.27] | 0.920 | 1.000 | 0.851 | False |  |
| gpu_semis | avail_b200 | 5 | 70 | 16 | -0.007 | -0.053 | [-0.16, 0.06] | 0.235 | 1.000 | 0.484 | False |  |
| gpu_semis | avail_b200 | 20 | 55 | 14 | n/a | -0.065 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| power_capacity | level_h100 | 1 | 74 | 35 | -0.041 | -0.030 | [-0.18, 0.07] | 0.656 | 1.000 | 0.851 | False |  |
| power_capacity | level_h100 | 5 | 70 | 32 | 0.417 | 0.114 | [-0.05, 0.28] | 0.136 | 0.866 | 0.274 | False |  |
| power_capacity | level_h100 | 20 | 55 | 22 | n/a | 0.110 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| power_capacity | level_b200 | 1 | 74 | 27 | -0.345 | -0.250 | [-0.40, -0.10] | 0.014 | 0.248 | 0.041 | False |  |
| power_capacity | level_b200 | 5 | 70 | 26 | -0.092 | -0.025 | [-0.21, 0.11] | 0.660 | 1.000 | 0.823 | False |  |
| power_capacity | level_b200 | 20 | 55 | 24 | n/a | 0.110 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| power_capacity | disp_h100 | 1 | 74 | 56 | 0.000 | 0.000 | [-0.22, 0.25] | 0.999 | 1.000 | 0.986 | False |  |
| power_capacity | disp_h100 | 5 | 70 | 54 | -0.149 | -0.065 | [-0.28, 0.15] | 0.480 | 1.000 | 0.435 | False |  |
| power_capacity | disp_h100 | 20 | 55 | 46 | n/a | -0.197 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| power_capacity | disp_b200 | 1 | 74 | 17 | 0.069 | 0.108 | [-0.18, 0.29] | 0.307 | 1.000 | 0.405 | False |  |
| power_capacity | disp_b200 | 5 | 70 | 15 | -0.025 | -0.015 | [-0.18, 0.11] | 0.814 | 1.000 | 0.903 | False |  |
| power_capacity | disp_b200 | 20 | 55 | 12 | n/a | -0.103 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| power_capacity | avail_h100 | 1 | 74 | 22 | 0.000 | 0.002 | [-0.15, 0.19] | 0.984 | 1.000 | 0.959 | False |  |
| power_capacity | avail_h100 | 5 | 70 | 21 | -0.007 | -0.037 | [-0.18, 0.10] | 0.501 | 1.000 | 0.468 | False |  |
| power_capacity | avail_h100 | 20 | 55 | 17 | n/a | -0.064 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| power_capacity | avail_b200 | 1 | 74 | 17 | 0.000 | 0.005 | [-0.15, 0.19] | 0.960 | 1.000 | 0.919 | False |  |
| power_capacity | avail_b200 | 5 | 70 | 16 | -0.007 | -0.036 | [-0.18, 0.11] | 0.526 | 1.000 | 0.468 | False |  |
| power_capacity | avail_b200 | 20 | 55 | 14 | n/a | -0.083 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |

## Diagnostic: cross-correlogram (descriptive, not a test)

corr(signal at session t, basket excess return of session t+k). k < 0: returns realized before the signal was known; k = 0 is the predictive test.

| k | level_b200 | level_h100 |
|---|---|---|
| -5 | -0.01 [-0.17, 0.17] | -0.11 [-0.28, 0.14] |
| -4 | -0.02 [-0.10, 0.08] | -0.29 [-0.43, -0.11] |
| -3 | -0.17 [-0.34, 0.00] | -0.05 [-0.29, 0.22] |
| -2 | -0.24 [-0.40, -0.07] | -0.19 [-0.36, -0.03] |
| -1 | -0.02 [-0.36, 0.30] | -0.21 [-0.35, -0.01] |
| 0 | -0.31 [-0.47, -0.15] | -0.02 [-0.28, 0.16] |
| 1 | -0.09 [-0.32, 0.15] | 0.00 [-0.26, 0.24] |
| 2 | 0.08 [-0.08, 0.22] | 0.13 [-0.05, 0.35] |
| 3 | -0.01 [-0.21, 0.24] | 0.09 [-0.17, 0.26] |
| 4 | 0.03 [-0.08, 0.21] | 0.28 [-0.07, 0.45] |
| 5 | -0.01 [-0.14, 0.14] | 0.04 [-0.25, 0.23] |

