# Browser WebAssembly

The workspace member `wasm/` (`terrio_crs_wasm`) compiles the entire CRS engine into a **zero-import** `wasm32-unknown-unknown` cdylib that runs in any modern browser with no WASI runtime or JavaScript glue generator.

## Build and Run Locally

```sh
blood build terrio_crs_wasm --target wasm32-unknown-unknown --emit cdylib -o web/terrio_crs.wasm
python3 -m http.server 8000 --directory web
```

Open `http://localhost:8000` to try the interactive demo (`web/index.html`).

## Exported C ABI Functions

`wasm/wasm.blood` exports:

- `terrio_crs_transform_epsg`: transform a 3D point between two EPSG integer codes.
- `terrio_crs_transform_spec`: transform a 3D point between two arbitrary CRS strings (EPSG, ESRI, IAU, `+proj=`, WKT, PROJJSON).
- `terrio_crs_transform_bounds`: transform a 2D bounding box with densification, antimeridian wrap, and pole detection.
- `terrio_crs_transform_4d`: transform a 4D coordinate `(x, y, z, epoch_year)`.

## JavaScript Wrapper (`web/terrio_crs.js`)

```js
import { loadTerrioCrs } from "./terrio_crs.js";

const crs = await loadTerrioCrs("./terrio_crs.wasm");

const sf = crs.transformSpec("EPSG:4326", "EPSG:3857", -122.4194, 37.7749, 0);
console.log(sf.x, sf.y, sf.z);
```

## Module Footprint

- **Minimal kernel (core projections, no embedded catalog):** `169 KiB` raw / `71.7 KiB` gzipped.
- **Full engine (41 projections, WKT1/WKT2/PROJJSON/GeoKeys, NTv2/GeoTIFF shift grids, all 13,922 EPSG/ESRI/IAU CRSs embedded):** `~1.0 MiB` raw / `~558 KiB` gzipped, **0 host imports**.
