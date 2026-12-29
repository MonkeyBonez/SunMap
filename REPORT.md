# GOES fog POC — running report

Updated 2026-12-29T07:22+00:00. Daytime (9 am–5 pm Pacific) scans only.

| metric | value |
|---|---|
| days | 13 |
| cell_times | 8064 |
| agreement | 0.7393353174603174 |
| station_disagreements | 75 |
| goes_right_share | 0.4 |
| om_right_share | 0.6 |
| median_latency_min | 1.9333333333333333 |
| median_delivery_min | 95.3 |
| fog_mornings | 2 |
| burnoff_error_min | {"goes": 15, "om": 45.0} |
| decision | "do not build (forecast is good enough)" |



Decision rule: build the GOES job if GOES is right in ≥ 70 % of its disagreements with the forecast at SFO/OAK and the median latency is ≤ 15 min.
