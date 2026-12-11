# GOES fog POC — running report

Updated 2026-12-11T07:40+00:00. Daytime (9 am–5 pm Pacific) scans only.

| metric | value |
|---|---|
| days | 8 |
| cell_times | 2464 |
| agreement | 0.7114448051948052 |
| station_disagreements | 21 |
| goes_right_share | 0.14285714285714285 |
| om_right_share | 0.8571428571428571 |
| median_latency_min | 1.9166666666666667 |
| median_delivery_min | 97.6 |
| fog_mornings | 0 |
| burnoff_error_min | {"goes": null, "om": null} |
| decision | "do not build (forecast is good enough)" |

only 8 daytime days logged; the decision needs ≥ 10

Decision rule: build the GOES job if GOES is right in ≥ 70 % of its disagreements with the forecast at SFO/OAK and the median latency is ≤ 15 min.
