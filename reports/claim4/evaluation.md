# Claim 4 evaluation: does our GPU rental index lead compute-linked equities?

Generated 2026-12-20T02:20:06.536676+00:00. Pre-registration: `docs/claim4_plan.md`. Tests and evaluations declared for claim 4: 114; variant entries project-wide: 66.

Bars: Alpaca market data API, SIP feed, adjusted for splits and dividends. Bars are not stored in the repository (D29); manifest `reports/claim4/data_manifest.json`, SHA-256 `f7161b7cad666ba2...`. Index: fixed-panel history series built from gpurentalprices.com data (CC BY 4.0, "GPU rental price data by gpurentalprices.com").

This report shows aggregate statistics only. Outcome: category-balanced basket of 21 compute-linked stocks minus XLK, from the open after the signal to the close h sessions later.

## Verdict

- **No signal passed the validation gate. The paper strategy stays in shadow mode.**
- Family P (primary lead-lag): 0 of 18 tests pass after Holm and the permutation check.
- Family E (event study): 0 of 6 pass; events per GPU and horizon range from 2 to 10 (minimum for inference: 10).
- Family W (walk-forward): 0 of 18 pass; at most 65 out-of-sample forecasts (minimum: 120).
- Family S (bucket baskets, secondary): 1 of 54 pass at a false discovery rate of 10%.

## Sample and power

| horizon (sessions) | windows | first | last | MDE |rho|, alpha 0.05 | MDE |rho|, Holm first step |
|---|---|---|---|---|---|
| 1 | 85 | 2026-08-20 | 2026-12-18 | 0.30 | 0.40 |
| 5 | 81 | 2026-08-20 | 2026-12-14 | 0.31 | 0.41 |
| 20 | 66 | 2026-08-20 | 2026-11-20 | 0.34 | 0.45 |

MDE: smallest correlation detectable with 80% power (Fisher z). Windows overlap for h > 1, so the effective sample is smaller still. Realistic predictive correlations for daily returns are 0.1 or less; detecting 0.1 after Holm needs about 1,463 sessions.

## Family P: lead-lag, basket minus benchmark (primary)

Slope: excess return in % for a signal change of 0.01. rho: Pearson correlation with a 95% block-bootstrap interval. p HAC: Newey-West t-test; p Holm: adjusted over the 18 tests; p perm: circular-shift permutation.

| signal | h | n | non-zero | slope | rho | rho 95% CI | p HAC | p adj | p perm | passes | note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 85 | 42 | -0.078 | -0.053 | [-0.29, 0.12] | 0.619 | 1.000 | 0.729 | False |  |
| level_h100 | 5 | 81 | 39 | 0.319 | 0.080 | [-0.14, 0.23] | 0.291 | 1.000 | 0.397 | False |  |
| level_h100 | 20 | 66 | 29 | 0.057 | 0.012 | [-0.22, 0.17] | 0.857 | 1.000 | 0.929 | False |  |
| level_b200 | 1 | 85 | 28 | -0.421 | -0.288 | [-0.43, -0.15] | 0.004 | 0.071 | 0.012 | False |  |
| level_b200 | 5 | 81 | 28 | -0.408 | -0.104 | [-0.21, 0.01] | 0.049 | 0.739 | 0.370 | False |  |
| level_b200 | 20 | 66 | 25 | -0.559 | -0.129 | [-0.28, 0.15] | 0.229 | 1.000 | 0.321 | False |  |
| disp_h100 | 1 | 85 | 58 | 0.045 | 0.057 | [-0.17, 0.31] | 0.656 | 1.000 | 0.624 | False |  |
| disp_h100 | 5 | 81 | 57 | -0.205 | -0.095 | [-0.29, 0.06] | 0.228 | 1.000 | 0.205 | False |  |
| disp_h100 | 20 | 66 | 51 | -0.415 | -0.152 | [-0.29, 0.05] | 0.008 | 0.137 | 0.071 | False |  |
| disp_b200 | 1 | 85 | 18 | 0.111 | 0.165 | [-0.13, 0.36] | 0.107 | 1.000 | 0.188 | False |  |
| disp_b200 | 5 | 81 | 18 | 0.123 | 0.069 | [-0.10, 0.17] | 0.196 | 1.000 | 0.548 | False |  |
| disp_b200 | 20 | 66 | 14 | 0.119 | 0.060 | [-0.24, 0.25] | 0.577 | 1.000 | 0.607 | False |  |
| avail_h100 | 1 | 85 | 29 | -0.005 | -0.068 | [-0.29, 0.16] | 0.600 | 1.000 | 0.553 | False |  |
| avail_h100 | 5 | 81 | 27 | -0.024 | -0.125 | [-0.25, 0.02] | 0.081 | 0.985 | 0.151 | False |  |
| avail_h100 | 20 | 66 | 20 | -0.014 | -0.057 | [-0.17, 0.05] | 0.063 | 0.889 | 0.357 | False |  |
| avail_b200 | 1 | 85 | 24 | -0.005 | -0.069 | [-0.29, 0.17] | 0.596 | 1.000 | 0.518 | False |  |
| avail_b200 | 5 | 81 | 22 | -0.024 | -0.128 | [-0.26, 0.02] | 0.076 | 0.985 | 0.151 | False |  |
| avail_b200 | 20 | 66 | 15 | -0.017 | -0.074 | [-0.15, 0.07] | 0.029 | 0.457 | 0.393 | False |  |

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
| level_h100 | 1 | 65 | -0.118 | -0.102 | 0.734 | 0.771 | 0.492 | 1.000 | False | 65 out-of-sample forecasts < 120 required |
| level_h100 | 5 | 57 | -0.038 | -0.029 | 0.249 | 0.441 | 0.719 | 1.000 | False | 57 out-of-sample forecasts < 120 required |
| level_h100 | 20 | 27 | -0.252 | -0.309 | n/a | n/a | 0.778 | n/a | False | 27 out-of-sample forecasts < 120 required |
| level_b200 | 1 | 65 | -0.068 | -0.052 | 0.032 | 0.018 | 0.538 | 0.578 | False | 65 out-of-sample forecasts < 120 required |
| level_b200 | 5 | 57 | 0.003 | 0.011 | 0.191 | 0.056 | 0.719 | 1.000 | False | 57 out-of-sample forecasts < 120 required |
| level_b200 | 20 | 27 | -0.023 | -0.070 | n/a | n/a | 0.815 | n/a | False | 27 out-of-sample forecasts < 120 required |
| disp_h100 | 1 | 65 | -0.046 | -0.030 | 0.861 | 0.953 | 0.492 | 1.000 | False | 65 out-of-sample forecasts < 120 required |
| disp_h100 | 5 | 57 | -0.017 | -0.009 | 0.306 | 0.538 | 0.649 | 1.000 | False | 57 out-of-sample forecasts < 120 required |
| disp_h100 | 20 | 27 | 0.080 | 0.038 | n/a | n/a | 0.815 | n/a | False | 27 out-of-sample forecasts < 120 required |
| disp_b200 | 1 | 65 | -0.050 | -0.035 | 0.330 | 0.295 | 0.523 | 1.000 | False | 65 out-of-sample forecasts < 120 required |
| disp_b200 | 5 | 57 | -0.012 | -0.004 | 0.254 | 0.371 | 0.684 | 1.000 | False | 57 out-of-sample forecasts < 120 required |
| disp_b200 | 20 | 27 | -0.040 | -0.088 | n/a | n/a | 0.815 | n/a | False | 27 out-of-sample forecasts < 120 required |
| avail_h100 | 1 | 65 | -0.620 | -0.597 | 0.436 | 0.462 | 0.492 | 1.000 | False | 65 out-of-sample forecasts < 120 required |
| avail_h100 | 5 | 57 | -12.348 | -12.238 | 0.537 | 0.617 | 0.649 | 1.000 | False | 57 out-of-sample forecasts < 120 required |
| avail_h100 | 20 | 27 | -33.663 | -35.237 | n/a | n/a | 0.630 | n/a | False | 27 out-of-sample forecasts < 120 required |
| avail_b200 | 1 | 65 | -0.098 | -0.082 | 0.823 | 0.834 | 0.508 | 1.000 | False | 65 out-of-sample forecasts < 120 required |
| avail_b200 | 5 | 57 | 0.011 | 0.019 | 0.172 | 0.043 | 0.667 | 1.000 | False | 57 out-of-sample forecasts < 120 required |
| avail_b200 | 20 | 27 | -0.076 | -0.125 | n/a | n/a | 0.852 | n/a | False | 27 out-of-sample forecasts < 120 required |

## Gate G3: long-short strategy on the walk-forward forecasts, net of costs

Trades only when the forecast exceeds the round-trip cost. Mean net return per window in %, by cost multiple. Costs are assumptions (docs/claim4_plan.md section 7): 15 bps per side for stocks, 3 bps for XLK, 1 bp fees on sells, borrow 5.0% a year on short stocks and 0.5% on the short benchmark.

| signal | h | windows | trades | Sharpe | 95% CI | passes | 0x | 0.5x | 1x | 2x | 4x |
|---|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 65 | 10 | -1.772 | [-5.28, 1.98] | False | -0.044 | -0.074 | -0.105 | -0.166 | -0.288 |
| level_h100 | 5 | 57 | 50 | 1.011 | [-1.69, 5.37] | False | 1.370 | 1.160 | 0.950 | 0.530 | -0.311 |
| level_h100 | 20 | 27 | 27 | 1.760 | n/a | False | 4.072 | 3.691 | 3.309 | 2.545 | 1.018 |
| level_b200 | 1 | 65 | 10 | 2.685 | [-1.33, 5.92] | False | 0.182 | 0.152 | 0.121 | 0.060 | -0.063 |
| level_b200 | 5 | 57 | 51 | 1.223 | [-1.57, 5.83] | False | 1.588 | 1.374 | 1.159 | 0.730 | -0.127 |
| level_b200 | 20 | 27 | 27 | 2.303 | n/a | False | 4.791 | 4.403 | 4.014 | 3.237 | 1.684 |
| disp_h100 | 1 | 65 | 3 | -3.348 | [-5.68, 0.00] | False | -0.144 | -0.153 | -0.162 | -0.181 | -0.218 |
| disp_h100 | 5 | 57 | 50 | 0.825 | [-2.04, 5.16] | False | 1.207 | 0.999 | 0.790 | 0.373 | -0.461 |
| disp_h100 | 20 | 27 | 27 | 2.303 | n/a | False | 4.791 | 4.403 | 4.014 | 3.237 | 1.684 |
| disp_b200 | 1 | 65 | 10 | -1.498 | [-4.59, 2.29] | False | -0.031 | -0.061 | -0.092 | -0.153 | -0.274 |
| disp_b200 | 5 | 57 | 50 | 1.171 | [-1.64, 5.65] | False | 1.530 | 1.320 | 1.110 | 0.690 | -0.151 |
| disp_b200 | 20 | 27 | 27 | 2.303 | n/a | False | 4.791 | 4.403 | 4.014 | 3.237 | 1.684 |
| avail_h100 | 1 | 65 | 11 | -1.151 | [-3.81, 1.97] | False | -0.021 | -0.055 | -0.088 | -0.155 | -0.289 |
| avail_h100 | 5 | 57 | 50 | 0.681 | [-1.73, 4.08] | False | 1.070 | 0.862 | 0.653 | 0.236 | -0.599 |
| avail_h100 | 20 | 27 | 26 | 0.560 | n/a | False | 1.872 | 1.531 | 1.190 | 0.509 | -0.855 |
| avail_b200 | 1 | 65 | 10 | -1.409 | [-4.18, 1.81] | False | -0.046 | -0.077 | -0.107 | -0.168 | -0.289 |
| avail_b200 | 5 | 57 | 50 | 1.093 | [-1.55, 5.19] | False | 1.455 | 1.246 | 1.036 | 0.618 | -0.220 |
| avail_b200 | 20 | 27 | 26 | 2.373 | n/a | False | 4.840 | 4.466 | 4.092 | 3.344 | 1.848 |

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
| neocloud | level_h100 | 1 | 85 | 42 | -0.114 | -0.047 | [-0.33, 0.17] | 0.708 | 0.780 | 0.729 | False |  |
| neocloud | level_h100 | 5 | 81 | 39 | 0.324 | 0.052 | [-0.21, 0.22] | 0.557 | 0.753 | 0.534 | False |  |
| neocloud | level_h100 | 20 | 66 | 29 | -0.283 | -0.038 | [-0.29, 0.13] | 0.619 | 0.753 | 0.679 | False |  |
| neocloud | level_b200 | 1 | 85 | 28 | -0.744 | -0.309 | [-0.42, -0.18] | 0.000 | 0.019 | 0.012 | True |  |
| neocloud | level_b200 | 5 | 81 | 28 | -0.947 | -0.155 | [-0.24, -0.05] | 0.003 | 0.078 | 0.192 | False |  |
| neocloud | level_b200 | 20 | 66 | 25 | -1.273 | -0.185 | [-0.32, 0.07] | 0.079 | 0.276 | 0.214 | False |  |
| neocloud | disp_h100 | 1 | 85 | 58 | 0.055 | 0.043 | [-0.17, 0.29] | 0.732 | 0.790 | 0.718 | False |  |
| neocloud | disp_h100 | 5 | 81 | 57 | -0.403 | -0.119 | [-0.30, 0.03] | 0.099 | 0.315 | 0.151 | False |  |
| neocloud | disp_h100 | 20 | 66 | 51 | -0.616 | -0.142 | [-0.27, 0.02] | 0.010 | 0.122 | 0.071 | False |  |
| neocloud | disp_b200 | 1 | 85 | 18 | 0.195 | 0.176 | [-0.10, 0.37] | 0.051 | 0.217 | 0.153 | False |  |
| neocloud | disp_b200 | 5 | 81 | 18 | 0.273 | 0.097 | [-0.08, 0.20] | 0.047 | 0.217 | 0.384 | False |  |
| neocloud | disp_b200 | 20 | 66 | 14 | 0.350 | 0.111 | [-0.16, 0.29] | 0.230 | 0.496 | 0.321 | False |  |
| neocloud | avail_h100 | 1 | 85 | 29 | -0.006 | -0.055 | [-0.30, 0.20] | 0.691 | 0.777 | 0.671 | False |  |
| neocloud | avail_h100 | 5 | 81 | 27 | -0.029 | -0.098 | [-0.22, 0.04] | 0.152 | 0.356 | 0.219 | False |  |
| neocloud | avail_h100 | 20 | 66 | 20 | -0.020 | -0.052 | [-0.19, 0.02] | 0.020 | 0.135 | 0.464 | False |  |
| neocloud | avail_b200 | 1 | 85 | 24 | -0.007 | -0.062 | [-0.31, 0.19] | 0.655 | 0.753 | 0.624 | False |  |
| neocloud | avail_b200 | 5 | 81 | 22 | -0.030 | -0.102 | [-0.23, 0.04] | 0.131 | 0.338 | 0.219 | False |  |
| neocloud | avail_b200 | 20 | 66 | 15 | -0.024 | -0.066 | [-0.14, 0.07] | 0.007 | 0.122 | 0.536 | False |  |
| gpu_semis | level_h100 | 1 | 85 | 42 | -0.021 | -0.023 | [-0.24, 0.12] | 0.791 | 0.806 | 0.941 | False |  |
| gpu_semis | level_h100 | 5 | 81 | 39 | 0.334 | 0.116 | [-0.07, 0.26] | 0.082 | 0.276 | 0.301 | False |  |
| gpu_semis | level_h100 | 20 | 66 | 29 | -0.140 | -0.033 | [-0.24, 0.20] | 0.598 | 0.753 | 0.857 | False |  |
| gpu_semis | level_b200 | 1 | 85 | 28 | -0.187 | -0.208 | [-0.44, -0.01] | 0.116 | 0.338 | 0.118 | False |  |
| gpu_semis | level_b200 | 5 | 81 | 28 | -0.183 | -0.065 | [-0.19, 0.10] | 0.281 | 0.520 | 0.685 | False |  |
| gpu_semis | level_b200 | 20 | 66 | 25 | -0.691 | -0.177 | [-0.32, 0.11] | 0.121 | 0.338 | 0.286 | False |  |
| gpu_semis | disp_h100 | 1 | 85 | 58 | -0.004 | -0.008 | [-0.19, 0.21] | 0.945 | 0.945 | 0.929 | False |  |
| gpu_semis | disp_h100 | 5 | 81 | 57 | -0.168 | -0.108 | [-0.33, 0.09] | 0.330 | 0.540 | 0.123 | False |  |
| gpu_semis | disp_h100 | 20 | 66 | 51 | -0.299 | -0.121 | [-0.25, 0.06] | 0.018 | 0.135 | 0.107 | False |  |
| gpu_semis | disp_b200 | 1 | 85 | 18 | 0.070 | 0.169 | [-0.12, 0.41] | 0.184 | 0.414 | 0.118 | False |  |
| gpu_semis | disp_b200 | 5 | 81 | 18 | 0.070 | 0.054 | [-0.14, 0.18] | 0.417 | 0.625 | 0.726 | False |  |
| gpu_semis | disp_b200 | 20 | 66 | 14 | 0.236 | 0.132 | [-0.15, 0.29] | 0.128 | 0.338 | 0.357 | False |  |
| gpu_semis | avail_h100 | 1 | 85 | 29 | -0.004 | -0.085 | [-0.34, 0.19] | 0.537 | 0.744 | 0.341 | False |  |
| gpu_semis | avail_h100 | 5 | 81 | 27 | -0.028 | -0.205 | [-0.39, -0.02] | 0.052 | 0.217 | 0.014 | False |  |
| gpu_semis | avail_h100 | 20 | 66 | 20 | -0.009 | -0.041 | [-0.14, 0.04] | 0.148 | 0.356 | 0.643 | False |  |
| gpu_semis | avail_b200 | 1 | 85 | 24 | -0.003 | -0.079 | [-0.34, 0.19] | 0.573 | 0.753 | 0.400 | False |  |
| gpu_semis | avail_b200 | 5 | 81 | 22 | -0.028 | -0.204 | [-0.39, -0.02] | 0.052 | 0.217 | 0.014 | False |  |
| gpu_semis | avail_b200 | 20 | 66 | 15 | -0.012 | -0.060 | [-0.16, 0.07] | 0.065 | 0.253 | 0.571 | False |  |
| power_capacity | level_h100 | 1 | 85 | 42 | -0.099 | -0.065 | [-0.23, 0.05] | 0.395 | 0.609 | 0.612 | False |  |
| power_capacity | level_h100 | 5 | 81 | 39 | 0.300 | 0.081 | [-0.10, 0.22] | 0.280 | 0.520 | 0.301 | False |  |
| power_capacity | level_h100 | 20 | 66 | 29 | 0.594 | 0.150 | [-0.04, 0.30] | 0.014 | 0.122 | 0.179 | False |  |
| power_capacity | level_b200 | 1 | 85 | 28 | -0.331 | -0.220 | [-0.37, -0.08] | 0.013 | 0.122 | 0.047 | False |  |
| power_capacity | level_b200 | 5 | 81 | 28 | -0.093 | -0.025 | [-0.18, 0.09] | 0.636 | 0.753 | 0.836 | False |  |
| power_capacity | level_b200 | 20 | 66 | 25 | 0.287 | 0.078 | [-0.11, 0.35] | 0.522 | 0.742 | 0.500 | False |  |
| power_capacity | disp_h100 | 1 | 85 | 58 | 0.082 | 0.102 | [-0.16, 0.36] | 0.461 | 0.674 | 0.376 | False |  |
| power_capacity | disp_h100 | 5 | 81 | 57 | -0.045 | -0.022 | [-0.23, 0.14] | 0.785 | 0.806 | 0.712 | False |  |
| power_capacity | disp_h100 | 20 | 66 | 51 | -0.329 | -0.142 | [-0.30, 0.08] | 0.033 | 0.200 | 0.107 | False |  |
| power_capacity | disp_b200 | 1 | 85 | 18 | 0.067 | 0.096 | [-0.17, 0.26] | 0.308 | 0.520 | 0.435 | False |  |
| power_capacity | disp_b200 | 5 | 81 | 18 | 0.027 | 0.016 | [-0.14, 0.14] | 0.787 | 0.806 | 0.877 | False |  |
| power_capacity | disp_b200 | 20 | 66 | 14 | -0.228 | -0.135 | [-0.42, 0.11] | 0.308 | 0.520 | 0.536 | False |  |
| power_capacity | avail_h100 | 1 | 85 | 29 | -0.004 | -0.058 | [-0.28, 0.16] | 0.633 | 0.753 | 0.671 | False |  |
| power_capacity | avail_h100 | 5 | 81 | 27 | -0.014 | -0.081 | [-0.22, 0.10] | 0.268 | 0.520 | 0.329 | False |  |
| power_capacity | avail_h100 | 20 | 66 | 20 | -0.012 | -0.061 | [-0.21, 0.19] | 0.361 | 0.574 | 0.250 | False |  |
| power_capacity | avail_b200 | 1 | 85 | 24 | -0.004 | -0.056 | [-0.28, 0.16] | 0.652 | 0.753 | 0.659 | False |  |
| power_capacity | avail_b200 | 5 | 81 | 22 | -0.014 | -0.081 | [-0.23, 0.10] | 0.273 | 0.520 | 0.329 | False |  |
| power_capacity | avail_b200 | 20 | 66 | 15 | -0.015 | -0.076 | [-0.21, 0.19] | 0.294 | 0.520 | 0.250 | False |  |

## Diagnostic: cross-correlogram (descriptive, not a test)

corr(signal at session t, basket excess return of session t+k). k < 0: returns realized before the signal was known; k = 0 is the predictive test.

| k | level_b200 | level_h100 |
|---|---|---|
| -5 | 0.04 [-0.10, 0.21] | -0.08 [-0.24, 0.15] |
| -4 | 0.01 [-0.08, 0.10] | -0.23 [-0.39, -0.01] |
| -3 | -0.12 [-0.25, 0.05] | -0.05 [-0.27, 0.18] |
| -2 | -0.20 [-0.36, -0.03] | -0.15 [-0.31, 0.01] |
| -1 | -0.05 [-0.38, 0.23] | -0.19 [-0.33, -0.00] |
| 0 | -0.29 [-0.43, -0.15] | -0.05 [-0.29, 0.12] |
| 1 | -0.09 [-0.29, 0.11] | -0.00 [-0.24, 0.22] |
| 2 | 0.10 [-0.05, 0.24] | 0.12 [-0.03, 0.31] |
| 3 | 0.02 [-0.17, 0.23] | 0.11 [-0.13, 0.28] |
| 4 | -0.05 [-0.27, 0.12] | 0.18 [-0.23, 0.39] |
| 5 | 0.00 [-0.11, 0.13] | 0.05 [-0.22, 0.22] |

