# GOES fog POC — running report

Updated 2026-12-02T13:10+00:00. Daytime (9 am–5 pm Pacific) scans only.

| metric | value |
|---|---|
| days | 12 |
| cell_times | 4320 |
| agreement | 0.6587962962962963 |
| station_disagreements | 72 |
| goes_right_share | 0.4027777777777778 |
| om_right_share | 0.5972222222222222 |
| median_latency_min | 1.9666666666666666 |
| median_delivery_min | 101.9 |
| fog_mornings | 0 |
| burnoff_error_min | {"goes": null, "om": null} |
| decision | "do not build (forecast is good enough)" |



Decision rule: build the GOES job if GOES is right in ≥ 70 % of its disagreements with the forecast at SFO/OAK and the median latency is ≤ 15 min.
