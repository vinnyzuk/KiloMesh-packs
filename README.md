# KiloMesh offline packs

Per-state offline downloads for the RKiloMesh app, published as GitHub Release files:

- `<state>-routing.zip`: Valhalla road-routing tiles (motorcycle routing, turn-by-turn). Cut from one Australia-wide build, so tiles on a state border are identical in both packs and routes run across borders when both are installed.
- `<state>-map.pmtiles`: street map (OpenMapTiles schema, zoom 0 to 14) for MapLibre.
- `packs.json`: the catalogue the app reads from `releases/latest/download/packs.json`.

States: qld, nsw, act, vic, tas, sa, wa, nt.

## Data licence and attribution

Map and routing data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), available under the [Open Database Licence (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/). These packs are Produced Works / derivative databases of OpenStreetMap; the source extract is from [Geofabrik](https://download.geofabrik.de/australia-oceania/australia.html). Ocean and coastline polygons come from [osmdata.openstreetmap.de](https://osmdata.openstreetmap.de/) (also © OpenStreetMap contributors, ODbL). Low-zoom map layers use [Natural Earth](https://www.naturalearthdata.com/) (public domain). Built with [Valhalla](https://github.com/valhalla/valhalla) and [Planetiler](https://github.com/onthegomap/planetiler).

Any app or map showing this data must show "© OpenStreetMap contributors".

## Rebuilding

```
tools/build_packs.sh            # WORK=~/ridelink-packs-build by default; re-runnable
```

Needs Docker, about 40 GB free disk and ideally 16 GB RAM. Then upload everything in `$WORK/out` to a new release.
