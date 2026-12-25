# GOES fog POC — running report

Updated 2026-12-25T01:26+00:00. Daytime (9 am–5 pm Pacific) scans only.

| metric | value |
|---|---|
| days | 9 |
| cell_times | 5696 |
| agreement | 0.6729283707865169 |
| station_disagreements | 65 |
| goes_right_share | 0.4307692307692308 |
| om_right_share | 0.5692307692307692 |
| median_latency_min | 1.9166666666666667 |
| median_delivery_min | 95.8 |
| fog_mornings | 2 |
| burnoff_error_min | {"goes": 15, "om": 45.0} |
| decision | "do not build (forecast is good enough)" |

only 9 daytime days logged; the decision needs ≥ 10

Decision rule: build the GOES job if GOES is right in ≥ 70 % of its disagreements with the forecast at SFO/OAK and the median latency is ≤ 15 min.
