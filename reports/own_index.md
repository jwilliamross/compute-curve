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
| 2026-12-23 | H100 | 3.990 | provider_weighted_median | 38 | 31 | True |
| 2026-12-23 | B200 | 8.240 | provider_weighted_median | 24 | 20 | True |

## History panel, last 10 days

| as_of_date | gpu_model | value | method | n_listings | n_providers | meets_coverage |
|---|---|---|---|---|---|---|
| 2026-12-13 | B200 | 8.895 | provider_weighted_median|panel6 | 7 | 4 | True |
| 2026-12-13 | H100 | 3.490 | provider_weighted_median|panel12 | 15 | 9 | True |
| 2026-12-14 | B200 | 8.895 | provider_weighted_median|panel6 | 7 | 4 | True |
| 2026-12-14 | H100 | 3.490 | provider_weighted_median|panel12 | 15 | 9 | True |
| 2026-12-15 | B200 | 8.895 | provider_weighted_median|panel6 | 7 | 4 | True |
| 2026-12-15 | H100 | 3.490 | provider_weighted_median|panel12 | 15 | 9 | True |
| 2026-12-16 | B200 | 8.895 | provider_weighted_median|panel6 | 14 | 4 | True |
| 2026-12-16 | H100 | 3.490 | provider_weighted_median|panel12 | 30 | 9 | True |
| 2026-12-17 | H100 | 3.490 | provider_weighted_median|panel12 | 15 | 9 | True |
| 2026-12-17 | B200 | 8.895 | provider_weighted_median|panel6 | 7 | 4 | True |
| 2026-12-18 | B200 | 8.895 | provider_weighted_median|panel6 | 7 | 4 | True |
| 2026-12-18 | H100 | 3.740 | provider_weighted_median|panel12 | 15 | 9 | True |
| 2026-12-19 | B200 | 8.895 | provider_weighted_median|panel6 | 7 | 4 | True |
| 2026-12-19 | H100 | 3.490 | provider_weighted_median|panel12 | 15 | 9 | True |
| 2026-12-20 | B200 | 8.895 | provider_weighted_median|panel6 | 7 | 4 | True |
| 2026-12-20 | H100 | 3.490 | provider_weighted_median|panel12 | 15 | 9 | True |
| 2026-12-21 | B200 | 8.895 | provider_weighted_median|panel6 | 7 | 4 | True |
| 2026-12-21 | H100 | 3.490 | provider_weighted_median|panel12 | 15 | 9 | True |
| 2026-12-22 | H100 | 3.490 | provider_weighted_median|panel12 | 15 | 9 | True |
| 2026-12-22 | B200 | 8.895 | provider_weighted_median|panel6 | 7 | 4 | True |

## H100 by provider, latest day

| provider | source | n | median | min | max |
|---|---|---|---|---|---|
| clore | fastgpu | 1 | 1.313 | 1.313 | 1.313 |
| lium | lium | 2 | 1.345 | 1.300 | 1.390 |
| octaspace | fastgpu | 1 | 1.480 | 1.480 | 1.480 |
| voltagepark | cgi | 1 | 1.990 | 1.990 | 1.990 |
| theta | fastgpu | 1 | 2.290 | 2.290 | 2.290 |
| kilawatt | fastgpu | 1 | 2.450 | 2.450 | 2.450 |
| openrelay | fastgpu | 1 | 2.600 | 2.600 | 2.600 |
| gmi | fastgpu | 1 | 2.600 | 2.600 | 2.600 |
| northflank | fastgpu | 1 | 2.740 | 2.740 | 2.740 |
| fluence | fastgpu | 2 | 2.861 | 2.091 | 3.630 |
| deepinfra | fastgpu | 1 | 2.900 | 2.900 | 2.900 |
| ovhcloud | fastgpu | 1 | 2.990 | 2.990 | 2.990 |
| thundercompute | fastgpu | 1 | 3.200 | 3.200 | 3.200 |
| hyperstack | fastgpu | 2 | 3.270 | 2.700 | 3.840 |
| massedcompute | cgi | 1 | 3.430 | 3.430 | 3.430 |
| hyperbolic | cgi | 1 | 3.990 | 3.990 | 3.990 |
| together | cgi | 1 | 3.990 | 3.990 | 3.990 |
| daytona | fastgpu | 1 | 4.290 | 4.290 | 4.290 |
| modal | fastgpu | 1 | 4.291 | 4.291 | 4.291 |
| paperspace | fastgpu | 1 | 4.410 | 4.410 | 4.410 |
| digitalocean | cgi | 1 | 4.410 | 4.410 | 4.410 |
| vultr | fastgpu | 1 | 4.450 | 4.450 | 4.450 |
| nebius | fastgpu | 1 | 4.500 | 4.500 | 4.500 |
| crusoe | fastgpu | 1 | 4.500 | 4.500 | 4.500 |
| lambda | lambda | 5 | 4.690 | 3.790 | 4.890 |
| replicate | fastgpu | 1 | 5.490 | 5.490 | 5.490 |
| verda | verda | 1 | 5.675 | 5.675 | 5.675 |
| quantacloud | fastgpu | 1 | 5.710 | 5.710 | 5.710 |
| comfycloud | fastgpu | 1 | 6.230 | 6.230 | 6.230 |
| baseten | fastgpu | 1 | 6.500 | 6.500 | 6.500 |
| runcomfy | fastgpu | 1 | 7.490 | 7.490 | 7.490 |

## B200 by provider, latest day

| provider | source | n | median | min | max |
|---|---|---|---|---|---|
| deepinfra | fastgpu | 1 | 4.890 | 4.890 | 4.890 |
| packet | fastgpu | 1 | 4.990 | 4.990 | 4.990 |
| gmi | fastgpu | 1 | 5.000 | 5.000 | 5.000 |
| lium | lium | 1 | 5.600 | 5.600 | 5.600 |
| northflank | fastgpu | 1 | 5.870 | 5.870 | 5.870 |
| hyperstack | fastgpu | 1 | 7.000 | 7.000 | 7.000 |
| modal | fastgpu | 1 | 7.492 | 7.492 | 7.492 |
| openrelay | fastgpu | 1 | 7.500 | 7.500 | 7.500 |
| lambda | lambda | 4 | 7.840 | 7.690 | 7.990 |
| hostinger | fastgpu | 1 | 7.970 | 7.970 | 7.970 |
| vultr | fastgpu | 1 | 8.490 | 8.490 | 8.490 |
| nebius | fastgpu | 1 | 8.500 | 8.500 | 8.500 |
| crusoe | fastgpu | 1 | 8.500 | 8.500 | 8.500 |
| runcrate | fastgpu | 1 | 8.580 | 8.580 | 8.580 |
| fluence | fastgpu | 1 | 9.227 | 9.227 | 9.227 |
| together | cgi | 1 | 9.290 | 9.290 | 9.290 |
| baseten | fastgpu | 1 | 9.980 | 9.980 | 9.980 |
| quantacloud | fastgpu | 1 | 10.130 | 10.130 | 10.130 |
| verda | verda | 2 | 10.200 | 10.100 | 10.300 |
| comfycloud | fastgpu | 1 | 11.230 | 11.230 | 11.230 |
