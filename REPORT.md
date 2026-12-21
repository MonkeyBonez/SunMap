# GOES fog POC — running report

Updated 2026-12-21T05:52+00:00. Daytime (9 am–5 pm Pacific) scans only.

| metric | value |
|---|---|
| days | 6 |
| cell_times | 3648 |
| agreement | 0.6258223684210527 |
| station_disagreements | 41 |
| goes_right_share | 0.4146341463414634 |
| om_right_share | 0.5853658536585366 |
| median_latency_min | 1.95 |
| median_delivery_min | 91.6 |
| fog_mornings | 2 |
| burnoff_error_min | {"goes": 15, "om": 45.0} |
| decision | "do not build (forecast is good enough)" |

only 6 daytime days logged; the decision needs ≥ 10

Decision rule: build the GOES job if GOES is right in ≥ 70 % of its disagreements with the forecast at SFO/OAK and the median latency is ≤ 15 min.
