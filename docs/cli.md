# Command Line (CLI)

The CLI in `src/main.blood` mirrors `terrio crs <SRC> --to <DST> <X> <Y> [Z]`. Run it via `blood run terrio_crs.main -- ...` or build a standalone binary with `blood build terrio_crs.main -o terrio-crs`.

## Usage

```text
terrio-crs <SRC> --to <DST> [--epoch <YEAR>] [--grid-dir <DIR>] [--authority-order] <X> <Y> [Z]
terrio-crs <SRC> --to <DST> [--grid-dir <DIR>] --bounds <MIN_X> <MIN_Y> <MAX_X> <MAX_Y>
terrio-crs <SRC> --to <DST> [--epoch <YEAR>] [--grid-dir <DIR>] [--authority-order]   (stdin)
terrio-crs --info <CRS> [<CRS>...]
terrio-crs --identify <CRS>
terrio-crs --to-wkt1 <CRS>
terrio-crs --to-wkt2 <CRS>
terrio-crs --to-projjson <CRS>
terrio-crs --to-proj <CRS>
terrio-crs --to-geokeys <CRS>
terrio-crs --catalog-stats
terrio-crs --list
terrio-crs --help
```

## Options

| Flag | Description |
|---|---|
| `--to <DST>` | Target CRS (`EPSG:<code>`, `ESRI:<code>`, `IAU:<code>`, `+proj=...`, WKT1, WKT2, PROJJSON, or alias). |
| `--epoch <YEAR>` | Decimal year epoch for 15-parameter time-dependent Helmert pipelines (cannot be combined with `--bounds`). |
| `--grid-dir <DIR>` | Directory containing `.gsb` / `.tif` datum shift grids. |
| `--authority-order` | Honor official authority axis order (e.g. `(lat, lon)` for `EPSG:4326`) instead of GIS `(x/lon, y/lat)` order. |
| `--bounds <MIN_X> <MIN_Y> <MAX_X> <MAX_Y>` | Transform a 2D bounding box with 21 interior points per edge, antimeridian wrap detection, and enclosed-pole detection. |
| `--info <CRS>...` | Print name, authority code, kind, axis order, ellipsoid, datum ops, area of use, and vertical component. |
| `--identify <CRS>` | Match an untagged PROJ/WKT/PROJJSON definition against the embedded EPSG catalog. |
| `--to-wkt1`, `--to-wkt2`, `--to-projjson`, `--to-proj`, `--to-geokeys` | Export a CRS definition into the chosen interchange format. |
| `--catalog-stats` | Print record counts across the embedded EPSG, ESRI, and IAU 2015 catalogs. |
| `--list` | List all 41 supported `+proj=` methods and embedded catalog totals. |

## Examples

```sh
# Point transform
terrio-crs EPSG:4326 --to EPSG:3857 -122.4194 37.7749

# Authority axis order (EPSG:4326 takes lat, lon)
terrio-crs --authority-order EPSG:4326 --to EPSG:3857 37.7749 -122.4194

# Bounding box enclosing the South Pole
terrio-crs EPSG:3031 --to EPSG:4326 --bounds -1000000 -1000000 1000000 1000000

# Read coordinates from stdin (up to 16 MiB)
printf "0 0\n-122.4194 37.7749 12.5\n" | terrio-crs EPSG:4326 --to EPSG:3857

# Export Lambert-93 as WKT2:2019
terrio-crs --to-wkt2 EPSG:2154
```
