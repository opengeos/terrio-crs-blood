# CRS Catalogs & Datum Routing

`terrio-crs-blood` embeds three compressed CRS catalogs directly in the compiled binary using Blood's `std.compress.zstd`, requiring no external `proj.db` SQLite database or filesystem installation.

## Embedded Catalog Coverage (13,922 CRSs)

| Authority | Prefix | Records | Source Files |
|---|---|---|---|
| **EPSG** | `EPSG:<code>` | 8,545 CRSs, 5,518 datum ops, 585 compound CRSs, 309 vertical CRSs | `src/epsg.blood`, `src/epsg_data.blood` |
| **ESRI** | `ESRI:<code>` | 2,591 CRSs, 757 datum ops | `src/extra_catalog.blood`, `src/extra_catalog_data.blood` |
| **IAU 2015** | `IAU:<code>`, `IAU_2015:<code>` | 2,201 planetary CRSs (Mars, Moon, Venus, Mercury, Jupiter, etc.) | `src/extra_catalog.blood`, `src/extra_catalog_data.blood` |

Common aliases are also accepted: `WGS84`, `CRS84`, `OGC:CRS84`, `NAD83`, `ETRS89`, `NAD27`, and `WEB_MERCATOR`.

Inspect catalog counts at any time:

```sh
blood run terrio_crs.main -- --catalog-stats
```

```text
EPSG CRSs:     8545
EPSG ops:      5518
Compounds:     585
ESRI CRSs:     2591
ESRI ops:      757
IAU 2015 CRSs: 2201
```

## Multi-Step Datum Pipeline

Datum transformations (`src/datum.blood`) support full `;`-separated PROJ step pipelines:

- **Geocentric conversion (`cart`)**: geodetic `(lon, lat, h)` <-> geocentric `(X, Y, Z)` via Bowring's inverse formula.
- **Helmert (`helmert`, `molobadekas`)**: 3-parameter, 7-parameter (Position Vector and Coordinate Frame; Approximate and Exact rotation matrices; optional Molodensky-Badekas pivot), and 15-parameter time-dependent transforms (`dx`, `dy`, `dz`, `drx`, `dry`, `drz`, `ds`, `t_epoch`).
- **Geographic & vertical offsets (`geogoffset`, `vertoffset`, `axisswap`)**: constant and sloped height offsets plus depth Z-axis inversion (`1,2,-3`).
- **Shift grids (`hgridshift`, `vgridshift`, `gridshift`)**: executed when matching grids are supplied via `Transform.transform_3d_with_grids` or `--grid-dir`.

## Area-of-Use & Accuracy Routing

When transforming between different datums:

1. **Same-datum bypass**: if source and target share the same datum code (or equivalent datum ops), datum conversion is skipped.
2. **Grid-op preference**: when shift grids are provided, matching `grid_ops` covering `(lon, lat)` are ranked onshore-first and lowest-accuracy-first.
3. **Analytic fallback**: otherwise, `ops` are ranked by area-of-use containment (`DatumOp.contains`), preferring onshore over offshore operations and lower published accuracy (metres).
4. **Ballpark control**: `TransformOptions { always_xy, allow_ballpark }` defaults to `allow_ballpark: true` (matching PROJ and `terrio`); set `allow_ballpark: false` to reject ballpark-only operations.

## 4D Epoch Transforms

Time-dependent 15-parameter Helmert pipelines evaluate parameter rates at the requested decimal year epoch:

```sh
blood run terrio_crs.main -- EPSG:7844 --to EPSG:4326 --epoch 2025.0 149.13 -35.28 500
```

## Compound & Geocentric CRSs

- **Compound CRSs** (585 embedded, e.g. `EPSG:7415` Amersfoort / RD New + NAP height) track horizontal projection, datum, vertical unit scaling, and up/down orientation (`down: true` for depth systems).
- **Geocentric CRSs** (e.g. `EPSG:4978` WGS 84 XYZ) convert directly between Cartesian `(X, Y, Z)` metres and geodetic/projected CRSs.
