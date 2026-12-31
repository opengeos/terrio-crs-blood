# Formats & GeoKeys

`Crs.parse` auto-detects authority codes, `+proj=` strings, WKT1, WKT2:2019, and PROJJSON v0.7. Every parsed CRS can also be exported back to any supported format.

## Supported Formats

| Format | Parse | Export | Implementation |
|---|---|---|---|
| **PROJ4 string** (`+proj=...`) | `Crs.from_proj` / `Crs.parse` | `Crs.to_proj4` / `--to-proj` | `src/crs.blood`, `src/wkt.blood` |
| **OGC WKT1** (`PROJCS`, `GEOGCS`, `GEOCCS`, `COMPD_CS`) | `Crs.parse` / `wkt.parse_wkt` | `Crs.to_wkt1` / `--to-wkt1` | `src/wkt.blood` |
| **ISO 19162:2019 WKT2** (`PROJCRS`, `GEOGCRS`, `GEODCRS`, `COMPOUNDCRS`, `BOUNDCRS`) | `Crs.parse` / `wkt.parse_wkt` | `Crs.to_wkt2` / `--to-wkt2` | `src/wkt.blood` |
| **PROJJSON v0.7** | `Crs.parse` / `projjson.parse_projjson` | `Crs.to_projjson` / `--to-projjson` | `src/projjson.blood` |
| **GeoTIFF GeoKeys** (`34735` / `34736` / `34737`) | `geokeys.from_geokeys` | `geokeys.to_geokeys` / `--to-geokeys` | `src/geokeys.blood` |

## WKT1 & WKT2:2019

The recursive WKT AST parser handles:

- Parameter-only WKT1 and WKT2 definitions without `AUTHORITY` / `ID` tags.
- `TOWGS84[...]` (WKT1) and `BOUNDCRS[... ABRIDGEDTRANSFORMATION[...]]` (WKT2), including Position Vector and Coordinate Frame conventions and ISO 19162 unitless parameter defaults.
- Rotated pole (`DERIVINGCONVERSION[METHOD["PROJ ob_tran ..."]]` in WKT2 and `EXTENSION["PROJ4", ...]` in WKT1).
- Explicit axis order (`AXIS[...]`) and angular/linear unit conversions (metres, feet, US survey feet, degrees, grads, radians).

## PROJJSON v0.7

Parsed directly using Blood's zero-copy `std.json.Cursor` (with nesting depth cap 64):

- `GeographicCRS`, `ProjectedCRS`, `GeodeticCRS`, `CompoundCRS`, `BoundCRS`, and `DerivedGeographicCRS`.
- Full parameter export across all supported projections and datum-nested `prime_meridian` / `AbridgedTransformation` objects.

## GeoTIFF GeoKeys

Encodes and decodes standard GeoTIFF tags (`GeoKeyDirectoryTag` 34735, `GeoDoubleParamsTag` 34736, `GeoAsciiParamsTag` 34737):

- Standard EPSG-coded geographic (`2048`), projected (`3072`), and vertical (`4096`) keys.
- User-defined (`32767`) projections with CT method codes (`3075`), ellipsoid keys (`2056`/`2057`/`2058`/`2059`), prime meridian (`2061`), `GeogTOWGS84GeoKey` (`2062`), and sorted `GeoKeyDirectory` entries per the GeoTIFF 1.1 specification.

## CRS Identification

Match an untagged PROJ string or WKT definition against the embedded EPSG catalog:

```sh
blood run terrio_crs.main -- --identify "+proj=utm +zone=10 +datum=WGS84 +units=m"
# EPSG:32610
```

In Blood code, call `Crs.identify_epsg(cat, crs)` after loading `EpsgCatalog.load()`.
