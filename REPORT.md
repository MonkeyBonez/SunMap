# GOES fog POC — running report

Updated 2027-01-02T02:44+00:00. Daytime (9 am–5 pm Pacific) scans only.

| metric | value |
|---|---|
| days | 14 |
| cell_times | 7872 |
| agreement | 0.7460619918699187 |
| station_disagreements | 71 |
| goes_right_share | 0.4225352112676056 |
| om_right_share | 0.5774647887323944 |
| median_latency_min | 1.9166666666666667 |
| median_delivery_min | 99.6 |
| fog_mornings | 1 |
| burnoff_error_min | {"goes": null, "om": 0} |
| decision | "do not build (forecast is good enough)" |



Decision rule: build the GOES job if GOES is right in ≥ 70 % of its disagreements with the forecast at SFO/OAK and the median latency is ≤ 15 min.
