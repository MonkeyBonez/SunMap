# GOES fog POC — running report

Updated 2026-12-22T20:53+00:00. Daytime (9 am–5 pm Pacific) scans only.

| metric | value |
|---|---|
| days | 8 |
| cell_times | 4352 |
| agreement | 0.6645220588235294 |
| station_disagreements | 48 |
| goes_right_share | 0.5 |
| om_right_share | 0.5 |
| median_latency_min | 1.95 |
| median_delivery_min | 94.7 |
| fog_mornings | 2 |
| burnoff_error_min | {"goes": 15, "om": 45.0} |
| decision | "do not build (forecast is good enough)" |

only 8 daytime days logged; the decision needs ≥ 10

Decision rule: build the GOES job if GOES is right in ≥ 70 % of its disagreements with the forecast at SFO/OAK and the median latency is ≤ 15 min.
