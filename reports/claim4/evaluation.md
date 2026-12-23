# Claim 4 evaluation: does our GPU rental index lead compute-linked equities?

Generated 2026-12-23T03:39:16.825087+00:00. Pre-registration: `docs/claim4_plan.md`. Tests and evaluations declared for claim 4: 114; variant entries project-wide: 66.

Bars: Alpaca market data API, SIP feed, adjusted for splits and dividends. Bars are not stored in the repository (D29); manifest `reports/claim4/data_manifest.json`, SHA-256 `96c5ad0bb88584ae...`. Index: fixed-panel history series built from gpurentalprices.com data (CC BY 4.0, "GPU rental price data by gpurentalprices.com").

This report shows aggregate statistics only. Outcome: category-balanced basket of 21 compute-linked stocks minus XLK, from the open after the signal to the close h sessions later.

## Verdict

- **No signal passed the validation gate. The paper strategy stays in shadow mode.**
- Family P (primary lead-lag): 0 of 18 tests pass after Holm and the permutation check.
- Family E (event study): 0 of 6 pass; events per GPU and horizon range from 2 to 10 (minimum for inference: 10).
- Family W (walk-forward): 0 of 18 pass; at most 67 out-of-sample forecasts (minimum: 120).
- Family S (bucket baskets, secondary): 2 of 54 pass at a false discovery rate of 10%.

## Sample and power

| horizon (sessions) | windows | first | last | MDE |rho|, alpha 0.05 | MDE |rho|, Holm first step |
|---|---|---|---|---|---|
| 1 | 87 | 2026-08-20 | 2026-12-22 | 0.30 | 0.40 |
| 5 | 83 | 2026-08-20 | 2026-12-16 | 0.30 | 0.40 |
| 20 | 68 | 2026-08-20 | 2026-11-24 | 0.33 | 0.44 |

MDE: smallest correlation detectable with 80% power (Fisher z). Windows overlap for h > 1, so the effective sample is smaller still. Realistic predictive correlations for daily returns are 0.1 or less; detecting 0.1 after Holm needs about 1,463 sessions.

## Family P: lead-lag, basket minus benchmark (primary)

Slope: excess return in % for a signal change of 0.01. rho: Pearson correlation with a 95% block-bootstrap interval. p HAC: Newey-West t-test; p Holm: adjusted over the 18 tests; p perm: circular-shift permutation.

| signal | h | n | non-zero | slope | rho | rho 95% CI | p HAC | p adj | p perm | passes | note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 87 | 42 | -0.077 | -0.051 | [-0.29, 0.12] | 0.623 | 1.000 | 0.759 | False |  |
| level_h100 | 5 | 83 | 40 | 0.310 | 0.077 | [-0.15, 0.23] | 0.307 | 1.000 | 0.493 | False |  |
| level_h100 | 20 | 68 | 30 | 0.304 | 0.066 | [-0.19, 0.20] | 0.163 | 1.000 | 0.233 | False |  |
| level_b200 | 1 | 87 | 28 | -0.414 | -0.281 | [-0.42, -0.13] | 0.005 | 0.084 | 0.011 | False |  |
| level_b200 | 5 | 83 | 28 | -0.424 | -0.107 | [-0.21, 0.00] | 0.042 | 0.665 | 0.480 | False |  |
| level_b200 | 20 | 68 | 26 | -0.414 | -0.094 | [-0.26, 0.17] | 0.384 | 1.000 | 0.467 | False |  |
| disp_h100 | 1 | 87 | 60 | 0.053 | 0.071 | [-0.15, 0.31] | 0.563 | 1.000 | 0.540 | False |  |
| disp_h100 | 5 | 83 | 58 | -0.110 | -0.052 | [-0.25, 0.12] | 0.507 | 1.000 | 0.467 | False |  |
| disp_h100 | 20 | 68 | 52 | -0.386 | -0.137 | [-0.26, 0.04] | 0.008 | 0.135 | 0.033 | False |  |
| disp_b200 | 1 | 87 | 18 | 0.110 | 0.162 | [-0.14, 0.36] | 0.114 | 1.000 | 0.195 | False |  |
| disp_b200 | 5 | 83 | 18 | 0.125 | 0.069 | [-0.10, 0.17] | 0.184 | 1.000 | 0.560 | False |  |
| disp_b200 | 20 | 68 | 15 | 0.089 | 0.044 | [-0.26, 0.25] | 0.690 | 1.000 | 0.733 | False |  |
| avail_h100 | 1 | 87 | 29 | -0.005 | -0.068 | [-0.28, 0.16] | 0.600 | 1.000 | 0.529 | False |  |
| avail_h100 | 5 | 83 | 27 | -0.024 | -0.123 | [-0.25, 0.01] | 0.081 | 1.000 | 0.160 | False |  |
| avail_h100 | 20 | 68 | 22 | -0.001 | -0.005 | [-0.11, 0.17] | 0.925 | 1.000 | 0.900 | False |  |
| avail_b200 | 1 | 87 | 24 | -0.005 | -0.069 | [-0.28, 0.16] | 0.595 | 1.000 | 0.494 | False |  |
| avail_b200 | 5 | 83 | 22 | -0.024 | -0.126 | [-0.25, 0.01] | 0.076 | 1.000 | 0.147 | False |  |
| avail_b200 | 20 | 68 | 17 | -0.004 | -0.018 | [-0.13, 0.20] | 0.754 | 1.000 | 0.800 | False |  |

## Family E: event study on index moves of 2% or more

| GPU | h | events | mean signed CAR % | 95% CI % | p sign-flip | p Holm | passes | note |
|---|---|---|---|---|---|---|---|---|
| H100 | 1 | 10 | -0.621 | [-2.15, 1.13] | 0.498 | 1.000 | False |  |
| H100 | 5 | 6 | 3.194 | n/a | 0.188 | 0.938 | False | insufficient events (6 < 10); descriptive only |
| H100 | 20 | 2 | 1.964 | n/a | 0.500 | 1.000 | False | insufficient events (2 < 10); descriptive only |
| B200 | 1 | 7 | -2.376 | n/a | 0.016 | 0.094 | False | insufficient events (7 < 10); descriptive only |
| B200 | 5 | 6 | -2.523 | n/a | 0.312 | 1.000 | False | insufficient events (6 < 10); descriptive only |
| B200 | 20 | 3 | -4.257 | n/a | 1.000 | 1.000 | False | insufficient events (3 < 10); descriptive only |

## Family W: walk-forward forecasts against naive baselines

Baselines: B0 zero excess return; B1 expanding mean. R2 OS: out-of-sample R-squared of the model relative to each baseline. CW p: Clark-West one-sided p-value; Holm over the 18 models uses the larger of the two.

| signal | h | OOS | R2 OS vs B0 | R2 OS vs B1 | CW p B0 | CW p B1 | hit rate | p Holm | passes | note |
|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 67 | -0.112 | -0.100 | 0.712 | 0.772 | 0.507 | 1.000 | False | 67 out-of-sample forecasts < 120 required |
| level_h100 | 5 | 59 | -0.049 | -0.029 | 0.282 | 0.448 | 0.695 | 1.000 | False | 59 out-of-sample forecasts < 120 required |
| level_h100 | 20 | 29 | -0.566 | -0.363 | n/a | n/a | 0.724 | n/a | False | 29 out-of-sample forecasts < 120 required |
| level_b200 | 1 | 67 | -0.066 | -0.054 | 0.032 | 0.020 | 0.537 | 0.579 | False | 67 out-of-sample forecasts < 120 required |
| level_b200 | 5 | 59 | -0.008 | 0.012 | 0.221 | 0.050 | 0.695 | 1.000 | False | 59 out-of-sample forecasts < 120 required |
| level_b200 | 20 | 29 | -0.258 | -0.096 | n/a | n/a | 0.759 | n/a | False | 29 out-of-sample forecasts < 120 required |
| disp_h100 | 1 | 67 | -0.040 | -0.029 | 0.822 | 0.936 | 0.493 | 1.000 | False | 67 out-of-sample forecasts < 120 required |
| disp_h100 | 5 | 59 | -0.037 | -0.017 | 0.366 | 0.794 | 0.627 | 1.000 | False | 59 out-of-sample forecasts < 120 required |
| disp_h100 | 20 | 29 | -0.119 | 0.025 | n/a | n/a | 0.759 | n/a | False | 29 out-of-sample forecasts < 120 required |
| disp_b200 | 1 | 67 | -0.046 | -0.034 | 0.315 | 0.298 | 0.537 | 1.000 | False | 67 out-of-sample forecasts < 120 required |
| disp_b200 | 5 | 59 | -0.024 | -0.004 | 0.289 | 0.368 | 0.661 | 1.000 | False | 59 out-of-sample forecasts < 120 required |
| disp_b200 | 20 | 29 | -0.249 | -0.087 | n/a | n/a | 0.759 | n/a | False | 29 out-of-sample forecasts < 120 required |
| avail_h100 | 1 | 67 | -0.598 | -0.580 | 0.419 | 0.464 | 0.507 | 1.000 | False | 67 out-of-sample forecasts < 120 required |
| avail_h100 | 5 | 59 | -12.054 | -11.796 | 0.545 | 0.617 | 0.627 | 1.000 | False | 59 out-of-sample forecasts < 120 required |
| avail_h100 | 20 | 29 | -33.230 | -28.804 | n/a | n/a | 0.586 | n/a | False | 29 out-of-sample forecasts < 120 required |
| avail_b200 | 1 | 67 | -0.092 | -0.080 | 0.804 | 0.833 | 0.522 | 1.000 | False | 67 out-of-sample forecasts < 120 required |
| avail_b200 | 5 | 59 | -0.001 | 0.019 | 0.201 | 0.042 | 0.644 | 1.000 | False | 59 out-of-sample forecasts < 120 required |
| avail_b200 | 20 | 29 | -0.277 | -0.112 | n/a | n/a | 0.793 | n/a | False | 29 out-of-sample forecasts < 120 required |

## Gate G3: long-short strategy on the walk-forward forecasts, net of costs

Trades only when the forecast exceeds the round-trip cost. Mean net return per window in %, by cost multiple. Costs are assumptions (docs/claim4_plan.md section 7): 15 bps per side for stocks, 3 bps for XLK, 1 bp fees on sells, borrow 5.0% a year on short stocks and 0.5% on the short benchmark.

| signal | h | windows | trades | Sharpe | 95% CI | passes | 0x | 0.5x | 1x | 2x | 4x |
|---|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 67 | 10 | -1.746 | [-5.11, 1.86] | False | -0.042 | -0.072 | -0.102 | -0.161 | -0.279 |
| level_h100 | 5 | 59 | 52 | 0.809 | [-1.87, 4.96] | False | 1.183 | 0.971 | 0.760 | 0.338 | -0.507 |
| level_h100 | 20 | 29 | 29 | 1.451 | n/a | False | 3.524 | 3.141 | 2.759 | 1.995 | 0.466 |
| level_b200 | 1 | 67 | 10 | 2.639 | [-1.23, 5.73] | False | 0.177 | 0.147 | 0.117 | 0.058 | -0.061 |
| level_b200 | 5 | 59 | 53 | 1.014 | [-1.71, 5.31] | False | 1.393 | 1.178 | 0.962 | 0.532 | -0.329 |
| level_b200 | 20 | 29 | 29 | 1.904 | n/a | False | 4.192 | 3.804 | 3.416 | 2.639 | 1.085 |
| disp_h100 | 1 | 67 | 4 | -2.208 | [-5.20, 2.76] | False | -0.093 | -0.105 | -0.117 | -0.140 | -0.188 |
| disp_h100 | 5 | 59 | 52 | 0.632 | [-2.11, 4.61] | False | 1.025 | 0.815 | 0.606 | 0.186 | -0.652 |
| disp_h100 | 20 | 29 | 29 | 1.904 | n/a | False | 4.192 | 3.804 | 3.416 | 2.639 | 1.085 |
| disp_b200 | 1 | 67 | 10 | -1.478 | [-4.40, 2.22] | False | -0.030 | -0.059 | -0.089 | -0.148 | -0.266 |
| disp_b200 | 5 | 59 | 52 | 0.964 | [-1.74, 5.17] | False | 1.337 | 1.126 | 0.915 | 0.492 | -0.352 |
| disp_b200 | 20 | 29 | 29 | 1.904 | n/a | False | 4.192 | 3.804 | 3.416 | 2.639 | 1.085 |
| avail_h100 | 1 | 67 | 11 | -1.137 | [-3.97, 2.11] | False | -0.021 | -0.053 | -0.086 | -0.151 | -0.280 |
| avail_h100 | 5 | 59 | 52 | 0.494 | [-1.91, 3.64] | False | 0.893 | 0.683 | 0.473 | 0.054 | -0.785 |
| avail_h100 | 20 | 29 | 28 | 0.376 | n/a | False | 1.475 | 1.131 | 0.787 | 0.098 | -1.279 |
| avail_b200 | 1 | 67 | 10 | -1.391 | [-4.23, 1.88] | False | -0.045 | -0.075 | -0.104 | -0.163 | -0.281 |
| avail_b200 | 5 | 59 | 52 | 0.889 | [-1.78, 4.67] | False | 1.264 | 1.054 | 0.844 | 0.423 | -0.419 |
| avail_b200 | 20 | 29 | 28 | 1.961 | n/a | False | 4.238 | 3.863 | 3.488 | 2.738 | 1.238 |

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
| neocloud | level_h100 | 1 | 87 | 42 | -0.111 | -0.044 | [-0.33, 0.17] | 0.713 | 0.855 | 0.770 | False |  |
| neocloud | level_h100 | 5 | 83 | 40 | 0.314 | 0.050 | [-0.22, 0.22] | 0.573 | 0.842 | 0.707 | False |  |
| neocloud | level_h100 | 20 | 68 | 30 | 0.118 | 0.016 | [-0.26, 0.15] | 0.783 | 0.855 | 0.633 | False |  |
| neocloud | level_b200 | 1 | 87 | 28 | -0.729 | -0.297 | [-0.41, -0.17] | 0.001 | 0.018 | 0.011 | True |  |
| neocloud | level_b200 | 5 | 83 | 28 | -0.969 | -0.157 | [-0.25, -0.05] | 0.002 | 0.042 | 0.200 | False |  |
| neocloud | level_b200 | 20 | 68 | 26 | -1.042 | -0.149 | [-0.30, 0.09] | 0.150 | 0.516 | 0.267 | False |  |
| neocloud | disp_h100 | 1 | 87 | 60 | 0.072 | 0.058 | [-0.15, 0.30] | 0.632 | 0.842 | 0.655 | False |  |
| neocloud | disp_h100 | 5 | 83 | 58 | -0.261 | -0.079 | [-0.27, 0.09] | 0.288 | 0.628 | 0.240 | False |  |
| neocloud | disp_h100 | 20 | 68 | 52 | -0.573 | -0.129 | [-0.23, 0.02] | 0.010 | 0.132 | 0.033 | False |  |
| neocloud | disp_b200 | 1 | 87 | 18 | 0.194 | 0.171 | [-0.11, 0.36] | 0.057 | 0.278 | 0.149 | False |  |
| neocloud | disp_b200 | 5 | 83 | 18 | 0.275 | 0.097 | [-0.08, 0.20] | 0.044 | 0.278 | 0.413 | False |  |
| neocloud | disp_b200 | 20 | 68 | 15 | 0.304 | 0.094 | [-0.18, 0.28] | 0.321 | 0.642 | 0.300 | False |  |
| neocloud | avail_h100 | 1 | 87 | 29 | -0.006 | -0.055 | [-0.29, 0.20] | 0.690 | 0.855 | 0.644 | False |  |
| neocloud | avail_h100 | 5 | 83 | 27 | -0.029 | -0.096 | [-0.22, 0.04] | 0.153 | 0.516 | 0.227 | False |  |
| neocloud | avail_h100 | 20 | 68 | 22 | -0.001 | -0.003 | [-0.10, 0.13] | 0.945 | 0.966 | 0.967 | False |  |
| neocloud | avail_b200 | 1 | 87 | 24 | -0.007 | -0.061 | [-0.29, 0.19] | 0.655 | 0.842 | 0.621 | False |  |
| neocloud | avail_b200 | 5 | 83 | 22 | -0.030 | -0.101 | [-0.22, 0.03] | 0.132 | 0.510 | 0.187 | False |  |
| neocloud | avail_b200 | 20 | 68 | 17 | -0.005 | -0.013 | [-0.12, 0.16] | 0.791 | 0.855 | 0.800 | False |  |
| gpu_semis | level_h100 | 1 | 87 | 42 | -0.021 | -0.023 | [-0.23, 0.12] | 0.790 | 0.855 | 0.897 | False |  |
| gpu_semis | level_h100 | 5 | 83 | 40 | 0.324 | 0.111 | [-0.09, 0.26] | 0.091 | 0.411 | 0.400 | False |  |
| gpu_semis | level_h100 | 20 | 68 | 30 | 0.144 | 0.035 | [-0.21, 0.21] | 0.539 | 0.842 | 0.633 | False |  |
| gpu_semis | level_b200 | 1 | 87 | 28 | -0.187 | -0.208 | [-0.43, -0.01] | 0.117 | 0.485 | 0.080 | False |  |
| gpu_semis | level_b200 | 5 | 83 | 28 | -0.199 | -0.069 | [-0.19, 0.09] | 0.247 | 0.628 | 0.680 | False |  |
| gpu_semis | level_b200 | 20 | 68 | 26 | -0.529 | -0.132 | [-0.30, 0.14] | 0.250 | 0.628 | 0.433 | False |  |
| gpu_semis | disp_h100 | 1 | 87 | 60 | -0.003 | -0.007 | [-0.19, 0.20] | 0.946 | 0.966 | 0.977 | False |  |
| gpu_semis | disp_h100 | 5 | 83 | 58 | -0.079 | -0.051 | [-0.27, 0.15] | 0.579 | 0.842 | 0.387 | False |  |
| gpu_semis | disp_h100 | 20 | 68 | 52 | -0.268 | -0.104 | [-0.21, 0.06] | 0.021 | 0.193 | 0.100 | False |  |
| gpu_semis | disp_b200 | 1 | 87 | 18 | 0.070 | 0.169 | [-0.12, 0.41] | 0.184 | 0.585 | 0.172 | False |  |
| gpu_semis | disp_b200 | 5 | 83 | 18 | 0.072 | 0.054 | [-0.16, 0.18] | 0.401 | 0.722 | 0.680 | False |  |
| gpu_semis | disp_b200 | 20 | 68 | 15 | 0.203 | 0.109 | [-0.16, 0.28] | 0.226 | 0.628 | 0.433 | False |  |
| gpu_semis | avail_h100 | 1 | 87 | 29 | -0.004 | -0.085 | [-0.34, 0.20] | 0.537 | 0.842 | 0.356 | False |  |
| gpu_semis | avail_h100 | 5 | 83 | 27 | -0.028 | -0.200 | [-0.37, -0.02] | 0.051 | 0.278 | 0.013 | False |  |
| gpu_semis | avail_h100 | 20 | 68 | 22 | 0.003 | 0.015 | [-0.09, 0.19] | 0.779 | 0.855 | 0.933 | False |  |
| gpu_semis | avail_b200 | 1 | 87 | 24 | -0.003 | -0.079 | [-0.34, 0.21] | 0.573 | 0.842 | 0.437 | False |  |
| gpu_semis | avail_b200 | 5 | 83 | 22 | -0.028 | -0.199 | [-0.37, -0.02] | 0.051 | 0.278 | 0.013 | False |  |
| gpu_semis | avail_b200 | 20 | 68 | 17 | 0.000 | 0.002 | [-0.11, 0.21] | 0.973 | 0.973 | 1.000 | False |  |
| power_capacity | level_h100 | 1 | 87 | 42 | -0.098 | -0.064 | [-0.22, 0.05] | 0.396 | 0.722 | 0.632 | False |  |
| power_capacity | level_h100 | 5 | 83 | 40 | 0.293 | 0.079 | [-0.12, 0.22] | 0.291 | 0.628 | 0.480 | False |  |
| power_capacity | level_h100 | 20 | 68 | 30 | 0.649 | 0.170 | [0.01, 0.30] | 0.001 | 0.018 | 0.033 | True |  |
| power_capacity | level_b200 | 1 | 87 | 28 | -0.326 | -0.215 | [-0.36, -0.07] | 0.014 | 0.154 | 0.057 | False |  |
| power_capacity | level_b200 | 5 | 83 | 28 | -0.104 | -0.028 | [-0.19, 0.08] | 0.595 | 0.842 | 0.760 | False |  |
| power_capacity | level_b200 | 20 | 68 | 26 | 0.331 | 0.090 | [-0.09, 0.35] | 0.454 | 0.791 | 0.500 | False |  |
| power_capacity | disp_h100 | 1 | 87 | 60 | 0.090 | 0.118 | [-0.13, 0.38] | 0.374 | 0.721 | 0.264 | False |  |
| power_capacity | disp_h100 | 5 | 83 | 58 | 0.011 | 0.006 | [-0.20, 0.19] | 0.948 | 0.966 | 0.960 | False |  |
| power_capacity | disp_h100 | 20 | 68 | 52 | -0.316 | -0.135 | [-0.28, 0.08] | 0.036 | 0.277 | 0.100 | False |  |
| power_capacity | disp_b200 | 1 | 87 | 18 | 0.066 | 0.095 | [-0.17, 0.25] | 0.317 | 0.642 | 0.460 | False |  |
| power_capacity | disp_b200 | 5 | 83 | 18 | 0.028 | 0.017 | [-0.12, 0.14] | 0.775 | 0.855 | 0.920 | False |  |
| power_capacity | disp_b200 | 20 | 68 | 15 | -0.240 | -0.141 | [-0.43, 0.10] | 0.284 | 0.628 | 0.367 | False |  |
| power_capacity | avail_h100 | 1 | 87 | 29 | -0.004 | -0.058 | [-0.29, 0.16] | 0.632 | 0.842 | 0.644 | False |  |
| power_capacity | avail_h100 | 5 | 83 | 27 | -0.014 | -0.080 | [-0.21, 0.09] | 0.270 | 0.628 | 0.267 | False |  |
| power_capacity | avail_h100 | 20 | 68 | 22 | -0.006 | -0.028 | [-0.16, 0.27] | 0.706 | 0.855 | 0.567 | False |  |
| power_capacity | avail_b200 | 1 | 87 | 24 | -0.004 | -0.056 | [-0.29, 0.16] | 0.651 | 0.842 | 0.621 | False |  |
| power_capacity | avail_b200 | 5 | 83 | 22 | -0.014 | -0.080 | [-0.22, 0.09] | 0.274 | 0.628 | 0.240 | False |  |
| power_capacity | avail_b200 | 20 | 68 | 17 | -0.008 | -0.041 | [-0.18, 0.29] | 0.611 | 0.842 | 0.400 | False |  |

## Diagnostic: cross-correlogram (descriptive, not a test)

corr(signal at session t, basket excess return of session t+k). k < 0: returns realized before the signal was known; k = 0 is the predictive test.

| k | level_b200 | level_h100 |
|---|---|---|
| -5 | 0.04 [-0.10, 0.21] | -0.08 [-0.24, 0.16] |
| -4 | 0.01 [-0.08, 0.11] | -0.22 [-0.38, -0.01] |
| -3 | -0.11 [-0.24, 0.05] | -0.05 [-0.27, 0.17] |
| -2 | -0.20 [-0.35, -0.03] | -0.15 [-0.31, 0.02] |
| -1 | -0.04 [-0.37, 0.23] | -0.18 [-0.33, 0.01] |
| 0 | -0.28 [-0.42, -0.13] | -0.05 [-0.29, 0.12] |
| 1 | -0.08 [-0.28, 0.11] | 0.00 [-0.24, 0.22] |
| 2 | 0.10 [-0.03, 0.24] | 0.12 [-0.03, 0.30] |
| 3 | 0.02 [-0.17, 0.24] | 0.12 [-0.09, 0.29] |
| 4 | -0.05 [-0.26, 0.13] | 0.18 [-0.19, 0.38] |
| 5 | 0.01 [-0.11, 0.14] | 0.06 [-0.20, 0.25] |

