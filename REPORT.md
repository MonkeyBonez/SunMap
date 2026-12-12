# GOES fog POC — running report

Updated 2026-12-12T07:46+00:00. Daytime (9 am–5 pm Pacific) scans only.

| metric | value |
|---|---|
| days | 7 |
| cell_times | 2112 |
| agreement | 0.7012310606060606 |
| station_disagreements | 16 |
| goes_right_share | 0.1875 |
| om_right_share | 0.8125 |
| median_latency_min | 1.925 |
| median_delivery_min | 101.9 |
| fog_mornings | 0 |
| burnoff_error_min | {"goes": null, "om": null} |
| decision | "do not build (forecast is good enough)" |

only 7 daytime days logged; the decision needs ≥ 10

Decision rule: build the GOES job if GOES is right in ≥ 70 % of its disagreements with the forecast at SFO/OAK and the median latency is ≤ 15 min.
