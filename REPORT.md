# GOES fog POC — running report

Updated 2026-12-24T20:42+00:00. Daytime (9 am–5 pm Pacific) scans only.

| metric | value |
|---|---|
| days | 9 |
| cell_times | 5376 |
| agreement | 0.6662946428571429 |
| station_disagreements | 63 |
| goes_right_share | 0.42857142857142855 |
| om_right_share | 0.5714285714285714 |
| median_latency_min | 1.9166666666666667 |
| median_delivery_min | 95.3 |
| fog_mornings | 2 |
| burnoff_error_min | {"goes": 15, "om": 45.0} |
| decision | "do not build (forecast is good enough)" |

only 9 daytime days logged; the decision needs ≥ 10

Decision rule: build the GOES job if GOES is right in ≥ 70 % of its disagreements with the forecast at SFO/OAK and the median latency is ≤ 15 min.
