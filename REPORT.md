# GOES fog POC — running report

Updated 2026-12-27T19:52+00:00. Daytime (9 am–5 pm Pacific) scans only.

| metric | value |
|---|---|
| days | 12 |
| cell_times | 7360 |
| agreement | 0.7197010869565217 |
| station_disagreements | 74 |
| goes_right_share | 0.40540540540540543 |
| om_right_share | 0.5945945945945946 |
| median_latency_min | 1.9166666666666667 |
| median_delivery_min | 95.3 |
| fog_mornings | 2 |
| burnoff_error_min | {"goes": 15, "om": 45.0} |
| decision | "do not build (forecast is good enough)" |



Decision rule: build the GOES job if GOES is right in ≥ 70 % of its disagreements with the forecast at SFO/OAK and the median latency is ≤ 15 min.
