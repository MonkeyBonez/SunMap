# GOES fog POC — running report

Updated 2027-01-01T02:51+00:00. Daytime (9 am–5 pm Pacific) scans only.

| metric | value |
|---|---|
| days | 14 |
| cell_times | 8416 |
| agreement | 0.7280180608365019 |
| station_disagreements | 79 |
| goes_right_share | 0.4430379746835443 |
| om_right_share | 0.5569620253164557 |
| median_latency_min | 1.9166666666666667 |
| median_delivery_min | 97.7 |
| fog_mornings | 1 |
| burnoff_error_min | {"goes": null, "om": 0} |
| decision | "do not build (forecast is good enough)" |



Decision rule: build the GOES job if GOES is right in ≥ 70 % of its disagreements with the forecast at SFO/OAK and the median latency is ≤ 15 min.
