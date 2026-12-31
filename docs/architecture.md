# Architecture

`terrio-crs-blood` is organized as a two-member Blood workspace (`workspace.blood`): the root library/CLI package (`terrio_crs`, sources under `src/`) and the zero-import browser WebAssembly package (`wasm/`).

## Repository Layout

```text
terrio-crs-blood/
├── package.blood                 # Root package manifest (src: "src", entry: "terrio_crs.main")
├── workspace.blood               # Workspace members: [".", "wasm"]
├── src/
│   ├── math.blood                # 46 PROJ ellipsoids, units, prime meridians, Mlfn, authalic helpers
│   ├── proj.blood                # Core projections (merc, tmerc/etmerc, lcc, aea, stere) & Projection enum
│   ├── proj_more.blood           # 21 Tier 1 projections (eqdc, laea, sterea, somerc, omerc, krovak, aeqd, ...)
│   ├── proj_extra.blood          # 9 Tier 4 projections (ob_tran, tmerczoned, gnom, vandg, wintri/wink1/2, gall, gstmerc)
│   ├── datum.blood               # Bowring geocentric, 3/7/15-param Helmert, GeogOffset, VertOffset, step pipelines
│   ├── grid.blood                # NTv2 (.gsb) & GeoTIFF (.tif) shift grids, bilinear + iterative inverse, std.sys.Fs
│   ├── epsg.blood                # EPSG zstd catalog loader, indexed map & single/pair streaming lookup
│   ├── epsg_data.blood           # Embedded zstd+base64 EPSG catalog (8,545 CRSs, 5,518 ops, 585 compounds, 309 verticals)
│   ├── extra_catalog.blood       # ESRI & IAU 2015 catalog loaders
│   ├── extra_catalog_data.blood  # Embedded zstd+base64 ESRI (2,591 CRSs) & IAU 2015 (2,201 CRSs) catalogs
│   ├── wkt.blood                 # WKT1 & WKT2:2019 AST parser and exporters, PROJ4 exporter
│   ├── projjson.blood            # PROJJSON v0.7 parser (std.json.Cursor) and exporter
│   ├── geokeys.blood             # GeoTIFF GeoKeyDirectory (34735/34736/34737) decoder & encoder
│   ├── crs.blood                 # Crs, Transform, TransformOptions, datum routing, bounds, equality, identify_epsg
│   ├── main.blood                # CLI entry point (terrio_crs.main)
│   ├── bench.blood               # 1M-point throughput benchmark (terrio_crs.bench.main)
│   └── terrio_crs_tests.blood    # 42 unit & property tests cross-verified against terrio v0.16.1 (+1 in wasm/wasm.blood)
├── wasm/
│   ├── package.blood             # Zero-import wasm32-unknown-unknown cdylib manifest
│   └── wasm.blood                # C ABI exports (transform_epsg, transform_spec, transform_bounds, transform_4d)
├── web/
│   ├── index.html                # Interactive browser demo page
│   └── terrio_crs.js             # ES module loader for terrio_crs.wasm
└── docs/                         # Zensical documentation source
```

## Design Principles

- **Zero external runtime dependencies**: uses only Blood's standard library (`std.f64`, `std.compress.zstd`, `std.compress.deflate`, `std.json`, `std.enc`, `std.sys.Fs`).
- **Flat tagged `Projection` dispatch**: avoids virtual calls on the per-point hot path while supporting recursive rotated projections (`ObTran`) via `Box<Projection>`.
- **Fast-path + on-demand catalog decompression**: everyday EPSG codes (`4326`, `3857`, `32601..32660`, `32701..32760`, `5070`, `2154`, `27700`) construct immediately without decompressing the full table, while any of the 13,922 embedded codes decompress on demand.
- **Explicit capability boundaries**: shift-grid filesystem access is isolated behind `needs { std.sys.Fs }`, making the core math kernel pure and allowing full in-memory testing via `std.sys.MemFs`.
