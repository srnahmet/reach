# Reach · Accessibility Prototype

**What can you reach in a ten-minute drive when a road closes?**

[Open the interactive map](https://srnahmet.github.io/reach/) · [Download the standalone app](https://raw.githubusercontent.com/srnahmet/reach/main/index.html)

Reach compares the road network reachable from a single starting point in Ankara or Istanbul. A two-dimensional map shows where access changes. A rotating 3D view lets you switch between terrain and additional driving time. All calculations run locally in the browser. No account, API key or routing server is required.

## Try the Golden Horn crossing

1. Choose **Istanbul** and keep **Karaköy** as the starting point. Set the lower clock to **10 min**. Turn off **Bridge closures** and **Traffic** in the legend.
2. Turn **Traffic** back on. It restores the last hour, initially 18:00. In this model the reachable network shrinks from **612.6 km** to **202.3 km** at 18:00 on a weekday.
3. Turn **Bridge closures** back on to restore both closures. Select **Same time · open** under **Compare loss to**. The reachable network falls to **120.2 km**. The extra loss of **40.6%** isolates the effect of closing the bridges at 18:00.
4. Switch between **Free flow** and **Evening** with closures still active to see the traffic effect on that same network. Use the small play button by the hour slider to follow a weekday. The lower play button animates a single trip.

5. With both closures on, select **Show detour to Sirkeci**. The yellow line follows a route through the open network. Switch to **3D Viewer** or press **Replay route** to follow it again. Click another road to compare travel times to a different destination. The dashed blue line shows the reference route.

### Beyond the ten-minute limit

The two switches recalculate the network. Click a colour label to hide or show that layer without changing any travel times. These settings carry over between 2D and 3D. The comparison menu only changes the percentage and reference route.

Copper marks the 410.3 km that weekday traffic alone pushes beyond ten minutes. Those roads stay copper when the bridges close. The red closure markings take priority.

What happened to the additional 82.1 km that left the reachable network at 18:00? Each segment in the original ten-minute network is counted once.

| Map colour | Road length | Meaning |
| --- | ---: | --- |
| 🟠 Detour delay | 79.1 km | A route still exists, but the journey takes longer than ten minutes. |
| ⚪ No route | 1.0 km | No route remains from the origin within the modelled network. |
| 🔴 Closed | 2.0 km | These segments are explicitly closed in this scenario. |

Red lines mark the full closure. Only the part reachable at the same hour with all roads open counts towards the loss. A white segment may have a route outside the study window.

The Karaköy–Sirkeci journey is an example of a delay. At the same departure hour, the estimated drive changes from **6 min 57 s** to **37 min 22 s**. The animation is accelerated. The time display gives the full journey even when it exceeds the accessibility limit.

## Isolate a closure in Ankara

Ankara uses fixed road-class speeds throughout. From **YDA Center**, toggle **Konya Road** at ten minutes. The accessible network changes from **545.5 km** to **529.4 km**, a loss of **16.1 km**. Ankara has no departure-hour controls.

### Reading the numbers

| Comparison | Question |
| --- | --- |
| Free flow · open | How much road length could be reached at the assumed road-class speeds? |
| Selected hour · open | How much is reachable under this traffic profile? |
| Selected hour · closures | What remains reachable after rerouting around the marked sections? |

Hourly comparisons are available in Istanbul only. The headline percentage is the reduction in **reachable road kilometres** relative to the selected baseline. It measures neither land area nor population. A closure can change a route without changing the total at a particular time limit.

Terrain starts at 3× vertical exaggeration. Delay uses the extra minutes to each node compared with open roads in free flow, regardless of the comparison menu. Height is capped at ten minutes. Click a node for the actual estimate. Unreachable nodes stay at the base.

## Architecture

```mermaid
flowchart LR
  A[OSM extracts] --> B[Directed road graph]
  C[Istanbul hourly profiles] --> D[Edge travel times]
  B --> D
  E[Closure switches] --> F[Dijkstra search]
  D --> F
  F --> G[Arrival times and routes]
  G --> H[React controls and chart]
  G --> I[Canvas map]
  G --> J[Perspective network viewer]
  K[Terrain samples] --> J
```

**Preparation.** Offline processing clips each city to a 14 × 12 km window and projects coordinates into local metres. It preserves one-way restrictions, assigns road-class speeds and marks the closure groups. Elevation is sampled at road vertices. The compiled page embeds the datasets, fonts and renderer.

**Routing.** Each directed edge costs its length in metres multiplied by 3.6, divided by its base speed in km/h, then multiplied by the hourly travel-time factor when the Istanbul traffic layer is active. Closed edges are skipped. A binary heap drives Dijkstra’s algorithm. Predecessors reconstruct paths for clicked destinations.

**Playback.** Each segment contributes its length once its midpoint can be reached from an allowed direction. Cumulative per-second totals make it possible to scrub the animation without rerunning the searches. Divided carriageways count separately. React controls scenario state. Canvas draws the map and projects the same vertices through an orbiting perspective camera.

## Data and reuse

| Input | Provenance and treatment |
| --- | --- |
| Streets, buildings and water | © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). [Geofabrik Türkiye](https://download.geofabrik.de/europe/turkey.html) for Ankara, [BBBike Istanbul](https://download.bbbike.org/osm/bbbike/Istanbul/) for the Golden Horn. |
| Istanbul traffic | [İstanbul Metropolitan Municipality, January 2024](https://data.ibb.gov.tr/dataset/3ee6d744-5da2-40c8-9cd6-0e3e41f1928f/resource/7d9cbf11-f4b8-464d-bb3a-642b79e8b32b/download/traffic_density_202401.csv). Contains public sector information licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). [İBB Open Data Licence](https://data.ibb.gov.tr/license). Hourly observations were filtered, aggregated and converted to relative travel times. |
| Ankara travel times | Fixed road-class assumptions of 12–66 km/h. No hourly traffic data or synthetic congestion profile is used. |
| Terrain | [Mapzen Terrain Tiles, Skadi](https://registry.opendata.aws/terrain-tiles/). SRTM data courtesy of the U.S. Geological Survey. [Source credits](https://github.com/tilezen/joerd/blob/master/docs/attribution.md). |

The derived OSM databases are available under ODbL 1.0 as [Ankara](ankara.json) and [Istanbul](map.json). The `points` array stores local metre coordinates. Each entry in `roads` contains speed, one-way flag, closure bit and a sequence of point indices. [Terrain samples](elevations.json) are indexed by the same point IDs and encoded as base64 little-endian signed 16-bit metres. Preserve attribution and observe the applicable share-alike requirements when redistributing databases.

Istanbul uses 239 grid cells with enough weekday observations. We exclude January 1, weekends and samples with fewer than three vehicles. Each hour needs at least eight valid records. The median overnight speed divided by the hourly median speed gives a multiplier with a minimum of one. Missing cells use the hourly median multiplier across the grid.

## Limits and distribution

Closures are hypothetical. The model holds speeds constant during a trip and does not predict queues caused by diverted traffic. It omits signal timing, turn restrictions and routes outside the study window. Ground elevations can differ from bridge decks and tunnels. Results are for exploration, not navigation.

This repository contains the compiled browser release and data downloads. The development source is private. The data licences do not grant rights to the application code. See [third-party notices](NOTICES.txt) for the libraries, icons and fonts.

