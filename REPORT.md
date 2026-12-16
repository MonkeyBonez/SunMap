# GOES fog POC — running report

Updated 2026-12-16T22:40+00:00. Daytime (9 am–5 pm Pacific) scans only.

| metric | value |
|---|---|
| days | 6 |
| cell_times | 1760 |
| agreement | 0.8045454545454546 |
| station_disagreements | 11 |
| goes_right_share | 0.2727272727272727 |
| om_right_share | 0.7272727272727273 |
| median_latency_min | 2.1 |
| median_delivery_min | 95.5 |
| fog_mornings | 0 |
| burnoff_error_min | {"goes": null, "om": null} |
| decision | "do not build (forecast is good enough)" |

only 6 daytime days logged; the decision needs ≥ 10

Decision rule: build the GOES job if GOES is right in ≥ 70 % of its disagreements with the forecast at SFO/OAK and the median latency is ≤ 15 min.
