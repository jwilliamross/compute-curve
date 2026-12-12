# Claim 4 evaluation: does our GPU rental index lead compute-linked equities?

Generated 2026-12-12T12:28:51.833219+00:00. Pre-registration: `docs/claim4_plan.md`. Tests and evaluations declared for claim 4: 114; variant entries project-wide: 66.

Bars: Alpaca market data API, SIP feed, adjusted for splits and dividends. Bars are not stored in the repository (D29); manifest `reports/claim4/data_manifest.json`, SHA-256 `3ffe7659b2529af1...`. Index: fixed-panel history series built from gpurentalprices.com data (CC BY 4.0, "GPU rental price data by gpurentalprices.com").

This report shows aggregate statistics only. Outcome: category-balanced basket of 21 compute-linked stocks minus XLK, from the open after the signal to the close h sessions later.

## Verdict

- **No signal passed the validation gate. The paper strategy stays in shadow mode.**
- Family P (primary lead-lag): 0 of 18 tests pass after Holm and the permutation check.
- Family E (event study): 0 of 6 pass; events per GPU and horizon range from 2 to 10 (minimum for inference: 10).
- Family W (walk-forward): 0 of 18 pass; at most 60 out-of-sample forecasts (minimum: 120).
- Family S (bucket baskets, secondary): 1 of 54 pass at a false discovery rate of 10%.

## Sample and power

| horizon (sessions) | windows | first | last | MDE |rho|, alpha 0.05 | MDE |rho|, Holm first step |
|---|---|---|---|---|---|
| 1 | 80 | 2026-08-20 | 2026-12-11 | 0.31 | 0.41 |
| 5 | 76 | 2026-08-20 | 2026-12-07 | 0.32 | 0.42 |
| 20 | 61 | 2026-08-20 | 2026-11-13 | 0.35 | 0.46 |

MDE: smallest correlation detectable with 80% power (Fisher z). Windows overlap for h > 1, so the effective sample is smaller still. Realistic predictive correlations for daily returns are 0.1 or less; detecting 0.1 after Holm needs about 1,463 sessions.

## Family P: lead-lag, basket minus benchmark (primary)

Slope: excess return in % for a signal change of 0.01. rho: Pearson correlation with a 95% block-bootstrap interval. p HAC: Newey-West t-test; p Holm: adjusted over the 18 tests; p perm: circular-shift permutation.

| signal | h | n | non-zero | slope | rho | rho 95% CI | p HAC | p adj | p perm | passes | note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 80 | 38 | -0.058 | -0.039 | [-0.27, 0.13] | 0.705 | 1.000 | 0.688 | False |  |
| level_h100 | 5 | 76 | 36 | 0.413 | 0.107 | [-0.11, 0.26] | 0.154 | 1.000 | 0.412 | False |  |
| level_h100 | 20 | 61 | 27 | 0.220 | 0.049 | [-0.21, 0.23] | 0.461 | 1.000 | 0.696 | False |  |
| level_b200 | 1 | 80 | 28 | -0.408 | -0.286 | [-0.44, -0.13] | 0.006 | 0.104 | 0.013 | False |  |
| level_b200 | 5 | 76 | 28 | -0.371 | -0.099 | [-0.21, 0.02] | 0.077 | 1.000 | 0.368 | False |  |
| level_b200 | 20 | 61 | 25 | -0.472 | -0.118 | [-0.29, 0.19] | 0.353 | 1.000 | 0.435 | False |  |
| disp_h100 | 1 | 80 | 57 | 0.024 | 0.031 | [-0.18, 0.28] | 0.812 | 1.000 | 0.825 | False |  |
| disp_h100 | 5 | 76 | 56 | -0.162 | -0.076 | [-0.29, 0.09] | 0.340 | 1.000 | 0.250 | False |  |
| disp_h100 | 20 | 61 | 48 | -0.377 | -0.148 | [-0.31, 0.06] | 0.016 | 0.268 | 0.043 | False |  |
| disp_b200 | 1 | 80 | 18 | 0.109 | 0.167 | [-0.13, 0.37] | 0.122 | 1.000 | 0.138 | False |  |
| disp_b200 | 5 | 76 | 18 | 0.119 | 0.069 | [-0.10, 0.19] | 0.226 | 1.000 | 0.529 | False |  |
| disp_b200 | 20 | 61 | 14 | 0.118 | 0.064 | [-0.27, 0.26] | 0.594 | 1.000 | 0.565 | False |  |
| avail_h100 | 1 | 80 | 27 | -0.003 | -0.042 | [-0.28, 0.21] | 0.760 | 1.000 | 0.725 | False |  |
| avail_h100 | 5 | 76 | 25 | -0.020 | -0.104 | [-0.25, 0.07] | 0.181 | 1.000 | 0.088 | False |  |
| avail_h100 | 20 | 61 | 18 | -0.013 | -0.060 | [-0.17, 0.07] | 0.081 | 1.000 | 0.348 | False |  |
| avail_b200 | 1 | 80 | 22 | -0.003 | -0.043 | [-0.28, 0.21] | 0.755 | 1.000 | 0.725 | False |  |
| avail_b200 | 5 | 76 | 20 | -0.020 | -0.107 | [-0.25, 0.07] | 0.171 | 1.000 | 0.088 | False |  |
| avail_b200 | 20 | 61 | 15 | -0.017 | -0.080 | [-0.18, 0.08] | 0.040 | 0.647 | 0.304 | False |  |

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
| level_h100 | 1 | 60 | -0.117 | -0.110 | 0.685 | 0.782 | 0.533 | 1.000 | False | 60 out-of-sample forecasts < 120 required |
| level_h100 | 5 | 52 | -0.008 | -0.026 | 0.183 | 0.383 | 0.769 | 1.000 | False | 52 out-of-sample forecasts < 120 required |
| level_h100 | 20 | 22 | 0.039 | -0.608 | n/a | n/a | 0.818 | n/a | False | 22 out-of-sample forecasts < 120 required |
| level_b200 | 1 | 60 | -0.068 | -0.062 | 0.029 | 0.021 | 0.583 | 0.524 | False | 60 out-of-sample forecasts < 120 required |
| level_b200 | 5 | 52 | 0.027 | 0.010 | 0.143 | 0.068 | 0.769 | 1.000 | False | 52 out-of-sample forecasts < 120 required |
| level_b200 | 20 | 22 | 0.300 | -0.171 | n/a | n/a | 0.864 | n/a | False | 22 out-of-sample forecasts < 120 required |
| disp_h100 | 1 | 60 | -0.040 | -0.034 | 0.811 | 0.966 | 0.533 | 1.000 | False | 60 out-of-sample forecasts < 120 required |
| disp_h100 | 5 | 52 | 0.003 | -0.014 | 0.252 | 0.734 | 0.692 | 1.000 | False | 52 out-of-sample forecasts < 120 required |
| disp_h100 | 20 | 22 | 0.431 | 0.048 | n/a | n/a | 0.864 | n/a | False | 22 out-of-sample forecasts < 120 required |
| disp_b200 | 1 | 60 | -0.044 | -0.038 | 0.289 | 0.301 | 0.567 | 1.000 | False | 60 out-of-sample forecasts < 120 required |
| disp_b200 | 5 | 52 | 0.012 | -0.005 | 0.195 | 0.378 | 0.731 | 1.000 | False | 52 out-of-sample forecasts < 120 required |
| disp_b200 | 20 | 22 | 0.312 | -0.152 | n/a | n/a | 0.864 | n/a | False | 22 out-of-sample forecasts < 120 required |
| avail_h100 | 1 | 60 | -0.645 | -0.635 | 0.403 | 0.479 | 0.533 | 1.000 | False | 60 out-of-sample forecasts < 120 required |
| avail_h100 | 5 | 52 | -13.294 | -13.542 | 0.526 | 0.623 | 0.692 | 1.000 | False | 52 out-of-sample forecasts < 120 required |
| avail_h100 | 20 | 22 | -37.461 | -63.383 | n/a | n/a | 0.636 | n/a | False | 22 out-of-sample forecasts < 120 required |
| avail_b200 | 1 | 60 | -0.096 | -0.090 | 0.791 | 0.850 | 0.533 | 1.000 | False | 60 out-of-sample forecasts < 120 required |
| avail_b200 | 5 | 52 | 0.030 | 0.013 | 0.138 | 0.075 | 0.712 | 1.000 | False | 52 out-of-sample forecasts < 120 required |
| avail_b200 | 20 | 22 | 0.267 | -0.228 | n/a | n/a | 0.909 | n/a | False | 22 out-of-sample forecasts < 120 required |

## Gate G3: long-short strategy on the walk-forward forecasts, net of costs

Trades only when the forecast exceeds the round-trip cost. Mean net return per window in %, by cost multiple. Costs are assumptions (docs/claim4_plan.md section 7): 15 bps per side for stocks, 3 bps for XLK, 1 bp fees on sells, borrow 5.0% a year on short stocks and 0.5% on the short benchmark.

| signal | h | windows | trades | Sharpe | 95% CI | passes | 0x | 0.5x | 1x | 2x | 4x |
|---|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 60 | 10 | -1.844 | [-5.33, 2.00] | False | -0.047 | -0.080 | -0.113 | -0.179 | -0.312 |
| level_h100 | 5 | 52 | 45 | 1.502 | [-1.37, 6.58] | False | 1.812 | 1.605 | 1.397 | 0.982 | 0.153 |
| level_h100 | 20 | 22 | 22 | 2.489 | n/a | False | 5.186 | 4.805 | 4.425 | 3.664 | 2.143 |
| level_b200 | 1 | 60 | 10 | 2.797 | [-1.66, 6.13] | False | 0.197 | 0.164 | 0.131 | 0.065 | -0.068 |
| level_b200 | 5 | 52 | 46 | 1.735 | [-1.26, 7.15] | False | 2.050 | 1.838 | 1.626 | 1.202 | 0.355 |
| level_b200 | 20 | 22 | 22 | 3.434 | n/a | False | 6.067 | 5.679 | 5.291 | 4.514 | 2.960 |
| disp_h100 | 1 | 60 | 3 | -3.489 | [-5.95, 0.00] | False | -0.156 | -0.166 | -0.176 | -0.196 | -0.236 |
| disp_h100 | 5 | 52 | 45 | 1.282 | [-1.65, 6.06] | False | 1.633 | 1.428 | 1.222 | 0.811 | -0.012 |
| disp_h100 | 20 | 22 | 22 | 3.434 | n/a | False | 6.067 | 5.679 | 5.291 | 4.514 | 2.960 |
| disp_b200 | 1 | 60 | 10 | -1.559 | [-4.77, 2.40] | False | -0.033 | -0.066 | -0.099 | -0.165 | -0.297 |
| disp_b200 | 5 | 52 | 45 | 1.677 | [-1.28, 6.99] | False | 1.987 | 1.780 | 1.572 | 1.158 | 0.328 |
| disp_b200 | 20 | 22 | 22 | 3.434 | n/a | False | 6.067 | 5.679 | 5.291 | 4.514 | 2.960 |
| avail_h100 | 1 | 60 | 11 | -1.197 | [-4.00, 1.89] | False | -0.023 | -0.059 | -0.096 | -0.168 | -0.313 |
| avail_h100 | 5 | 52 | 46 | 1.017 | [-1.51, 4.77] | False | 1.398 | 1.187 | 0.977 | 0.557 | -0.284 |
| avail_h100 | 20 | 22 | 21 | 0.836 | n/a | False | 2.486 | 2.155 | 1.825 | 1.165 | -0.156 |
| avail_b200 | 1 | 60 | 10 | -1.466 | [-4.35, 1.61] | False | -0.050 | -0.083 | -0.116 | -0.182 | -0.313 |
| avail_b200 | 5 | 52 | 46 | 1.476 | [-1.36, 6.36] | False | 1.819 | 1.608 | 1.397 | 0.975 | 0.131 |
| avail_b200 | 20 | 22 | 21 | 3.574 | n/a | False | 6.128 | 5.757 | 5.387 | 4.645 | 3.162 |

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
| neocloud | level_h100 | 1 | 80 | 38 | -0.077 | -0.032 | [-0.30, 0.19] | 0.792 | 0.910 | 0.750 | False |  |
| neocloud | level_h100 | 5 | 76 | 36 | 0.499 | 0.083 | [-0.17, 0.23] | 0.321 | 0.516 | 0.500 | False |  |
| neocloud | level_h100 | 20 | 61 | 27 | -0.019 | -0.003 | [-0.27, 0.17] | 0.972 | 0.976 | 1.000 | False |  |
| neocloud | level_b200 | 1 | 80 | 28 | -0.723 | -0.308 | [-0.43, -0.17] | 0.001 | 0.017 | 0.013 | True |  |
| neocloud | level_b200 | 5 | 76 | 28 | -0.902 | -0.154 | [-0.25, -0.04] | 0.005 | 0.083 | 0.221 | False |  |
| neocloud | level_b200 | 20 | 61 | 25 | -1.126 | -0.179 | [-0.33, 0.10] | 0.168 | 0.431 | 0.261 | False |  |
| neocloud | disp_h100 | 1 | 80 | 57 | 0.023 | 0.018 | [-0.17, 0.25] | 0.887 | 0.954 | 0.875 | False |  |
| neocloud | disp_h100 | 5 | 76 | 56 | -0.360 | -0.108 | [-0.32, 0.05] | 0.147 | 0.420 | 0.191 | False |  |
| neocloud | disp_h100 | 20 | 61 | 48 | -0.544 | -0.136 | [-0.27, 0.03] | 0.022 | 0.172 | 0.043 | False |  |
| neocloud | disp_b200 | 1 | 80 | 18 | 0.193 | 0.178 | [-0.11, 0.38] | 0.060 | 0.294 | 0.113 | False |  |
| neocloud | disp_b200 | 5 | 76 | 18 | 0.268 | 0.100 | [-0.07, 0.22] | 0.054 | 0.293 | 0.426 | False |  |
| neocloud | disp_b200 | 20 | 61 | 14 | 0.348 | 0.121 | [-0.19, 0.29] | 0.262 | 0.512 | 0.304 | False |  |
| neocloud | avail_h100 | 1 | 80 | 27 | -0.002 | -0.018 | [-0.28, 0.25] | 0.901 | 0.954 | 0.875 | False |  |
| neocloud | avail_h100 | 5 | 76 | 25 | -0.025 | -0.085 | [-0.22, 0.08] | 0.265 | 0.512 | 0.103 | False |  |
| neocloud | avail_h100 | 20 | 61 | 18 | -0.019 | -0.054 | [-0.17, 0.04] | 0.016 | 0.146 | 0.478 | False |  |
| neocloud | avail_b200 | 1 | 80 | 22 | -0.003 | -0.025 | [-0.28, 0.25] | 0.865 | 0.954 | 0.825 | False |  |
| neocloud | avail_b200 | 5 | 76 | 20 | -0.027 | -0.090 | [-0.23, 0.08] | 0.235 | 0.494 | 0.088 | False |  |
| neocloud | avail_b200 | 20 | 61 | 15 | -0.024 | -0.072 | [-0.14, 0.07] | 0.006 | 0.083 | 0.435 | False |  |
| gpu_semis | level_h100 | 1 | 80 | 38 | -0.012 | -0.014 | [-0.24, 0.13] | 0.878 | 0.954 | 0.925 | False |  |
| gpu_semis | level_h100 | 5 | 76 | 36 | 0.333 | 0.129 | [-0.09, 0.29] | 0.082 | 0.330 | 0.309 | False |  |
| gpu_semis | level_h100 | 20 | 61 | 27 | -0.079 | -0.020 | [-0.23, 0.26] | 0.769 | 0.910 | 0.913 | False |  |
| gpu_semis | level_b200 | 1 | 80 | 28 | -0.178 | -0.207 | [-0.45, 0.00] | 0.140 | 0.420 | 0.062 | False |  |
| gpu_semis | level_b200 | 5 | 76 | 28 | -0.119 | -0.047 | [-0.19, 0.15] | 0.512 | 0.709 | 0.735 | False |  |
| gpu_semis | level_b200 | 20 | 61 | 25 | -0.600 | -0.170 | [-0.33, 0.17] | 0.238 | 0.494 | 0.478 | False |  |
| gpu_semis | disp_h100 | 1 | 80 | 57 | -0.017 | -0.035 | [-0.22, 0.21] | 0.764 | 0.910 | 0.750 | False |  |
| gpu_semis | disp_h100 | 5 | 76 | 56 | -0.058 | -0.040 | [-0.26, 0.13] | 0.654 | 0.841 | 0.529 | False |  |
| gpu_semis | disp_h100 | 20 | 61 | 48 | -0.269 | -0.120 | [-0.27, 0.08] | 0.031 | 0.211 | 0.043 | False |  |
| gpu_semis | disp_b200 | 1 | 80 | 18 | 0.069 | 0.175 | [-0.13, 0.43] | 0.205 | 0.494 | 0.125 | False |  |
| gpu_semis | disp_b200 | 5 | 76 | 18 | 0.063 | 0.055 | [-0.16, 0.20] | 0.494 | 0.702 | 0.647 | False |  |
| gpu_semis | disp_b200 | 20 | 61 | 14 | 0.234 | 0.146 | [-0.19, 0.29] | 0.156 | 0.422 | 0.348 | False |  |
| gpu_semis | avail_h100 | 1 | 80 | 27 | -0.006 | -0.148 | [-0.41, 0.13] | 0.290 | 0.516 | 0.138 | False |  |
| gpu_semis | avail_h100 | 5 | 76 | 25 | -0.017 | -0.133 | [-0.28, 0.02] | 0.092 | 0.330 | 0.059 | False |  |
| gpu_semis | avail_h100 | 20 | 61 | 18 | -0.009 | -0.044 | [-0.15, 0.07] | 0.148 | 0.420 | 0.609 | False |  |
| gpu_semis | avail_b200 | 1 | 80 | 22 | -0.006 | -0.140 | [-0.40, 0.15] | 0.319 | 0.516 | 0.175 | False |  |
| gpu_semis | avail_b200 | 5 | 76 | 20 | -0.017 | -0.131 | [-0.28, 0.02] | 0.090 | 0.330 | 0.059 | False |  |
| gpu_semis | avail_b200 | 20 | 61 | 15 | -0.012 | -0.066 | [-0.18, 0.08] | 0.070 | 0.314 | 0.435 | False |  |
| power_capacity | level_h100 | 1 | 80 | 38 | -0.083 | -0.055 | [-0.19, 0.05] | 0.457 | 0.686 | 0.625 | False |  |
| power_capacity | level_h100 | 5 | 76 | 36 | 0.406 | 0.110 | [-0.05, 0.26] | 0.142 | 0.420 | 0.338 | False |  |
| power_capacity | level_h100 | 20 | 61 | 27 | 0.757 | 0.186 | [-0.02, 0.36] | 0.001 | 0.017 | 0.130 | False |  |
| power_capacity | level_b200 | 1 | 80 | 28 | -0.322 | -0.219 | [-0.37, -0.07] | 0.016 | 0.146 | 0.050 | False |  |
| power_capacity | level_b200 | 5 | 76 | 28 | -0.092 | -0.026 | [-0.18, 0.09] | 0.641 | 0.841 | 0.750 | False |  |
| power_capacity | level_b200 | 20 | 61 | 25 | 0.311 | 0.085 | [-0.09, 0.35] | 0.480 | 0.700 | 0.565 | False |  |
| power_capacity | disp_h100 | 1 | 80 | 57 | 0.066 | 0.081 | [-0.17, 0.34] | 0.567 | 0.766 | 0.450 | False |  |
| power_capacity | disp_h100 | 5 | 76 | 56 | -0.069 | -0.034 | [-0.25, 0.14] | 0.688 | 0.865 | 0.588 | False |  |
| power_capacity | disp_h100 | 20 | 61 | 48 | -0.318 | -0.137 | [-0.29, 0.10] | 0.049 | 0.293 | 0.043 | False |  |
| power_capacity | disp_b200 | 1 | 80 | 18 | 0.066 | 0.097 | [-0.17, 0.26] | 0.325 | 0.516 | 0.450 | False |  |
| power_capacity | disp_b200 | 5 | 76 | 18 | 0.027 | 0.016 | [-0.13, 0.14] | 0.788 | 0.910 | 0.853 | False |  |
| power_capacity | disp_b200 | 20 | 61 | 14 | -0.229 | -0.137 | [-0.42, 0.12] | 0.306 | 0.516 | 0.435 | False |  |
| power_capacity | avail_h100 | 1 | 80 | 27 | -0.000 | -0.006 | [-0.21, 0.21] | 0.959 | 0.976 | 0.963 | False |  |
| power_capacity | avail_h100 | 5 | 76 | 25 | -0.017 | -0.097 | [-0.25, 0.10] | 0.212 | 0.494 | 0.074 | False |  |
| power_capacity | avail_h100 | 20 | 61 | 18 | -0.012 | -0.060 | [-0.21, 0.22] | 0.380 | 0.587 | 0.261 | False |  |
| power_capacity | avail_b200 | 1 | 80 | 22 | -0.000 | -0.004 | [-0.21, 0.22] | 0.976 | 0.976 | 1.000 | False |  |
| power_capacity | avail_b200 | 5 | 76 | 20 | -0.017 | -0.097 | [-0.25, 0.10] | 0.221 | 0.494 | 0.088 | False |  |
| power_capacity | avail_b200 | 20 | 61 | 15 | -0.015 | -0.077 | [-0.23, 0.22] | 0.303 | 0.516 | 0.261 | False |  |

## Diagnostic: cross-correlogram (descriptive, not a test)

corr(signal at session t, basket excess return of session t+k). k < 0: returns realized before the signal was known; k = 0 is the predictive test.

| k | level_b200 | level_h100 |
|---|---|---|
| -5 | 0.05 [-0.10, 0.22] | -0.08 [-0.25, 0.16] |
| -4 | 0.02 [-0.08, 0.12] | -0.23 [-0.39, -0.03] |
| -3 | -0.11 [-0.25, 0.07] | -0.06 [-0.29, 0.18] |
| -2 | -0.20 [-0.36, -0.01] | -0.15 [-0.32, 0.03] |
| -1 | -0.04 [-0.35, 0.24] | -0.18 [-0.33, 0.03] |
| 0 | -0.29 [-0.44, -0.13] | -0.04 [-0.27, 0.13] |
| 1 | -0.08 [-0.28, 0.13] | 0.01 [-0.24, 0.25] |
| 2 | 0.11 [-0.02, 0.26] | 0.13 [-0.03, 0.33] |
| 3 | 0.03 [-0.17, 0.24] | 0.11 [-0.12, 0.29] |
| 4 | -0.04 [-0.26, 0.12] | 0.20 [-0.17, 0.41] |
| 5 | 0.00 [-0.12, 0.14] | 0.03 [-0.25, 0.20] |

