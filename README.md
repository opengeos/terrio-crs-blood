# terrio-crs-blood

A minimal experimental port of [terrio-crs](https://github.com/opengeos/terrio/tree/main/crates/terrio-crs) written in [Blood](https://github.com/anomalyco/blood) (`v0.0.28`), used to evaluate Blood's ergonomics, numerical accuracy, property testing, throughput, and native/WebAssembly binary sizes on a real geospatial math kernel.

## What is ported

- **Ellipsoids, units, and prime meridians** (`math.blood`): PROJ named ellipsoids (`WGS84`, `GRS80`, `airy`, `bessel`, `clrk66`, `intl`, `krass`, `sphere`, etc.), linear units (`m`, `km`, `ft`, `us-ft`, etc.), prime meridians, and projection helpers (`asinh`, `atanh`, `tsfn`, `msfn`, `qsfn`, `sinhpsi2tanphi`, `phi2`).
- **Geocentric & Helmert datum transforms** (`datum.blood`): geodetic <-> geocentric conversions via Bowring's formula (`to_cart`/`from_cart`) and 3-/7-parameter Helmert transforms (Position Vector & Coordinate Frame, Approximate & Exact rotations, optional Molodensky-Badekas pivot).
- **Map projections** (`proj.blood`):
  - `longlat` (Geographic)
  - `merc` (Mercator / Web Mercator `EPSG:3857`)
  - `tmerc` / `utm` (Exact Poder-Engsager / Karney `etmerc`, 6th-order auxiliary latitude series)
  - `lcc` (Lambert Conformal Conic, 1SP & 2SP)
  - `aea` (Albers Equal Area)
  - `stere` (Polar & Oblique Stereographic)
- **CRS parser, embedded EPSG catalog, and `Transform` API** (`crs.blood`, `epsg.blood`):
  - Full embedded EPSG catalog (`8,545` CRSs, `5,518` datum transformations, `585` compound CRSs, `309` vertical CRSs, compressed with zstd)
  - Multi-operation area-of-use datum routing, 4D epoch transforms, semantic equality (`Crs.equivalent`), axis-order options, and densified bounds transforms (`Transform.transform_bounds`)
  - Arbitrary `+proj=...` strings (`+lat_1`, `+lat_2`, `+lat_0`, `+lon_0`, `+lat_ts`, `+k_0`, `+x_0`, `+y_0`, `+ellps`, `+datum`, `+towgs84`, `+units`, `+to_meter`, `+to_deg`, `+pm`, `+zone`, `+south`, `+axis`)
- **WKT1, WKT2:2019, PROJJSON v0.7, PROJ4 export, and GeoTIFF GeoKeys** (`wkt.blood`, `projjson.blood`, `geokeys.blood`):
  - `Crs.parse` auto-detects `EPSG:<code>`, common aliases (`WGS84`, `CRS84`, `NAD83`, `ETRS89`, `NAD27`, `WEB_MERCATOR`), `+proj=...`, OGC WKT1, ISO 19162:2019 WKT2 (including `BOUNDCRS` and `COMPOUNDCRS`), and PROJJSON v0.7
  - Exporters `Crs.to_wkt1`, `Crs.to_wkt2`, `Crs.to_projjson`, `Crs.to_proj4`, and GeoTIFF GeoKeys (`from_geokeys` / `to_geokeys` for Tags 34735/34736/34737)
- **CLI** (`main.blood`): mirrors `terrio crs <SRC> --to <DST> [--epoch <YEAR>] [--authority-order] <X> <Y> [Z]`, with `--bounds`, stdin batch mode, `--info`, `--to-wkt1`, `--to-wkt2`, `--to-projjson`, `--to-proj`, `--to-geokeys`, `--catalog-stats`, and `--list`.
- **Browser WebAssembly (`wasm/` + `web/`):** zero-import `wasm32-unknown-unknown --emit cdylib` module with an ES module wrapper (`web/terrio_crs.js`) and interactive demo page (`web/index.html`).

## Quick start

```sh
blood check
blood lint
blood test
blood run -- EPSG:4326 --to EPSG:3857 -122.4194 37.7749
blood run -- EPSG:32610 --to EPSG:4326 699960 3900000
blood run -- EPSG:4326 --to EPSG:5070 -96.0 39.0
blood run -- EPSG:27700 --to EPSG:4326 530000 180000
```

Batch transform from stdin:

```sh
printf "0 0\n-122.4194 37.7749\n" | blood run -- EPSG:4326 --to EPSG:3857
```

## Browser WebAssembly demo

Build the browser WASM module (requires `wasm-ld`) and serve `web/`:

```sh
blood build terrio_crs_wasm --target wasm32-unknown-unknown --emit cdylib -o web/terrio_crs.wasm
python3 -m http.server 8000 --directory web
```

Then open `http://localhost:8000`. The module has **zero host imports** and exports `terrio_crs_transform_epsg` and `terrio_crs_transform_spec`.

## Build sizes (Blood `v0.0.28`, Linux x86-64)

| Artifact | Command | Raw size | Gzipped |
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

Note on fairness: `terrio-crs` is a full 7,900+ EPSG library with dynamic dispatch (`Box<dyn Proj>`), multi-operation area-of-use routing, grid-shift checks, and glibc `libm` FFI for `asinh`/`atanh`. `terrio-crs-blood` is a stripped-down minimal kernel using a flat tagged `Projection` enum and inline Blood math, so it avoids routing and vtable overhead. The benchmark confirms that Blood's LLVM codegen reaches competitive single-threaded floating-point throughput.

## Accuracy vs `terrio`

All unit tests in `terrio_crs_tests.blood` are cross-verified against `terrio` (`v0.16.1`, GDAL/PROJ-aligned):
- Web Mercator (`EPSG:3857`), UTM (`EPSG:32610`, `EPSG:32756`), Conus Albers (`EPSG:5070`), Lambert-93 (`EPSG:2154`), and Polar Stereographic (`EPSG:3031`, `EPSG:3413`) agree to `< 0.1 mm`.
- OSGB36 (`EPSG:27700`, 7-parameter Helmert) agrees within `~3 mm` (approximate vs exact small-angle rotation).
- Property-based tests (`blood test --seeds 0:16`) verify round-trip accuracy across random points inside UTM, Lambert-93, Conus Albers, and 3D OSGB36 Helmert transforms.

## License

MIT (derived from `terrio-crs` and PROJ algorithms).
