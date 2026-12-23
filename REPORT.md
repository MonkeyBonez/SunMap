# GOES fog POC — running report

Updated 2026-12-23T20:46+00:00. Daytime (9 am–5 pm Pacific) scans only.

| metric | value |
|---|---|
| days | 9 |
| cell_times | 4832 |
| agreement | 0.6957781456953642 |
| station_disagreements | 48 |
| goes_right_share | 0.5 |
| om_right_share | 0.5 |
| median_latency_min | 1.95 |
| median_delivery_min | 91.3 |
| fog_mornings | 2 |
| burnoff_error_min | {"goes": 15, "om": 45.0} |
| decision | "do not build (forecast is good enough)" |

only 9 daytime days logged; the decision needs ≥ 10

Decision rule: build the GOES job if GOES is right in ≥ 70 % of its disagreements with the forecast at SFO/OAK and the median latency is ≤ 15 min.
