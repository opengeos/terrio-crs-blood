# Shift Grids (NTv2 & GeoTIFF)

`src/grid.blood` implements pure-Blood horizontal and vertical datum shift grid parsers, bilinear interpolation, iterative inversion, and capability-scoped filesystem loading (`std.sys.Fs`).

## Supported Grid Formats

### NTv2 (`.gsb`)

- Little-endian and big-endian binary headers (`NUM_OREC`, `NUM_SREC`, `NUM_FILE`, `GS_TYPE`).
- Multi-subgrid hierarchies searched finest-first (reverse subgrid order per the NTv2 specification).
- Automatic conversion of NTv2 west-positive arc-second shifts into east-positive `(dlon_rad, dlat_rad)`.

### Classic GeoTIFF (`.tif` / `.tiff`)

- Little-endian (`II`) and big-endian (`MM`) classic TIFF with multi-IFD support.
- Compression: uncompressed (`1`) and DEFLATE/zlib (`8` and `32946`) via Blood's `std.compress.deflate`.
- Layouts: stripped and tiled (`TileWidth` / `TileLength`), chunky (`PlanarConfiguration = 1`) and planar (`PlanarConfiguration = 2`), floating-point predictor (`Predictor = 3`).
- Sample formats: `float32` and `float64` (`SampleFormat = 3`), `GDAL_NODATA` (`42113`) handling, and `GTRasterTypeGeoKey` (`PixelIsPoint` vs `PixelIsArea`).
- Vertical geoid grids (1-band metres) and PROJ horizontal shift grids (2-band `dlat`/`dlon` arc-seconds).

## Safety Limits

- Duplicate TIFF tag guard (CWE-407 protection).
- Bounded strip/tile DEFLATE expansion (`max_out`) and bounded file reads: **64 MiB** per grid file and **256 MiB** cumulative directory cap when scanning `--grid-dir`.

## Using Grids from the CLI

Pass `--grid-dir <DIR>` to load all `.gsb` and `.tif` grids in a directory and prefer grid-backed datum operations over analytic Helmert fallbacks:

```sh
blood run terrio_crs.main -- --grid-dir /path/to/proj-grids EPSG:27700 --to EPSG:4326 530000 180000
```

`--grid-dir` works with single points, stdin batch streaming, and `--bounds`.

## Testing with `std.sys.MemFs`

Because `terrio_crs.grid.load_grid` and `terrio_crs.grid.load_dir` depend only on Blood's `std.sys.Fs` effect, grid loading can be tested completely in-memory without touching disk:

```blood
provide { std.sys.MemFs } {
    std.sys.Fs.make_dir_all("/grids")?
    std.sys.Fs.write("/grids/shift.gsb", ntv2_bytes)?
    let grids = terrio_crs.grid.load_dir("/grids")?
    let pt = Transform.transform_3d_with_grids(tf, lon, lat, z, .None, grids)?
}
```
