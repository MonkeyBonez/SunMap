# GOES fog POC — running report

Updated 2026-11-29T03:07+00:00. Daytime (9 am–5 pm Pacific) scans only.

| metric | value |
|---|---|
| days | 14 |
| cell_times | 4320 |
| agreement | 0.6819444444444445 |
| station_disagreements | 70 |
| goes_right_share | 0.4142857142857143 |
| om_right_share | 0.5857142857142857 |
| median_latency_min | 2.0166666666666666 |
| median_delivery_min | 98.0 |
| fog_mornings | 0 |
| burnoff_error_min | {"goes": null, "om": null} |
| decision | "do not build (forecast is good enough)" |



Decision rule: build the GOES job if GOES is right in ≥ 70 % of its disagreements with the forecast at SFO/OAK and the median latency is ≤ 15 min.
