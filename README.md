# poimap-data

Offline map packs for POI Map, an Android Auto map of campgrounds, hikes and bushwalks, and lookouts. This
repository holds release files only: one release per data version (`data-<YYYYMMDD>`), and the app reads
`releases/latest/download/packs.json`.

| File | Contents |
|---|---|
| `<STATE>-basemap.pmtiles` | Basemap vector tiles for the state, zoom 0–14 (Protomaps daily build) |
| `<STATE>-overlay.pmtiles` | Road-condition classes (sealed, 2WD dirt, 4WD if wet, 4WD only, 4WD challenging) and section starts |
| `<STATE>-pois.json.gz` | Campgrounds, hikes and bushwalks, and lookouts, with their access-road class |
| `<STATE>-graph.bin.gz` | Offline routing graph |
| `packs.json` | Manifest: data version, source dates, file sizes and SHA-256 hashes |

States: ACT, NSW, VIC, QLD, SA, WA, TAS, NT.

## Licence and attribution

The packs contain information from OpenStreetMap, © OpenStreetMap contributors, which is made available under the
[Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/). See
<https://www.openstreetmap.org/copyright>. The packs are derived databases and are made available under the same
licence.

Basemap tiles come from the [Protomaps](https://protomaps.com) daily build, which is derived from OpenStreetMap.
Road classes, POIs and routing graphs are built from the [Geofabrik](https://download.geofabrik.de) Australia
extract with [Planetiler](https://github.com/onthegomap/planetiler) and cut per state with
[go-pmtiles](https://github.com/protomaps/go-pmtiles).

Road conditions come from OpenStreetMap tags and can be wrong or out of date. Check local conditions before you
drive, especially on 4WD tracks.
