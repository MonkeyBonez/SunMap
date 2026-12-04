# GOES fog POC — running report

Updated 2026-12-04T22:35+00:00. Daytime (9 am–5 pm Pacific) scans only.

| metric | value |
|---|---|
| days | 12 |
| cell_times | 4000 |
| agreement | 0.62575 |
| station_disagreements | 75 |
| goes_right_share | 0.4 |
| om_right_share | 0.6 |
| median_latency_min | 1.95 |
| median_delivery_min | 101.9 |
| fog_mornings | 0 |
| burnoff_error_min | {"goes": null, "om": null} |
| decision | "do not build (forecast is good enough)" |



Decision rule: build the GOES job if GOES is right in ≥ 70 % of its disagreements with the forecast at SFO/OAK and the median latency is ≤ 15 min.
