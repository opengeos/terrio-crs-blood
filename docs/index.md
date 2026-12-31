# terrio-crs-blood

**terrio-crs-blood** is a pure-[Blood](https://github.com/anomalyco/blood) (`v0.0.28`) port of [terrio-crs](https://github.com/opengeos/terrio/tree/main/crates/terrio-crs): a self-contained geospatial coordinate reference system (CRS) transformation engine with zero external C/PROJ runtime dependencies.

## Highlights

- **41 `+proj=` methods** and **46 PROJ named ellipsoids**, including exact Poder-Engsager / Karney Transverse Mercator (`etmerc`), LCC 1SP/2SP, Albers, Polar/Oblique Stereographic, LAEA, Hotine Oblique Mercator, Krovak, Vincenty-geodesic AEQD, Geostationary Satellite, Orthographic, Rotated Pole (`ob_tran`), and global pseudocylindrical projections.
- **13,922 embedded CRSs** compressed with zstd and decompressed on demand via Blood's `std.compress.zstd`:
  - **8,545 EPSG CRSs** + **5,518 datum ops** + **585 compound CRSs** + **309 vertical CRSs**
  - **2,591 ESRI CRSs** (`ESRI:<code>`) + **757 datum ops**
  - **2,201 IAU 2015 planetary CRSs** (`IAU:<code>` / `IAU_2015:<code>`, including Mars and Moon)
- **Full datum pipeline**: Bowring geocentric conversions, 3-/7-/15-parameter time-dependent Helmert transforms, Molodensky-Badekas pivot, geographic and vertical offsets, area-of-use and accuracy routing, and 4D epoch transforms.
- **Pure-Blood shift grids**: NTv2 (`.gsb`) and classic GeoTIFF (`.tif`, uncompressed and DEFLATE/zlib, tiled/striped, multi-IFD) readers with bilinear interpolation, fixed-point iterative inverse, and `std.sys.Fs` / `MemFs` loading.
- **Standard interchange formats**: parse and export PROJ4 strings, OGC WKT1, ISO 19162:2019 WKT2 (including `BOUNDCRS` and `COMPOUNDCRS`), PROJJSON v0.7, and GeoTIFF GeoKeys (`34735`/`34736`/`34737`), plus untagged CRS identification (`Crs.identify_epsg`).
- **Native CLI and zero-import browser WebAssembly**: compiles cleanly to native executables, WASI (`wasm32-wasip1`), and a zero-import `wasm32-unknown-unknown` cdylib (`~558 KiB` gzipped with all 13,922 CRSs embedded).

## Quick Example

```sh
# WGS 84 to Web Mercator (San Francisco)
blood run terrio_crs.main -- EPSG:4326 --to EPSG:3857 -122.4194 37.7749
# -13627665.2712 4547675.3543

# WGS 84 to ESRI World Robinson (New York)
blood run terrio_crs.main -- EPSG:4326 --to ESRI:54030 -73.9857 40.7484
# -6417060.5755 4355826.0589

# Mars 2015 geographic to Martian Mercator
blood run terrio_crs.main -- IAU:49900 --to "+proj=merc +R=3396190" 10 20
# 592746.9752 1210329.114

# Identify an untagged PROJ string
blood run terrio_crs.main -- --identify "+proj=utm +zone=10 +datum=WGS84 +units=m"
# EPSG:32610
```

## Where to Next?

- [Installation](installation.md): install the Blood toolchain and clone the repository.
- [Quick Start](getting-started.md): run tests, CLI transforms, and the browser WASM demo.
- [Projections & Ellipsoids](projections.md): full list of supported `+proj=` methods and ellipsoids.
- [CRS Catalogs & Datum Routing](catalogs.md): EPSG, ESRI, and IAU 2015 lookups, datum routing, and 4D epochs.
- [Formats & GeoKeys](formats.md): WKT1, WKT2:2019, PROJJSON v0.7, PROJ4, and GeoTIFF GeoKeys.
- [Shift Grids](grids.md): NTv2 (`.gsb`) and GeoTIFF (`.tif`) datum shift grids.
