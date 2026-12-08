# GOES fog POC — running report

Updated 2026-12-08T04:28+00:00. Daytime (9 am–5 pm Pacific) scans only.

| metric | value |
|---|---|
| days | 11 |
| cell_times | 3360 |
| agreement | 0.5991071428571428 |
| station_disagreements | 53 |
| goes_right_share | 0.32075471698113206 |
| om_right_share | 0.6792452830188679 |
| median_latency_min | 1.9166666666666667 |
| median_delivery_min | 97.8 |
| fog_mornings | 0 |
| burnoff_error_min | {"goes": null, "om": null} |
| decision | "do not build (forecast is good enough)" |



Decision rule: build the GOES job if GOES is right in ≥ 70 % of its disagreements with the forecast at SFO/OAK and the median latency is ≤ 15 min.
