# Claim 4 evaluation: does our GPU rental index lead compute-linked equities?

Generated 2026-12-26T03:20:52.628892+00:00. Pre-registration: `docs/claim4_plan.md`. Tests and evaluations declared for claim 4: 114; variant entries project-wide: 66.

Bars: Alpaca market data API, SIP feed, adjusted for splits and dividends. Bars are not stored in the repository (D29); manifest `reports/claim4/data_manifest.json`, SHA-256 `8d1ba1055376dc8f...`. Index: fixed-panel history series built from gpurentalprices.com data (CC BY 4.0, "GPU rental price data by gpurentalprices.com").

This report shows aggregate statistics only. Outcome: category-balanced basket of 21 compute-linked stocks minus XLK, from the open after the signal to the close h sessions later.

## Verdict

- **No signal passed the validation gate. The paper strategy stays in shadow mode.**
- Family P (primary lead-lag): 0 of 18 tests pass after Holm and the permutation check.
- Family E (event study): 0 of 6 pass; events per GPU and horizon range from 2 to 11 (minimum for inference: 10).
- Family W (walk-forward): 0 of 18 pass; at most 69 out-of-sample forecasts (minimum: 120).
- Family S (bucket baskets, secondary): 2 of 54 pass at a false discovery rate of 10%.

## Sample and power

| horizon (sessions) | windows | first | last | MDE |rho|, alpha 0.05 | MDE |rho|, Holm first step |
|---|---|---|---|---|---|
| 1 | 89 | 2026-08-20 | 2026-12-24 | 0.29 | 0.39 |
| 5 | 85 | 2026-08-20 | 2026-12-18 | 0.30 | 0.40 |
| 20 | 70 | 2026-08-20 | 2026-11-27 | 0.33 | 0.44 |

MDE: smallest correlation detectable with 80% power (Fisher z). Windows overlap for h > 1, so the effective sample is smaller still. Realistic predictive correlations for daily returns are 0.1 or less; detecting 0.1 after Holm needs about 1,463 sessions.

## Family P: lead-lag, basket minus benchmark (primary)

Slope: excess return in % for a signal change of 0.01. rho: Pearson correlation with a 95% block-bootstrap interval. p HAC: Newey-West t-test; p Holm: adjusted over the 18 tests; p perm: circular-shift permutation.

| signal | h | n | non-zero | slope | rho | rho 95% CI | p HAC | p adj | p perm | passes | note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 89 | 44 | -0.002 | -0.001 | [-0.22, 0.17] | 0.989 | 1.000 | 0.989 | False |  |
| level_h100 | 5 | 85 | 42 | 0.311 | 0.077 | [-0.14, 0.23] | 0.307 | 1.000 | 0.545 | False |  |
| level_h100 | 20 | 70 | 32 | 0.499 | 0.103 | [-0.18, 0.22] | 0.024 | 0.389 | 0.062 | False |  |
| level_b200 | 1 | 89 | 28 | -0.421 | -0.282 | [-0.42, -0.15] | 0.004 | 0.069 | 0.011 | False |  |
| level_b200 | 5 | 85 | 28 | -0.423 | -0.107 | [-0.21, 0.01] | 0.041 | 0.613 | 0.455 | False |  |
| level_b200 | 20 | 70 | 26 | -0.489 | -0.102 | [-0.26, 0.13] | 0.278 | 1.000 | 0.438 | False |  |
| disp_h100 | 1 | 89 | 61 | 0.037 | 0.050 | [-0.17, 0.29] | 0.674 | 1.000 | 0.562 | False |  |
| disp_h100 | 5 | 85 | 58 | -0.110 | -0.052 | [-0.24, 0.10] | 0.507 | 1.000 | 0.455 | False |  |
| disp_h100 | 20 | 70 | 54 | -0.415 | -0.137 | [-0.25, 0.04] | 0.007 | 0.112 | 0.031 | False |  |
| disp_b200 | 1 | 89 | 19 | 0.121 | 0.181 | [-0.07, 0.37] | 0.057 | 0.769 | 0.124 | False |  |
| disp_b200 | 5 | 85 | 18 | 0.125 | 0.069 | [-0.09, 0.17] | 0.185 | 1.000 | 0.597 | False |  |
| disp_b200 | 20 | 70 | 15 | 0.092 | 0.041 | [-0.22, 0.24] | 0.674 | 1.000 | 0.750 | False |  |
| avail_h100 | 1 | 89 | 30 | -0.004 | -0.060 | [-0.27, 0.17] | 0.639 | 1.000 | 0.562 | False |  |
| avail_h100 | 5 | 85 | 29 | -0.022 | -0.121 | [-0.24, 0.01] | 0.073 | 0.807 | 0.117 | False |  |
| avail_h100 | 20 | 70 | 23 | -0.022 | -0.088 | [-0.24, 0.03] | 0.108 | 1.000 | 0.219 | False |  |
| avail_b200 | 1 | 89 | 25 | -0.004 | -0.060 | [-0.28, 0.17] | 0.636 | 1.000 | 0.539 | False |  |
| avail_b200 | 5 | 85 | 24 | -0.023 | -0.123 | [-0.25, 0.01] | 0.067 | 0.807 | 0.117 | False |  |
| avail_b200 | 20 | 70 | 18 | -0.024 | -0.098 | [-0.22, 0.02] | 0.055 | 0.769 | 0.125 | False |  |

## Family E: event study on index moves of 2% or more

| GPU | h | events | mean signed CAR % | 95% CI % | p sign-flip | p Holm | passes | note |
|---|---|---|---|---|---|---|---|---|
| H100 | 1 | 11 | -0.363 | [-2.02, 1.20] | 0.675 | 1.000 | False |  |
| H100 | 5 | 6 | 3.194 | n/a | 0.188 | 0.938 | False | insufficient events (6 < 10); descriptive only |
| H100 | 20 | 2 | 1.964 | n/a | 0.500 | 1.000 | False | insufficient events (2 < 10); descriptive only |
| B200 | 1 | 7 | -2.376 | n/a | 0.016 | 0.094 | False | insufficient events (7 < 10); descriptive only |
| B200 | 5 | 6 | -2.523 | n/a | 0.312 | 1.000 | False | insufficient events (6 < 10); descriptive only |
| B200 | 20 | 3 | -4.257 | n/a | 1.000 | 1.000 | False | insufficient events (3 < 10); descriptive only |

## Family W: walk-forward forecasts against naive baselines

Baselines: B0 zero excess return; B1 expanding mean. R2 OS: out-of-sample R-squared of the model relative to each baseline. CW p: Clark-West one-sided p-value; Holm over the 18 models uses the larger of the two.

| signal | h | OOS | R2 OS vs B0 | R2 OS vs B1 | CW p B0 | CW p B1 | hit rate | p Holm | passes | note |
|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 69 | -0.120 | -0.103 | 0.773 | 0.811 | 0.493 | 1.000 | False | 69 out-of-sample forecasts < 120 required |
| level_h100 | 5 | 61 | -0.048 | -0.029 | 0.271 | 0.448 | 0.705 | 1.000 | False | 61 out-of-sample forecasts < 120 required |
| level_h100 | 20 | 31 | -0.886 | -0.307 | n/a | n/a | 0.677 | n/a | False | 31 out-of-sample forecasts < 120 required |
| level_b200 | 1 | 69 | -0.065 | -0.049 | 0.033 | 0.018 | 0.522 | 0.598 | False | 69 out-of-sample forecasts < 120 required |
| level_b200 | 5 | 61 | -0.006 | 0.012 | 0.212 | 0.050 | 0.705 | 1.000 | False | 61 out-of-sample forecasts < 120 required |
| level_b200 | 20 | 31 | -0.520 | -0.053 | n/a | n/a | 0.710 | n/a | False | 31 out-of-sample forecasts < 120 required |
| disp_h100 | 1 | 69 | -0.047 | -0.031 | 0.871 | 0.955 | 0.478 | 1.000 | False | 69 out-of-sample forecasts < 120 required |
| disp_h100 | 5 | 61 | -0.035 | -0.017 | 0.354 | 0.795 | 0.639 | 1.000 | False | 61 out-of-sample forecasts < 120 required |
| disp_h100 | 20 | 31 | -0.404 | 0.027 | n/a | n/a | 0.710 | n/a | False | 31 out-of-sample forecasts < 120 required |
| disp_b200 | 1 | 69 | -0.040 | -0.025 | 0.283 | 0.234 | 0.536 | 1.000 | False | 69 out-of-sample forecasts < 120 required |
| disp_b200 | 5 | 61 | -0.022 | -0.004 | 0.278 | 0.368 | 0.672 | 1.000 | False | 61 out-of-sample forecasts < 120 required |
| disp_b200 | 20 | 31 | -0.530 | -0.060 | n/a | n/a | 0.710 | n/a | False | 31 out-of-sample forecasts < 120 required |
| avail_h100 | 1 | 69 | -0.586 | -0.563 | 0.449 | 0.472 | 0.493 | 1.000 | False | 69 out-of-sample forecasts < 120 required |
| avail_h100 | 5 | 61 | -12.031 | -11.796 | 0.542 | 0.616 | 0.623 | 1.000 | False | 61 out-of-sample forecasts < 120 required |
| avail_h100 | 20 | 31 | -28.314 | -19.321 | n/a | n/a | 0.548 | n/a | False | 31 out-of-sample forecasts < 120 required |
| avail_b200 | 1 | 69 | -0.095 | -0.079 | 0.832 | 0.841 | 0.507 | 1.000 | False | 69 out-of-sample forecasts < 120 required |
| avail_b200 | 5 | 61 | -0.000 | 0.018 | 0.191 | 0.039 | 0.639 | 1.000 | False | 61 out-of-sample forecasts < 120 required |
| avail_b200 | 20 | 31 | -0.526 | -0.058 | n/a | n/a | 0.742 | n/a | False | 31 out-of-sample forecasts < 120 required |

## Gate G3: long-short strategy on the walk-forward forecasts, net of costs

Trades only when the forecast exceeds the round-trip cost. Mean net return per window in %, by cost multiple. Costs are assumptions (docs/claim4_plan.md section 7): 15 bps per side for stocks, 3 bps for XLK, 1 bp fees on sells, borrow 5.0% a year on short stocks and 0.5% on the short benchmark.

| signal | h | windows | trades | Sharpe | 95% CI | passes | 0x | 0.5x | 1x | 2x | 4x |
|---|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 69 | 11 | -2.260 | [-5.44, 1.09] | False | -0.073 | -0.105 | -0.137 | -0.200 | -0.326 |
| level_h100 | 5 | 61 | 54 | 0.833 | [-1.91, 4.69] | False | 1.194 | 0.982 | 0.770 | 0.346 | -0.503 |
| level_h100 | 20 | 31 | 31 | 0.822 | n/a | False | 2.532 | 2.149 | 1.766 | 1.001 | -0.529 |
| level_b200 | 1 | 69 | 10 | 2.600 | [-1.27, 5.67] | False | 0.171 | 0.143 | 0.114 | 0.056 | -0.059 |
| level_b200 | 5 | 61 | 55 | 1.034 | [-1.79, 5.14] | False | 1.397 | 1.181 | 0.965 | 0.533 | -0.331 |
| level_b200 | 20 | 31 | 31 | 1.142 | n/a | False | 3.157 | 2.769 | 2.381 | 1.604 | 0.050 |
| disp_h100 | 1 | 69 | 5 | -2.728 | [-5.49, 1.40] | False | -0.122 | -0.137 | -0.151 | -0.180 | -0.238 |
| disp_h100 | 5 | 61 | 54 | 0.658 | [-2.20, 4.39] | False | 1.042 | 0.831 | 0.620 | 0.199 | -0.644 |
| disp_h100 | 20 | 31 | 31 | 1.142 | n/a | False | 3.157 | 2.769 | 2.381 | 1.604 | 0.050 |
| disp_b200 | 1 | 69 | 11 | -0.980 | [-3.98, 2.94] | False | 0.003 | -0.028 | -0.060 | -0.123 | -0.249 |
| disp_b200 | 5 | 61 | 54 | 0.985 | [-1.81, 5.05] | False | 1.343 | 1.131 | 0.919 | 0.495 | -0.354 |
| disp_b200 | 20 | 31 | 31 | 1.142 | n/a | False | 3.157 | 2.769 | 2.381 | 1.604 | 0.050 |
| avail_h100 | 1 | 69 | 11 | -1.120 | [-3.81, 1.97] | False | -0.020 | -0.052 | -0.083 | -0.146 | -0.272 |
| avail_h100 | 5 | 61 | 53 | 0.512 | [-1.96, 3.69] | False | 0.896 | 0.689 | 0.483 | 0.069 | -0.758 |
| avail_h100 | 20 | 31 | 30 | -0.035 | n/a | False | 0.616 | 0.268 | -0.079 | -0.773 | -2.161 |
| avail_b200 | 1 | 69 | 10 | -1.370 | [-4.18, 1.77] | False | -0.044 | -0.072 | -0.101 | -0.158 | -0.273 |
| avail_b200 | 5 | 61 | 53 | 0.901 | [-1.78, 4.75] | False | 1.256 | 1.048 | 0.841 | 0.426 | -0.404 |
| avail_b200 | 20 | 31 | 30 | 1.180 | n/a | False | 3.200 | 2.825 | 2.449 | 1.697 | 0.193 |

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
| neocloud | level_h100 | 1 | 89 | 44 | 0.089 | 0.038 | [-0.25, 0.26] | 0.735 | 0.810 | 0.674 | False |  |
| neocloud | level_h100 | 5 | 85 | 42 | 0.318 | 0.051 | [-0.22, 0.22] | 0.567 | 0.710 | 0.688 | False |  |
| neocloud | level_h100 | 20 | 70 | 32 | 0.432 | 0.057 | [-0.25, 0.17] | 0.300 | 0.463 | 0.250 | False |  |
| neocloud | level_b200 | 1 | 89 | 28 | -0.743 | -0.296 | [-0.41, -0.18] | 0.000 | 0.010 | 0.011 | True |  |
| neocloud | level_b200 | 5 | 85 | 28 | -0.963 | -0.156 | [-0.25, -0.05] | 0.002 | 0.041 | 0.247 | False |  |
| neocloud | level_b200 | 20 | 70 | 26 | -1.152 | -0.154 | [-0.30, 0.07] | 0.088 | 0.328 | 0.312 | False |  |
| neocloud | disp_h100 | 1 | 89 | 61 | 0.029 | 0.023 | [-0.18, 0.26] | 0.846 | 0.879 | 0.753 | False |  |
| neocloud | disp_h100 | 5 | 85 | 58 | -0.261 | -0.079 | [-0.27, 0.08] | 0.287 | 0.463 | 0.286 | False |  |
| neocloud | disp_h100 | 20 | 70 | 54 | -0.612 | -0.129 | [-0.23, 0.01] | 0.008 | 0.105 | 0.031 | False |  |
| neocloud | disp_b200 | 1 | 89 | 19 | 0.233 | 0.209 | [-0.03, 0.39] | 0.014 | 0.122 | 0.101 | False |  |
| neocloud | disp_b200 | 5 | 85 | 18 | 0.274 | 0.097 | [-0.07, 0.20] | 0.044 | 0.257 | 0.416 | False |  |
| neocloud | disp_b200 | 20 | 70 | 15 | 0.308 | 0.088 | [-0.16, 0.27] | 0.296 | 0.463 | 0.375 | False |  |
| neocloud | avail_h100 | 1 | 89 | 30 | -0.005 | -0.041 | [-0.28, 0.21] | 0.759 | 0.815 | 0.730 | False |  |
| neocloud | avail_h100 | 5 | 85 | 29 | -0.028 | -0.097 | [-0.21, 0.03] | 0.131 | 0.371 | 0.208 | False |  |
| neocloud | avail_h100 | 20 | 70 | 23 | -0.031 | -0.080 | [-0.22, 0.01] | 0.097 | 0.328 | 0.219 | False |  |
| neocloud | avail_b200 | 1 | 89 | 25 | -0.005 | -0.047 | [-0.28, 0.21] | 0.726 | 0.810 | 0.674 | False |  |
| neocloud | avail_b200 | 5 | 85 | 24 | -0.029 | -0.102 | [-0.22, 0.03] | 0.112 | 0.337 | 0.182 | False |  |
| neocloud | avail_b200 | 20 | 70 | 18 | -0.034 | -0.089 | [-0.19, -0.00] | 0.048 | 0.257 | 0.250 | False |  |
| gpu_semis | level_h100 | 1 | 89 | 44 | -0.023 | -0.027 | [-0.20, 0.11] | 0.734 | 0.810 | 0.730 | False |  |
| gpu_semis | level_h100 | 5 | 85 | 42 | 0.327 | 0.112 | [-0.07, 0.25] | 0.088 | 0.328 | 0.442 | False |  |
| gpu_semis | level_h100 | 20 | 70 | 32 | 0.315 | 0.072 | [-0.20, 0.21] | 0.232 | 0.448 | 0.094 | False |  |
| gpu_semis | level_b200 | 1 | 89 | 28 | -0.189 | -0.208 | [-0.43, -0.02] | 0.111 | 0.337 | 0.056 | False |  |
| gpu_semis | level_b200 | 5 | 85 | 28 | -0.196 | -0.068 | [-0.18, 0.10] | 0.252 | 0.463 | 0.662 | False |  |
| gpu_semis | level_b200 | 20 | 70 | 26 | -0.594 | -0.137 | [-0.30, 0.12] | 0.164 | 0.421 | 0.438 | False |  |
| gpu_semis | disp_h100 | 1 | 89 | 61 | -0.002 | -0.005 | [-0.18, 0.20] | 0.964 | 0.964 | 0.989 | False |  |
| gpu_semis | disp_h100 | 5 | 85 | 58 | -0.079 | -0.051 | [-0.26, 0.14] | 0.579 | 0.710 | 0.429 | False |  |
| gpu_semis | disp_h100 | 20 | 70 | 54 | -0.298 | -0.109 | [-0.21, 0.05] | 0.016 | 0.122 | 0.031 | False |  |
| gpu_semis | disp_b200 | 1 | 89 | 19 | 0.065 | 0.159 | [-0.11, 0.40] | 0.202 | 0.437 | 0.191 | False |  |
| gpu_semis | disp_b200 | 5 | 85 | 18 | 0.072 | 0.054 | [-0.15, 0.18] | 0.404 | 0.590 | 0.714 | False |  |
| gpu_semis | disp_b200 | 20 | 70 | 15 | 0.205 | 0.102 | [-0.14, 0.28] | 0.204 | 0.437 | 0.438 | False |  |
| gpu_semis | avail_h100 | 1 | 89 | 30 | -0.004 | -0.085 | [-0.34, 0.19] | 0.533 | 0.710 | 0.348 | False |  |
| gpu_semis | avail_h100 | 5 | 85 | 29 | -0.024 | -0.180 | [-0.34, -0.01] | 0.061 | 0.275 | 0.013 | False |  |
| gpu_semis | avail_h100 | 20 | 70 | 23 | -0.015 | -0.068 | [-0.22, 0.02] | 0.173 | 0.424 | 0.250 | False |  |
| gpu_semis | avail_b200 | 1 | 89 | 25 | -0.003 | -0.079 | [-0.34, 0.20] | 0.568 | 0.710 | 0.382 | False |  |
| gpu_semis | avail_b200 | 5 | 85 | 24 | -0.024 | -0.179 | [-0.34, -0.01] | 0.060 | 0.275 | 0.013 | False |  |
| gpu_semis | avail_b200 | 20 | 70 | 18 | -0.017 | -0.079 | [-0.21, 0.01] | 0.097 | 0.328 | 0.188 | False |  |
| power_capacity | level_h100 | 1 | 89 | 44 | -0.071 | -0.051 | [-0.18, 0.05] | 0.439 | 0.624 | 0.618 | False |  |
| power_capacity | level_h100 | 5 | 85 | 42 | 0.287 | 0.077 | [-0.11, 0.22] | 0.300 | 0.463 | 0.494 | False |  |
| power_capacity | level_h100 | 20 | 70 | 32 | 0.751 | 0.192 | [0.02, 0.32] | 0.000 | 0.002 | 0.031 | True |  |
| power_capacity | level_b200 | 1 | 89 | 28 | -0.330 | -0.216 | [-0.36, -0.08] | 0.013 | 0.122 | 0.056 | False |  |
| power_capacity | level_b200 | 5 | 85 | 28 | -0.109 | -0.030 | [-0.19, 0.08] | 0.576 | 0.710 | 0.818 | False |  |
| power_capacity | level_b200 | 20 | 70 | 26 | 0.280 | 0.072 | [-0.11, 0.31] | 0.528 | 0.710 | 0.531 | False |  |
| power_capacity | disp_h100 | 1 | 89 | 61 | 0.085 | 0.112 | [-0.14, 0.36] | 0.382 | 0.573 | 0.292 | False |  |
| power_capacity | disp_h100 | 5 | 85 | 58 | 0.011 | 0.006 | [-0.19, 0.18] | 0.948 | 0.964 | 0.987 | False |  |
| power_capacity | disp_h100 | 20 | 70 | 54 | -0.335 | -0.137 | [-0.28, 0.07] | 0.028 | 0.191 | 0.031 | False |  |
| power_capacity | disp_b200 | 1 | 89 | 19 | 0.065 | 0.095 | [-0.14, 0.25] | 0.293 | 0.463 | 0.348 | False |  |
| power_capacity | disp_b200 | 5 | 85 | 18 | 0.029 | 0.017 | [-0.12, 0.14] | 0.770 | 0.815 | 0.935 | False |  |
| power_capacity | disp_b200 | 20 | 70 | 15 | -0.238 | -0.132 | [-0.39, 0.09] | 0.289 | 0.463 | 0.375 | False |  |
| power_capacity | avail_h100 | 1 | 89 | 30 | -0.004 | -0.056 | [-0.28, 0.16] | 0.639 | 0.767 | 0.596 | False |  |
| power_capacity | avail_h100 | 5 | 85 | 29 | -0.015 | -0.086 | [-0.22, 0.08] | 0.215 | 0.437 | 0.247 | False |  |
| power_capacity | avail_h100 | 20 | 70 | 23 | -0.019 | -0.094 | [-0.27, 0.12] | 0.201 | 0.437 | 0.125 | False |  |
| power_capacity | avail_b200 | 1 | 89 | 25 | -0.004 | -0.054 | [-0.28, 0.16] | 0.658 | 0.773 | 0.573 | False |  |
| power_capacity | avail_b200 | 5 | 85 | 24 | -0.015 | -0.086 | [-0.23, 0.08] | 0.219 | 0.437 | 0.260 | False |  |
| power_capacity | avail_b200 | 20 | 70 | 18 | -0.021 | -0.105 | [-0.27, 0.12] | 0.162 | 0.421 | 0.125 | False |  |

## Diagnostic: cross-correlogram (descriptive, not a test)

corr(signal at session t, basket excess return of session t+k). k < 0: returns realized before the signal was known; k = 0 is the predictive test.

| k | level_b200 | level_h100 |
|---|---|---|
| -5 | 0.04 [-0.10, 0.20] | 0.01 [-0.20, 0.23] |
| -4 | 0.01 [-0.08, 0.10] | -0.19 [-0.36, 0.00] |
| -3 | -0.11 [-0.25, 0.05] | -0.12 [-0.31, 0.11] |
| -2 | -0.20 [-0.35, -0.03] | -0.08 [-0.27, 0.10] |
| -1 | -0.05 [-0.35, 0.23] | -0.04 [-0.29, 0.20] |
| 0 | -0.28 [-0.42, -0.15] | -0.00 [-0.22, 0.17] |
| 1 | -0.09 [-0.28, 0.10] | -0.00 [-0.24, 0.20] |
| 2 | 0.10 [-0.04, 0.24] | 0.12 [-0.03, 0.30] |
| 3 | 0.01 [-0.17, 0.22] | 0.11 [-0.10, 0.28] |
| 4 | -0.05 [-0.28, 0.12] | 0.17 [-0.21, 0.39] |
| 5 | -0.00 [-0.11, 0.13] | 0.05 [-0.20, 0.23] |

