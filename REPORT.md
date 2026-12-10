# GOES fog POC — running report

Updated 2026-12-10T05:47+00:00. Daytime (9 am–5 pm Pacific) scans only.

| metric | value |
|---|---|
| days | 9 |
| cell_times | 2816 |
| agreement | 0.6647727272727273 |
| station_disagreements | 33 |
| goes_right_share | 0.42424242424242425 |
| om_right_share | 0.5757575757575758 |
| median_latency_min | 1.9166666666666667 |
| median_delivery_min | 96.9 |
| fog_mornings | 0 |
| burnoff_error_min | {"goes": null, "om": null} |
| decision | "do not build (forecast is good enough)" |

only 9 daytime days logged; the decision needs ≥ 10

Decision rule: build the GOES job if GOES is right in ≥ 70 % of its disagreements with the forecast at SFO/OAK and the median latency is ≤ 15 min.
