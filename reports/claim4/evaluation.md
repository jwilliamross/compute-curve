# Claim 4 evaluation: does our GPU rental index lead compute-linked equities?

Generated 2026-12-16T10:19:26.903365+00:00. Pre-registration: `docs/claim4_plan.md`. Tests and evaluations declared for claim 4: 114; variant entries project-wide: 66.

Bars: Alpaca market data API, SIP feed, adjusted for splits and dividends. Bars are not stored in the repository (D29); manifest `reports/claim4/data_manifest.json`, SHA-256 `48fffb8a175b80ed...`. Index: fixed-panel history series built from gpurentalprices.com data (CC BY 4.0, "GPU rental price data by gpurentalprices.com").

This report shows aggregate statistics only. Outcome: category-balanced basket of 21 compute-linked stocks minus XLK, from the open after the signal to the close h sessions later.

## Verdict

- **No signal passed the validation gate. The paper strategy stays in shadow mode.**
- Family P (primary lead-lag): 0 of 18 tests pass after Holm and the permutation check.
- Family E (event study): 0 of 6 pass; events per GPU and horizon range from 2 to 10 (minimum for inference: 10).
- Family W (walk-forward): 0 of 18 pass; at most 62 out-of-sample forecasts (minimum: 120).
- Family S (bucket baskets, secondary): 1 of 54 pass at a false discovery rate of 10%.

## Sample and power

| horizon (sessions) | windows | first | last | MDE |rho|, alpha 0.05 | MDE |rho|, Holm first step |
|---|---|---|---|---|---|
| 1 | 82 | 2026-08-20 | 2026-12-15 | 0.31 | 0.41 |
| 5 | 78 | 2026-08-20 | 2026-12-09 | 0.31 | 0.42 |
| 20 | 63 | 2026-08-20 | 2026-11-17 | 0.35 | 0.46 |

MDE: smallest correlation detectable with 80% power (Fisher z). Windows overlap for h > 1, so the effective sample is smaller still. Realistic predictive correlations for daily returns are 0.1 or less; detecting 0.1 after Holm needs about 1,463 sessions.

## Family P: lead-lag, basket minus benchmark (primary)

Slope: excess return in % for a signal change of 0.01. rho: Pearson correlation with a 95% block-bootstrap interval. p HAC: Newey-West t-test; p Holm: adjusted over the 18 tests; p perm: circular-shift permutation.

| signal | h | n | non-zero | slope | rho | rho 95% CI | p HAC | p adj | p perm | passes | note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 82 | 39 | -0.066 | -0.045 | [-0.29, 0.13] | 0.668 | 1.000 | 0.744 | False |  |
| level_h100 | 5 | 78 | 37 | 0.417 | 0.108 | [-0.11, 0.25] | 0.148 | 1.000 | 0.271 | False |  |
| level_h100 | 20 | 63 | 27 | 0.219 | 0.049 | [-0.20, 0.23] | 0.461 | 1.000 | 0.480 | False |  |
| level_b200 | 1 | 82 | 28 | -0.413 | -0.287 | [-0.44, -0.13] | 0.005 | 0.090 | 0.012 | False |  |
| level_b200 | 5 | 78 | 28 | -0.370 | -0.098 | [-0.21, 0.02] | 0.076 | 1.000 | 0.314 | False |  |
| level_b200 | 20 | 63 | 25 | -0.487 | -0.121 | [-0.29, 0.18] | 0.327 | 1.000 | 0.400 | False |  |
| disp_h100 | 1 | 82 | 58 | 0.045 | 0.058 | [-0.18, 0.32] | 0.656 | 1.000 | 0.585 | False |  |
| disp_h100 | 5 | 78 | 56 | -0.162 | -0.076 | [-0.28, 0.08] | 0.340 | 1.000 | 0.357 | False |  |
| disp_h100 | 20 | 63 | 49 | -0.389 | -0.154 | [-0.32, 0.06] | 0.011 | 0.181 | 0.040 | False |  |
| disp_b200 | 1 | 82 | 18 | 0.110 | 0.166 | [-0.13, 0.37] | 0.116 | 1.000 | 0.159 | False |  |
| disp_b200 | 5 | 78 | 18 | 0.119 | 0.069 | [-0.10, 0.18] | 0.226 | 1.000 | 0.571 | False |  |
| disp_b200 | 20 | 63 | 14 | 0.118 | 0.064 | [-0.27, 0.27] | 0.591 | 1.000 | 0.560 | False |  |
| avail_h100 | 1 | 82 | 27 | -0.003 | -0.041 | [-0.28, 0.22] | 0.761 | 1.000 | 0.744 | False |  |
| avail_h100 | 5 | 78 | 26 | -0.020 | -0.109 | [-0.25, 0.04] | 0.150 | 1.000 | 0.100 | False |  |
| avail_h100 | 20 | 63 | 18 | -0.013 | -0.059 | [-0.17, 0.06] | 0.077 | 1.000 | 0.440 | False |  |
| avail_b200 | 1 | 82 | 22 | -0.003 | -0.043 | [-0.28, 0.21] | 0.755 | 1.000 | 0.707 | False |  |
| avail_b200 | 5 | 78 | 21 | -0.021 | -0.111 | [-0.25, 0.04] | 0.141 | 1.000 | 0.100 | False |  |
| avail_b200 | 20 | 63 | 15 | -0.017 | -0.080 | [-0.17, 0.06] | 0.038 | 0.604 | 0.360 | False |  |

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
| level_h100 | 1 | 62 | -0.118 | -0.107 | 0.707 | 0.778 | 0.516 | 1.000 | False | 62 out-of-sample forecasts < 120 required |
| level_h100 | 5 | 54 | -0.006 | -0.026 | 0.175 | 0.380 | 0.759 | 1.000 | False | 54 out-of-sample forecasts < 120 required |
| level_h100 | 20 | 24 | 0.030 | -0.573 | n/a | n/a | 0.833 | n/a | False | 24 out-of-sample forecasts < 120 required |
| level_b200 | 1 | 62 | -0.069 | -0.058 | 0.031 | 0.020 | 0.565 | 0.551 | False | 62 out-of-sample forecasts < 120 required |
| level_b200 | 5 | 54 | 0.029 | 0.010 | 0.136 | 0.069 | 0.759 | 1.000 | False | 54 out-of-sample forecasts < 120 required |
| level_b200 | 20 | 24 | 0.289 | -0.153 | n/a | n/a | 0.875 | n/a | False | 24 out-of-sample forecasts < 120 required |
| disp_h100 | 1 | 62 | -0.042 | -0.032 | 0.825 | 0.954 | 0.516 | 1.000 | False | 62 out-of-sample forecasts < 120 required |
| disp_h100 | 5 | 54 | 0.005 | -0.014 | 0.242 | 0.735 | 0.685 | 1.000 | False | 54 out-of-sample forecasts < 120 required |
| disp_h100 | 20 | 24 | 0.417 | 0.054 | n/a | n/a | 0.875 | n/a | False | 24 out-of-sample forecasts < 120 required |
| disp_b200 | 1 | 62 | -0.047 | -0.037 | 0.306 | 0.299 | 0.548 | 1.000 | False | 62 out-of-sample forecasts < 120 required |
| disp_b200 | 5 | 54 | 0.014 | -0.005 | 0.186 | 0.378 | 0.722 | 1.000 | False | 54 out-of-sample forecasts < 120 required |
| disp_b200 | 20 | 24 | 0.295 | -0.144 | n/a | n/a | 0.875 | n/a | False | 24 out-of-sample forecasts < 120 required |
| avail_h100 | 1 | 62 | -0.640 | -0.624 | 0.423 | 0.479 | 0.516 | 1.000 | False | 62 out-of-sample forecasts < 120 required |
| avail_h100 | 5 | 54 | -13.201 | -13.478 | 0.523 | 0.622 | 0.685 | 1.000 | False | 54 out-of-sample forecasts < 120 required |
| avail_h100 | 20 | 24 | -36.480 | -59.792 | n/a | n/a | 0.667 | n/a | False | 24 out-of-sample forecasts < 120 required |
| avail_b200 | 1 | 62 | -0.099 | -0.088 | 0.811 | 0.851 | 0.516 | 1.000 | False | 62 out-of-sample forecasts < 120 required |
| avail_b200 | 5 | 54 | 0.033 | 0.014 | 0.130 | 0.069 | 0.704 | 1.000 | False | 54 out-of-sample forecasts < 120 required |
| avail_b200 | 20 | 24 | 0.251 | -0.214 | n/a | n/a | 0.917 | n/a | False | 24 out-of-sample forecasts < 120 required |

## Gate G3: long-short strategy on the walk-forward forecasts, net of costs

Trades only when the forecast exceeds the round-trip cost. Mean net return per window in %, by cost multiple. Costs are assumptions (docs/claim4_plan.md section 7): 15 bps per side for stocks, 3 bps for XLK, 1 bp fees on sells, borrow 5.0% a year on short stocks and 0.5% on the short benchmark.

| signal | h | windows | trades | Sharpe | 95% CI | passes | 0x | 0.5x | 1x | 2x | 4x |
|---|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 62 | 10 | -1.814 | [-5.26, 2.08] | False | -0.046 | -0.078 | -0.110 | -0.174 | -0.302 |
| level_h100 | 5 | 54 | 47 | 1.521 | [-1.37, 6.61] | False | 1.808 | 1.600 | 1.391 | 0.974 | 0.140 |
| level_h100 | 20 | 24 | 24 | 2.558 | n/a | False | 5.114 | 4.733 | 4.352 | 3.590 | 2.067 |
| level_b200 | 1 | 62 | 10 | 2.751 | [-1.58, 5.88] | False | 0.191 | 0.159 | 0.127 | 0.063 | -0.066 |
| level_b200 | 5 | 54 | 48 | 1.749 | [-1.23, 7.22] | False | 2.038 | 1.825 | 1.612 | 1.186 | 0.334 |
| level_b200 | 20 | 24 | 24 | 3.476 | n/a | False | 5.923 | 5.534 | 5.146 | 4.369 | 2.816 |
| disp_h100 | 1 | 62 | 3 | -3.431 | [-5.84, 0.00] | False | -0.151 | -0.161 | -0.170 | -0.190 | -0.228 |
| disp_h100 | 5 | 54 | 47 | 1.304 | [-1.61, 6.24] | False | 1.636 | 1.429 | 1.222 | 0.809 | -0.019 |
| disp_h100 | 20 | 24 | 24 | 3.476 | n/a | False | 5.923 | 5.534 | 5.146 | 4.369 | 2.816 |
| disp_b200 | 1 | 62 | 10 | -1.534 | [-4.76, 2.26] | False | -0.032 | -0.064 | -0.096 | -0.160 | -0.288 |
| disp_b200 | 5 | 54 | 47 | 1.692 | [-1.26, 7.14] | False | 1.977 | 1.768 | 1.560 | 1.143 | 0.308 |
| disp_b200 | 20 | 24 | 24 | 3.476 | n/a | False | 5.923 | 5.534 | 5.146 | 4.369 | 2.816 |
| avail_h100 | 1 | 62 | 11 | -1.178 | [-3.92, 2.08] | False | -0.022 | -0.057 | -0.093 | -0.163 | -0.303 |
| avail_h100 | 5 | 54 | 48 | 1.044 | [-1.55, 5.06] | False | 1.409 | 1.198 | 0.987 | 0.564 | -0.281 |
| avail_h100 | 20 | 24 | 23 | 0.942 | n/a | False | 2.639 | 2.304 | 1.969 | 1.299 | -0.041 |
| avail_b200 | 1 | 62 | 10 | -1.443 | [-4.13, 1.80] | False | -0.049 | -0.080 | -0.112 | -0.176 | -0.303 |
| avail_b200 | 5 | 54 | 48 | 1.494 | [-1.40, 6.44] | False | 1.815 | 1.603 | 1.391 | 0.967 | 0.118 |
| avail_b200 | 20 | 24 | 23 | 3.611 | n/a | False | 5.978 | 5.606 | 5.234 | 4.490 | 3.001 |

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
| neocloud | level_h100 | 1 | 82 | 39 | -0.095 | -0.039 | [-0.33, 0.18] | 0.749 | 0.898 | 0.720 | False |  |
| neocloud | level_h100 | 5 | 78 | 37 | 0.503 | 0.083 | [-0.17, 0.24] | 0.315 | 0.507 | 0.414 | False |  |
| neocloud | level_h100 | 20 | 63 | 27 | -0.021 | -0.003 | [-0.27, 0.17] | 0.970 | 0.976 | 0.960 | False |  |
| neocloud | level_b200 | 1 | 82 | 28 | -0.732 | -0.309 | [-0.43, -0.17] | 0.001 | 0.014 | 0.012 | True |  |
| neocloud | level_b200 | 5 | 78 | 28 | -0.890 | -0.152 | [-0.25, -0.04] | 0.005 | 0.083 | 0.143 | False |  |
| neocloud | level_b200 | 20 | 63 | 25 | -1.156 | -0.182 | [-0.33, 0.10] | 0.143 | 0.388 | 0.240 | False |  |
| neocloud | disp_h100 | 1 | 82 | 58 | 0.055 | 0.043 | [-0.18, 0.30] | 0.732 | 0.898 | 0.622 | False |  |
| neocloud | disp_h100 | 5 | 78 | 56 | -0.360 | -0.108 | [-0.30, 0.05] | 0.145 | 0.388 | 0.214 | False |  |
| neocloud | disp_h100 | 20 | 63 | 49 | -0.569 | -0.142 | [-0.29, 0.03] | 0.013 | 0.125 | 0.040 | False |  |
| neocloud | disp_b200 | 1 | 82 | 18 | 0.194 | 0.178 | [-0.11, 0.38] | 0.056 | 0.264 | 0.146 | False |  |
| neocloud | disp_b200 | 5 | 78 | 18 | 0.266 | 0.099 | [-0.08, 0.22] | 0.056 | 0.264 | 0.386 | False |  |
| neocloud | disp_b200 | 20 | 63 | 14 | 0.348 | 0.120 | [-0.19, 0.29] | 0.255 | 0.491 | 0.400 | False |  |
| neocloud | avail_h100 | 1 | 82 | 27 | -0.002 | -0.018 | [-0.28, 0.25] | 0.902 | 0.974 | 0.915 | False |  |
| neocloud | avail_h100 | 5 | 78 | 26 | -0.025 | -0.085 | [-0.22, 0.07] | 0.250 | 0.491 | 0.186 | False |  |
| neocloud | avail_h100 | 20 | 63 | 18 | -0.019 | -0.054 | [-0.16, 0.03] | 0.016 | 0.125 | 0.520 | False |  |
| neocloud | avail_b200 | 1 | 82 | 22 | -0.003 | -0.024 | [-0.28, 0.24] | 0.865 | 0.973 | 0.878 | False |  |
| neocloud | avail_b200 | 5 | 78 | 21 | -0.026 | -0.090 | [-0.22, 0.06] | 0.220 | 0.465 | 0.171 | False |  |
| neocloud | avail_b200 | 20 | 63 | 15 | -0.024 | -0.072 | [-0.15, 0.04] | 0.006 | 0.083 | 0.440 | False |  |
| gpu_semis | level_h100 | 1 | 82 | 39 | -0.010 | -0.012 | [-0.24, 0.14] | 0.896 | 0.974 | 0.927 | False |  |
| gpu_semis | level_h100 | 5 | 78 | 37 | 0.342 | 0.130 | [-0.08, 0.28] | 0.074 | 0.266 | 0.229 | False |  |
| gpu_semis | level_h100 | 20 | 63 | 27 | -0.080 | -0.020 | [-0.23, 0.23] | 0.765 | 0.898 | 0.760 | False |  |
| gpu_semis | level_b200 | 1 | 82 | 28 | -0.179 | -0.208 | [-0.46, -0.00] | 0.136 | 0.388 | 0.061 | False |  |
| gpu_semis | level_b200 | 5 | 78 | 28 | -0.137 | -0.053 | [-0.19, 0.12] | 0.428 | 0.624 | 0.571 | False |  |
| gpu_semis | level_b200 | 20 | 63 | 25 | -0.615 | -0.174 | [-0.33, 0.15] | 0.211 | 0.465 | 0.480 | False |  |
| gpu_semis | disp_h100 | 1 | 82 | 58 | -0.004 | -0.008 | [-0.21, 0.23] | 0.944 | 0.976 | 0.963 | False |  |
| gpu_semis | disp_h100 | 5 | 78 | 56 | -0.058 | -0.040 | [-0.26, 0.13] | 0.656 | 0.861 | 0.486 | False |  |
| gpu_semis | disp_h100 | 20 | 63 | 49 | -0.286 | -0.128 | [-0.30, 0.08] | 0.022 | 0.148 | 0.080 | False |  |
| gpu_semis | disp_b200 | 1 | 82 | 18 | 0.069 | 0.174 | [-0.13, 0.44] | 0.201 | 0.465 | 0.110 | False |  |
| gpu_semis | disp_b200 | 5 | 78 | 18 | 0.065 | 0.055 | [-0.16, 0.20] | 0.471 | 0.652 | 0.600 | False |  |
| gpu_semis | disp_b200 | 20 | 63 | 14 | 0.235 | 0.145 | [-0.19, 0.29] | 0.151 | 0.388 | 0.440 | False |  |
| gpu_semis | avail_h100 | 1 | 82 | 27 | -0.006 | -0.147 | [-0.41, 0.12] | 0.290 | 0.507 | 0.134 | False |  |
| gpu_semis | avail_h100 | 5 | 78 | 26 | -0.020 | -0.155 | [-0.31, -0.00] | 0.064 | 0.264 | 0.014 | False |  |
| gpu_semis | avail_h100 | 20 | 63 | 18 | -0.009 | -0.044 | [-0.15, 0.05] | 0.147 | 0.388 | 0.560 | False |  |
| gpu_semis | avail_b200 | 1 | 82 | 22 | -0.006 | -0.139 | [-0.41, 0.14] | 0.319 | 0.507 | 0.146 | False |  |
| gpu_semis | avail_b200 | 5 | 78 | 21 | -0.020 | -0.153 | [-0.30, -0.00] | 0.062 | 0.264 | 0.014 | False |  |
| gpu_semis | avail_b200 | 20 | 63 | 15 | -0.012 | -0.065 | [-0.18, 0.05] | 0.068 | 0.264 | 0.520 | False |  |
| power_capacity | level_h100 | 1 | 82 | 39 | -0.092 | -0.061 | [-0.22, 0.05] | 0.422 | 0.624 | 0.634 | False |  |
| power_capacity | level_h100 | 5 | 78 | 37 | 0.406 | 0.110 | [-0.05, 0.26] | 0.144 | 0.388 | 0.257 | False |  |
| power_capacity | level_h100 | 20 | 63 | 27 | 0.757 | 0.186 | [-0.01, 0.36] | 0.001 | 0.014 | 0.120 | False |  |
| power_capacity | level_b200 | 1 | 82 | 28 | -0.327 | -0.221 | [-0.37, -0.07] | 0.014 | 0.125 | 0.061 | False |  |
| power_capacity | level_b200 | 5 | 78 | 28 | -0.084 | -0.023 | [-0.17, 0.10] | 0.669 | 0.861 | 0.771 | False |  |
| power_capacity | level_b200 | 20 | 63 | 25 | 0.309 | 0.085 | [-0.10, 0.36] | 0.487 | 0.658 | 0.520 | False |  |
| power_capacity | disp_h100 | 1 | 82 | 58 | 0.082 | 0.104 | [-0.16, 0.38] | 0.461 | 0.652 | 0.305 | False |  |
| power_capacity | disp_h100 | 5 | 78 | 56 | -0.069 | -0.034 | [-0.23, 0.14] | 0.688 | 0.864 | 0.657 | False |  |
| power_capacity | disp_h100 | 20 | 63 | 49 | -0.313 | -0.136 | [-0.29, 0.10] | 0.040 | 0.237 | 0.080 | False |  |
| power_capacity | disp_b200 | 1 | 82 | 18 | 0.066 | 0.097 | [-0.17, 0.27] | 0.316 | 0.507 | 0.451 | False |  |
| power_capacity | disp_b200 | 5 | 78 | 18 | 0.026 | 0.016 | [-0.14, 0.14] | 0.796 | 0.914 | 0.914 | False |  |
| power_capacity | disp_b200 | 20 | 63 | 14 | -0.229 | -0.137 | [-0.43, 0.11] | 0.306 | 0.507 | 0.320 | False |  |
| power_capacity | avail_h100 | 1 | 82 | 27 | -0.000 | -0.006 | [-0.22, 0.22] | 0.959 | 0.976 | 0.963 | False |  |
| power_capacity | avail_h100 | 5 | 78 | 26 | -0.017 | -0.093 | [-0.24, 0.08] | 0.216 | 0.465 | 0.157 | False |  |
| power_capacity | avail_h100 | 20 | 63 | 18 | -0.012 | -0.060 | [-0.21, 0.19] | 0.380 | 0.586 | 0.280 | False |  |
| power_capacity | avail_b200 | 1 | 82 | 22 | -0.000 | -0.004 | [-0.22, 0.22] | 0.976 | 0.976 | 0.988 | False |  |
| power_capacity | avail_b200 | 5 | 78 | 21 | -0.017 | -0.093 | [-0.25, 0.09] | 0.224 | 0.465 | 0.143 | False |  |
| power_capacity | avail_b200 | 20 | 63 | 15 | -0.015 | -0.077 | [-0.22, 0.20] | 0.302 | 0.507 | 0.320 | False |  |

## Diagnostic: cross-correlogram (descriptive, not a test)

corr(signal at session t, basket excess return of session t+k). k < 0: returns realized before the signal was known; k = 0 is the predictive test.

| k | level_b200 | level_h100 |
|---|---|---|
| -5 | 0.05 [-0.10, 0.21] | -0.08 [-0.25, 0.15] |
| -4 | 0.01 [-0.08, 0.11] | -0.23 [-0.39, -0.01] |
| -3 | -0.11 [-0.25, 0.06] | -0.05 [-0.28, 0.18] |
| -2 | -0.20 [-0.36, -0.02] | -0.15 [-0.31, 0.03] |
| -1 | -0.04 [-0.37, 0.23] | -0.19 [-0.33, 0.02] |
| 0 | -0.29 [-0.44, -0.13] | -0.04 [-0.29, 0.13] |
| 1 | -0.09 [-0.28, 0.13] | 0.00 [-0.25, 0.22] |
| 2 | 0.11 [-0.02, 0.25] | 0.14 [-0.01, 0.35] |
| 3 | 0.02 [-0.17, 0.23] | 0.11 [-0.13, 0.27] |
| 4 | -0.05 [-0.28, 0.13] | 0.20 [-0.19, 0.41] |
| 5 | 0.01 [-0.11, 0.14] | 0.03 [-0.24, 0.20] |

