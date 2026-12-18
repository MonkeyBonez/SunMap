# GOES fog POC — running report

Updated 2026-12-18T23:45+00:00. Daytime (9 am–5 pm Pacific) scans only.

| metric | value |
|---|---|
| days | 7 |
| cell_times | 3168 |
| agreement | 0.7512626262626263 |
| station_disagreements | 24 |
| goes_right_share | 0.4583333333333333 |
| om_right_share | 0.5416666666666666 |
| median_latency_min | 2.0166666666666666 |
| median_delivery_min | 96.7 |
| fog_mornings | 1 |
| burnoff_error_min | {"goes": 15, "om": 90} |
| decision | "do not build (forecast is good enough)" |

only 7 daytime days logged; the decision needs ≥ 10

Decision rule: build the GOES job if GOES is right in ≥ 70 % of its disagreements with the forecast at SFO/OAK and the median latency is ≤ 15 min.
