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
| 2026-12-01 | H100 | 3.200 | provider_weighted_median | 48 | 35 | True |
| 2026-12-01 | B200 | 7.000 | provider_weighted_median | 21 | 17 | True |

## History panel, last 10 days

| as_of_date | gpu_model | value | method | n_listings | n_providers | meets_coverage |
|---|---|---|---|---|---|---|
| 2026-11-21 | B200 | 8.550 | provider_weighted_median|panel6 | 9 | 6 | True |
| 2026-11-21 | H100 | 3.640 | provider_weighted_median|panel12 | 19 | 12 | True |
| 2026-11-22 | B200 | 8.550 | provider_weighted_median|panel6 | 9 | 6 | True |
| 2026-11-22 | H100 | 3.640 | provider_weighted_median|panel12 | 19 | 12 | True |
| 2026-11-23 | B200 | 8.550 | provider_weighted_median|panel6 | 9 | 6 | True |
| 2026-11-23 | H100 | 3.640 | provider_weighted_median|panel12 | 19 | 12 | True |
| 2026-11-24 | B200 | 8.550 | provider_weighted_median|panel6 | 9 | 6 | True |
| 2026-11-24 | H100 | 3.640 | provider_weighted_median|panel12 | 19 | 12 | True |
| 2026-11-25 | H100 | 3.640 | provider_weighted_median|panel12 | 19 | 12 | True |
| 2026-11-25 | B200 | 8.550 | provider_weighted_median|panel6 | 9 | 6 | True |
| 2026-11-26 | B200 | 8.550 | provider_weighted_median|panel6 | 9 | 6 | True |
| 2026-11-26 | H100 | 3.640 | provider_weighted_median|panel12 | 19 | 12 | True |
| 2026-11-27 | B200 | 8.550 | provider_weighted_median|panel6 | 9 | 6 | True |
| 2026-11-27 | H100 | 3.640 | provider_weighted_median|panel12 | 19 | 12 | True |
| 2026-11-28 | B200 | 8.550 | provider_weighted_median|panel6 | 9 | 6 | True |
| 2026-11-28 | H100 | 3.640 | provider_weighted_median|panel12 | 19 | 12 | True |
| 2026-11-29 | B200 | 8.550 | provider_weighted_median|panel6 | 9 | 6 | True |
| 2026-11-29 | H100 | 3.640 | provider_weighted_median|panel12 | 19 | 12 | True |
| 2026-12-01 | H100 | 3.840 | provider_weighted_median|panel12 | 19 | 12 | True |
| 2026-12-01 | B200 | 8.550 | provider_weighted_median|panel6 | 9 | 6 | True |

## H100 by provider, latest day

| provider | source | n | median | min | max |
|---|---|---|---|---|---|
| clore | fastgpu | 1 | 0.875 | 0.875 | 0.875 |
| lium | lium | 2 | 1.345 | 1.300 | 1.390 |
| hyperai | gpurentalprices | 1 | 1.800 | 1.800 | 1.800 |
| voltagepark | gpurentalprices | 1 | 1.990 | 1.990 | 1.990 |
| tensordock | gpurentalprices | 1 | 2.250 | 2.250 | 2.250 |
| theta | fastgpu | 1 | 2.290 | 2.290 | 2.290 |
| gmi | fastgpu | 1 | 2.600 | 2.600 | 2.600 |
| openrelay | fastgpu | 1 | 2.600 | 2.600 | 2.600 |
| gmicloud | gpurentalprices | 1 | 2.600 | 2.600 | 2.600 |
| northflank | fastgpu | 1 | 2.740 | 2.740 | 2.740 |
| hyperstack | hyperstack | 3 | 2.800 | 2.700 | 3.840 |
| deepinfra | fastgpu | 1 | 2.900 | 2.900 | 2.900 |
| fluence | fastgpu | 3 | 2.978 | 2.531 | 4.571 |
| civo | cgi | 1 | 2.990 | 2.990 | 2.990 |
| ovhcloud | fastgpu | 1 | 2.990 | 2.990 | 2.990 |
| ovh | gpurentalprices | 1 | 2.990 | 2.990 | 2.990 |
| quantacloud | fastgpu | 1 | 3.070 | 3.070 | 3.070 |
| thundercompute | gpurentalprices | 1 | 3.200 | 3.200 | 3.200 |
| massedcompute | gpurentalprices | 3 | 3.280 | 3.100 | 3.430 |
| scaleway | gpurentalprices | 2 | 3.286 | 3.123 | 3.449 |
| spheron | gpurentalprices | 1 | 3.380 | 3.380 | 3.380 |
| hyperbolic | cgi | 1 | 3.490 | 3.490 | 3.490 |
| jarvislabs | gpurentalprices | 1 | 3.490 | 3.490 | 3.490 |
| runcrate | gpurentalprices | 1 | 3.870 | 3.870 | 3.870 |
| crusoe | gpurentalprices | 1 | 3.900 | 3.900 | 3.900 |
| modal | fastgpu | 1 | 3.949 | 3.949 | 3.949 |
| together | gpurentalprices | 1 | 3.990 | 3.990 | 3.990 |
| daytona | gpurentalprices | 1 | 4.290 | 4.290 | 4.290 |
| digitalocean | gpurentalprices | 2 | 4.410 | 4.410 | 4.410 |
| paperspace | fastgpu | 1 | 4.410 | 4.410 | 4.410 |
| nebius | gpurentalprices | 1 | 4.500 | 4.500 | 4.500 |
| lambda | lambda | 5 | 4.690 | 3.790 | 4.890 |
| replicate | fastgpu | 1 | 5.490 | 5.490 | 5.490 |
| verda | verda | 1 | 5.508 | 5.508 | 5.508 |
| coreweave | gpurentalprices | 1 | 6.155 | 6.155 | 6.155 |

## B200 by provider, latest day

| provider | source | n | median | min | max |
|---|---|---|---|---|---|
| deepinfra | fastgpu | 1 | 4.890 | 4.890 | 4.890 |
| gmi | fastgpu | 1 | 5.000 | 5.000 | 5.000 |
| gmicloud | gpurentalprices | 1 | 5.000 | 5.000 | 5.000 |
| lium | lium | 1 | 5.600 | 5.600 | 5.600 |
| northflank | fastgpu | 1 | 5.870 | 5.870 | 5.870 |
| modal | fastgpu | 1 | 6.250 | 6.250 | 6.250 |
| openrelay | fastgpu | 1 | 6.300 | 6.300 | 6.300 |
| fluence | fastgpu | 1 | 6.601 | 6.601 | 6.601 |
| hyperstack | hyperstack | 1 | 7.000 | 7.000 | 7.000 |
| daytona | gpurentalprices | 1 | 7.490 | 7.490 | 7.490 |
| lambda | lambda | 4 | 7.840 | 7.690 | 7.990 |
| crusoe | fastgpu | 1 | 8.500 | 8.500 | 8.500 |
| nebius | gpurentalprices | 1 | 8.500 | 8.500 | 8.500 |
| coreweave | gpurentalprices | 1 | 8.600 | 8.600 | 8.600 |
| together | gpurentalprices | 1 | 9.290 | 9.290 | 9.290 |
| verda | verda | 2 | 10.096 | 9.993 | 10.200 |
| spheron | gpurentalprices | 1 | 11.060 | 11.060 | 11.060 |
