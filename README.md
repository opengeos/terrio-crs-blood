# terrio-crs-blood

A pure-[Blood](https://github.com/anomalyco/blood) (`v0.0.28`) port of [terrio-crs](https://github.com/opengeos/terrio/tree/main/crates/terrio-crs), covering the full CRS engine across four feature tiers: 41 `+proj=` methods, 13,922 embedded EPSG / ESRI / IAU 2015 CRSs, multi-step datum routing, WKT1 / WKT2:2019 / PROJJSON / GeoTIFF GeoKeys, NTv2 and DEFLATE GeoTIFF shift grids, CRS identification, CLI, and zero-import browser WebAssembly.

Documentation: **[https://opengeos.github.io/terrio-crs-blood/](https://opengeos.github.io/terrio-crs-blood/)**

## What is ported

- **Ellipsoids, units, and prime meridians** (`src/math.blood`): all 46 PROJ named ellipsoids (`WGS84`, `GRS80`, `airy`, `bessel`, `clrk66`, `intl`, `krass`, `sphere`, etc.), linear units (`m`, `km`, `ft`, `us-ft`, etc.), angular units (`+to_deg`), prime meridians, meridional distance (`Mlfn`), authalic latitude series (`authset`/`authlat_inverse`), and projection helpers.
- **Geocentric, Helmert & shift-grid datum pipelines** (`src/datum.blood`, `src/grid.blood`):
  - Geodetic <-> geocentric conversions via Bowring's formula (`to_cart`/`from_cart`)
  - 3-, 7-, and 15-parameter time-dependent Helmert transforms (Position Vector & Coordinate Frame, Approximate & Exact rotations, Molodensky-Badekas pivot)
  - Geographic offset (`geogoffset`), vertical offset with slope (`vertoffset`), and axis-flip steps
  - Pure-Blood NTv2 (`.gsb`) and classic GeoTIFF (`.tif`, uncompressed and DEFLATE via `std.compress.deflate`) shift-grid readers with bilinear interpolation, fixed-point iterative inverse, and `std.sys.Fs`-backed grid loading (testable via `std.sys.MemFs`)
- **Map projections (41 `+proj=` methods)** (`src/proj.blood`, `src/proj_more.blood`, `src/proj_extra.blood`):
  - Geographic & geocentric: `longlat`, `geocent`
  - Cylindrical & pseudocylindrical: `merc`, `tmerc`/`utm`, `tmerczoned`, `gstmerc`, `cass`, `eqc`, `cea`, `mill`, `gall`, `sinu`, `eqearth`, `robin`, `eck4`, `natearth`, `moll`, `wag4`, `wag5`, `vandg`, `wintri`, `wink1`, `wink2`
  - Conic: `lcc` (1SP & 2SP), `aea`, `eqdc`, `bonne`, `poly`, `krovak`, `mod_krovak`
  - Azimuthal & oblique: `stere`, `sterea`, `laea`, `aeqd` (with Vincenty geodesics), `ortho`, `gnom`, `geos`, `omerc`, `somerc`, `ob_tran` (rotated pole & rotated projections)
- **Embedded CRS catalogs (13,922 CRSs)** (`src/epsg.blood`, `src/epsg_data.blood`, `src/extra_catalog.blood`, `src/extra_catalog_data.blood`):
  - **EPSG**: 8,545 CRSs, 5,518 datum transformations, 585 compound CRSs, 309 vertical CRSs
  - **ESRI**: 2,591 CRSs (`ESRI:<code>`, e.g. `ESRI:102003`, `ESRI:54030`) and 757 datum ops
  - **IAU 2015**: 2,201 planetary CRSs (`IAU:<code>` / `IAU_2015:<code>`, e.g. `IAU:49900` Mars, `IAU:30100` Moon)
  - Compressed with zstd and decompressed on demand via Blood's `std.compress.zstd`
- **Formats & CRS identification** (`src/wkt.blood`, `src/projjson.blood`, `src/geokeys.blood`, `src/crs.blood`):
  - Parse and export PROJ4 strings, OGC WKT1, ISO 19162:2019 WKT2 (including `BOUNDCRS` and `COMPOUNDCRS`), PROJJSON v0.7, and GeoTIFF GeoKeys (`34735`/`34736`/`34737`)
  - Densified bounding-box transformation (`transform_bounds`) with antimeridian and enclosed-pole detection
  - Semantic CRS equality (`Crs.equivalent`), authority axis-order options (`always_xy`), ballpark control (`allow_ballpark`), 4D epoch transforms (`transform_4d`), and untagged CRS identification (`Crs.identify_epsg`)
- **CLI** (`src/main.blood`): mirrors `terrio crs <SRC> --to <DST> <X> <Y> [Z]`, with `--epoch`, `--grid-dir`, `--bounds`, `--authority-order`, `--info`, `--identify`, `--to-wkt1`, `--to-wkt2`, `--to-projjson`, `--to-proj`, `--to-geokeys`, `--catalog-stats`, `--list`, and stdin batch mode.
- **Browser WebAssembly (`wasm/` + `web/`):** zero-import `wasm32-unknown-unknown --emit cdylib` module (`~1.0 MiB` raw / `~558 KiB` gzipped with all catalogs embedded) with an ES module wrapper (`web/terrio_crs.js`) and interactive demo page (`web/index.html`).

## Quick start

```sh
blood check
blood lint
blood test
blood run terrio_crs.main -- EPSG:4326 --to EPSG:3857 -122.4194 37.7749
blood run terrio_crs.main -- EPSG:32610 --to EPSG:4326 699960 3900000
blood run terrio_crs.main -- EPSG:4326 --to EPSG:5070 -96.0 39.0
blood run terrio_crs.main -- EPSG:27700 --to EPSG:4326 530000 180000
blood run terrio_crs.main -- EPSG:4326 --to ESRI:54030 -73.9857 40.7484
blood run terrio_crs.main -- IAU:49900 --to "+proj=merc +R=3396190" 10 20
blood run terrio_crs.main -- --identify "+proj=utm +zone=10 +datum=WGS84 +units=m"
blood run terrio_crs.main -- --catalog-stats
```

Batch transform from stdin:

```sh
printf "0 0\n-122.4194 37.7749\n" | blood run terrio_crs.main -- EPSG:4326 --to EPSG:3857
```

## Browser WebAssembly demo

Build the browser WASM module (requires `wasm-ld`) and serve `web/`:

```sh
blood build terrio_crs_wasm --target wasm32-unknown-unknown --emit cdylib -o web/terrio_crs.wasm
python3 -m http.server 8000 --directory web
```

Then open `http://localhost:8000`. The module has **zero host imports** and exports `terrio_crs_transform_epsg`, `terrio_crs_transform_spec`, `terrio_crs_transform_bounds`, and `terrio_crs_transform_4d`.

## Build sizes (Blood `v0.0.28`, Linux x86-64)

Baseline minimal kernel measurements before embedding the full 13,922-CRS zstd catalogs (with all catalogs embedded, the browser WASM cdylib is `~1.0 MiB` raw / `~558 KiB` gzipped):

| Artifact | Command | Raw size (minimal) | Gzipped (minimal) |
|---|---|---|---|
| Native CLI binary | `blood build terrio_crs.main -o terrio-crs` | 309 KiB | - |
| WASI CLI (`wasm32-wasip1`) | `blood build terrio_crs.main --target wasm32-wasip1 -o terrio-crs.wasm` | 215 KiB | 90.7 KiB |
| Browser cdylib (`wasm32-unknown-unknown`) | `blood build terrio_crs_wasm --target wasm32-unknown-unknown --emit cdylib -o web/terrio_crs.wasm` | 169 KiB | 71.7 KiB |

## Throughput benchmark (1,000,000 points, single-threaded)

Run the Blood benchmark with:

```sh
blood build terrio_crs.bench.main -o /tmp/terrio-crs-bench && /tmp/terrio-crs-bench
```

Measured on Linux x86-64 (1M sequential `transform_2d` calls per projection, release builds):

| Transform | `terrio-crs-blood` (Blood v0.0.28) | `terrio-crs` (Rust 1.90, v0.16.1) |
|---|---|---|
| `EPSG:4326 -> EPSG:3857` (Web Mercator) | **49.6 ns/pt** (20.15 M pts/s) | 92.0 ns/pt (10.87 M pts/s) |
| `EPSG:4326 -> EPSG:32610` (UTM 10N, `etmerc`) | **86.2 ns/pt** (11.61 M pts/s) | 139.7 ns/pt (7.16 M pts/s) |
| `EPSG:4326 -> EPSG:5070` (Conus Albers) | **33.3 ns/pt** (30.03 M pts/s) | 152.6 ns/pt (6.55 M pts/s) |
| `EPSG:4326 -> EPSG:2154` (Lambert-93) | **98.1 ns/pt** (10.19 M pts/s) | 181.7 ns/pt (5.50 M pts/s) |
| `EPSG:27700 -> EPSG:4326` (OSGB36 + 7-param Helmert) | **265.2 ns/pt** (3.77 M pts/s) | 345.5 ns/pt (2.89 M pts/s) |

Note on fairness: `terrio-crs` uses dynamic dispatch (`Box<dyn Proj>`) and glibc `libm` FFI for `asinh`/`atanh`, whereas `terrio-crs-blood` uses a flat tagged `Projection` enum and inline Blood math, avoiding vtable overhead on hot paths. The benchmark confirms that Blood's LLVM codegen reaches competitive single-threaded floating-point throughput.

## Accuracy vs `terrio`

All unit and property tests in `src/terrio_crs_tests.blood` are cross-verified against `terrio` (`v0.16.1`, GDAL/PROJ-aligned):
- All 41 `+proj=` methods, EPSG / ESRI / IAU 2015 lookups, WKT1 / WKT2 / PROJJSON / GeoKeys round-trips, and NTv2 + DEFLATE GeoTIFF shift grids pass `blood check`, `blood lint` (0 findings), and `blood test`.
- Property-based tests (`blood test --seeds 0:16`) verify round-trip accuracy across random points inside UTM, Lambert-93, Conus Albers, and 3D OSGB36 Helmert transforms.

## License

MIT (derived from `terrio-crs` and PROJ algorithms; see `NOTICE` for EPSG / ESRI / IAU dataset attributions).
