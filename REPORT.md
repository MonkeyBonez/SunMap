# GOES fog POC — running report

Updated 2026-12-30T02:46+00:00. Daytime (9 am–5 pm Pacific) scans only.

| metric | value |
|---|---|
| days | 14 |
| cell_times | 8544 |
| agreement | 0.7539794007490637 |
| station_disagreements | 75 |
| goes_right_share | 0.4 |
| om_right_share | 0.6 |
| median_latency_min | 1.9333333333333333 |
| median_delivery_min | 96.0 |
| fog_mornings | 2 |
| burnoff_error_min | {"goes": 15, "om": 45.0} |
| decision | "do not build (forecast is good enough)" |



Decision rule: build the GOES job if GOES is right in ≥ 70 % of its disagreements with the forecast at SFO/OAK and the median latency is ≤ 15 min.
