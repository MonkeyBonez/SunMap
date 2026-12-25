# GOES fog POC — running report

Updated 2026-12-25T20:38+00:00. Daytime (9 am–5 pm Pacific) scans only.

| metric | value |
|---|---|
| days | 10 |
| cell_times | 6048 |
| agreement | 0.6911375661375662 |
| station_disagreements | 65 |
| goes_right_share | 0.4307692307692308 |
| om_right_share | 0.5692307692307692 |
| median_latency_min | 1.9 |
| median_delivery_min | 95.6 |
| fog_mornings | 2 |
| burnoff_error_min | {"goes": 15, "om": 45.0} |
| decision | "do not build (forecast is good enough)" |



Decision rule: build the GOES job if GOES is right in ≥ 70 % of its disagreements with the forecast at SFO/OAK and the median latency is ≤ 15 min.
