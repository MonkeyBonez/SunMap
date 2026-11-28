# GOES fog POC — running report

Updated 2026-11-28T22:10+00:00. Daytime (9 am–5 pm Pacific) scans only.

| metric | value |
|---|---|
| days | 16 |
| cell_times | 5152 |
| agreement | 0.6779891304347826 |
| station_disagreements | 84 |
| goes_right_share | 0.40476190476190477 |
| om_right_share | 0.5952380952380952 |
| median_latency_min | 2.0 |
| median_delivery_min | 99.1 |
| fog_mornings | 1 |
| burnoff_error_min | {"goes": 90, "om": 30} |
| decision | "do not build (forecast is good enough)" |



Decision rule: build the GOES job if GOES is right in ≥ 70 % of its disagreements with the forecast at SFO/OAK and the median latency is ≤ 15 min.
