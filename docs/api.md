# Blood Library API

`terrio_crs` can be used directly from another Blood package as a workspace or Git dependency.

## Adding as a Dependency

In your `package.blood`:

```blood
Package {
    name: "my_app"
    deps: [
        Dep {
            name: "terrio_crs"
            source: .Git { url: "https://github.com/opengeos/terrio-crs-blood.git", branch: "main" }
        }
    ]
}
```

## Core Types & Entry Points

### Parsing and Constructing `Crs`

```blood
let wgs84 = terrio_crs.Crs.from_epsg(4326)?
let web_merc = terrio_crs.Crs.parse("EPSG:3857")?
let tf_wgs_merc = terrio_crs.Transform.new(wgs84, web_merc)
let esri_robinson = terrio_crs.Crs.parse("ESRI:54030")?
let mars = terrio_crs.Crs.parse("IAU:49900")?
let custom = terrio_crs.Crs.from_proj("+proj=lcc +lat_1=33 +lat_2=45 +lat_0=39 +lon_0=-96 +ellps=GRS80 +units=us-ft")?
```

For repeated lookups, load the embedded EPSG catalog once:

```blood
let cat = terrio_crs.epsg.EpsgCatalog.load()?
let src = terrio_crs.Crs.from_epsg_with_catalog(cat, 4326)?
let dst = terrio_crs.Crs.from_epsg_with_catalog(cat, 2227)?
```

### Transforming Coordinates and Bounds

```blood
// Default options: always_xy = true, allow_ballpark = true
let tf = terrio_crs.Transform.from_specs("EPSG:4326", "EPSG:3857")?
let pt2 = terrio_crs.Transform.transform_2d(tf, -122.4194, 37.7749)?
let pt3 = terrio_crs.Transform.transform_3d(tf, -122.4194, 37.7749, 100.0)?
let pt4 = terrio_crs.Transform.transform_4d(tf, -122.4194, 37.7749, 100.0, 2025.0)?

// Transform a bounding box (21 interior points per edge)
let bbox = terrio_crs.proj.Bounds2 { min_x: -10.0, min_y: 40.0, max_x: 10.0, max_y: 50.0 }
let out_bbox = terrio_crs.Transform.transform_bounds(tf, bbox)?

// Explicit axis order and ballpark control
let opts = terrio_crs.TransformOptions { always_xy: false, allow_ballpark: false }
let tf_strict = terrio_crs.Transform.with_options(src, dst, opts)
```

### Formats, Equality & Identification

```blood
let wkt1 = terrio_crs.Crs.to_wkt1(dst)
let wkt2 = terrio_crs.Crs.to_wkt2(dst)
let pjson = terrio_crs.Crs.to_projjson(dst)
let proj4 = terrio_crs.Crs.to_proj4(dst)
let geokeys = terrio_crs.geokeys.to_geokeys(dst)

let same = terrio_crs.Crs.equivalent(a, b)
let matched_epsg = terrio_crs.Crs.identify_epsg(cat, custom)
```

### Shift Grids

```blood
let grids = terrio_crs.grid.load_dir("/path/to/grids")?
let shifted = terrio_crs.Transform.transform_3d_with_grids(tf, x, y, z, .None, grids)?
```
