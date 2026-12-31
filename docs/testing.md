# Accuracy & Testing

All 43 workspace unit and property tests (42 in [src/terrio_crs_tests.blood](https://github.com/opengeos/terrio-crs-blood/blob/main/src/terrio_crs_tests.blood) and 1 in [wasm/wasm.blood](https://github.com/opengeos/terrio-crs-blood/blob/main/wasm/wasm.blood)) are cross-verified against [terrio](https://github.com/opengeos/terrio) (`v0.16.1`, GDAL/PROJ-aligned).

## Running the Test Suite

```sh
blood check
blood lint
blood test
```

Run property tests across more random seeds:

```sh
blood test --seeds 0:16
```

## What Is Verified

- **Core & extended projections (41 methods)**: Web Mercator (`EPSG:3857`), UTM North/South (`EPSG:32610`, `EPSG:32756`), Conus Albers (`EPSG:5070`), Lambert-93 (`EPSG:2154`), Polar Stereographic (`EPSG:3031`, `EPSG:3413`), ETRS89 LAEA (`EPSG:3035`), EASE-Grid 2.0 (`EPSG:6933`), Equal Earth (`EPSG:8857`), RD New (`EPSG:28992`), Swiss LV95 (`EPSG:2056`), Krovak (`EPSG:5514`), Alaska Oblique Mercator (`EPSG:26931`), `eqdc`, `sinu`, `robin`, `moll`/`wag4`/`wag5`, `geos`, `ortho`, `aeqd`, `cass`, `poly`, `eqc`, `bonne`, `eck4`, `natearth`, `mill`, `ob_tran` (rotated pole and rotated projections), `tmerczoned`, `gnom`, `vandg`, `wintri`, `wink1`, `wink2`, `gall`, and `gstmerc`.
- **Catalog integrity**: verifies exact counts across all 8,545 EPSG CRSs, 5,518 datum ops, 585 compound CRSs, 2,591 ESRI CRSs, 757 ESRI ops, and 2,201 IAU 2015 planetary CRSs, plus fast-path vs catalog parity.
- **Datum pipelines & epochs**: 3-, 7-, and 15-parameter time-dependent Helmert transforms, Molodensky-Badekas pivots, `EPSG:7415` compound heights, `EPSG:4978` geocentric XYZ, grad geographic CRSs (`EPSG:4807`), and `allow_ballpark` filtering.
- **Interchange round-trips**: WKT1, WKT2:2019 (including `BOUNDCRS`, `COMPOUNDCRS`, and `DERIVINGCONVERSION`), PROJJSON v0.7, PROJ4, GeoTIFF GeoKeys (standard and user-defined), and `Crs.identify_epsg`.
- **Shift grids**: synthetic NTv2 (`.gsb`) and DEFLATE-compressed classic GeoTIFF (`.tif`, striped, tiled, planar, floating-point predictor, `GDAL_NODATA`, multi-IFD) verified in-memory via `provide { std.sys.MemFs }`.
- **Property-based tests**: Blood's built-in property test engine + shrinker validates forward/inverse round-trips across randomized points inside UTM, Lambert-93, Conus Albers, and 3D OSGB36 Helmert transforms.

## Pre-commit Quality Gate

[.pre-commit-config.yaml](https://github.com/opengeos/terrio-crs-blood/blob/main/.pre-commit-config.yaml) enforces:

- `check-added-large-files` (`--maxkb=1024`)
- `check-yaml`, `check-toml`, `check-json`, `check-merge-conflict`
- `end-of-file-fixer`, `trailing-whitespace`
- Local `blood check` and `blood lint` hooks on `.blood` files
