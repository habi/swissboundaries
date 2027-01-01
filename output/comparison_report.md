Generated: 2027-01-01 09:41:17 UTC

## Dataset Overview

| Metric                         | Value |
|--------------------------------|------:|
| Total Swisstopo municipalities |  2111 |
| Matched in OSM                 |  2108 |
| Missing in OSM                 |     3 |
| Only in OSM (not in Swisstopo) |    17 |

## Accuracy Metrics (for matched municipalities)

| Metric                    | Value  |
|---------------------------|--------|
| Mean IoU                  | 0.9997 |
| Median IoU                | 1.0000 |
| Mean area difference      | 0.025% |
| Mean symmetric difference | 0.029% |
| Mean Hausdorff distance   | 2.8412 |

## Quality Distribution

| Quality    | Count | Percentage |
|------------|-------|-----------:|
| IoU ≥ 0.98 |  2105 |     99.858 |
| IoU ≥ 0.95 |     1 |      0.047 |
| IoU ≥ 0.90 |     0 |      0.000 |
| IoU < 0.90 |     2 |      0.095 |

## Historical Comparison (vs 2026-12-31)

| Metric                           | Value   |
|----------------------------------|---------|
| Previous mean IoU                |   0.999 |
| Current mean IoU                 |   1.000 |
| Change                           |  +0.000 |
| Previous mean area difference    |   0.069% |
| Current mean area difference     |   0.025% |
| Area difference change           |  -0.044% |
| Previous mean Hausdorff distance |  10.198 |
| Current mean Hausdorff distance  |   2.841 |
| Hausdorff change                 |  -7.356 |

## Worst 10 Matches (by IoU)

| name         |   bfs_nummer |      iou |   area_diff_pct |
|:-------------|-------------:|---------:|----------------:|
| Gimel        |         5428 | 0.736275 |       26.3723   |
| Lucens       |         5675 | 0.795312 |       20.4686   |
| Stalden (VS) |         6293 | 0.968272 |        0.506057 |
| Eschenz      |         4806 | 0.982138 |        1.54071  |
| Staldenried  |         6294 | 0.984012 |        0.769497 |
| Bister       |         6172 | 0.992974 |        0.217409 |
| Bettmeralp   |         6205 | 0.993886 |        0.266716 |
| Inden        |         6109 | 0.995129 |        0.207253 |
| Tannay       |         5729 | 0.996283 |        0.272855 |
| Varen        |         6116 | 0.996337 |        0.155471 |

## Most Improved (if historical data available)

| name           |   bfs_nummer |   prev_iou |   curr_iou |   improvement |   relation |
|:---------------|-------------:|-----------:|-----------:|--------------:|-----------:|
| Visp           |         6297 |   0.263001 |   0.999997 |    0.736996   |    1685398 |
| Weggis         |         1069 |   0.828151 |   0.999998 |    0.171846   |    1682929 |
| Brig-Glis      |         6002 |   0.995935 |   0.999998 |    0.00406267 |    1685283 |
| Ernen          |         6056 |   0.996704 |   0.999997 |    0.0032937  |    1685300 |
| Naters         |         6007 |   0.996997 |   0.999999 |    0.00300191 |    1685345 |
| Visperterminen |         6298 |   0.994515 |   0.997465 |    0.00295024 |    1685399 |
| Grengiols      |         6177 |   0.995491 |   0.997285 |    0.00179474 |    1685311 |
| Binn           |         6054 |   0.998649 |   0.999997 |    0.00134839 |    1685275 |

## Most Deteriorated (if historical data available)

No significant deteriorations detected.

## BFS numbers only in Swisstopo (missing in OSM) (showing first 20):
| name              |   bfs_nummer |
|:------------------|-------------:|
| La Vallée de Joux |         5940 |
| Mathod-Suscévaz   |         5941 |
| Unnergoms         |         6078 |

## BFS numbers only in OSM (not in Swisstopo) (showing first 20):

| name                            |   bfs_nummer |   relation |
|:--------------------------------|-------------:|-----------:|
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
| Thunersee                       |         9073 |    1682683 |
| Brienzersee                     |         9089 |    1682392 |
| Bielersee (BE)                  |         9149 |    1682381 |
| Bielersee (NE)                  |         9150 |    1685453 |
| Lac de Neuchâtel (BE)           |         9152 |   18625441 |
| Lac de Neuchâtel (NE)           |         9155 |    1685500 |