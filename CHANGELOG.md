# Changelog

All notable changes to `mvt_polyline` are documented in this file.

## [0.2.0] — 2026-12-31

### Performance
- **Google Encoded Polyline codec (`polyline.blood`):**
  - Replaced byte-by-byte `Bytes.push_byte` and copying `Bytes.to_str` in `encode_polyline` with a 512-byte stack staging buffer, unrolled 1..=4-byte delta encoding, zero-copy `std.bytes.Bytes.into_str` transfer (and SSO `std.bytes.to_str_ascii` for short polylines `<= 64` bytes).
  - Replaced `std.f64.round().to_i64()` with exact single-add + float-to-int half-away-from-zero scaling (`HALF_MINUS_ULP = 0.49999999999999994`) and combined WGS84 range + finite checks.
  - Switched ZigZag encode/decode to branchless `@inline(always) @overflow(wrap)` bit-ops and removed redundant `checked_sub` / hot-path `checked_add` calls.
  - Added single-bounds-check unrolled 1..=4-byte delta fast path in `decode_polyline_bytes` and `count_polyline_coords_bytes` with `@cold` slow-path separation and right-sized `Vec.with_capacity(n >> 2 + 1)` preallocation.

## [0.1.0] — 2026-12-30

### Added
- **Google Encoded Polyline (`polyline.blood`, `error.blood`):**
  - `encode_polyline` and `decode_polyline` / `decode_polyline_bytes` supporting precision `1..=11` in `i64` with half-away-from-zero rounding matching Google Maps and `georust/polyline`.
  - Ergonomic helpers `encode_polyline5`, `decode_polyline5`, `encode_polyline6`, `decode_polyline6`.
  - Zero-allocation validators `is_valid_polyline`, `is_valid_polyline_bytes`, `is_valid_polyline5`, `is_valid_polyline6`, and `count_polyline_coords` proven under `@budget(max_heap_allocs: 0)`.
  - Strict rejection of non-finite (`NaN`/`±Inf`) inputs, out-of-range WGS84 bounds, bytes outside `63..=126`, trailing continuation bits, missing longitudes, and integer/varint overflows.
- **Slippy Map Tile Math, Bing Quadkey & Web Mercator EPSG:3857 (`tile.blood`):**
  - `TileCoord` (`z <= 30`, `x < 2^z`, `y < 2^z`), `BBox`, and `Direction`.
  - Zero-allocation `lonlat_to_mercator`, `mercator_to_lonlat` (`R = 6,378,137.0 m`), `lonlat_to_tile`, `tile_bounds_wgs84`, and `tile_bounds_mercator` with Web Mercator latitude clamping (`±85.05112877980659°`).
  - Direct Morton bit-interleaving Bing Quadkey bijection (`tile_to_quadkey`, `tile_to_quadkey_buf`, `quadkey_to_tile`, `quadkey_bytes_to_tile`, `tile_to_morton`, `morton_to_tile`).
  - Tile hierarchy (`tile_parent`, `tile_children`), 8-way neighbors with horizontal `±180°` wraparound (`tile_neighbor`, `tile_neighbors`), XYZ ↔ TMS involution (`tms_flip_y`), and MVT integer pixel coordinate transforms (`lonlat_to_tile_pixel`, `tile_pixel_to_lonlat`).
- **Mapbox Vector Tiles v2.1 (`mvt_geom.blood`, `mvt.blood`):**
  - MVT v2.1 §4.3 Geometry CommandInteger & ZigZag ParameterInteger codec (`encode_geometry`, `decode_geometry`, `decode_geometry_with_limits`) with cursor delta tracking, overflow-immune 128-bit Shoelace signed-area winding classification (`ring_winding_sign`), and automatic winding normalization on encode.
  - Zero-dependency Protobuf binary wire codec (`encode_tile`, `decode_tile`, `decode_tile_with_limits`) covering all 7 official `Tile.Value` scalar types (`String`, `Float`, `Double`, `Int`, `UInt`, `SInt`, `Bool`), packed & unpacked `tags`/`geometry`, arbitrary Protobuf field order, unknown extension/group skipping, anti-DoS `MvtLimits`, and HashDoS-resistant `std.SecureMap` layer dictionary deduplication.
  - RFC 7946 GeoJSON `FeatureCollection` bridge (`tile_to_geojson`, `tile_to_geojson_with`, `layer_to_geojson`, `layer_to_geojson_with`) powered by `std.json.Writer`.
- **Verification & CI:**
  - 24 test targets spanning official Google Polyline & `georust/polyline` vectors, all 6 MVT v2.1 §4.3.5 geometry vectors, Slippy/Mercator/Quadkey vectors, `@budget(max_heap_allocs: 0)` proofs, and `std.Tape` property/fuzz suites.
  - GitHub Actions CI workflow (`.github/workflows/ci.yml`) covering `check`, VM & native tests, `lint`, and purity audit.
