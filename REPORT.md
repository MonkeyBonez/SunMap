# GOES fog POC — running report

Updated 2026-12-17T23:41+00:00. Daytime (9 am–5 pm Pacific) scans only.

| metric | value |
|---|---|
| days | 7 |
| cell_times | 2496 |
| agreement | 0.8293269230769231 |
| station_disagreements | 15 |
| goes_right_share | 0.4 |
| om_right_share | 0.6 |
| median_latency_min | 2.0166666666666666 |
| median_delivery_min | 96.3 |
| fog_mornings | 1 |
| burnoff_error_min | {"goes": 15, "om": 90} |
| decision | "do not build (forecast is good enough)" |

only 7 daytime days logged; the decision needs ≥ 10

Decision rule: build the GOES job if GOES is right in ≥ 70 % of its disagreements with the forecast at SFO/OAK and the median latency is ≤ 15 min.
