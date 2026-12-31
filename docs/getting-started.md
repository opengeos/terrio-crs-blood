# Quick Start

## Point Transformations

Transform coordinates with `blood run terrio_crs.main --` (or the compiled `./terrio-crs` binary):

```sh
# WGS 84 (EPSG:4326) to Web Mercator (EPSG:3857)
blood run terrio_crs.main -- EPSG:4326 --to EPSG:3857 -122.4194 37.7749

# UTM Zone 10N (EPSG:32610) to WGS 84
blood run terrio_crs.main -- EPSG:32610 --to EPSG:4326 699960 3900000

# OSGB36 British National Grid (EPSG:27700) to WGS 84 (7-parameter Helmert)
blood run terrio_crs.main -- EPSG:27700 --to EPSG:4326 530000 180000

# Compound CRS (Amersfoort RD New + NAP height, EPSG:7415) to WGS 84
blood run terrio_crs.main -- EPSG:7415 --to EPSG:4326 122096.81 486744.86 12.5
```

## Batch Stdin Mode

Omit the coordinates to read whitespace-separated `x y` or `x y z` lines from stdin (up to 16 MiB; blank lines and `#` comments are skipped):

```sh
printf "# sample points\n0 0\n-122.4194 37.7749 15.0\n" \
  | blood run terrio_crs.main -- EPSG:4326 --to EPSG:3857
```

## Bounding Box Transformation

Use `--bounds <MIN_X> <MIN_Y> <MAX_X> <MAX_Y>` to transform a 2D bounding box with 21 densified interior points per edge, including antimeridian and enclosed-pole detection:

```sh
# Antarctic Polar Stereographic box enclosing the South Pole
blood run terrio_crs.main -- EPSG:3031 --to EPSG:4326 --bounds -1000000 -1000000 1000000 1000000
```

## Format Conversion & Inspection

```sh
# Inspect CRS metadata, ellipsoid, datum ops, area of use, and vertical component
blood run terrio_crs.main -- --info EPSG:7415

# Export to WKT1, WKT2:2019, PROJJSON v0.7, PROJ4, or GeoTIFF GeoKeys
blood run terrio_crs.main -- --to-wkt2 EPSG:2154
blood run terrio_crs.main -- --to-projjson EPSG:32610
blood run terrio_crs.main -- --to-geokeys EPSG:32610

# Identify an untagged PROJ string or WKT definition
blood run terrio_crs.main -- --identify "+proj=utm +zone=10 +datum=WGS84 +units=m"
```

## Run the Browser Demo

```sh
blood build terrio_crs_wasm --target wasm32-unknown-unknown --emit cdylib -o web/terrio_crs.wasm
python3 -m http.server 8000 --directory web
```

Open `http://localhost:8000` in your browser to test live coordinate transformations running completely client-side in WebAssembly.
