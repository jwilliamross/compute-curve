# Claim 4 evaluation: does our GPU rental index lead compute-linked equities?

Generated 2026-12-17T03:31:17.757992+00:00. Pre-registration: `docs/claim4_plan.md`. Tests and evaluations declared for claim 4: 114; variant entries project-wide: 66.

Bars: Alpaca market data API, SIP feed, adjusted for splits and dividends. Bars are not stored in the repository (D29); manifest `reports/claim4/data_manifest.json`, SHA-256 `594b99420649917e...`. Index: fixed-panel history series built from gpurentalprices.com data (CC BY 4.0, "GPU rental price data by gpurentalprices.com").

This report shows aggregate statistics only. Outcome: category-balanced basket of 21 compute-linked stocks minus XLK, from the open after the signal to the close h sessions later.

## Verdict

- **No signal passed the validation gate. The paper strategy stays in shadow mode.**
- Family P (primary lead-lag): 0 of 18 tests pass after Holm and the permutation check.
- Family E (event study): 0 of 6 pass; events per GPU and horizon range from 2 to 10 (minimum for inference: 10).
- Family W (walk-forward): 0 of 18 pass; at most 63 out-of-sample forecasts (minimum: 120).
- Family S (bucket baskets, secondary): 1 of 54 pass at a false discovery rate of 10%.

## Sample and power

| horizon (sessions) | windows | first | last | MDE |rho|, alpha 0.05 | MDE |rho|, Holm first step |
|---|---|---|---|---|---|
| 1 | 83 | 2026-08-20 | 2026-12-16 | 0.30 | 0.40 |
| 5 | 79 | 2026-08-20 | 2026-12-10 | 0.31 | 0.41 |
| 20 | 64 | 2026-08-20 | 2026-11-18 | 0.34 | 0.45 |

MDE: smallest correlation detectable with 80% power (Fisher z). Windows overlap for h > 1, so the effective sample is smaller still. Realistic predictive correlations for daily returns are 0.1 or less; detecting 0.1 after Holm needs about 1,463 sessions.

## Family P: lead-lag, basket minus benchmark (primary)

Slope: excess return in % for a signal change of 0.01. rho: Pearson correlation with a 95% block-bootstrap interval. p HAC: Newey-West t-test; p Holm: adjusted over the 18 tests; p perm: circular-shift permutation.

| signal | h | n | non-zero | slope | rho | rho 95% CI | p HAC | p adj | p perm | passes | note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 83 | 40 | -0.072 | -0.049 | [-0.30, 0.13] | 0.640 | 1.000 | 0.699 | False |  |
| level_h100 | 5 | 79 | 37 | 0.415 | 0.107 | [-0.11, 0.25] | 0.150 | 1.000 | 0.268 | False |  |
| level_h100 | 20 | 64 | 27 | 0.218 | 0.048 | [-0.20, 0.23] | 0.461 | 1.000 | 0.538 | False |  |
| level_b200 | 1 | 83 | 28 | -0.416 | -0.288 | [-0.43, -0.13] | 0.005 | 0.082 | 0.012 | False |  |
| level_b200 | 5 | 79 | 28 | -0.377 | -0.100 | [-0.21, 0.01] | 0.069 | 1.000 | 0.296 | False |  |
| level_b200 | 20 | 64 | 25 | -0.502 | -0.124 | [-0.29, 0.18] | 0.305 | 1.000 | 0.346 | False |  |
| disp_h100 | 1 | 83 | 58 | 0.045 | 0.058 | [-0.16, 0.31] | 0.656 | 1.000 | 0.602 | False |  |
| disp_h100 | 5 | 79 | 56 | -0.162 | -0.075 | [-0.28, 0.08] | 0.341 | 1.000 | 0.352 | False |  |
| disp_h100 | 20 | 64 | 49 | -0.390 | -0.153 | [-0.32, 0.06] | 0.010 | 0.172 | 0.038 | False |  |
| disp_b200 | 1 | 83 | 18 | 0.110 | 0.166 | [-0.13, 0.37] | 0.113 | 1.000 | 0.157 | False |  |
| disp_b200 | 5 | 79 | 18 | 0.120 | 0.069 | [-0.10, 0.18] | 0.220 | 1.000 | 0.577 | False |  |
| disp_b200 | 20 | 64 | 14 | 0.118 | 0.064 | [-0.27, 0.26] | 0.588 | 1.000 | 0.500 | False |  |
| avail_h100 | 1 | 83 | 27 | -0.003 | -0.041 | [-0.27, 0.21] | 0.761 | 1.000 | 0.675 | False |  |
| avail_h100 | 5 | 79 | 26 | -0.020 | -0.109 | [-0.25, 0.04] | 0.150 | 1.000 | 0.070 | False |  |
| avail_h100 | 20 | 64 | 18 | -0.013 | -0.059 | [-0.17, 0.06] | 0.074 | 1.000 | 0.346 | False |  |
| avail_b200 | 1 | 83 | 22 | -0.003 | -0.042 | [-0.27, 0.22] | 0.755 | 1.000 | 0.651 | False |  |
| avail_b200 | 5 | 79 | 21 | -0.021 | -0.111 | [-0.25, 0.04] | 0.141 | 1.000 | 0.070 | False |  |
| avail_b200 | 20 | 64 | 15 | -0.017 | -0.079 | [-0.17, 0.07] | 0.036 | 0.571 | 0.346 | False |  |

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
| level_h100 | 1 | 63 | -0.119 | -0.106 | 0.717 | 0.774 | 0.508 | 1.000 | False | 63 out-of-sample forecasts < 120 required |
| level_h100 | 5 | 55 | -0.010 | -0.025 | 0.181 | 0.382 | 0.745 | 1.000 | False | 55 out-of-sample forecasts < 120 required |
| level_h100 | 20 | 25 | -0.016 | -0.531 | n/a | n/a | 0.840 | n/a | False | 25 out-of-sample forecasts < 120 required |
| level_b200 | 1 | 63 | -0.069 | -0.056 | 0.031 | 0.019 | 0.556 | 0.564 | False | 63 out-of-sample forecasts < 120 required |
| level_b200 | 5 | 55 | 0.025 | 0.010 | 0.142 | 0.067 | 0.745 | 1.000 | False | 55 out-of-sample forecasts < 120 required |
| level_b200 | 20 | 25 | 0.246 | -0.135 | n/a | n/a | 0.880 | n/a | False | 25 out-of-sample forecasts < 120 required |
| disp_h100 | 1 | 63 | -0.043 | -0.031 | 0.840 | 0.953 | 0.508 | 1.000 | False | 63 out-of-sample forecasts < 120 required |
| disp_h100 | 5 | 55 | 0.001 | -0.014 | 0.251 | 0.735 | 0.673 | 1.000 | False | 55 out-of-sample forecasts < 120 required |
| disp_h100 | 20 | 25 | 0.370 | 0.051 | n/a | n/a | 0.880 | n/a | False | 25 out-of-sample forecasts < 120 required |
| disp_b200 | 1 | 63 | -0.048 | -0.036 | 0.315 | 0.297 | 0.540 | 1.000 | False | 63 out-of-sample forecasts < 120 required |
| disp_b200 | 5 | 55 | 0.010 | -0.005 | 0.193 | 0.377 | 0.709 | 1.000 | False | 55 out-of-sample forecasts < 120 required |
| disp_b200 | 20 | 25 | 0.247 | -0.135 | n/a | n/a | 0.880 | n/a | False | 25 out-of-sample forecasts < 120 required |
| avail_h100 | 1 | 63 | -0.636 | -0.616 | 0.434 | 0.479 | 0.508 | 1.000 | False | 63 out-of-sample forecasts < 120 required |
| avail_h100 | 5 | 55 | -13.171 | -13.386 | 0.525 | 0.622 | 0.673 | 1.000 | False | 55 out-of-sample forecasts < 120 required |
| avail_h100 | 20 | 25 | -36.505 | -55.507 | n/a | n/a | 0.680 | n/a | False | 25 out-of-sample forecasts < 120 required |
| avail_b200 | 1 | 63 | -0.100 | -0.087 | 0.822 | 0.850 | 0.508 | 1.000 | False | 63 out-of-sample forecasts < 120 required |
| avail_b200 | 5 | 55 | 0.029 | 0.014 | 0.135 | 0.068 | 0.691 | 1.000 | False | 55 out-of-sample forecasts < 120 required |
| avail_b200 | 20 | 25 | 0.204 | -0.199 | n/a | n/a | 0.920 | n/a | False | 25 out-of-sample forecasts < 120 required |

## Gate G3: long-short strategy on the walk-forward forecasts, net of costs

Trades only when the forecast exceeds the round-trip cost. Mean net return per window in %, by cost multiple. Costs are assumptions (docs/claim4_plan.md section 7): 15 bps per side for stocks, 3 bps for XLK, 1 bp fees on sells, borrow 5.0% a year on short stocks and 0.5% on the short benchmark.

| signal | h | windows | trades | Sharpe | 95% CI | passes | 0x | 0.5x | 1x | 2x | 4x |
|---|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 63 | 10 | -1.800 | [-5.22, 2.06] | False | -0.045 | -0.077 | -0.108 | -0.171 | -0.297 |
| level_h100 | 5 | 55 | 48 | 1.439 | [-1.47, 6.29] | False | 1.728 | 1.519 | 1.310 | 0.892 | 0.055 |
| level_h100 | 20 | 25 | 25 | 2.488 | n/a | False | 4.947 | 4.566 | 4.185 | 3.422 | 1.897 |
| level_b200 | 1 | 63 | 10 | 2.728 | [-1.38, 5.91] | False | 0.188 | 0.156 | 0.125 | 0.062 | -0.065 |
| level_b200 | 5 | 55 | 49 | 1.664 | [-1.32, 6.82] | False | 1.953 | 1.740 | 1.527 | 1.100 | 0.246 |
| level_b200 | 20 | 25 | 25 | 3.351 | n/a | False | 5.724 | 5.335 | 4.947 | 4.170 | 2.616 |
| disp_h100 | 1 | 63 | 3 | -3.402 | [-5.77, 0.00] | False | -0.149 | -0.158 | -0.168 | -0.187 | -0.225 |
| disp_h100 | 5 | 55 | 48 | 1.228 | [-1.74, 6.02] | False | 1.559 | 1.352 | 1.144 | 0.729 | -0.101 |
| disp_h100 | 20 | 25 | 25 | 3.351 | n/a | False | 5.724 | 5.335 | 4.947 | 4.170 | 2.616 |
| disp_b200 | 1 | 63 | 10 | -1.521 | [-4.57, 2.28] | False | -0.032 | -0.063 | -0.094 | -0.157 | -0.283 |
| disp_b200 | 5 | 55 | 48 | 1.608 | [-1.39, 6.68] | False | 1.894 | 1.685 | 1.475 | 1.057 | 0.221 |
| disp_b200 | 20 | 25 | 25 | 3.351 | n/a | False | 5.724 | 5.335 | 4.947 | 4.170 | 2.616 |
| avail_h100 | 1 | 63 | 11 | -1.169 | [-3.97, 1.95] | False | -0.022 | -0.057 | -0.091 | -0.160 | -0.298 |
| avail_h100 | 5 | 55 | 49 | 0.971 | [-1.68, 4.63] | False | 1.336 | 1.125 | 0.913 | 0.489 | -0.358 |
| avail_h100 | 20 | 25 | 24 | 0.926 | n/a | False | 2.571 | 2.234 | 1.897 | 1.223 | -0.126 |
| avail_b200 | 1 | 63 | 10 | -1.431 | [-4.26, 1.70] | False | -0.048 | -0.079 | -0.110 | -0.173 | -0.298 |
| avail_b200 | 5 | 55 | 49 | 1.414 | [-1.44, 6.03] | False | 1.735 | 1.523 | 1.310 | 0.885 | 0.034 |
| avail_b200 | 20 | 25 | 24 | 3.476 | n/a | False | 5.777 | 5.404 | 5.031 | 4.285 | 2.794 |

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
| neocloud | level_h100 | 1 | 83 | 40 | -0.105 | -0.043 | [-0.33, 0.18] | 0.727 | 0.878 | 0.735 | False |  |
| neocloud | level_h100 | 5 | 79 | 37 | 0.500 | 0.083 | [-0.18, 0.24] | 0.319 | 0.507 | 0.394 | False |  |
| neocloud | level_h100 | 20 | 64 | 27 | -0.022 | -0.003 | [-0.27, 0.17] | 0.968 | 0.976 | 0.962 | False |  |
| neocloud | level_b200 | 1 | 83 | 28 | -0.736 | -0.310 | [-0.42, -0.17] | 0.000 | 0.013 | 0.012 | True |  |
| neocloud | level_b200 | 5 | 79 | 28 | -0.899 | -0.153 | [-0.26, -0.04] | 0.005 | 0.084 | 0.127 | False |  |
| neocloud | level_b200 | 20 | 64 | 25 | -1.180 | -0.184 | [-0.33, 0.08] | 0.127 | 0.379 | 0.192 | False |  |
| neocloud | disp_h100 | 1 | 83 | 58 | 0.055 | 0.043 | [-0.16, 0.30] | 0.732 | 0.878 | 0.687 | False |  |
| neocloud | disp_h100 | 5 | 79 | 56 | -0.360 | -0.107 | [-0.31, 0.05] | 0.146 | 0.379 | 0.225 | False |  |
| neocloud | disp_h100 | 20 | 64 | 49 | -0.570 | -0.141 | [-0.28, 0.03] | 0.013 | 0.124 | 0.038 | False |  |
| neocloud | disp_b200 | 1 | 83 | 18 | 0.194 | 0.178 | [-0.12, 0.37] | 0.054 | 0.260 | 0.133 | False |  |
| neocloud | disp_b200 | 5 | 79 | 18 | 0.267 | 0.099 | [-0.06, 0.21] | 0.054 | 0.260 | 0.380 | False |  |
| neocloud | disp_b200 | 20 | 64 | 14 | 0.349 | 0.119 | [-0.20, 0.29] | 0.249 | 0.481 | 0.346 | False |  |
| neocloud | avail_h100 | 1 | 83 | 27 | -0.002 | -0.018 | [-0.27, 0.25] | 0.902 | 0.974 | 0.892 | False |  |
| neocloud | avail_h100 | 5 | 79 | 26 | -0.025 | -0.085 | [-0.22, 0.07] | 0.249 | 0.481 | 0.155 | False |  |
| neocloud | avail_h100 | 20 | 64 | 18 | -0.019 | -0.053 | [-0.17, 0.03] | 0.017 | 0.129 | 0.385 | False |  |
| neocloud | avail_b200 | 1 | 83 | 22 | -0.003 | -0.024 | [-0.27, 0.25] | 0.865 | 0.954 | 0.831 | False |  |
| neocloud | avail_b200 | 5 | 79 | 21 | -0.026 | -0.090 | [-0.23, 0.07] | 0.219 | 0.465 | 0.155 | False |  |
| neocloud | avail_b200 | 20 | 64 | 15 | -0.024 | -0.071 | [-0.15, 0.06] | 0.006 | 0.085 | 0.423 | False |  |
| gpu_semis | level_h100 | 1 | 83 | 40 | -0.017 | -0.019 | [-0.24, 0.13] | 0.832 | 0.936 | 0.904 | False |  |
| gpu_semis | level_h100 | 5 | 79 | 37 | 0.338 | 0.125 | [-0.09, 0.27] | 0.075 | 0.270 | 0.211 | False |  |
| gpu_semis | level_h100 | 20 | 64 | 27 | -0.080 | -0.020 | [-0.23, 0.22] | 0.762 | 0.894 | 0.846 | False |  |
| gpu_semis | level_b200 | 1 | 83 | 28 | -0.182 | -0.209 | [-0.45, -0.00] | 0.128 | 0.379 | 0.072 | False |  |
| gpu_semis | level_b200 | 5 | 79 | 28 | -0.149 | -0.057 | [-0.19, 0.12] | 0.377 | 0.568 | 0.592 | False |  |
| gpu_semis | level_b200 | 20 | 64 | 25 | -0.630 | -0.176 | [-0.33, 0.15] | 0.189 | 0.456 | 0.423 | False |  |
| gpu_semis | disp_h100 | 1 | 83 | 58 | -0.004 | -0.008 | [-0.20, 0.23] | 0.944 | 0.976 | 0.940 | False |  |
| gpu_semis | disp_h100 | 5 | 79 | 56 | -0.058 | -0.039 | [-0.27, 0.13] | 0.658 | 0.864 | 0.634 | False |  |
| gpu_semis | disp_h100 | 20 | 64 | 49 | -0.286 | -0.127 | [-0.29, 0.07] | 0.021 | 0.142 | 0.077 | False |  |
| gpu_semis | disp_b200 | 1 | 83 | 18 | 0.069 | 0.173 | [-0.13, 0.43] | 0.194 | 0.456 | 0.145 | False |  |
| gpu_semis | disp_b200 | 5 | 79 | 18 | 0.067 | 0.055 | [-0.15, 0.19] | 0.455 | 0.639 | 0.634 | False |  |
| gpu_semis | disp_b200 | 20 | 64 | 14 | 0.235 | 0.143 | [-0.18, 0.29] | 0.146 | 0.379 | 0.385 | False |  |
| gpu_semis | avail_h100 | 1 | 83 | 27 | -0.006 | -0.145 | [-0.40, 0.13] | 0.290 | 0.507 | 0.133 | False |  |
| gpu_semis | avail_h100 | 5 | 79 | 26 | -0.020 | -0.152 | [-0.30, -0.00] | 0.065 | 0.260 | 0.014 | False |  |
| gpu_semis | avail_h100 | 20 | 64 | 18 | -0.009 | -0.044 | [-0.15, 0.05] | 0.147 | 0.379 | 0.615 | False |  |
| gpu_semis | avail_b200 | 1 | 83 | 22 | -0.006 | -0.138 | [-0.39, 0.14] | 0.319 | 0.507 | 0.157 | False |  |
| gpu_semis | avail_b200 | 5 | 79 | 21 | -0.020 | -0.150 | [-0.30, -0.00] | 0.062 | 0.260 | 0.014 | False |  |
| gpu_semis | avail_b200 | 20 | 64 | 15 | -0.012 | -0.065 | [-0.18, 0.06] | 0.067 | 0.260 | 0.538 | False |  |
| power_capacity | level_h100 | 1 | 83 | 40 | -0.095 | -0.063 | [-0.23, 0.05] | 0.408 | 0.595 | 0.627 | False |  |
| power_capacity | level_h100 | 5 | 79 | 37 | 0.407 | 0.110 | [-0.05, 0.26] | 0.145 | 0.379 | 0.268 | False |  |
| power_capacity | level_h100 | 20 | 64 | 27 | 0.757 | 0.186 | [-0.00, 0.35] | 0.000 | 0.013 | 0.154 | False |  |
| power_capacity | level_b200 | 1 | 83 | 28 | -0.329 | -0.222 | [-0.37, -0.08] | 0.014 | 0.124 | 0.060 | False |  |
| power_capacity | level_b200 | 5 | 79 | 28 | -0.082 | -0.023 | [-0.18, 0.10] | 0.676 | 0.864 | 0.775 | False |  |
| power_capacity | level_b200 | 20 | 64 | 25 | 0.306 | 0.084 | [-0.11, 0.35] | 0.493 | 0.666 | 0.538 | False |  |
| power_capacity | disp_h100 | 1 | 83 | 58 | 0.082 | 0.104 | [-0.15, 0.37] | 0.461 | 0.639 | 0.313 | False |  |
| power_capacity | disp_h100 | 5 | 79 | 56 | -0.069 | -0.034 | [-0.24, 0.14] | 0.688 | 0.864 | 0.676 | False |  |
| power_capacity | disp_h100 | 20 | 64 | 49 | -0.313 | -0.136 | [-0.29, 0.09] | 0.039 | 0.235 | 0.077 | False |  |
| power_capacity | disp_b200 | 1 | 83 | 18 | 0.066 | 0.097 | [-0.17, 0.27] | 0.313 | 0.507 | 0.422 | False |  |
| power_capacity | disp_b200 | 5 | 79 | 18 | 0.026 | 0.016 | [-0.14, 0.14] | 0.798 | 0.917 | 0.915 | False |  |
| power_capacity | disp_b200 | 20 | 64 | 14 | -0.229 | -0.137 | [-0.42, 0.11] | 0.306 | 0.507 | 0.346 | False |  |
| power_capacity | avail_h100 | 1 | 83 | 27 | -0.000 | -0.006 | [-0.21, 0.22] | 0.959 | 0.976 | 0.988 | False |  |
| power_capacity | avail_h100 | 5 | 79 | 26 | -0.017 | -0.093 | [-0.24, 0.08] | 0.216 | 0.465 | 0.099 | False |  |
| power_capacity | avail_h100 | 20 | 64 | 18 | -0.012 | -0.060 | [-0.21, 0.19] | 0.379 | 0.568 | 0.269 | False |  |
| power_capacity | avail_b200 | 1 | 83 | 22 | -0.000 | -0.004 | [-0.21, 0.23] | 0.976 | 0.976 | 1.000 | False |  |
| power_capacity | avail_b200 | 5 | 79 | 21 | -0.017 | -0.093 | [-0.24, 0.09] | 0.224 | 0.465 | 0.141 | False |  |
| power_capacity | avail_b200 | 20 | 64 | 15 | -0.015 | -0.077 | [-0.23, 0.20] | 0.301 | 0.507 | 0.269 | False |  |

## Diagnostic: cross-correlogram (descriptive, not a test)

corr(signal at session t, basket excess return of session t+k). k < 0: returns realized before the signal was known; k = 0 is the predictive test.

| k | level_b200 | level_h100 |
|---|---|---|
| -5 | 0.04 [-0.11, 0.22] | -0.08 [-0.24, 0.15] |
| -4 | 0.01 [-0.08, 0.11] | -0.23 [-0.39, -0.02] |
| -3 | -0.11 [-0.25, 0.05] | -0.05 [-0.27, 0.19] |
| -2 | -0.20 [-0.36, -0.03] | -0.15 [-0.32, 0.02] |
| -1 | -0.04 [-0.37, 0.23] | -0.19 [-0.33, 0.00] |
| 0 | -0.29 [-0.43, -0.13] | -0.05 [-0.30, 0.13] |
| 1 | -0.09 [-0.28, 0.12] | 0.00 [-0.24, 0.22] |
| 2 | 0.11 [-0.04, 0.25] | 0.13 [-0.03, 0.32] |
| 3 | 0.02 [-0.17, 0.23] | 0.12 [-0.11, 0.28] |
| 4 | -0.05 [-0.28, 0.13] | 0.20 [-0.19, 0.40] |
| 5 | 0.00 [-0.11, 0.14] | 0.03 [-0.24, 0.20] |

