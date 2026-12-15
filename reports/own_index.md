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
| 2026-12-15 | H100 | 3.200 | provider_weighted_median | 52 | 39 | True |
| 2026-12-15 | B200 | 7.595 | provider_weighted_median | 26 | 22 | True |

## History panel, last 10 days

| as_of_date | gpu_model | value | method | n_listings | n_providers | meets_coverage |
|---|---|---|---|---|---|---|
| 2026-12-02 | B200 | 8.500 | provider_weighted_median|panel6 | 24 | 5 | True |
| 2026-12-02 | H100 | 3.790 | provider_weighted_median|panel12 | 54 | 11 | True |
| 2026-12-04 | B200 | 8.895 | provider_weighted_median|panel6 | 14 | 4 | True |
| 2026-12-04 | H100 | 3.490 | provider_weighted_median|panel12 | 30 | 9 | True |
| 2026-12-05 | B200 | 9.290 | provider_weighted_median|panel6 | 21 | 4 | True |
| 2026-12-05 | H100 | 3.490 | provider_weighted_median|panel12 | 45 | 9 | True |
| 2026-12-08 | B200 | 8.895 | provider_weighted_median|panel6 | 14 | 4 | True |
| 2026-12-08 | H100 | 3.490 | provider_weighted_median|panel12 | 30 | 9 | True |
| 2026-12-10 | H100 | 3.600 | provider_weighted_median|panel12 | 15 | 9 | True |
| 2026-12-10 | B200 | 8.895 | provider_weighted_median|panel6 | 7 | 4 | True |
| 2026-12-11 | B200 | 8.895 | provider_weighted_median|panel6 | 7 | 4 | True |
| 2026-12-11 | H100 | 3.490 | provider_weighted_median|panel12 | 15 | 9 | True |
| 2026-12-12 | B200 | 8.895 | provider_weighted_median|panel6 | 7 | 4 | True |
| 2026-12-12 | H100 | 3.490 | provider_weighted_median|panel12 | 15 | 9 | True |
| 2026-12-13 | B200 | 8.895 | provider_weighted_median|panel6 | 7 | 4 | True |
| 2026-12-13 | H100 | 3.490 | provider_weighted_median|panel12 | 15 | 9 | True |
| 2026-12-14 | B200 | 8.895 | provider_weighted_median|panel6 | 7 | 4 | True |
| 2026-12-14 | H100 | 3.490 | provider_weighted_median|panel12 | 15 | 9 | True |
| 2026-12-15 | H100 | 3.490 | provider_weighted_median|panel12 | 15 | 9 | True |
| 2026-12-15 | B200 | 8.895 | provider_weighted_median|panel6 | 7 | 4 | True |

## H100 by provider, latest day

| provider | source | n | median | min | max |
|---|---|---|---|---|---|
| clore | fastgpu | 1 | 0.919 | 0.919 | 0.919 |
| lium | lium | 2 | 1.345 | 1.300 | 1.390 |
| octaspace | fastgpu | 1 | 1.480 | 1.480 | 1.480 |
| voltagepark | gpurentalprices | 1 | 1.990 | 1.990 | 1.990 |
| theta | fastgpu | 1 | 2.290 | 2.290 | 2.290 |
| hyperai | gpurentalprices | 1 | 2.400 | 2.400 | 2.400 |
| kilawatt | fastgpu | 1 | 2.450 | 2.450 | 2.450 |
| openrelay | fastgpu | 1 | 2.600 | 2.600 | 2.600 |
| gmicloud | gpurentalprices | 1 | 2.600 | 2.600 | 2.600 |
| gmi | fastgpu | 1 | 2.600 | 2.600 | 2.600 |
| northflank | fastgpu | 1 | 2.740 | 2.740 | 2.740 |
| spheron | gpurentalprices | 1 | 2.850 | 2.850 | 2.850 |
| deepinfra | fastgpu | 1 | 2.900 | 2.900 | 2.900 |
| civo | cgi | 1 | 2.990 | 2.990 | 2.990 |
| ovh | gpurentalprices | 1 | 2.990 | 2.990 | 2.990 |
| ovhcloud | fastgpu | 1 | 2.990 | 2.990 | 2.990 |
| quantacloud | fastgpu | 1 | 3.070 | 3.070 | 3.070 |
| fluence | fastgpu | 3 | 3.144 | 3.081 | 4.514 |
| thundercompute | gpurentalprices | 1 | 3.200 | 3.200 | 3.200 |
| scaleway | gpurentalprices | 2 | 3.244 | 3.083 | 3.405 |
| hyperstack | fastgpu | 2 | 3.270 | 2.700 | 3.840 |
| massedcompute | gpurentalprices | 3 | 3.280 | 3.100 | 3.430 |
| jarvislabs | gpurentalprices | 1 | 3.490 | 3.490 | 3.490 |
| everxcloud | fastgpu | 2 | 3.855 | 3.410 | 4.300 |
| runcrate | gpurentalprices | 1 | 3.920 | 3.920 | 3.920 |
| hyperbolic | cgi | 1 | 3.990 | 3.990 | 3.990 |
| together | gpurentalprices | 1 | 3.990 | 3.990 | 3.990 |
| daytona | gpurentalprices | 1 | 4.290 | 4.290 | 4.290 |
| modal | fastgpu | 1 | 4.291 | 4.291 | 4.291 |
| paperspace | fastgpu | 1 | 4.410 | 4.410 | 4.410 |
| digitalocean | gpurentalprices | 2 | 4.410 | 4.410 | 4.410 |
| vultr | fastgpu | 1 | 4.450 | 4.450 | 4.450 |
| nebius | gpurentalprices | 1 | 4.500 | 4.500 | 4.500 |
| crusoe | fastgpu | 1 | 4.500 | 4.500 | 4.500 |
| lambda | lambda | 5 | 4.690 | 3.790 | 4.890 |
| replicate | fastgpu | 1 | 5.490 | 5.490 | 5.490 |
| verda | verda | 1 | 5.619 | 5.619 | 5.619 |
| comfycloud | fastgpu | 1 | 6.230 | 6.230 | 6.230 |
| baseten | fastgpu | 1 | 6.500 | 6.500 | 6.500 |

## B200 by provider, latest day

| provider | source | n | median | min | max |
|---|---|---|---|---|---|
| deepinfra | fastgpu | 1 | 4.890 | 4.890 | 4.890 |
| packet | fastgpu | 1 | 4.990 | 4.990 | 4.990 |
| gmicloud | gpurentalprices | 1 | 5.000 | 5.000 | 5.000 |
| gmi | fastgpu | 1 | 5.000 | 5.000 | 5.000 |
| lium | lium | 1 | 5.600 | 5.600 | 5.600 |
| northflank | fastgpu | 1 | 5.870 | 5.870 | 5.870 |
| hyperstack | fastgpu | 1 | 7.000 | 7.000 | 7.000 |
| fluence | fastgpu | 1 | 7.152 | 7.152 | 7.152 |
| daytona | gpurentalprices | 1 | 7.490 | 7.490 | 7.490 |
| modal | fastgpu | 1 | 7.492 | 7.492 | 7.492 |
| openrelay | fastgpu | 1 | 7.500 | 7.500 | 7.500 |
| lambda | lambda | 4 | 7.840 | 7.690 | 7.990 |
| everxcloud | fastgpu | 1 | 7.920 | 7.920 | 7.920 |
| hostinger | fastgpu | 1 | 7.970 | 7.970 | 7.970 |
| vultr | fastgpu | 1 | 8.490 | 8.490 | 8.490 |
| crusoe | fastgpu | 1 | 8.500 | 8.500 | 8.500 |
| nebius | gpurentalprices | 1 | 8.500 | 8.500 | 8.500 |
| spheron | gpurentalprices | 1 | 8.750 | 8.750 | 8.750 |
| together | gpurentalprices | 1 | 9.290 | 9.290 | 9.290 |
| baseten | fastgpu | 1 | 9.980 | 9.980 | 9.980 |
| verda | verda | 2 | 10.545 | 10.440 | 10.650 |
| comfycloud | fastgpu | 1 | 11.230 | 11.230 | 11.230 |
