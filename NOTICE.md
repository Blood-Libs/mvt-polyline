# Third-Party Notices and Attribution

This package (`mvt_polyline`) is an independent, clean-room implementation in pure Blood `v0.0.26`
(`caps: []`, zero `unsafe`, zero OS/disk/network I/O, zero external dependencies, compatible with
native LLVM targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`).

## Upstream References Studied

### 1. `georust/polyline`
- **Repository:** <https://github.com/georust/polyline>
- **Commit studied:** `7fc654d463a0a7a0b5c23bb4b2ba34b4ac60d73a` (v0.11.0)
- **Original License:** Dual-licensed under Apache-2.0 OR MIT
- **Original Copyright:**
  - Copyright (c) 2017 The GeoRust Project Developers

The Google Encoded Polyline precision-5/precision-6 scaling, ZigZag delta bit-packing, error
taxonomy, and test suite vectors (including `precision5`, `precision6`, `rounding_error`,
`limits`, `truncated`, `bad_coords`, `broken_string`, `invalid_string`, and the Swedish west-coast
precision-6 route fixture) were studied from `georust/polyline` and re-implemented idiomatically in
pure Blood — extending precision support to `1..=11` in `i64`, enforcing strict ASCII bounds
`63..=126`, rejecting truncated trailing continuation bytes, rejecting `NaN`/`±Inf`, and adding
zero-allocation validators (`is_valid_polyline`, `count_polyline_coords`) proven under
`@budget(max_heap_allocs: 0)`.

## Public Specifications Implemented Clean-Room

- **Mapbox Vector Tile Specification v2.1** — Mapbox Inc. (<https://github.com/mapbox/vector-tile-spec/tree/master/2.1>, CC-BY-3.0 specification): Protobuf wire schema (`Tile`, `Layer`, `Feature`, `Value` with all 7 scalar types, `GeomType`), §4.3 Geometry CommandInteger & ZigZag ParameterInteger encoding, §4.3.4.4 Shoelace signed-area exterior/interior ring winding classification, and all §4.3.5 reference geometry vectors.
- **Google Encoded Polyline Algorithm Format** — Google Maps Platform documentation (<https://developers.google.com/maps/documentation/utilities/polylinealgorithm>).
- **Slippy Map Tilenames & Web Mercator (`EPSG:3857`)** — OpenStreetMap XYZ / OSGeo TMS tile grid specification (`R = 6,378,137.0 m`, latitude bounds `±85.05112877980659°`).
- **Bing Maps Tile System (Quadkey)** — Microsoft Bing Maps quadtree addressing (`'0'..'3'` Morton bit-interleaving).
- **RFC 7946 (GeoJSON)** — IETF GeoJSON Format specification (used for the `tile_to_geojson` / `layer_to_geojson` WGS84 `FeatureCollection` bridge).
