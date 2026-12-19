# GOES fog POC — running report

Updated 2026-12-19T19:09+00:00. Daytime (9 am–5 pm Pacific) scans only.

| metric | value |
|---|---|
| days | 7 |
| cell_times | 3072 |
| agreement | 0.7486979166666666 |
| station_disagreements | 19 |
| goes_right_share | 0.42105263157894735 |
| om_right_share | 0.5789473684210527 |
| median_latency_min | 2.033333333333333 |
| median_delivery_min | 95.6 |
| fog_mornings | 1 |
| burnoff_error_min | {"goes": 15, "om": 90} |
| decision | "do not build (forecast is good enough)" |

only 7 daytime days logged; the decision needs ≥ 10

Decision rule: build the GOES job if GOES is right in ≥ 70 % of its disagreements with the forecast at SFO/OAK and the median latency is ≤ 15 min.
