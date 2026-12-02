# Claim 4 evaluation: does our GPU rental index lead compute-linked equities?

Generated 2026-12-02T18:29:17.452064+00:00. Pre-registration: `docs/claim4_plan.md`. Tests and evaluations declared for claim 4: 114; variant entries project-wide: 66.

Bars: Alpaca market data API, SIP feed, adjusted for splits and dividends. Bars are not stored in the repository (D29); manifest `reports/claim4/data_manifest.json`, SHA-256 `f6de30c1b73c6f4a...`. Index: fixed-panel history series built from gpurentalprices.com data (CC BY 4.0, "GPU rental price data by gpurentalprices.com").

This report shows aggregate statistics only. Outcome: category-balanced basket of 21 compute-linked stocks minus XLK, from the open after the signal to the close h sessions later.

## Verdict

- **No signal passed the validation gate. The paper strategy stays in shadow mode.**
- Family P (primary lead-lag): 0 of 18 tests pass after Holm and the permutation check.
- Family E (event study): 0 of 6 pass; events per GPU and horizon range from 1 to 9 (minimum for inference: 10).
- Family W (walk-forward): 0 of 18 pass; at most 52 out-of-sample forecasts (minimum: 120).
- Family S (bucket baskets, secondary): 1 of 54 pass at a false discovery rate of 10%.

## Sample and power

| horizon (sessions) | windows | first | last | MDE |rho|, alpha 0.05 | MDE |rho|, Holm first step |
|---|---|---|---|---|---|
| 1 | 72 | 2026-08-20 | 2026-12-01 | 0.33 | 0.43 |
| 5 | 68 | 2026-08-20 | 2026-11-24 | 0.33 | 0.44 |
| 20 | 53 | 2026-08-20 | 2026-11-03 | 0.38 | 0.49 |

MDE: smallest correlation detectable with 80% power (Fisher z). Windows overlap for h > 1, so the effective sample is smaller still. Realistic predictive correlations for daily returns are 0.1 or less; detecting 0.1 after Holm needs about 1,463 sessions.

## Family P: lead-lag, basket minus benchmark (primary)

Slope: excess return in % for a signal change of 0.01. rho: Pearson correlation with a 95% block-bootstrap interval. p HAC: Newey-West t-test; p Holm: adjusted over the 18 tests; p perm: circular-shift permutation.

| signal | h | n | non-zero | slope | rho | rho 95% CI | p HAC | p adj | p perm | passes | note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 72 | 33 | -0.007 | -0.005 | [-0.28, 0.18] | 0.961 | 1.000 | 0.931 | False |  |
| level_h100 | 5 | 68 | 30 | 0.143 | 0.043 | [-0.17, 0.19] | 0.540 | 1.000 | 0.683 | False |  |
| level_h100 | 20 | 53 | 20 | n/a | -0.138 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| level_b200 | 1 | 72 | 26 | -0.404 | -0.296 | [-0.47, -0.13] | 0.010 | 0.185 | 0.014 | False |  |
| level_b200 | 5 | 68 | 26 | -0.329 | -0.103 | [-0.25, 0.05] | 0.158 | 1.000 | 0.367 | False |  |
| level_b200 | 20 | 53 | 23 | n/a | -0.249 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| disp_h100 | 1 | 72 | 54 | 0.045 | 0.052 | [-0.13, 0.26] | 0.621 | 1.000 | 0.611 | False |  |
| disp_h100 | 5 | 68 | 52 | -0.221 | -0.108 | [-0.36, 0.12] | 0.270 | 1.000 | 0.200 | False |  |
| disp_h100 | 20 | 53 | 44 | n/a | -0.072 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| disp_b200 | 1 | 72 | 15 | 0.147 | 0.232 | [-0.07, 0.42] | 0.012 | 0.204 | 0.097 | False |  |
| disp_b200 | 5 | 68 | 15 | 0.104 | 0.070 | [-0.17, 0.22] | 0.386 | 1.000 | 0.500 | False |  |
| disp_b200 | 20 | 53 | 11 | n/a | 0.201 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| avail_h100 | 1 | 72 | 21 | -0.004 | -0.048 | [-0.24, 0.19] | 0.700 | 1.000 | 0.611 | False |  |
| avail_h100 | 5 | 68 | 21 | -0.008 | -0.043 | [-0.19, 0.08] | 0.409 | 1.000 | 0.483 | False |  |
| avail_h100 | 20 | 53 | 15 | n/a | -0.019 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| avail_b200 | 1 | 72 | 16 | -0.003 | -0.043 | [-0.24, 0.20] | 0.735 | 1.000 | 0.625 | False |  |
| avail_b200 | 5 | 68 | 16 | -0.008 | -0.046 | [-0.19, 0.08] | 0.368 | 1.000 | 0.517 | False |  |
| avail_b200 | 20 | 53 | 13 | n/a | -0.027 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |

## Family E: event study on index moves of 2% or more

| GPU | h | events | mean signed CAR % | 95% CI % | p sign-flip | p Holm | passes | note |
|---|---|---|---|---|---|---|---|---|
| H100 | 1 | 9 | -0.426 | n/a | 0.672 | 1.000 | False | insufficient events (9 < 10); descriptive only |
| H100 | 5 | 5 | 2.801 | n/a | 0.375 | 1.000 | False | insufficient events (5 < 10); descriptive only |
| H100 | 20 | 1 | 2.018 | n/a | 1.000 | 1.000 | False | insufficient events (1 < 10); descriptive only |
| B200 | 1 | 5 | -2.780 | n/a | 0.062 | 0.375 | False | insufficient events (5 < 10); descriptive only |
| B200 | 5 | 5 | -4.061 | n/a | 0.062 | 0.375 | False | insufficient events (5 < 10); descriptive only |
| B200 | 20 | 2 | -7.052 | n/a | 1.000 | 1.000 | False | insufficient events (2 < 10); descriptive only |

## Family W: walk-forward forecasts against naive baselines

Baselines: B0 zero excess return; B1 expanding mean. R2 OS: out-of-sample R-squared of the model relative to each baseline. CW p: Clark-West one-sided p-value; Holm over the 18 models uses the larger of the two.

| signal | h | OOS | R2 OS vs B0 | R2 OS vs B1 | CW p B0 | CW p B1 | hit rate | p Holm | passes | note |
|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 52 | -0.142 | -0.137 | 0.682 | 0.785 | 0.519 | 1.000 | False | 52 out-of-sample forecasts < 120 required |
| level_h100 | 5 | 44 | 0.099 | -0.057 | 0.028 | 0.434 | 0.795 | 1.000 | False | 44 out-of-sample forecasts < 120 required |
| level_h100 | 20 | 14 | 0.836 | 0.031 | n/a | n/a | 1.000 | n/a | False | 14 out-of-sample forecasts < 120 required |
| level_b200 | 1 | 52 | -0.094 | -0.089 | 0.041 | 0.033 | 0.558 | 0.744 | False | 52 out-of-sample forecasts < 120 required |
| level_b200 | 5 | 44 | 0.158 | 0.012 | 0.002 | 0.097 | 0.795 | 1.000 | False | 44 out-of-sample forecasts < 120 required |
| level_b200 | 20 | 14 | 0.850 | 0.116 | n/a | n/a | 1.000 | n/a | False | 14 out-of-sample forecasts < 120 required |
| disp_h100 | 1 | 52 | -0.021 | -0.016 | 0.639 | 0.901 | 0.519 | 1.000 | False | 52 out-of-sample forecasts < 120 required |
| disp_h100 | 5 | 44 | 0.129 | -0.022 | 0.020 | 0.865 | 0.727 | 1.000 | False | 44 out-of-sample forecasts < 120 required |
| disp_h100 | 20 | 14 | 0.803 | -0.165 | n/a | n/a | 1.000 | n/a | False | 14 out-of-sample forecasts < 120 required |
| disp_b200 | 1 | 52 | -0.019 | -0.014 | 0.164 | 0.157 | 0.538 | 1.000 | False | 52 out-of-sample forecasts < 120 required |
| disp_b200 | 5 | 44 | 0.138 | -0.012 | 0.007 | 0.418 | 0.750 | 1.000 | False | 44 out-of-sample forecasts < 120 required |
| disp_b200 | 20 | 14 | 0.836 | 0.034 | n/a | n/a | 1.000 | n/a | False | 14 out-of-sample forecasts < 120 required |
| avail_h100 | 1 | 52 | -0.783 | -0.775 | 0.342 | 0.425 | 0.519 | 1.000 | False | 52 out-of-sample forecasts < 120 required |
| avail_h100 | 5 | 44 | -21.110 | -24.950 | 0.491 | 0.630 | 0.705 | 1.000 | False | 44 out-of-sample forecasts < 120 required |
| avail_h100 | 20 | 14 | -47.671 | -286.357 | n/a | n/a | 0.643 | n/a | False | 14 out-of-sample forecasts < 120 required |
| avail_b200 | 1 | 52 | -0.103 | -0.098 | 0.758 | 0.838 | 0.519 | 1.000 | False | 52 out-of-sample forecasts < 120 required |
| avail_b200 | 5 | 44 | 0.156 | 0.009 | 0.010 | 0.131 | 0.727 | 1.000 | False | 44 out-of-sample forecasts < 120 required |
| avail_b200 | 20 | 14 | 0.567 | -1.556 | n/a | n/a | 1.000 | n/a | False | 14 out-of-sample forecasts < 120 required |

## Gate G3: long-short strategy on the walk-forward forecasts, net of costs

Trades only when the forecast exceeds the round-trip cost. Mean net return per window in %, by cost multiple. Costs are assumptions (docs/claim4_plan.md section 7): 15 bps per side for stocks, 3 bps for XLK, 1 bp fees on sells, borrow 5.0% a year on short stocks and 0.5% on the short benchmark.

| signal | h | windows | trades | Sharpe | 95% CI | passes | 0x | 0.5x | 1x | 2x | 4x |
|---|---|---|---|---|---|---|---|---|---|---|---|
| level_h100 | 1 | 52 | 10 | -1.980 | [-5.73, 1.84] | False | -0.055 | -0.093 | -0.131 | -0.207 | -0.360 |
| level_h100 | 5 | 44 | 37 | 3.348 | [0.14, 7.86] | True | 2.780 | 2.578 | 2.377 | 1.974 | 1.168 |
| level_h100 | 20 | 14 | 14 | 7.350 | n/a | False | 8.260 | 7.871 | 7.483 | 6.706 | 5.152 |
| level_b200 | 1 | 52 | 8 | 2.389 | [-2.35, 6.10] | False | 0.175 | 0.144 | 0.114 | 0.052 | -0.071 |
| level_b200 | 5 | 44 | 38 | 3.712 | [0.41, 8.72] | True | 3.062 | 2.855 | 2.648 | 2.234 | 1.406 |
| level_b200 | 20 | 14 | 14 | 7.350 | n/a | False | 8.260 | 7.871 | 7.483 | 6.706 | 5.152 |
| disp_h100 | 1 | 52 | 1 | -2.201 | [-3.89, 0.00] | False | -0.050 | -0.053 | -0.057 | -0.065 | -0.080 |
| disp_h100 | 5 | 44 | 38 | 3.016 | [-0.19, 7.61] | False | 2.672 | 2.467 | 2.262 | 1.852 | 1.033 |
| disp_h100 | 20 | 14 | 14 | 7.350 | n/a | False | 8.260 | 7.871 | 7.483 | 6.706 | 5.152 |
| disp_b200 | 1 | 52 | 8 | -0.393 | [-4.10, 3.53] | False | 0.040 | 0.009 | -0.021 | -0.082 | -0.204 |
| disp_b200 | 5 | 44 | 37 | 3.611 | [0.31, 8.41] | True | 2.987 | 2.785 | 2.584 | 2.181 | 1.375 |
| disp_b200 | 20 | 14 | 14 | 7.350 | n/a | False | 8.260 | 7.871 | 7.483 | 6.706 | 5.152 |
| avail_h100 | 1 | 52 | 10 | -2.515 | [-4.70, 0.04] | False | -0.119 | -0.157 | -0.195 | -0.271 | -0.422 |
| avail_h100 | 5 | 44 | 38 | 2.442 | [-0.16, 5.62] | False | 2.290 | 2.085 | 1.881 | 1.471 | 0.651 |
| avail_h100 | 20 | 14 | 14 | 0.764 | n/a | False | 2.535 | 2.211 | 1.886 | 1.237 | -0.062 |
| avail_b200 | 1 | 52 | 9 | -2.857 | [-5.21, -0.41] | False | -0.150 | -0.184 | -0.218 | -0.286 | -0.423 |
| avail_b200 | 5 | 44 | 38 | 3.231 | [0.06, 7.48] | True | 2.789 | 2.583 | 2.377 | 1.965 | 1.141 |
| avail_b200 | 20 | 14 | 14 | 7.350 | n/a | False | 8.260 | 7.871 | 7.483 | 6.706 | 5.152 |

## Gate

| pair | G1 | G2 | G3 | G4 | validated |
|---|---|---|---|---|---|
| level_h100|h1 | False | False | False | False | False |
| level_h100|h5 | False | False | True | False | False |
| level_h100|h20 | False | False | False | False | False |
| level_b200|h1 | False | False | False | False | False |
| level_b200|h5 | False | False | True | False | False |
| level_b200|h20 | False | False | False | False | False |
| disp_h100|h1 | False | False | False | False | False |
| disp_h100|h5 | False | False | False | False | False |
| disp_h100|h20 | False | False | False | False | False |
| disp_b200|h1 | False | False | False | False | False |
| disp_b200|h5 | False | False | True | False | False |
| disp_b200|h20 | False | False | False | False | False |
| avail_h100|h1 | False | False | False | False | False |
| avail_h100|h5 | False | False | False | False | False |
| avail_h100|h20 | False | False | False | False | False |
| avail_b200|h1 | False | False | False | False | False |
| avail_b200|h5 | False | False | True | False | False |
| avail_b200|h20 | False | False | False | False | False |

## Family S: bucket baskets (secondary; cannot open the gate)

p adj: Benjamini-Hochberg over the 54 tests.

| target | signal | h | n | non-zero | slope | rho | rho 95% CI | p HAC | p adj | p perm | passes | note |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| neocloud | level_h100 | 1 | 72 | 33 | 0.057 | 0.025 | [-0.28, 0.25] | 0.821 | 1.000 | 0.889 | False |  |
| neocloud | level_h100 | 5 | 68 | 30 | 0.063 | 0.013 | [-0.22, 0.18] | 0.884 | 1.000 | 0.900 | False |  |
| neocloud | level_h100 | 20 | 53 | 20 | n/a | -0.186 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| neocloud | level_b200 | 1 | 72 | 26 | -0.677 | -0.303 | [-0.44, -0.17] | 0.001 | 0.039 | 0.042 | True |  |
| neocloud | level_b200 | 5 | 68 | 26 | -0.751 | -0.157 | [-0.29, 0.02] | 0.034 | 0.455 | 0.183 | False |  |
| neocloud | level_b200 | 20 | 53 | 23 | n/a | -0.275 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| neocloud | disp_h100 | 1 | 72 | 54 | 0.021 | 0.015 | [-0.15, 0.19] | 0.875 | 1.000 | 0.819 | False |  |
| neocloud | disp_h100 | 5 | 68 | 52 | -0.409 | -0.133 | [-0.38, 0.09] | 0.182 | 0.999 | 0.117 | False |  |
| neocloud | disp_h100 | 20 | 53 | 44 | n/a | -0.090 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| neocloud | disp_b200 | 1 | 72 | 15 | 0.246 | 0.237 | [-0.06, 0.42] | 0.002 | 0.043 | 0.083 | False |  |
| neocloud | disp_b200 | 5 | 68 | 15 | 0.268 | 0.120 | [-0.13, 0.26] | 0.087 | 0.779 | 0.200 | False |  |
| neocloud | disp_b200 | 20 | 53 | 11 | n/a | 0.225 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| neocloud | avail_h100 | 1 | 72 | 21 | -0.011 | -0.085 | [-0.29, 0.15] | 0.499 | 1.000 | 0.347 | False |  |
| neocloud | avail_h100 | 5 | 68 | 21 | -0.009 | -0.034 | [-0.17, 0.10] | 0.531 | 1.000 | 0.700 | False |  |
| neocloud | avail_h100 | 20 | 53 | 15 | n/a | -0.031 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| neocloud | avail_b200 | 1 | 72 | 16 | -0.010 | -0.082 | [-0.29, 0.15] | 0.521 | 1.000 | 0.403 | False |  |
| neocloud | avail_b200 | 5 | 68 | 16 | -0.010 | -0.037 | [-0.18, 0.09] | 0.469 | 1.000 | 0.633 | False |  |
| neocloud | avail_b200 | 20 | 53 | 13 | n/a | -0.040 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| gpu_semis | level_h100 | 1 | 72 | 33 | -0.024 | -0.030 | [-0.31, 0.14] | 0.776 | 1.000 | 0.792 | False |  |
| gpu_semis | level_h100 | 5 | 68 | 30 | 0.140 | 0.060 | [-0.19, 0.23] | 0.477 | 1.000 | 0.483 | False |  |
| gpu_semis | level_h100 | 20 | 53 | 20 | n/a | -0.142 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| gpu_semis | level_b200 | 1 | 72 | 26 | -0.177 | -0.217 | [-0.51, 0.02] | 0.185 | 0.999 | 0.125 | False |  |
| gpu_semis | level_b200 | 5 | 68 | 26 | -0.215 | -0.096 | [-0.26, 0.06] | 0.165 | 0.999 | 0.600 | False |  |
| gpu_semis | level_b200 | 20 | 53 | 23 | n/a | -0.274 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| gpu_semis | disp_h100 | 1 | 72 | 54 | 0.028 | 0.054 | [-0.17, 0.31] | 0.663 | 1.000 | 0.597 | False |  |
| gpu_semis | disp_h100 | 5 | 68 | 52 | -0.136 | -0.095 | [-0.33, 0.12] | 0.301 | 1.000 | 0.200 | False |  |
| gpu_semis | disp_h100 | 20 | 53 | 44 | n/a | -0.061 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| gpu_semis | disp_b200 | 1 | 72 | 15 | 0.091 | 0.240 | [-0.09, 0.52] | 0.101 | 0.779 | 0.097 | False |  |
| gpu_semis | disp_b200 | 5 | 68 | 15 | 0.071 | 0.068 | [-0.21, 0.25] | 0.473 | 1.000 | 0.550 | False |  |
| gpu_semis | disp_b200 | 20 | 53 | 11 | n/a | 0.235 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| gpu_semis | avail_h100 | 1 | 72 | 21 | -0.001 | -0.016 | [-0.23, 0.27] | 0.905 | 1.000 | 0.931 | False |  |
| gpu_semis | avail_h100 | 5 | 68 | 21 | -0.007 | -0.052 | [-0.17, 0.06] | 0.268 | 1.000 | 0.383 | False |  |
| gpu_semis | avail_h100 | 20 | 53 | 15 | n/a | -0.017 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| gpu_semis | avail_b200 | 1 | 72 | 16 | -0.000 | -0.004 | [-0.22, 0.28] | 0.979 | 1.000 | 0.986 | False |  |
| gpu_semis | avail_b200 | 5 | 68 | 16 | -0.007 | -0.059 | [-0.17, 0.06] | 0.218 | 1.000 | 0.400 | False |  |
| gpu_semis | avail_b200 | 20 | 53 | 13 | n/a | -0.029 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| power_capacity | level_h100 | 1 | 72 | 33 | -0.053 | -0.038 | [-0.20, 0.07] | 0.594 | 1.000 | 0.653 | False |  |
| power_capacity | level_h100 | 5 | 68 | 30 | 0.225 | 0.069 | [-0.09, 0.23] | 0.268 | 1.000 | 0.567 | False |  |
| power_capacity | level_h100 | 20 | 53 | 20 | n/a | 0.031 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| power_capacity | level_b200 | 1 | 72 | 26 | -0.359 | -0.257 | [-0.40, -0.10] | 0.018 | 0.330 | 0.042 | False |  |
| power_capacity | level_b200 | 5 | 68 | 26 | -0.021 | -0.007 | [-0.21, 0.14] | 0.921 | 1.000 | 0.950 | False |  |
| power_capacity | level_b200 | 20 | 53 | 23 | n/a | -0.046 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| power_capacity | disp_h100 | 1 | 72 | 54 | 0.085 | 0.097 | [-0.09, 0.29] | 0.361 | 1.000 | 0.375 | False |  |
| power_capacity | disp_h100 | 5 | 68 | 52 | -0.118 | -0.058 | [-0.30, 0.17] | 0.574 | 1.000 | 0.517 | False |  |
| power_capacity | disp_h100 | 20 | 53 | 44 | n/a | -0.015 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| power_capacity | disp_b200 | 1 | 72 | 15 | 0.105 | 0.161 | [-0.10, 0.31] | 0.060 | 0.645 | 0.264 | False |  |
| power_capacity | disp_b200 | 5 | 68 | 15 | -0.028 | -0.019 | [-0.21, 0.13] | 0.816 | 1.000 | 0.833 | False |  |
| power_capacity | disp_b200 | 20 | 53 | 11 | n/a | 0.014 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| power_capacity | avail_h100 | 1 | 72 | 21 | 0.000 | 0.003 | [-0.16, 0.20] | 0.975 | 1.000 | 0.972 | False |  |
| power_capacity | avail_h100 | 5 | 68 | 21 | -0.007 | -0.042 | [-0.20, 0.13] | 0.501 | 1.000 | 0.433 | False |  |
| power_capacity | avail_h100 | 20 | 53 | 15 | n/a | 0.013 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |
| power_capacity | avail_b200 | 1 | 72 | 16 | 0.001 | 0.007 | [-0.15, 0.21] | 0.952 | 1.000 | 0.958 | False |  |
| power_capacity | avail_b200 | 5 | 68 | 16 | -0.007 | -0.040 | [-0.20, 0.13] | 0.537 | 1.000 | 0.483 | False |  |
| power_capacity | avail_b200 | 20 | 53 | 13 | n/a | 0.013 | n/a | n/a | n/a | n/a | False | too few windows for HAC at h=20 (n < 3h) |

## Diagnostic: cross-correlogram (descriptive, not a test)

corr(signal at session t, basket excess return of session t+k). k < 0: returns realized before the signal was known; k = 0 is the predictive test.

| k | level_b200 | level_h100 |
|---|---|---|
| -5 | -0.00 [-0.16, 0.17] | -0.11 [-0.29, 0.16] |
| -4 | -0.01 [-0.10, 0.09] | -0.29 [-0.44, -0.13] |
| -3 | -0.17 [-0.34, 0.01] | -0.05 [-0.29, 0.23] |
| -2 | -0.24 [-0.41, -0.05] | -0.20 [-0.37, -0.02] |
| -1 | 0.03 [-0.27, 0.33] | -0.17 [-0.31, 0.04] |
| 0 | -0.30 [-0.47, -0.13] | -0.01 [-0.28, 0.18] |
| 1 | -0.09 [-0.31, 0.17] | 0.00 [-0.27, 0.27] |
| 2 | 0.09 [-0.07, 0.23] | 0.14 [-0.03, 0.37] |
| 3 | 0.00 [-0.20, 0.25] | 0.04 [-0.23, 0.21] |
| 4 | 0.04 [-0.09, 0.24] | 0.27 [-0.13, 0.46] |
| 5 | 0.00 [-0.14, 0.16] | 0.05 [-0.25, 0.25] |

