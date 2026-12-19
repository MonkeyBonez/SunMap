# GOES fog POC — running report

Updated 2026-12-19T22:17+00:00. Daytime (9 am–5 pm Pacific) scans only.

| metric | value |
|---|---|
| days | 7 |
| cell_times | 3424 |
| agreement | 0.677570093457944 |
| station_disagreements | 22 |
| goes_right_share | 0.36363636363636365 |
| om_right_share | 0.6363636363636364 |
| median_latency_min | 1.9916666666666667 |
| median_delivery_min | 95.5 |
| fog_mornings | 1 |
| burnoff_error_min | {"goes": 15, "om": 90} |
| decision | "do not build (forecast is good enough)" |

only 7 daytime days logged; the decision needs ≥ 10

Decision rule: build the GOES job if GOES is right in ≥ 70 % of its disagreements with the forecast at SFO/OAK and the median latency is ≤ 15 min.
