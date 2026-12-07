# GOES fog POC — running report

Updated 2026-12-07T04:19+00:00. Daytime (9 am–5 pm Pacific) scans only.

| metric | value |
|---|---|
| days | 12 |
| cell_times | 3552 |
| agreement | 0.5920608108108109 |
| station_disagreements | 61 |
| goes_right_share | 0.3770491803278688 |
| om_right_share | 0.6229508196721312 |
| median_latency_min | 1.9166666666666667 |
| median_delivery_min | 97.8 |
| fog_mornings | 0 |
| burnoff_error_min | {"goes": null, "om": null} |
| decision | "do not build (forecast is good enough)" |



Decision rule: build the GOES job if GOES is right in ≥ 70 % of its disagreements with the forecast at SFO/OAK and the median latency is ≤ 15 min.
