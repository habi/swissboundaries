Generated: 2026-12-25 06:38:52 UTC

## Dataset Overview

| Metric                         | Value |
|--------------------------------|------:|
| Total Swisstopo municipalities |  2111 |
| Matched in OSM                 |  2107 |
| Missing in OSM                 |     4 |
| Only in OSM (not in Swisstopo) |    25 |

## Accuracy Metrics (for matched municipalities)

| Metric                    | Value  |
|---------------------------|--------|
| Mean IoU                  | 0.9992 |
| Median IoU                | 1.0000 |
| Mean area difference      | 0.073% |
| Mean symmetric difference | 0.078% |
| Mean Hausdorff distance   | 10.7256 |

## Quality Distribution

| Quality    | Count | Percentage |
|------------|-------|-----------:|
| IoU ≥ 0.98 |  2100 |     99.668 |
| IoU ≥ 0.95 |     2 |      0.095 |
| IoU ≥ 0.90 |     1 |      0.047 |
| IoU < 0.90 |     4 |      0.190 |

## Historical Comparison (vs 2026-11-17)

| Metric                           | Value   |
|----------------------------------|---------|
| Previous mean IoU                |   1.000 |
| Current mean IoU                 |   0.999 |
| Change                           |  -0.001 |
| Previous mean area difference    |   0.001% |
| Current mean area difference     |   0.073% |
| Area difference change           |  +0.073% |
| Previous mean Hausdorff distance |   0.152 |
| Current mean Hausdorff distance  |  10.726 |
| Hausdorff change                 | +10.573 |

## Worst 10 Matches (by IoU)

| name            |   bfs_nummer |      iou |   area_diff_pct |
|:----------------|-------------:|---------:|----------------:|
| Visp            |         6297 | 0.263001 |       73.6998   |
| Gimel           |         5428 | 0.736275 |       26.3723   |
| Lucens          |         5675 | 0.795312 |       20.4686   |
| Weggis          |         1069 | 0.828151 |       17.1847   |
| Obergerlafingen |         2528 | 0.945598 |        5.44459  |
| Gerlafingen     |         2519 | 0.957437 |        4.03848  |
| Stalden (VS)    |         6293 | 0.968272 |        0.506057 |
| Eschenz         |         4806 | 0.982138 |        1.54071  |
| Staldenried     |         6294 | 0.984012 |        0.769497 |
| Bister          |         6172 | 0.992974 |        0.217409 |

## Most Improved (if historical data available)

No significant improvements detected.

## Most Deteriorated (if historical data available)

| name            |   bfs_nummer |   relation | osm_url                                        | boundary_diff_url                                                                     |   prev_iou |   curr_iou |   deterioration | changeset_url                                     | changeset_user   | changeset_timestamp   |
|:----------------|-------------:|-----------:|:-----------------------------------------------|:--------------------------------------------------------------------------------------|-----------:|-----------:|----------------:|:--------------------------------------------------|:-----------------|:----------------------|
| Visp            |         6297 |    1685398 | https://www.openstreetmap.org/relation/1685398 | https://www.openstreetmap.org/?mlat=46.358573&mlon=7.875795#map=16/46.358573/7.875795 |   0.999996 |   0.263001 |      0.736994   | https://www.openstreetmap.org/changeset/182831965 | SimonPoole       | 2026-05-18T13:15:55Z  |
| Gimel           |         5428 |    1684985 | https://www.openstreetmap.org/relation/1684985 | https://www.openstreetmap.org/?mlat=46.494277&mlon=6.297375#map=16/46.494277/6.297375 |   0.999996 |   0.736275 |      0.263721   | https://www.openstreetmap.org/changeset/187549245 | SimonPoole       | 2026-08-16T17:59:53Z  |
| Lucens          |         5675 |    1868686 | https://www.openstreetmap.org/relation/1868686 | https://www.openstreetmap.org/?mlat=46.700690&mlon=6.850890#map=16/46.700690/6.850890 |   0.999996 |   0.795312 |      0.204684   | https://www.openstreetmap.org/changeset/189382223 | SimonPoole       | 2026-09-22T07:09:22Z  |
| Weggis          |         1069 |    1682929 | https://www.openstreetmap.org/relation/1682929 | https://www.openstreetmap.org/?mlat=47.052463&mlon=8.437417#map=16/47.052463/8.437417 |   0.999998 |   0.828151 |      0.171846   | https://www.openstreetmap.org/changeset/181031853 | SimonPoole       | 2026-04-08T06:28:41Z  |
| Obergerlafingen |         2528 |    1683562 | https://www.openstreetmap.org/relation/1683562 | https://www.openstreetmap.org/?mlat=47.170958&mlon=7.581533#map=16/47.170958/7.581533 |   0.999989 |   0.945598 |      0.0543914  | https://www.openstreetmap.org/changeset/188478686 | habi             | 2026-09-03T15:29:00Z  |
| Gerlafingen     |         2519 |    1683508 | https://www.openstreetmap.org/relation/1683508 | https://www.openstreetmap.org/?mlat=47.170958&mlon=7.581533#map=16/47.170958/7.581533 |   0.999991 |   0.957437 |      0.0425536  | https://www.openstreetmap.org/changeset/188478686 | habi             | 2026-09-03T15:29:00Z  |
| Stalden (VS)    |         6293 |    1685379 | https://www.openstreetmap.org/relation/1685379 | https://www.openstreetmap.org/?mlat=46.239976&mlon=7.905500#map=16/46.239976/7.905500 |   0.999995 |   0.968272 |      0.0317229  | https://www.openstreetmap.org/changeset/180003125 | SimonPoole       | 2026-03-17T11:55:59Z  |
| Staldenried     |         6294 |    1685380 | https://www.openstreetmap.org/relation/1685380 | https://www.openstreetmap.org/?mlat=46.231044&mlon=7.918307#map=16/46.231044/7.918307 |   0.999997 |   0.984012 |      0.0159847  | https://www.openstreetmap.org/changeset/44224875  | nyuriks          | 2016-12-07T03:14:42Z  |
| Bister          |         6172 |    1685277 | https://www.openstreetmap.org/relation/1685277 | https://www.openstreetmap.org/?mlat=46.355119&mlon=8.081222#map=16/46.355119/8.081222 |   0.999995 |   0.992974 |      0.00702108 | https://www.openstreetmap.org/changeset/44212692  | nyuriks          | 2016-12-06T15:37:43Z  |
| Bettmeralp      |         6205 |    3411183 | https://www.openstreetmap.org/relation/3411183 | https://www.openstreetmap.org/?mlat=46.379672&mlon=8.084087#map=16/46.379672/8.084087 |   0.999997 |   0.993886 |      0.00611066 | https://www.openstreetmap.org/changeset/185094310 | SimonPoole       | 2026-07-04T14:38:25Z  |

## Most Deteriorated in Hausdorff Distance (if historical data available)

| name            |   bfs_nummer |   relation | osm_url                                        | boundary_diff_url                                                                     |   prev_hausdorff_m |   curr_hausdorff_m |   increase_m | changeset_url                                     | changeset_user   | changeset_timestamp   |
|:----------------|-------------:|-----------:|:-----------------------------------------------|:--------------------------------------------------------------------------------------|-------------------:|-------------------:|-------------:|:--------------------------------------------------|:-----------------|:----------------------|
| Visp            |         6297 |    1685398 | https://www.openstreetmap.org/relation/1685398 | https://www.openstreetmap.org/?mlat=46.358573&mlon=7.875795#map=16/46.358573/7.875795 |              0.015 |          13022.6   |    13022.6   | https://www.openstreetmap.org/changeset/182831965 | SimonPoole       | 2026-05-18T13:15:55Z  |
| Weggis          |         1069 |    1682929 | https://www.openstreetmap.org/relation/1682929 | https://www.openstreetmap.org/?mlat=47.052463&mlon=8.437417#map=16/47.052463/8.437417 |              0.015 |           1840.07  |     1840.05  | https://www.openstreetmap.org/changeset/181031853 | SimonPoole       | 2026-04-08T06:28:41Z  |
| Gimel           |         5428 |    1684985 | https://www.openstreetmap.org/relation/1684985 | https://www.openstreetmap.org/?mlat=46.494277&mlon=6.297375#map=16/46.494277/6.297375 |              0.015 |           1759.63  |     1759.61  | https://www.openstreetmap.org/changeset/187549245 | SimonPoole       | 2026-08-16T17:59:53Z  |
| Lucens          |         5675 |    1868686 | https://www.openstreetmap.org/relation/1868686 | https://www.openstreetmap.org/?mlat=46.700690&mlon=6.850890#map=16/46.700690/6.850890 |              0.015 |           1282.77  |     1282.75  | https://www.openstreetmap.org/changeset/189382223 | SimonPoole       | 2026-09-22T07:09:22Z  |
| Obergerlafingen |         2528 |    1683562 | https://www.openstreetmap.org/relation/1683562 | https://www.openstreetmap.org/?mlat=47.170958&mlon=7.581533#map=16/47.170958/7.581533 |              0.007 |            370.537 |      370.53  | https://www.openstreetmap.org/changeset/188478686 | habi             | 2026-09-03T15:29:00Z  |
| Gerlafingen     |         2519 |    1683508 | https://www.openstreetmap.org/relation/1683508 | https://www.openstreetmap.org/?mlat=47.170958&mlon=7.581533#map=16/47.170958/7.581533 |              0.015 |            370.537 |      370.522 | https://www.openstreetmap.org/changeset/188478686 | habi             | 2026-09-03T15:29:00Z  |
| Staldenried     |         6294 |    1685380 | https://www.openstreetmap.org/relation/1685380 | https://www.openstreetmap.org/?mlat=46.231044&mlon=7.918307#map=16/46.231044/7.918307 |              0.014 |            335.486 |      335.472 | https://www.openstreetmap.org/changeset/44224875  | nyuriks          | 2016-12-07T03:14:42Z  |
| Naters          |         6007 |    1685345 | https://www.openstreetmap.org/relation/1685345 | https://www.openstreetmap.org/?mlat=46.311367&mlon=7.900754#map=16/46.311367/7.900754 |              0.016 |            281.321 |      281.305 | https://www.openstreetmap.org/changeset/189380943 | SimonPoole       | 2026-09-22T06:32:46Z  |
| Stalden (VS)    |         6293 |    1685379 | https://www.openstreetmap.org/relation/1685379 | https://www.openstreetmap.org/?mlat=46.239976&mlon=7.905500#map=16/46.239976/7.905500 |              0.015 |            269.223 |      269.208 | https://www.openstreetmap.org/changeset/180003125 | SimonPoole       | 2026-03-17T11:55:59Z  |
| Visperterminen  |         6298 |    1685399 | https://www.openstreetmap.org/relation/1685399 | https://www.openstreetmap.org/?mlat=46.266565&mlon=7.955853#map=16/46.266565/7.955853 |              0.015 |            236.805 |      236.79  | https://www.openstreetmap.org/changeset/185177915 | SimonPoole       | 2026-07-06T06:39:46Z  |

## BFS numbers only in Swisstopo (missing in OSM) (showing first 20):
| name              |   bfs_nummer |
|:------------------|-------------:|
| Clairval          |          718 |
| La Vallée de Joux |         5940 |
| Mathod-Suscévaz   |         5941 |
| Unnergoms         |         6078 |

## BFS numbers only in OSM (not in Swisstopo) (showing first 20):

| name                            |   bfs_nummer |   relation |
|:--------------------------------|-------------:|-----------:|
| Reconvilier                     |          703 |    1682615 |
| Saules (BE)                     |          707 |    1682645 |
| Greppen                         |         1056 |    1682840 |
| Staatswald Galm                 |         2391 |    1683405 |
| Comunanza Cadenazzo/Monteceneri |         5391 |    1684666 |
| Comunanza Capriasca/Lugano      |         5394 |    1684667 |
| Saint-Oyens                     |         5436 |    1685139 |
| Saubraz                         |         5437 |    1685147 |
| Curtilles                       |         5669 |    1684939 |
| L'Abbaye                        |         5871 |    1685007 |
| Le Chenit                       |         5872 |    1685021 |
| Le Lieu                         |         5873 |    1685022 |
| Mathod                          |         5919 |    1685044 |
| Suscévaz                        |         5930 |    1685158 |
| Eggerberg                       |         6004 |    1685295 |
| Bellwald                        |         6052 |    1685273 |
| Fiesch                          |         6057 |    1685305 |
| Lax                             |         6061 |    1685325 |
| Baltschieder                    |         6281 |    1685272 |
| Thunersee                       |         9073 |    1682683 |