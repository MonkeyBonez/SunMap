# GOES fog POC — running report

Updated 2026-12-06T22:24+00:00. Daytime (9 am–5 pm Pacific) scans only.

| metric | value |
|---|---|
| days | 13 |
| cell_times | 4032 |
| agreement | 0.6329365079365079 |
| station_disagreements | 63 |
| goes_right_share | 0.36507936507936506 |
| om_right_share | 0.6349206349206349 |
| median_latency_min | 1.9833333333333334 |
| median_delivery_min | 97.6 |
| fog_mornings | 0 |
| burnoff_error_min | {"goes": null, "om": null} |
| decision | "do not build (forecast is good enough)" |



Decision rule: build the GOES job if GOES is right in ≥ 70 % of its disagreements with the forecast at SFO/OAK and the median latency is ≤ 15 min.
