# Benchmarks & Build Sizes

## Throughput Benchmark (1,000,000 Points, Single-Threaded)

Run the Blood benchmark locally:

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

!!! note "Note on fairness"
    `terrio-crs` uses dynamic dispatch (`Box<dyn Proj>`) and glibc `libm` FFI for `asinh`/`atanh`, whereas `terrio-crs-blood` uses a flat tagged `Projection` enum and inline Blood math, avoiding vtable overhead on hot paths. The benchmark confirms that Blood's LLVM codegen reaches competitive single-threaded floating-point throughput.

## Build Sizes (Blood `v0.0.28`, Linux x86-64)

### Minimal Kernel Baseline (Before Embedded Catalogs)

| Artifact | Command | Raw size | Gzipped |
|---|---|---|---|
| Native CLI binary | `blood build terrio_crs.main -o terrio-crs` | 309 KiB | - |
| WASI CLI (`wasm32-wasip1`) | `blood build terrio_crs.main --target wasm32-wasip1 -o terrio-crs.wasm` | 215 KiB | 90.7 KiB |
| Browser cdylib (`wasm32-unknown-unknown`) | `blood build terrio_crs_wasm --target wasm32-unknown-unknown --emit cdylib -o web/terrio_crs.wasm` | 169 KiB | 71.7 KiB |

### Full Feature Parity Build (All 4 Tiers + 13,922 Embedded CRSs)

| Artifact | Raw size | Gzipped |
|---|---|---|
| Browser cdylib (`wasm32-unknown-unknown`, zero host imports) | `~1.0 MiB` | `~558 KiB` |
