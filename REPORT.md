# GOES fog POC — running report

Updated 2026-12-24T01:33+00:00. Daytime (9 am–5 pm Pacific) scans only.

| metric | value |
|---|---|
| days | 8 |
| cell_times | 5024 |
| agreement | 0.6500796178343949 |
| station_disagreements | 60 |
| goes_right_share | 0.43333333333333335 |
| om_right_share | 0.5666666666666667 |
| median_latency_min | 1.9333333333333333 |
| median_delivery_min | 95.0 |
| fog_mornings | 2 |
| burnoff_error_min | {"goes": 15, "om": 45.0} |
| decision | "do not build (forecast is good enough)" |

only 8 daytime days logged; the decision needs ≥ 10

Decision rule: build the GOES job if GOES is right in ≥ 70 % of its disagreements with the forecast at SFO/OAK and the median latency is ≤ 15 min.
