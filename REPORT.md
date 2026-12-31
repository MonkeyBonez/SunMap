# GOES fog POC — running report

Updated 2026-12-31T21:26+00:00. Daytime (9 am–5 pm Pacific) scans only.

| metric | value |
|---|---|
| days | 16 |
| cell_times | 9024 |
| agreement | 0.7420212765957447 |
| station_disagreements | 81 |
| goes_right_share | 0.4444444444444444 |
| om_right_share | 0.5555555555555556 |
| median_latency_min | 1.9166666666666667 |
| median_delivery_min | 97.2 |
| fog_mornings | 2 |
| burnoff_error_min | {"goes": 15, "om": 45.0} |
| decision | "do not build (forecast is good enough)" |



Decision rule: build the GOES job if GOES is right in ≥ 70 % of its disagreements with the forecast at SFO/OAK and the median latency is ≤ 15 min.
