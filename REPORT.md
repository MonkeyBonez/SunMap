# GOES fog POC — running report

Updated 2026-12-31T02:50+00:00. Daytime (9 am–5 pm Pacific) scans only.

| metric | value |
|---|---|
| days | 15 |
| cell_times | 8672 |
| agreement | 0.7400830258302583 |
| station_disagreements | 80 |
| goes_right_share | 0.4375 |
| om_right_share | 0.5625 |
| median_latency_min | 1.9333333333333333 |
| median_delivery_min | 97.0 |
| fog_mornings | 2 |
| burnoff_error_min | {"goes": 15, "om": 45.0} |
| decision | "do not build (forecast is good enough)" |



Decision rule: build the GOES job if GOES is right in ≥ 70 % of its disagreements with the forecast at SFO/OAK and the median latency is ≤ 15 min.
