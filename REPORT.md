# GOES fog POC — running report

Updated 2026-12-09T12:56+00:00. Daytime (9 am–5 pm Pacific) scans only.

| metric | value |
|---|---|
| days | 10 |
| cell_times | 3168 |
| agreement | 0.65625 |
| station_disagreements | 41 |
| goes_right_share | 0.36585365853658536 |
| om_right_share | 0.6341463414634146 |
| median_latency_min | 1.9 |
| median_delivery_min | 97.5 |
| fog_mornings | 0 |
| burnoff_error_min | {"goes": null, "om": null} |
| decision | "do not build (forecast is good enough)" |



Decision rule: build the GOES job if GOES is right in ≥ 70 % of its disagreements with the forecast at SFO/OAK and the median latency is ≤ 15 min.
