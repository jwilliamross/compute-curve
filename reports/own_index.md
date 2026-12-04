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
| 2026-12-04 | H100 | 3.102 | provider_weighted_median | 45 | 34 | True |
| 2026-12-04 | B200 | 7.496 | provider_weighted_median | 20 | 16 | True |

## History panel, last 10 days

| as_of_date | gpu_model | value | method | n_listings | n_providers | meets_coverage |
|---|---|---|---|---|---|---|
| 2026-11-23 | B200 | 8.550 | provider_weighted_median|panel6 | 9 | 6 | True |
| 2026-11-23 | H100 | 3.640 | provider_weighted_median|panel12 | 19 | 12 | True |
| 2026-11-24 | B200 | 8.550 | provider_weighted_median|panel6 | 9 | 6 | True |
| 2026-11-24 | H100 | 3.640 | provider_weighted_median|panel12 | 19 | 12 | True |
| 2026-11-25 | B200 | 8.550 | provider_weighted_median|panel6 | 9 | 6 | True |
| 2026-11-25 | H100 | 3.640 | provider_weighted_median|panel12 | 19 | 12 | True |
| 2026-11-26 | B200 | 8.550 | provider_weighted_median|panel6 | 9 | 6 | True |
| 2026-11-26 | H100 | 3.640 | provider_weighted_median|panel12 | 19 | 12 | True |
| 2026-11-27 | H100 | 3.640 | provider_weighted_median|panel12 | 19 | 12 | True |
| 2026-11-27 | B200 | 8.550 | provider_weighted_median|panel6 | 9 | 6 | True |
| 2026-11-28 | B200 | 8.550 | provider_weighted_median|panel6 | 9 | 6 | True |
| 2026-11-28 | H100 | 3.640 | provider_weighted_median|panel12 | 19 | 12 | True |
| 2026-11-29 | B200 | 8.550 | provider_weighted_median|panel6 | 9 | 6 | True |
| 2026-11-29 | H100 | 3.640 | provider_weighted_median|panel12 | 19 | 12 | True |
| 2026-12-01 | B200 | 8.550 | provider_weighted_median|panel6 | 9 | 6 | True |
| 2026-12-01 | H100 | 3.840 | provider_weighted_median|panel12 | 19 | 12 | True |
| 2026-12-02 | B200 | 8.500 | provider_weighted_median|panel6 | 16 | 5 | True |
| 2026-12-02 | H100 | 3.640 | provider_weighted_median|panel12 | 36 | 11 | True |
| 2026-12-04 | H100 | 3.490 | provider_weighted_median|panel12 | 15 | 9 | True |
| 2026-12-04 | B200 | 8.895 | provider_weighted_median|panel6 | 7 | 4 | True |

## H100 by provider, latest day

| provider | source | n | median | min | max |
|---|---|---|---|---|---|
| clore | fastgpu | 1 | 0.984 | 0.984 | 0.984 |
| lium | lium | 2 | 1.345 | 1.300 | 1.390 |
| hyperai | gpurentalprices | 1 | 1.800 | 1.800 | 1.800 |
| voltagepark | gpurentalprices | 1 | 1.990 | 1.990 | 1.990 |
| theta | fastgpu | 1 | 2.290 | 2.290 | 2.290 |
| kilawatt | fastgpu | 1 | 2.450 | 2.450 | 2.450 |
| openrelay | fastgpu | 1 | 2.600 | 2.600 | 2.600 |
| gmi | fastgpu | 1 | 2.600 | 2.600 | 2.600 |
| gmicloud | gpurentalprices | 1 | 2.600 | 2.600 | 2.600 |
| northflank | fastgpu | 1 | 2.740 | 2.740 | 2.740 |
| spheron | gpurentalprices | 1 | 2.860 | 2.860 | 2.860 |
| deepinfra | fastgpu | 1 | 2.900 | 2.900 | 2.900 |
| fluence | fastgpu | 3 | 2.978 | 2.574 | 4.571 |
| civo | cgi | 1 | 2.990 | 2.990 | 2.990 |
| ovhcloud | fastgpu | 1 | 2.990 | 2.990 | 2.990 |
| ovh | gpurentalprices | 1 | 2.990 | 2.990 | 2.990 |
| quantacloud | fastgpu | 1 | 3.070 | 3.070 | 3.070 |
| thundercompute | gpurentalprices | 1 | 3.200 | 3.200 | 3.200 |
| scaleway | gpurentalprices | 2 | 3.266 | 3.104 | 3.428 |
| massedcompute | gpurentalprices | 3 | 3.280 | 3.100 | 3.430 |
| jarvislabs | gpurentalprices | 1 | 3.490 | 3.490 | 3.490 |
| runcrate | gpurentalprices | 1 | 3.870 | 3.870 | 3.870 |
| hyperbolic | cgi | 1 | 3.890 | 3.890 | 3.890 |
| together | gpurentalprices | 1 | 3.990 | 3.990 | 3.990 |
| daytona | gpurentalprices | 1 | 4.290 | 4.290 | 4.290 |
| modal | fastgpu | 1 | 4.291 | 4.291 | 4.291 |
| digitalocean | gpurentalprices | 2 | 4.410 | 4.410 | 4.410 |
| paperspace | fastgpu | 1 | 4.410 | 4.410 | 4.410 |
| nebius | gpurentalprices | 1 | 4.500 | 4.500 | 4.500 |
| crusoe | cgi | 1 | 4.500 | 4.500 | 4.500 |
| lambda | lambda | 5 | 4.690 | 3.790 | 4.890 |
| replicate | fastgpu | 1 | 5.490 | 5.490 | 5.490 |
| verda | verda | 1 | 5.563 | 5.563 | 5.563 |
| coreweave | cgi | 1 | 8.070 | 8.070 | 8.070 |

## B200 by provider, latest day

| provider | source | n | median | min | max |
|---|---|---|---|---|---|
| deepinfra | fastgpu | 1 | 4.890 | 4.890 | 4.890 |
| gmi | fastgpu | 1 | 5.000 | 5.000 | 5.000 |
| gmicloud | gpurentalprices | 1 | 5.000 | 5.000 | 5.000 |
| lium | lium | 1 | 5.600 | 5.600 | 5.600 |
| northflank | fastgpu | 1 | 5.870 | 5.870 | 5.870 |
| fluence | fastgpu | 1 | 6.601 | 6.601 | 6.601 |
| daytona | gpurentalprices | 1 | 7.490 | 7.490 | 7.490 |
| modal | fastgpu | 1 | 7.492 | 7.492 | 7.492 |
| openrelay | fastgpu | 1 | 7.500 | 7.500 | 7.500 |
| lambda | lambda | 4 | 7.840 | 7.690 | 7.990 |
| nebius | gpurentalprices | 1 | 8.500 | 8.500 | 8.500 |
| crusoe | fastgpu | 1 | 8.500 | 8.500 | 8.500 |
| together | gpurentalprices | 1 | 9.290 | 9.290 | 9.290 |
| verda | verda | 2 | 10.495 | 10.390 | 10.600 |
| spheron | gpurentalprices | 1 | 11.120 | 11.120 | 11.120 |
| coreweave | cgi | 1 | 14.380 | 14.380 | 14.380 |
