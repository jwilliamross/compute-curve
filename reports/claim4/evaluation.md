# Claim 4 evaluation: does our GPU rental index lead compute-linked equities?

Generated 2026-12-31T03:51:58.661171+00:00. Pre-registration: `docs/claim4_plan.md`. Tests and evaluations declared for claim 4: 114; variant entries project-wide: 66.

Bars: Alpaca market data API, SIP feed, adjusted for splits and dividends. Bars are not stored in the repository (D29); manifest `reports/claim4/data_manifest.json`, SHA-256 `aa4bfa87319b819b...`. Index: fixed-panel history series built from gpurentalprices.com data (CC BY 4.0, "GPU rental price data by gpurentalprices.com").

This report shows aggregate statistics only. Outcome: category-balanced basket of 21 compute-linked stocks minus XLK, from the open after the signal to the close h sessions later.

## Verdict

- **No signal passed the validation gate. The paper strategy stays in shadow mode.**
- Family P (primary lead-lag): 0 of 18 tests pass after Holm and the permutation check.
- Family E (event study): 0 of 6 pass; events per GPU and horizon range from 2 to 12 (minimum for inference: 10).
- Family W (walk-forward): 0 of 18 pass; at most 72 out-of-sample forecasts (minimum: 120).
- Family S (bucket baskets, secondary): 2 of 54 pass at a false discovery rate of 10%.

## Sample and power

| horizon (sessions) | windows | first | last | MDE |rho|, alpha 0.05 | MDE |rho|, Holm first step |
|---|---|---|---|---|---|
| 1 | 92 | 2026-08-20 | 2026-12-30 | 0.29 | 0.39 |
| 5 | 88 | 2026-08-20 | 2026-12-23 | 0.29 | 0.39 |
| 20 | 73 | 2026-08-20 | 2026-12-02 | 0.32 | 0.43 |

MDE: smallest correlation detectable with 80% power (Fisher z). Windows overlap for h > 1, so the effective sample is smaller still. Realistic predictive correlations for daily returns are 0.1 or less; detecting 0.1 after Holm needs about 1,463 sessions.

## Family P: lead-lag, basket minus benchmark (primary)

Slope: excess return in % for a signal change of 0.01. rho: Pearson correlation with a 95% block-bootstrap interval. p HAC: Newey-West t-test; p Holm: adjusted over the 18 tests; p perm: circular-shift permutation.

| signal | h | n | non-zero | slope | rho | rho 95% CI | p HAC | p adj | p perm | passes | note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 92 | 45 | 0.055 | 0.045 | [-0.23, 0.22] | 0.607 | 1.000 | 0.728 | False |  |
| level_h100 | 5 | 88 | 43 | 0.313 | 0.078 | [-0.14, 0.23] | 0.305 | 1.000 | 0.588 | False |  |
| level_h100 | 20 | 73 | 34 | 0.498 | 0.100 | [-0.18, 0.20] | 0.018 | 0.292 | 0.200 | False |  |
| level_b200 | 1 | 92 | 28 | -0.417 | -0.275 | [-0.41, -0.13] | 0.004 | 0.076 | 0.011 | False |  |
| level_b200 | 5 | 88 | 28 | -0.414 | -0.105 | [-0.21, 0.00] | 0.044 | 0.654 | 0.350 | False |  |
| level_b200 | 20 | 73 | 26 | -0.529 | -0.108 | [-0.26, 0.13] | 0.237 | 1.000 | 0.486 | False |  |
| disp_h100 | 1 | 92 | 63 | 0.031 | 0.041 | [-0.17, 0.29] | 0.727 | 1.000 | 0.652 | False |  |
| disp_h100 | 5 | 88 | 60 | -0.076 | -0.038 | [-0.22, 0.12] | 0.623 | 1.000 | 0.575 | False |  |
| disp_h100 | 20 | 73 | 55 | -0.354 | -0.128 | [-0.21, 0.03] | 0.005 | 0.080 | 0.257 | False |  |
| disp_b200 | 1 | 92 | 21 | 0.121 | 0.180 | [-0.07, 0.36] | 0.055 | 0.739 | 0.076 | False |  |
| disp_b200 | 5 | 88 | 18 | 0.124 | 0.068 | [-0.08, 0.17] | 0.189 | 1.000 | 0.475 | False |  |
| disp_b200 | 20 | 73 | 16 | 0.079 | 0.035 | [-0.18, 0.24] | 0.687 | 1.000 | 0.743 | False |  |
| avail_h100 | 1 | 92 | 32 | -0.003 | -0.038 | [-0.25, 0.19] | 0.761 | 1.000 | 0.772 | False |  |
| avail_h100 | 5 | 88 | 29 | -0.022 | -0.121 | [-0.24, 0.01] | 0.072 | 0.803 | 0.100 | False |  |
| avail_h100 | 20 | 73 | 23 | -0.022 | -0.086 | [-0.22, 0.02] | 0.105 | 1.000 | 0.086 | False |  |
| avail_b200 | 1 | 92 | 26 | -0.003 | -0.050 | [-0.26, 0.18] | 0.694 | 1.000 | 0.696 | False |  |
| avail_b200 | 5 | 88 | 24 | -0.023 | -0.123 | [-0.24, 0.01] | 0.067 | 0.803 | 0.087 | False |  |
| avail_b200 | 20 | 73 | 18 | -0.024 | -0.096 | [-0.20, 0.01] | 0.053 | 0.739 | 0.086 | False |  |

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
| level_h100 | 1 | 72 | -0.113 | -0.099 | 0.761 | 0.810 | 0.500 | 1.000 | False | 72 out-of-sample forecasts < 120 required |
| level_h100 | 5 | 64 | -0.040 | -0.028 | 0.249 | 0.447 | 0.719 | 1.000 | False | 64 out-of-sample forecasts < 120 required |
| level_h100 | 20 | 34 | -0.989 | -0.272 | n/a | n/a | 0.676 | n/a | False | 34 out-of-sample forecasts < 120 required |
| level_b200 | 1 | 72 | -0.063 | -0.049 | 0.034 | 0.019 | 0.514 | 0.608 | False | 72 out-of-sample forecasts < 120 required |
| level_b200 | 5 | 64 | 0.000 | 0.011 | 0.193 | 0.054 | 0.719 | 1.000 | False | 64 out-of-sample forecasts < 120 required |
| level_b200 | 20 | 34 | -0.628 | -0.040 | n/a | n/a | 0.706 | n/a | False | 34 out-of-sample forecasts < 120 required |
| disp_h100 | 1 | 72 | -0.044 | -0.031 | 0.865 | 0.960 | 0.486 | 1.000 | False | 72 out-of-sample forecasts < 120 required |
| disp_h100 | 5 | 64 | -0.032 | -0.020 | 0.338 | 0.845 | 0.641 | 1.000 | False | 64 out-of-sample forecasts < 120 required |
| disp_h100 | 20 | 34 | -0.521 | 0.028 | n/a | n/a | 0.706 | n/a | False | 34 out-of-sample forecasts < 120 required |
| disp_b200 | 1 | 72 | -0.037 | -0.023 | 0.270 | 0.230 | 0.542 | 1.000 | False | 72 out-of-sample forecasts < 120 required |
| disp_b200 | 5 | 64 | -0.015 | -0.004 | 0.253 | 0.370 | 0.688 | 1.000 | False | 64 out-of-sample forecasts < 120 required |
| disp_b200 | 20 | 34 | -0.664 | -0.064 | n/a | n/a | 0.706 | n/a | False | 34 out-of-sample forecasts < 120 required |
| avail_h100 | 1 | 72 | -0.565 | -0.545 | 0.455 | 0.491 | 0.500 | 1.000 | False | 72 out-of-sample forecasts < 120 required |
| avail_h100 | 5 | 64 | -11.888 | -11.741 | 0.535 | 0.616 | 0.641 | 1.000 | False | 64 out-of-sample forecasts < 120 required |
| avail_h100 | 20 | 34 | -26.975 | -16.881 | n/a | n/a | 0.559 | n/a | False | 34 out-of-sample forecasts < 120 required |
| avail_b200 | 1 | 72 | -0.091 | -0.077 | 0.830 | 0.849 | 0.514 | 1.000 | False | 72 out-of-sample forecasts < 120 required |
| avail_b200 | 5 | 64 | 0.006 | 0.018 | 0.171 | 0.040 | 0.656 | 1.000 | False | 64 out-of-sample forecasts < 120 required |
| avail_b200 | 20 | 34 | -0.643 | -0.050 | n/a | n/a | 0.735 | n/a | False | 34 out-of-sample forecasts < 120 required |

## Gate G3: long-short strategy on the walk-forward forecasts, net of costs

Trades only when the forecast exceeds the round-trip cost. Mean net return per window in %, by cost multiple. Costs are assumptions (docs/claim4_plan.md section 7): 15 bps per side for stocks, 3 bps for XLK, 1 bp fees on sells, borrow 5.0% a year on short stocks and 0.5% on the short benchmark.

| signal | h | windows | trades | Sharpe | 95% CI | passes | 0x | 0.5x | 1x | 2x | 4x |
|---|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 72 | 11 | -2.212 | [-5.16, 1.04] | False | -0.070 | -0.101 | -0.131 | -0.191 | -0.313 |
| level_h100 | 5 | 64 | 57 | 0.945 | [-1.69, 5.20] | False | 1.282 | 1.069 | 0.855 | 0.428 | -0.425 |
| level_h100 | 20 | 34 | 34 | 0.702 | n/a | False | 2.259 | 1.876 | 1.493 | 0.726 | -0.806 |
| level_b200 | 1 | 72 | 10 | 2.545 | [-1.33, 5.61] | False | 0.164 | 0.137 | 0.109 | 0.054 | -0.057 |
| level_b200 | 5 | 64 | 58 | 1.141 | [-1.59, 5.60] | False | 1.476 | 1.259 | 1.041 | 0.607 | -0.261 |
| level_b200 | 20 | 34 | 34 | 0.990 | n/a | False | 2.829 | 2.441 | 2.052 | 1.276 | -0.278 |
| disp_h100 | 1 | 72 | 5 | -2.670 | [-5.37, 1.15] | False | -0.117 | -0.131 | -0.145 | -0.173 | -0.228 |
| disp_h100 | 5 | 64 | 56 | 0.704 | [-2.00, 4.62] | False | 1.064 | 0.856 | 0.647 | 0.231 | -0.602 |
| disp_h100 | 20 | 34 | 34 | 0.990 | n/a | False | 2.829 | 2.441 | 2.052 | 1.276 | -0.278 |
| disp_b200 | 1 | 72 | 11 | -0.960 | [-3.97, 2.79] | False | 0.003 | -0.027 | -0.057 | -0.118 | -0.238 |
| disp_b200 | 5 | 64 | 57 | 1.093 | [-1.63, 5.48] | False | 1.424 | 1.211 | 0.998 | 0.571 | -0.283 |
| disp_b200 | 20 | 34 | 34 | 0.990 | n/a | False | 2.829 | 2.441 | 2.052 | 1.276 | -0.278 |
| avail_h100 | 1 | 72 | 12 | -1.505 | [-4.22, 1.35] | False | -0.047 | -0.080 | -0.112 | -0.178 | -0.310 |
| avail_h100 | 5 | 64 | 56 | 0.631 | [-1.72, 3.87] | False | 0.998 | 0.790 | 0.581 | 0.165 | -0.668 |
| avail_h100 | 20 | 34 | 33 | -0.086 | n/a | False | 0.512 | 0.161 | -0.190 | -0.891 | -2.294 |
| avail_b200 | 1 | 72 | 10 | -1.342 | [-4.10, 1.66] | False | -0.042 | -0.069 | -0.097 | -0.152 | -0.261 |
| avail_b200 | 5 | 64 | 56 | 1.011 | [-1.63, 5.03] | False | 1.341 | 1.132 | 0.923 | 0.505 | -0.331 |
| avail_b200 | 20 | 34 | 33 | 1.024 | n/a | False | 2.869 | 2.492 | 2.115 | 1.361 | -0.147 |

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
| neocloud | level_h100 | 1 | 92 | 45 | 0.137 | 0.067 | [-0.26, 0.27] | 0.507 | 0.721 | 0.554 | False |  |
| neocloud | level_h100 | 5 | 88 | 43 | 0.322 | 0.051 | [-0.22, 0.21] | 0.562 | 0.746 | 0.725 | False |  |
| neocloud | level_h100 | 20 | 73 | 34 | 0.432 | 0.055 | [-0.24, 0.15] | 0.278 | 0.498 | 0.229 | False |  |
| neocloud | level_b200 | 1 | 92 | 28 | -0.734 | -0.289 | [-0.40, -0.17] | 0.000 | 0.011 | 0.011 | True |  |
| neocloud | level_b200 | 5 | 88 | 28 | -0.945 | -0.153 | [-0.25, -0.04] | 0.003 | 0.044 | 0.163 | False |  |
| neocloud | level_b200 | 20 | 73 | 26 | -1.222 | -0.158 | [-0.30, 0.05] | 0.064 | 0.286 | 0.257 | False |  |
| neocloud | disp_h100 | 1 | 92 | 63 | 0.019 | 0.015 | [-0.20, 0.26] | 0.896 | 0.911 | 0.870 | False |  |
| neocloud | disp_h100 | 5 | 88 | 60 | -0.194 | -0.062 | [-0.24, 0.10] | 0.413 | 0.612 | 0.425 | False |  |
| neocloud | disp_h100 | 20 | 73 | 55 | -0.552 | -0.127 | [-0.20, 0.01] | 0.003 | 0.044 | 0.229 | False |  |
| neocloud | disp_b200 | 1 | 92 | 21 | 0.234 | 0.208 | [-0.03, 0.38] | 0.013 | 0.102 | 0.054 | False |  |
| neocloud | disp_b200 | 5 | 88 | 18 | 0.273 | 0.096 | [-0.06, 0.21] | 0.046 | 0.286 | 0.325 | False |  |
| neocloud | disp_b200 | 20 | 73 | 16 | 0.266 | 0.076 | [-0.13, 0.26] | 0.333 | 0.528 | 0.457 | False |  |
| neocloud | avail_h100 | 1 | 92 | 32 | -0.003 | -0.026 | [-0.26, 0.22] | 0.844 | 0.899 | 0.815 | False |  |
| neocloud | avail_h100 | 5 | 88 | 29 | -0.028 | -0.097 | [-0.21, 0.04] | 0.130 | 0.357 | 0.150 | False |  |
| neocloud | avail_h100 | 20 | 73 | 23 | -0.031 | -0.078 | [-0.21, -0.00] | 0.097 | 0.347 | 0.114 | False |  |
| neocloud | avail_b200 | 1 | 92 | 26 | -0.005 | -0.039 | [-0.27, 0.22] | 0.767 | 0.881 | 0.707 | False |  |
| neocloud | avail_b200 | 5 | 88 | 24 | -0.029 | -0.101 | [-0.21, 0.03] | 0.111 | 0.347 | 0.138 | False |  |
| neocloud | avail_b200 | 20 | 73 | 18 | -0.034 | -0.086 | [-0.19, -0.01] | 0.048 | 0.286 | 0.114 | False |  |
| gpu_semis | level_h100 | 1 | 92 | 45 | 0.006 | 0.008 | [-0.17, 0.13] | 0.908 | 0.911 | 0.924 | False |  |
| gpu_semis | level_h100 | 5 | 88 | 43 | 0.329 | 0.112 | [-0.07, 0.26] | 0.086 | 0.347 | 0.388 | False |  |
| gpu_semis | level_h100 | 20 | 73 | 34 | 0.318 | 0.071 | [-0.20, 0.21] | 0.216 | 0.438 | 0.257 | False |  |
| gpu_semis | level_b200 | 1 | 92 | 28 | -0.187 | -0.204 | [-0.42, -0.01] | 0.116 | 0.347 | 0.054 | False |  |
| gpu_semis | level_b200 | 5 | 88 | 28 | -0.186 | -0.064 | [-0.18, 0.10] | 0.274 | 0.498 | 0.637 | False |  |
| gpu_semis | level_b200 | 20 | 73 | 26 | -0.626 | -0.142 | [-0.31, 0.11] | 0.132 | 0.357 | 0.429 | False |  |
| gpu_semis | disp_h100 | 1 | 92 | 63 | -0.005 | -0.011 | [-0.19, 0.19] | 0.911 | 0.911 | 0.935 | False |  |
| gpu_semis | disp_h100 | 5 | 88 | 60 | -0.063 | -0.043 | [-0.24, 0.14] | 0.629 | 0.772 | 0.487 | False |  |
| gpu_semis | disp_h100 | 20 | 73 | 55 | -0.289 | -0.116 | [-0.20, 0.05] | 0.007 | 0.071 | 0.343 | False |  |
| gpu_semis | disp_b200 | 1 | 92 | 21 | 0.065 | 0.158 | [-0.11, 0.39] | 0.200 | 0.438 | 0.130 | False |  |
| gpu_semis | disp_b200 | 5 | 88 | 18 | 0.071 | 0.053 | [-0.13, 0.17] | 0.413 | 0.612 | 0.613 | False |  |
| gpu_semis | disp_b200 | 20 | 73 | 16 | 0.173 | 0.087 | [-0.13, 0.27] | 0.269 | 0.498 | 0.514 | False |  |
| gpu_semis | avail_h100 | 1 | 92 | 32 | -0.003 | -0.069 | [-0.32, 0.18] | 0.602 | 0.756 | 0.402 | False |  |
| gpu_semis | avail_h100 | 5 | 88 | 29 | -0.024 | -0.180 | [-0.35, -0.01] | 0.061 | 0.286 | 0.013 | False |  |
| gpu_semis | avail_h100 | 20 | 73 | 23 | -0.015 | -0.067 | [-0.21, 0.02] | 0.172 | 0.423 | 0.257 | False |  |
| gpu_semis | avail_b200 | 1 | 92 | 26 | -0.003 | -0.071 | [-0.33, 0.19] | 0.601 | 0.756 | 0.380 | False |  |
| gpu_semis | avail_b200 | 5 | 88 | 24 | -0.024 | -0.179 | [-0.34, -0.01] | 0.060 | 0.286 | 0.013 | False |  |
| gpu_semis | avail_b200 | 20 | 73 | 18 | -0.018 | -0.078 | [-0.21, 0.00] | 0.096 | 0.347 | 0.143 | False |  |
| power_capacity | level_h100 | 1 | 92 | 45 | 0.023 | 0.018 | [-0.18, 0.17] | 0.811 | 0.895 | 0.880 | False |  |
| power_capacity | level_h100 | 5 | 88 | 43 | 0.287 | 0.077 | [-0.11, 0.23] | 0.301 | 0.498 | 0.575 | False |  |
| power_capacity | level_h100 | 20 | 73 | 34 | 0.743 | 0.186 | [0.02, 0.30] | 0.000 | 0.003 | 0.029 | True |  |
| power_capacity | level_b200 | 1 | 92 | 28 | -0.329 | -0.212 | [-0.35, -0.07] | 0.013 | 0.102 | 0.033 | False |  |
| power_capacity | level_b200 | 5 | 88 | 28 | -0.111 | -0.030 | [-0.19, 0.07] | 0.566 | 0.746 | 0.825 | False |  |
| power_capacity | level_b200 | 20 | 73 | 26 | 0.260 | 0.066 | [-0.11, 0.30] | 0.564 | 0.746 | 0.571 | False |  |
| power_capacity | disp_h100 | 1 | 92 | 63 | 0.078 | 0.101 | [-0.14, 0.35] | 0.419 | 0.612 | 0.359 | False |  |
| power_capacity | disp_h100 | 5 | 88 | 60 | 0.029 | 0.016 | [-0.17, 0.19] | 0.849 | 0.899 | 0.838 | False |  |
| power_capacity | disp_h100 | 20 | 73 | 55 | -0.220 | -0.099 | [-0.23, 0.06] | 0.113 | 0.347 | 0.343 | False |  |
| power_capacity | disp_b200 | 1 | 92 | 21 | 0.064 | 0.093 | [-0.14, 0.25] | 0.298 | 0.498 | 0.402 | False |  |
| power_capacity | disp_b200 | 5 | 88 | 18 | 0.029 | 0.017 | [-0.12, 0.14] | 0.767 | 0.881 | 0.838 | False |  |
| power_capacity | disp_b200 | 20 | 73 | 16 | -0.203 | -0.114 | [-0.34, 0.10] | 0.304 | 0.498 | 0.314 | False |  |
| power_capacity | avail_h100 | 1 | 92 | 32 | -0.002 | -0.029 | [-0.23, 0.19] | 0.812 | 0.895 | 0.870 | False |  |
| power_capacity | avail_h100 | 5 | 88 | 29 | -0.015 | -0.086 | [-0.22, 0.06] | 0.216 | 0.438 | 0.225 | False |  |
| power_capacity | avail_h100 | 20 | 73 | 23 | -0.019 | -0.093 | [-0.25, 0.11] | 0.197 | 0.438 | 0.143 | False |  |
| power_capacity | avail_b200 | 1 | 92 | 26 | -0.003 | -0.040 | [-0.25, 0.18] | 0.741 | 0.881 | 0.772 | False |  |
| power_capacity | avail_b200 | 5 | 88 | 24 | -0.015 | -0.086 | [-0.22, 0.07] | 0.219 | 0.438 | 0.212 | False |  |
| power_capacity | avail_b200 | 20 | 73 | 18 | -0.021 | -0.103 | [-0.25, 0.11] | 0.157 | 0.404 | 0.086 | False |  |

## Diagnostic: cross-correlogram (descriptive, not a test)

corr(signal at session t, basket excess return of session t+k). k < 0: returns realized before the signal was known; k = 0 is the predictive test.

| k | level_b200 | level_h100 |
|---|---|---|
| -5 | 0.04 [-0.10, 0.20] | 0.02 [-0.20, 0.21] |
| -4 | 0.01 [-0.08, 0.10] | -0.18 [-0.35, -0.00] |
| -3 | -0.11 [-0.23, 0.04] | -0.12 [-0.30, 0.11] |
| -2 | -0.19 [-0.35, -0.03] | -0.08 [-0.28, 0.10] |
| -1 | -0.04 [-0.34, 0.22] | -0.04 [-0.27, 0.21] |
| 0 | -0.27 [-0.41, -0.13] | 0.05 [-0.23, 0.22] |
| 1 | -0.08 [-0.27, 0.10] | -0.00 [-0.19, 0.18] |
| 2 | 0.10 [-0.03, 0.23] | -0.00 [-0.21, 0.25] |
| 3 | 0.02 [-0.17, 0.23] | 0.05 [-0.17, 0.24] |
| 4 | -0.05 [-0.27, 0.11] | 0.17 [-0.21, 0.37] |
| 5 | 0.00 [-0.11, 0.13] | 0.05 [-0.19, 0.22] |

