Generated: 2026-12-31 09:19:34 UTC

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
| Mean IoU                  | 0.9993 |
| Median IoU                | 1.0000 |
| Mean area difference      | 0.069% |
| Mean symmetric difference | 0.073% |
| Mean Hausdorff distance   | 10.1976 |

## Quality Distribution

| Quality    | Count | Percentage |
|------------|-------|-----------:|
| IoU ≥ 0.98 |  2102 |     99.763 |
| IoU ≥ 0.95 |     1 |      0.047 |
| IoU ≥ 0.90 |     0 |      0.000 |
| IoU < 0.90 |     4 |      0.190 |

## Historical Comparison (vs 2026-12-30)

| Metric                           | Value   |
|----------------------------------|---------|
| Previous mean IoU                |   0.999 |
| Current mean IoU                 |   0.999 |
| Change                           |  +0.000 |
| Previous mean area difference    |   0.073% |
| Current mean area difference     |   0.069% |
| Area difference change           |  -0.005% |
| Previous mean Hausdorff distance |  10.601 |
| Current mean Hausdorff distance  |  10.198 |
| Hausdorff change                 |  -0.404 |

## Worst 10 Matches (by IoU)

| name           |   bfs_nummer |      iou |   area_diff_pct |
|:---------------|-------------:|---------:|----------------:|
| Visp           |         6297 | 0.263001 |       73.6998   |
| Gimel          |         5428 | 0.736275 |       26.3723   |
| Lucens         |         5675 | 0.795312 |       20.4686   |
| Weggis         |         1069 | 0.828151 |       17.1847   |
| Stalden (VS)   |         6293 | 0.968272 |        0.506057 |
| Eschenz        |         4806 | 0.982138 |        1.54071  |
| Staldenried    |         6294 | 0.984012 |        0.769497 |
| Bister         |         6172 | 0.992974 |        0.217409 |
| Bettmeralp     |         6205 | 0.993886 |        0.266716 |
| Visperterminen |         6298 | 0.994515 |        0.35265  |

## Most Improved (if historical data available)

| name            |   bfs_nummer |   prev_iou |   curr_iou |   improvement |   relation |
|:----------------|-------------:|-----------:|-----------:|--------------:|-----------:|
| Obergerlafingen |         2528 |   0.945598 |   0.999988 |    0.0543908  |    1683562 |
| Gerlafingen     |         2519 |   0.957437 |   0.999991 |    0.0425539  |    1683508 |
| Dozwil          |         4406 |   0.998126 |   0.999986 |    0.00186048 |    1684514 |

## Most Deteriorated (if historical data available)

No significant deteriorations detected.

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