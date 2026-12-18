# GOES fog POC — running report

Updated 2026-12-18T05:36+00:00. Daytime (9 am–5 pm Pacific) scans only.

| metric | value |
|---|---|
| days | 6 |
| cell_times | 2464 |
| agreement | 0.8271103896103896 |
| station_disagreements | 15 |
| goes_right_share | 0.4 |
| om_right_share | 0.6 |
| median_latency_min | 2.025 |
| median_delivery_min | 96.7 |
| fog_mornings | 1 |
| burnoff_error_min | {"goes": 15, "om": 90} |
| decision | "do not build (forecast is good enough)" |

only 6 daytime days logged; the decision needs ≥ 10

Decision rule: build the GOES job if GOES is right in ≥ 70 % of its disagreements with the forecast at SFO/OAK and the median latency is ≤ 15 min.
