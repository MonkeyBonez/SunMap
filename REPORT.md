# GOES fog POC — running report

Updated 2026-12-05T04:27+00:00. Daytime (9 am–5 pm Pacific) scans only.

| metric | value |
|---|---|
| days | 12 |
| cell_times | 3648 |
| agreement | 0.6255482456140351 |
| station_disagreements | 70 |
| goes_right_share | 0.38571428571428573 |
| om_right_share | 0.6142857142857143 |
| median_latency_min | 1.975 |
| median_delivery_min | 103.7 |
| fog_mornings | 0 |
| burnoff_error_min | {"goes": null, "om": null} |
| decision | "do not build (forecast is good enough)" |



Decision rule: build the GOES job if GOES is right in ≥ 70 % of its disagreements with the forecast at SFO/OAK and the median latency is ≤ 15 min.
