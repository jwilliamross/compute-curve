# Claim 4 evaluation: does our GPU rental index lead compute-linked equities?

Generated 2026-12-30T03:44:46.082644+00:00. Pre-registration: `docs/claim4_plan.md`. Tests and evaluations declared for claim 4: 114; variant entries project-wide: 66.

Bars: Alpaca market data API, SIP feed, adjusted for splits and dividends. Bars are not stored in the repository (D29); manifest `reports/claim4/data_manifest.json`, SHA-256 `491b5465eda533b0...`. Index: fixed-panel history series built from gpurentalprices.com data (CC BY 4.0, "GPU rental price data by gpurentalprices.com").

This report shows aggregate statistics only. Outcome: category-balanced basket of 21 compute-linked stocks minus XLK, from the open after the signal to the close h sessions later.

## Verdict

- **No signal passed the validation gate. The paper strategy stays in shadow mode.**
- Family P (primary lead-lag): 0 of 18 tests pass after Holm and the permutation check.
- Family E (event study): 0 of 6 pass; events per GPU and horizon range from 2 to 12 (minimum for inference: 10).
- Family W (walk-forward): 0 of 18 pass; at most 71 out-of-sample forecasts (minimum: 120).
- Family S (bucket baskets, secondary): 2 of 54 pass at a false discovery rate of 10%.

## Sample and power

| horizon (sessions) | windows | first | last | MDE |rho|, alpha 0.05 | MDE |rho|, Holm first step |
|---|---|---|---|---|---|
| 1 | 91 | 2026-08-20 | 2026-12-29 | 0.29 | 0.39 |
| 5 | 87 | 2026-08-20 | 2026-12-22 | 0.30 | 0.40 |
| 20 | 72 | 2026-08-20 | 2026-12-01 | 0.33 | 0.43 |

MDE: smallest correlation detectable with 80% power (Fisher z). Windows overlap for h > 1, so the effective sample is smaller still. Realistic predictive correlations for daily returns are 0.1 or less; detecting 0.1 after Holm needs about 1,463 sessions.

## Family P: lead-lag, basket minus benchmark (primary)

Slope: excess return in % for a signal change of 0.01. rho: Pearson correlation with a 95% block-bootstrap interval. p HAC: Newey-West t-test; p Holm: adjusted over the 18 tests; p perm: circular-shift permutation.

| signal | h | n | non-zero | slope | rho | rho 95% CI | p HAC | p adj | p perm | passes | note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 91 | 45 | 0.053 | 0.044 | [-0.23, 0.23] | 0.620 | 1.000 | 0.725 | False |  |
| level_h100 | 5 | 87 | 42 | 0.312 | 0.078 | [-0.14, 0.23] | 0.305 | 1.000 | 0.595 | False |  |
| level_h100 | 20 | 72 | 33 | 0.495 | 0.099 | [-0.18, 0.21] | 0.020 | 0.321 | 0.118 | False |  |
| level_b200 | 1 | 91 | 28 | -0.421 | -0.280 | [-0.42, -0.14] | 0.004 | 0.068 | 0.011 | False |  |
| level_b200 | 5 | 87 | 28 | -0.416 | -0.105 | [-0.21, 0.00] | 0.043 | 0.643 | 0.380 | False |  |
| level_b200 | 20 | 72 | 26 | -0.527 | -0.107 | [-0.26, 0.13] | 0.237 | 1.000 | 0.471 | False |  |
| disp_h100 | 1 | 91 | 63 | 0.031 | 0.041 | [-0.17, 0.29] | 0.726 | 1.000 | 0.714 | False |  |
| disp_h100 | 5 | 87 | 60 | -0.076 | -0.038 | [-0.22, 0.12] | 0.623 | 1.000 | 0.620 | False |  |
| disp_h100 | 20 | 72 | 54 | -0.418 | -0.134 | [-0.24, 0.03] | 0.006 | 0.106 | 0.029 | False |  |
| disp_b200 | 1 | 91 | 20 | 0.117 | 0.174 | [-0.07, 0.36] | 0.067 | 0.869 | 0.121 | False |  |
| disp_b200 | 5 | 87 | 18 | 0.124 | 0.068 | [-0.08, 0.17] | 0.188 | 1.000 | 0.519 | False |  |
| disp_b200 | 20 | 72 | 15 | 0.093 | 0.041 | [-0.21, 0.24] | 0.667 | 1.000 | 0.765 | False |  |
| avail_h100 | 1 | 91 | 32 | -0.003 | -0.039 | [-0.26, 0.19] | 0.759 | 1.000 | 0.648 | False |  |
| avail_h100 | 5 | 87 | 29 | -0.022 | -0.121 | [-0.24, 0.01] | 0.072 | 0.869 | 0.101 | False |  |
| avail_h100 | 20 | 72 | 23 | -0.022 | -0.086 | [-0.23, 0.02] | 0.106 | 1.000 | 0.088 | False |  |
| avail_b200 | 1 | 91 | 26 | -0.003 | -0.050 | [-0.27, 0.18] | 0.693 | 1.000 | 0.582 | False |  |
| avail_b200 | 5 | 87 | 24 | -0.023 | -0.123 | [-0.25, 0.01] | 0.067 | 0.869 | 0.101 | False |  |
| avail_b200 | 20 | 72 | 18 | -0.024 | -0.096 | [-0.21, 0.01] | 0.053 | 0.743 | 0.088 | False |  |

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
| level_h100 | 1 | 71 | -0.118 | -0.101 | 0.774 | 0.811 | 0.493 | 1.000 | False | 71 out-of-sample forecasts < 120 required |
| level_h100 | 5 | 63 | -0.042 | -0.029 | 0.255 | 0.448 | 0.714 | 1.000 | False | 63 out-of-sample forecasts < 120 required |
| level_h100 | 20 | 33 | -1.005 | -0.271 | n/a | n/a | 0.667 | n/a | False | 33 out-of-sample forecasts < 120 required |
| level_b200 | 1 | 71 | -0.064 | -0.048 | 0.034 | 0.018 | 0.521 | 0.606 | False | 71 out-of-sample forecasts < 120 required |
| level_b200 | 5 | 63 | -0.002 | 0.012 | 0.198 | 0.053 | 0.714 | 1.000 | False | 63 out-of-sample forecasts < 120 required |
| level_b200 | 20 | 33 | -0.643 | -0.041 | n/a | n/a | 0.697 | n/a | False | 33 out-of-sample forecasts < 120 required |
| disp_h100 | 1 | 71 | -0.047 | -0.031 | 0.878 | 0.960 | 0.479 | 1.000 | False | 71 out-of-sample forecasts < 120 required |
| disp_h100 | 5 | 63 | -0.034 | -0.020 | 0.346 | 0.845 | 0.635 | 1.000 | False | 63 out-of-sample forecasts < 120 required |
| disp_h100 | 20 | 33 | -0.540 | 0.024 | n/a | n/a | 0.697 | n/a | False | 33 out-of-sample forecasts < 120 required |
| disp_b200 | 1 | 71 | -0.042 | -0.027 | 0.296 | 0.248 | 0.535 | 1.000 | False | 71 out-of-sample forecasts < 120 required |
| disp_b200 | 5 | 63 | -0.017 | -0.004 | 0.260 | 0.369 | 0.683 | 1.000 | False | 63 out-of-sample forecasts < 120 required |
| disp_b200 | 20 | 33 | -0.663 | -0.054 | n/a | n/a | 0.697 | n/a | False | 33 out-of-sample forecasts < 120 required |
| avail_h100 | 1 | 71 | -0.579 | -0.555 | 0.465 | 0.491 | 0.493 | 1.000 | False | 71 out-of-sample forecasts < 120 required |
| avail_h100 | 5 | 63 | -11.921 | -11.750 | 0.537 | 0.616 | 0.635 | 1.000 | False | 63 out-of-sample forecasts < 120 required |
| avail_h100 | 20 | 33 | -27.349 | -16.967 | n/a | n/a | 0.545 | n/a | False | 33 out-of-sample forecasts < 120 required |
| avail_b200 | 1 | 71 | -0.095 | -0.079 | 0.840 | 0.849 | 0.507 | 1.000 | False | 71 out-of-sample forecasts < 120 required |
| avail_b200 | 5 | 63 | 0.005 | 0.018 | 0.176 | 0.039 | 0.651 | 1.000 | False | 63 out-of-sample forecasts < 120 required |
| avail_b200 | 20 | 33 | -0.658 | -0.051 | n/a | n/a | 0.727 | n/a | False | 33 out-of-sample forecasts < 120 required |

## Gate G3: long-short strategy on the walk-forward forecasts, net of costs

Trades only when the forecast exceeds the round-trip cost. Mean net return per window in %, by cost multiple. Costs are assumptions (docs/claim4_plan.md section 7): 15 bps per side for stocks, 3 bps for XLK, 1 bp fees on sells, borrow 5.0% a year on short stocks and 0.5% on the short benchmark.

| signal | h | windows | trades | Sharpe | 95% CI | passes | 0x | 0.5x | 1x | 2x | 4x |
|---|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 71 | 11 | -2.228 | [-5.28, 1.04] | False | -0.071 | -0.102 | -0.133 | -0.194 | -0.317 |
| level_h100 | 5 | 63 | 56 | 0.914 | [-1.77, 4.99] | False | 1.259 | 1.046 | 0.833 | 0.407 | -0.445 |
| level_h100 | 20 | 33 | 33 | 0.651 | n/a | False | 2.168 | 1.785 | 1.402 | 0.636 | -0.896 |
| level_b200 | 1 | 71 | 10 | 2.563 | [-1.40, 5.65] | False | 0.167 | 0.139 | 0.110 | 0.054 | -0.058 |
| level_b200 | 5 | 63 | 57 | 1.111 | [-1.68, 5.42] | False | 1.456 | 1.239 | 1.022 | 0.589 | -0.278 |
| level_b200 | 20 | 33 | 33 | 0.941 | n/a | False | 2.756 | 2.367 | 1.979 | 1.202 | -0.352 |
| disp_h100 | 1 | 71 | 5 | -2.689 | [-5.41, 1.16] | False | -0.119 | -0.133 | -0.147 | -0.175 | -0.231 |
| disp_h100 | 5 | 63 | 55 | 0.671 | [-2.09, 4.59] | False | 1.037 | 0.830 | 0.622 | 0.206 | -0.625 |
| disp_h100 | 20 | 33 | 33 | 0.941 | n/a | False | 2.756 | 2.367 | 1.979 | 1.202 | -0.352 |
| disp_b200 | 1 | 71 | 11 | -0.966 | [-3.97, 2.69] | False | 0.003 | -0.028 | -0.058 | -0.119 | -0.242 |
| disp_b200 | 5 | 63 | 56 | 1.063 | [-1.69, 5.33] | False | 1.404 | 1.191 | 0.978 | 0.552 | -0.300 |
| disp_b200 | 20 | 33 | 33 | 0.941 | n/a | False | 2.756 | 2.367 | 1.979 | 1.202 | -0.352 |
| avail_h100 | 1 | 71 | 12 | -1.515 | [-4.10, 1.39] | False | -0.047 | -0.081 | -0.114 | -0.181 | -0.315 |
| avail_h100 | 5 | 63 | 55 | 0.598 | [-1.83, 3.86] | False | 0.971 | 0.763 | 0.555 | 0.140 | -0.692 |
| avail_h100 | 20 | 33 | 32 | -0.149 | n/a | False | 0.368 | 0.018 | -0.331 | -1.031 | -2.429 |
| avail_b200 | 1 | 71 | 10 | -1.351 | [-4.00, 1.49] | False | -0.043 | -0.070 | -0.098 | -0.154 | -0.265 |
| avail_b200 | 5 | 63 | 55 | 0.980 | [-1.76, 4.79] | False | 1.319 | 1.110 | 0.902 | 0.485 | -0.349 |
| avail_b200 | 20 | 33 | 32 | 0.975 | n/a | False | 2.796 | 2.419 | 2.043 | 1.289 | -0.217 |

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
| neocloud | level_h100 | 1 | 91 | 45 | 0.134 | 0.066 | [-0.27, 0.27] | 0.516 | 0.734 | 0.516 | False |  |
| neocloud | level_h100 | 5 | 87 | 42 | 0.321 | 0.051 | [-0.21, 0.22] | 0.562 | 0.752 | 0.658 | False |  |
| neocloud | level_h100 | 20 | 72 | 33 | 0.424 | 0.054 | [-0.24, 0.16] | 0.291 | 0.492 | 0.324 | False |  |
| neocloud | level_b200 | 1 | 91 | 28 | -0.740 | -0.294 | [-0.40, -0.17] | 0.000 | 0.010 | 0.011 | True |  |
| neocloud | level_b200 | 5 | 87 | 28 | -0.948 | -0.153 | [-0.25, -0.05] | 0.002 | 0.045 | 0.228 | False |  |
| neocloud | level_b200 | 20 | 72 | 26 | -1.216 | -0.157 | [-0.30, 0.06] | 0.065 | 0.272 | 0.294 | False |  |
| neocloud | disp_h100 | 1 | 91 | 63 | 0.020 | 0.016 | [-0.19, 0.26] | 0.894 | 0.922 | 0.890 | False |  |
| neocloud | disp_h100 | 5 | 87 | 60 | -0.194 | -0.062 | [-0.25, 0.10] | 0.414 | 0.611 | 0.430 | False |  |
| neocloud | disp_h100 | 20 | 72 | 54 | -0.617 | -0.126 | [-0.22, 0.00] | 0.008 | 0.101 | 0.059 | False |  |
| neocloud | disp_b200 | 1 | 91 | 20 | 0.228 | 0.203 | [-0.03, 0.38] | 0.016 | 0.127 | 0.066 | False |  |
| neocloud | disp_b200 | 5 | 87 | 18 | 0.273 | 0.096 | [-0.06, 0.21] | 0.046 | 0.261 | 0.380 | False |  |
| neocloud | disp_b200 | 20 | 72 | 15 | 0.311 | 0.086 | [-0.15, 0.26] | 0.283 | 0.492 | 0.529 | False |  |
| neocloud | avail_h100 | 1 | 91 | 32 | -0.003 | -0.026 | [-0.27, 0.23] | 0.842 | 0.899 | 0.835 | False |  |
| neocloud | avail_h100 | 5 | 87 | 29 | -0.028 | -0.097 | [-0.21, 0.04] | 0.130 | 0.369 | 0.190 | False |  |
| neocloud | avail_h100 | 20 | 72 | 23 | -0.031 | -0.078 | [-0.22, -0.00] | 0.097 | 0.328 | 0.088 | False |  |
| neocloud | avail_b200 | 1 | 91 | 26 | -0.005 | -0.039 | [-0.27, 0.21] | 0.766 | 0.881 | 0.692 | False |  |
| neocloud | avail_b200 | 5 | 87 | 24 | -0.029 | -0.101 | [-0.22, 0.03] | 0.112 | 0.335 | 0.177 | False |  |
| neocloud | avail_b200 | 20 | 72 | 18 | -0.034 | -0.086 | [-0.19, -0.01] | 0.048 | 0.261 | 0.088 | False |  |
| gpu_semis | level_h100 | 1 | 91 | 45 | 0.005 | 0.007 | [-0.18, 0.13] | 0.922 | 0.922 | 0.912 | False |  |
| gpu_semis | level_h100 | 5 | 87 | 42 | 0.329 | 0.112 | [-0.08, 0.26] | 0.086 | 0.328 | 0.405 | False |  |
| gpu_semis | level_h100 | 20 | 72 | 33 | 0.312 | 0.070 | [-0.20, 0.21] | 0.224 | 0.433 | 0.176 | False |  |
| gpu_semis | level_b200 | 1 | 91 | 28 | -0.189 | -0.206 | [-0.42, -0.02] | 0.112 | 0.335 | 0.055 | False |  |
| gpu_semis | level_b200 | 5 | 87 | 28 | -0.189 | -0.065 | [-0.18, 0.10] | 0.267 | 0.492 | 0.671 | False |  |
| gpu_semis | level_b200 | 20 | 72 | 26 | -0.621 | -0.141 | [-0.31, 0.11] | 0.137 | 0.369 | 0.412 | False |  |
| gpu_semis | disp_h100 | 1 | 91 | 63 | -0.005 | -0.011 | [-0.17, 0.19] | 0.913 | 0.922 | 0.912 | False |  |
| gpu_semis | disp_h100 | 5 | 87 | 60 | -0.063 | -0.043 | [-0.24, 0.14] | 0.629 | 0.772 | 0.494 | False |  |
| gpu_semis | disp_h100 | 20 | 72 | 54 | -0.300 | -0.108 | [-0.21, 0.04] | 0.016 | 0.127 | 0.059 | False |  |
| gpu_semis | disp_b200 | 1 | 91 | 20 | 0.063 | 0.154 | [-0.12, 0.39] | 0.216 | 0.433 | 0.165 | False |  |
| gpu_semis | disp_b200 | 5 | 87 | 18 | 0.071 | 0.053 | [-0.13, 0.17] | 0.411 | 0.611 | 0.646 | False |  |
| gpu_semis | disp_b200 | 20 | 72 | 15 | 0.206 | 0.100 | [-0.14, 0.27] | 0.196 | 0.433 | 0.529 | False |  |
| gpu_semis | avail_h100 | 1 | 91 | 32 | -0.003 | -0.070 | [-0.33, 0.19] | 0.601 | 0.754 | 0.429 | False |  |
| gpu_semis | avail_h100 | 5 | 87 | 29 | -0.024 | -0.180 | [-0.34, -0.00] | 0.061 | 0.272 | 0.025 | False |  |
| gpu_semis | avail_h100 | 20 | 72 | 23 | -0.015 | -0.067 | [-0.21, 0.02] | 0.173 | 0.423 | 0.118 | False |  |
| gpu_semis | avail_b200 | 1 | 91 | 26 | -0.003 | -0.071 | [-0.33, 0.20] | 0.600 | 0.754 | 0.374 | False |  |
| gpu_semis | avail_b200 | 5 | 87 | 24 | -0.024 | -0.179 | [-0.34, -0.01] | 0.060 | 0.272 | 0.025 | False |  |
| gpu_semis | avail_b200 | 20 | 72 | 18 | -0.018 | -0.078 | [-0.21, 0.00] | 0.097 | 0.328 | 0.118 | False |  |
| power_capacity | level_h100 | 1 | 91 | 45 | 0.021 | 0.017 | [-0.18, 0.17] | 0.828 | 0.899 | 0.912 | False |  |
| power_capacity | level_h100 | 5 | 87 | 42 | 0.287 | 0.077 | [-0.10, 0.23] | 0.301 | 0.492 | 0.557 | False |  |
| power_capacity | level_h100 | 20 | 72 | 33 | 0.750 | 0.188 | [0.02, 0.31] | 0.000 | 0.003 | 0.029 | True |  |
| power_capacity | level_b200 | 1 | 91 | 28 | -0.333 | -0.216 | [-0.35, -0.07] | 0.012 | 0.127 | 0.055 | False |  |
| power_capacity | level_b200 | 5 | 87 | 28 | -0.112 | -0.030 | [-0.19, 0.07] | 0.566 | 0.752 | 0.835 | False |  |
| power_capacity | level_b200 | 20 | 72 | 26 | 0.255 | 0.065 | [-0.11, 0.31] | 0.571 | 0.752 | 0.647 | False |  |
| power_capacity | disp_h100 | 1 | 91 | 63 | 0.079 | 0.102 | [-0.13, 0.36] | 0.418 | 0.611 | 0.341 | False |  |
| power_capacity | disp_h100 | 5 | 87 | 60 | 0.029 | 0.016 | [-0.17, 0.18] | 0.849 | 0.899 | 0.835 | False |  |
| power_capacity | disp_h100 | 20 | 72 | 54 | -0.337 | -0.135 | [-0.28, 0.06] | 0.027 | 0.181 | 0.088 | False |  |
| power_capacity | disp_b200 | 1 | 91 | 20 | 0.060 | 0.087 | [-0.15, 0.24] | 0.341 | 0.542 | 0.473 | False |  |
| power_capacity | disp_b200 | 5 | 87 | 18 | 0.029 | 0.017 | [-0.12, 0.14] | 0.767 | 0.881 | 0.899 | False |  |
| power_capacity | disp_b200 | 20 | 72 | 15 | -0.237 | -0.129 | [-0.39, 0.08] | 0.293 | 0.492 | 0.353 | False |  |
| power_capacity | avail_h100 | 1 | 91 | 32 | -0.002 | -0.029 | [-0.24, 0.20] | 0.811 | 0.899 | 0.824 | False |  |
| power_capacity | avail_h100 | 5 | 87 | 29 | -0.015 | -0.086 | [-0.22, 0.08] | 0.216 | 0.433 | 0.177 | False |  |
| power_capacity | avail_h100 | 20 | 72 | 23 | -0.019 | -0.093 | [-0.26, 0.10] | 0.196 | 0.433 | 0.059 | False |  |
| power_capacity | avail_b200 | 1 | 91 | 26 | -0.003 | -0.040 | [-0.24, 0.18] | 0.740 | 0.881 | 0.670 | False |  |
| power_capacity | avail_b200 | 5 | 87 | 24 | -0.015 | -0.086 | [-0.22, 0.08] | 0.219 | 0.433 | 0.190 | False |  |
| power_capacity | avail_b200 | 20 | 72 | 18 | -0.021 | -0.103 | [-0.26, 0.10] | 0.156 | 0.402 | 0.059 | False |  |

## Diagnostic: cross-correlogram (descriptive, not a test)

corr(signal at session t, basket excess return of session t+k). k < 0: returns realized before the signal was known; k = 0 is the predictive test.

| k | level_b200 | level_h100 |
|---|---|---|
| -5 | 0.04 [-0.10, 0.20] | 0.01 [-0.20, 0.22] |
| -4 | 0.01 [-0.08, 0.10] | -0.18 [-0.36, -0.00] |
| -3 | -0.11 [-0.24, 0.05] | -0.12 [-0.30, 0.12] |
| -2 | -0.20 [-0.35, -0.03] | -0.08 [-0.28, 0.09] |
| -1 | -0.05 [-0.35, 0.23] | -0.04 [-0.28, 0.20] |
| 0 | -0.28 [-0.42, -0.14] | 0.04 [-0.23, 0.23] |
| 1 | -0.09 [-0.28, 0.10] | -0.01 [-0.19, 0.17] |
| 2 | 0.10 [-0.04, 0.23] | 0.07 [-0.10, 0.27] |
| 3 | 0.01 [-0.18, 0.23] | 0.11 [-0.10, 0.28] |
| 4 | -0.05 [-0.28, 0.11] | 0.17 [-0.21, 0.37] |
| 5 | -0.00 [-0.12, 0.13] | 0.05 [-0.20, 0.22] |

