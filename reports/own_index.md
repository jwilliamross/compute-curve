# Our H100 / B200 on-demand index

Built from collected listings only; no Silicon Data values are used.
Method: `provider_weighted_median`. Methodology and caveats: `docs/index_methodology.md`.
A value is used only if `meets_coverage` is true (at least 3 providers and 5 listings).

Two series are kept (full history in `reports/own_index.csv`):

- **headline**: every approved source, one source per provider per day. Its composition changes when sources are added, so it is not used for time-series models.
- **history_panel**: the gpurentalprices.com archive and live feed only, restricted to a provider panel fixed from the first 30 days. Models and evaluations use this series.

## Headline, latest day

| as_of_date | gpu_model | value | method | n_listings | n_providers | meets_coverage |
|---|---|---|---|---|---|---|
| 2026-12-31 | H100 | 3.840 | provider_weighted_median | 43 | 33 | True |
| 2026-12-31 | B200 | 7.970 | provider_weighted_median | 25 | 21 | True |

## History panel, last 10 days

| as_of_date | gpu_model | value | method | n_listings | n_providers | meets_coverage |
|---|---|---|---|---|---|---|
| 2026-12-21 | B200 | 8.895 | provider_weighted_median|panel6 | 7 | 4 | True |
| 2026-12-21 | H100 | 3.490 | provider_weighted_median|panel12 | 15 | 9 | True |
| 2026-12-22 | B200 | 8.895 | provider_weighted_median|panel6 | 7 | 4 | True |
| 2026-12-22 | H100 | 3.490 | provider_weighted_median|panel12 | 15 | 9 | True |
| 2026-12-23 | B200 | 8.895 | provider_weighted_median|panel6 | 9 | 6 | True |
| 2026-12-23 | H100 | 3.840 | provider_weighted_median|panel12 | 19 | 12 | True |
| 2026-12-24 | B200 | 9.290 | provider_weighted_median|panel6 | 13 | 6 | True |
| 2026-12-24 | H100 | 3.990 | provider_weighted_median|panel12 | 38 | 11 | True |
| 2026-12-25 | H100 | 3.990 | provider_weighted_median|panel12 | 39 | 11 | True |
| 2026-12-25 | B200 | 9.290 | provider_weighted_median|panel6 | 13 | 6 | True |
| 2026-12-26 | B200 | 9.290 | provider_weighted_median|panel6 | 13 | 6 | True |
| 2026-12-26 | H100 | 3.990 | provider_weighted_median|panel12 | 39 | 11 | True |
| 2026-12-27 | B200 | 9.290 | provider_weighted_median|panel6 | 13 | 6 | True |
| 2026-12-27 | H100 | 3.990 | provider_weighted_median|panel12 | 38 | 11 | True |
| 2026-12-28 | B200 | 9.290 | provider_weighted_median|panel6 | 13 | 6 | True |
| 2026-12-28 | H100 | 3.990 | provider_weighted_median|panel12 | 37 | 11 | True |
| 2026-12-29 | B200 | 9.029 | provider_weighted_median|panel6 | 13 | 6 | True |
| 2026-12-29 | H100 | 4.500 | provider_weighted_median|panel12 | 37 | 11 | True |
| 2026-12-30 | H100 | 3.990 | provider_weighted_median|panel12 | 37 | 11 | True |
| 2026-12-30 | B200 | 9.029 | provider_weighted_median|panel6 | 13 | 6 | True |

## H100 by provider, latest day

| provider | source | n | median | min | max |
|---|---|---|---|---|---|
| clore | fastgpu | 1 | 1.138 | 1.138 | 1.138 |
| lium | lium | 2 | 1.345 | 1.300 | 1.390 |
| octaspace | fastgpu | 1 | 1.480 | 1.480 | 1.480 |
| voltagepark | cgi | 1 | 1.990 | 1.990 | 1.990 |
| theta | fastgpu | 1 | 2.290 | 2.290 | 2.290 |
| kilawatt | fastgpu | 1 | 2.450 | 2.450 | 2.450 |
| openrelay | fastgpu | 1 | 2.600 | 2.600 | 2.600 |
| gmi | fastgpu | 1 | 2.600 | 2.600 | 2.600 |
| northflank | fastgpu | 1 | 2.740 | 2.740 | 2.740 |
| deepinfra | fastgpu | 1 | 2.900 | 2.900 | 2.900 |
| ovhcloud | fastgpu | 1 | 2.990 | 2.990 | 2.990 |
| thundercompute | fastgpu | 1 | 3.200 | 3.200 | 3.200 |
| hyperstack | fastgpu | 2 | 3.270 | 2.700 | 3.840 |
| massedcompute | cgi | 1 | 3.430 | 3.430 | 3.430 |
| fluence | fastgpu | 3 | 3.443 | 2.641 | 4.571 |
| jarvislabs | fastgpu | 1 | 3.490 | 3.490 | 3.490 |
| runcrate | fastgpu | 1 | 3.920 | 3.920 | 3.920 |
| together | cgi | 1 | 3.990 | 3.990 | 3.990 |
| daytona | fastgpu | 1 | 4.290 | 4.290 | 4.290 |
| modal | fastgpu | 1 | 4.291 | 4.291 | 4.291 |
| quantacloud | fastgpu | 2 | 4.390 | 3.070 | 5.710 |
| digitalocean | cgi | 1 | 4.410 | 4.410 | 4.410 |
| paperspace | fastgpu | 1 | 4.410 | 4.410 | 4.410 |
| vultr | fastgpu | 1 | 4.450 | 4.450 | 4.450 |
| nebius | fastgpu | 1 | 4.500 | 4.500 | 4.500 |
| crusoe | fastgpu | 1 | 4.500 | 4.500 | 4.500 |
| lambda | lambda | 5 | 4.690 | 3.790 | 4.890 |
| everxcloud | fastgpu | 2 | 4.980 | 3.450 | 6.510 |
| replicate | fastgpu | 1 | 5.490 | 5.490 | 5.490 |
| verda | verda | 1 | 5.675 | 5.675 | 5.675 |
| comfycloud | fastgpu | 1 | 6.230 | 6.230 | 6.230 |
| baseten | fastgpu | 1 | 6.500 | 6.500 | 6.500 |
| runcomfy | fastgpu | 1 | 7.490 | 7.490 | 7.490 |

## B200 by provider, latest day

| provider | source | n | median | min | max |
|---|---|---|---|---|---|
| packet | fastgpu | 1 | 3.990 | 3.990 | 3.990 |
| deepinfra | fastgpu | 1 | 4.890 | 4.890 | 4.890 |
| gmi | fastgpu | 1 | 5.000 | 5.000 | 5.000 |
| northflank | fastgpu | 1 | 5.870 | 5.870 | 5.870 |
| hyperstack | fastgpu | 1 | 7.000 | 7.000 | 7.000 |
| fluence | fastgpu | 1 | 7.359 | 7.359 | 7.359 |
| daytona | fastgpu | 1 | 7.490 | 7.490 | 7.490 |
| modal | fastgpu | 1 | 7.492 | 7.492 | 7.492 |
| openrelay | fastgpu | 1 | 7.500 | 7.500 | 7.500 |
| lambda | lambda | 4 | 7.840 | 7.690 | 7.990 |
| hostinger | fastgpu | 1 | 7.970 | 7.970 | 7.970 |
| jarvislabs | fastgpu | 1 | 7.990 | 7.990 | 7.990 |
| vultr | fastgpu | 1 | 8.490 | 8.490 | 8.490 |
| crusoe | fastgpu | 1 | 8.500 | 8.500 | 8.500 |
| nebius | fastgpu | 1 | 8.500 | 8.500 | 8.500 |
| quantacloud | fastgpu | 1 | 8.700 | 8.700 | 8.700 |
| verda | verda | 2 | 8.754 | 8.668 | 8.840 |
| together | cgi | 1 | 9.290 | 9.290 | 9.290 |
| baseten | fastgpu | 1 | 9.980 | 9.980 | 9.980 |
| comfycloud | fastgpu | 1 | 11.230 | 11.230 | 11.230 |
| everxcloud | fastgpu | 1 | 11.630 | 11.630 | 11.630 |
