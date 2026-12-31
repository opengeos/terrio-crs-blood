# Projections & Ellipsoids

All projection math is implemented in pure Blood across [src/proj.blood](https://github.com/opengeos/terrio-crs-blood/blob/main/src/proj.blood), [src/proj_more.blood](https://github.com/opengeos/terrio-crs-blood/blob/main/src/proj_more.blood), and [src/proj_extra.blood](https://github.com/opengeos/terrio-crs-blood/blob/main/src/proj_extra.blood), with ellipsoid and auxiliary-latitude helpers in [src/math.blood](https://github.com/opengeos/terrio-crs-blood/blob/main/src/math.blood).

## Supported `+proj=` Methods (41)

| Category | Methods |
|---|---|
| **Geographic & Geocentric** | `longlat` (alias `latlong`), `geocent` |
| **Cylindrical** | `merc`, `tmerc`, `utm`, `tmerczoned` (EPSG 9824), `gstmerc`, `cass`, `eqc`, `cea`, `mill`, `gall` |
| **Pseudocylindrical & Global** | `sinu`, `eqearth`, `robin`, `eck4`, `natearth`, `moll`, `wag4`, `wag5`, `vandg`, `wintri`, `wink1`, `wink2` |
| **Conic** | `lcc` (1SP & 2SP), `aea`, `eqdc`, `bonne`, `poly`, `krovak`, `mod_krovak` |
| **Azimuthal & Perspective** | `stere` (polar, oblique, equatorial), `sterea` (oblique double stereographic), `laea`, `aeqd` (ellipsoidal with Vincenty geodesics), `ortho`, `gnom` (spherical), `geos` (sweep `x` and `y`) |
| **Oblique & Rotated** | `omerc` (azimuth & two-point, `+no_rot`, `+no_uoff`), `somerc` (Swiss Oblique Mercator), `ob_tran` (rotated pole `+o_proj=longlat` and rotated projections via `Box<Projection>`) |

## Numerical Implementations

- **`tmerc` / `utm`**: 6th-order Poder-Engsager / Karney `etmerc` auxiliary-latitude Clenshaw series, accurate to sub-millimetre across wide zones.
- **`aeqd`**: Vincenty ellipsoidal forward and inverse geodesics with spherical/antipodal safeguards.
- **`laea`, `cea`, `aea`, `eqearth`**: authalic latitude series (`authset` / `authlat_inverse`) with pole guards.
- **`ob_tran`**: supports pole (`+o_lat_p`, `+o_lon_p`), center-azimuth (`+o_lon_c`, `+o_lat_c`, `+o_alpha`), and two-point (`+o_lon_1`, `+o_lat_1`, `+o_lon_2`, `+o_lat_2`) specifications.

## Ellipsoids, Units & Axis Modifiers

- **46 PROJ named ellipsoids**: `WGS84`, `GRS80`, `WGS72`, `WGS66`, `WGS60`, `airy`, `mod_airy`, `bessel`, `bess_nam`, `clrk66`, `clrk80`, `clrk80ign`, `intl`, `krass`, `aust_sa`, `GRS67`, `helmert`, `evrst30`, `evrst48`, `evrst56`, `evrst69`, `evrstSS`, `fschr60`, `fschr60m`, `fschr68`, `hough`, `IAU76`, `kaula`, `lerch`, `MERIT`, `mprts`, `new_intl`, `NWL9D`, `plessis`, `SEasia`, `SGS85`, `walbeck`, `andrae`, `CPM`, `delmbr`, `engelis`, `sphere`, and more.
- **Custom figures**: `+a=`, `+b=`, `+rf=`, `+f=`, `+es=`, `+e=`, `+R=`, and `+R_A` (authalic sphere radius).
- **Linear & angular units**: `m`, `km`, `dm`, `cm`, `mm`, `ft`, `us-ft`, `ind-ft`, `link`, `us-yd`, `yd`, `mi`, `us-mi`, `kmi`, `ch`, `us-ch`, custom `+to_meter=`, and angular `+to_deg=` (e.g. grads for `EPSG:4807`).
- **Prime meridians**: `greenwich`, `lisbon`, `paris`, `bogota`, `madrid`, `rome`, `bern`, `jakarta`, `ferro`, `brussels`, `stockholm`, `athens`, `oslo`, plus numeric `+pm=<deg>`.
- **Axis & geocentric latitude modifiers**: `+axis=` (`enu`, `neu`, `wsu`, `swu`, `esu`, `seu`, `wnu`, `nwu`) and `+geoc` (geocentric latitude for planetary CRSs).
