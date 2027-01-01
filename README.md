# `mvt_polyline` — Pure Blood Mapbox Vector Tiles v2.1, Google Encoded Polyline & Slippy Map / Quadkey Math

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/mvt-polyline/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/mvt-polyline/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/mvt-polyline@v0.2.0 --name mvt_polyline`
> **Docs & Benchmarks:** [blood-libs.github.io/mvt-polyline/](https://blood-libs.github.io/mvt-polyline/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Geospatial, Geometry & 3D

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.260 ms | 0.357 ms | **Blood 1.37× faster** |
| WASM32 `Oz` gz | 9.0 KiB | 8.8 KiB | +1% |
| Native ELF / RSS | 152.7 KiB / 1660 KiB | 301.2 KiB / 2004 KiB | -49% ELF |
| LLVM Tests | 24/24 passed (1.06s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

[![Pure Blood](https://img.shields.io/badge/Blood-v0.0.26-8B0000)](#)
[![Capabilities](https://img.shields.io/badge/caps-%5B%5D-2E8B57)](#)
[![Unsafe](https://img.shields.io/badge/unsafe-0-2E8B57)](#)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue)](LICENSE)

A zero-dependency, 100% pure Blood (`v0.0.26`) geospatial wire-encoding and tile-math library:

1. **Google Encoded Polyline Algorithm (Precision 5, 6, and 1..=11)** — lossless delta encoding/decoding with half-away-from-zero rounding, strict ASCII `63..=126` & truncation validation, overflow guards, and zero-allocation validators.
2. **Slippy Map Tile Math, Bing Maps Quadkeys & Web Mercator (`EPSG:3857`)** — zoom `0..=30`, Morton bit-interleaved Quadkey bijection, WGS84/Mercator forward & inverse projection, parent/children/neighbors with `±180°` wraparound, XYZ ↔ TMS flip, and MVT local tile-pixel transforms.
3. **Mapbox Vector Tiles v2.1 (`vector_tile.proto`)** — pure wire Protobuf encoder/decoder (zero external Protobuf dependencies), full §4.3 CommandInteger + ZigZag geometry codec with overflow-immune 128-bit Shoelace ring classification, HashDoS-resistant `std.SecureMap` key/value deduplication, and an RFC 7946 `tile_to_geojson` bridge built on `std.json.Writer`.

**Strict Purity Guarantees:** `caps: []` in `package.blood`, `0 unsafe`, `0 extern service`, zero OS/disk/network I/O, zero third-party dependencies (`std` only) — runs identically on native LLVM targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`.

## Installation

Add `mvt_polyline` to your `package.blood` dependencies (pointing to this repository or tag `v0.1.0`):

```blood
Package {
    name: "my_geo_app"
    version: "0.1.0"
    deps: [
        Dep { name: "mvt_polyline", git: "https://github.com/Blood-Libs/mvt-polyline", tag: "v0.2.0" }
    ]
}
```

## Quick Start Examples

### 1. Google Encoded Polyline (Precision 5 & 6)

```blood
let route: [mvt_polyline.Coord; 3] = [
    mvt_polyline.Coord.lat_lon(38.5, -120.2),
    mvt_polyline.Coord.lat_lon(40.7, -120.95),
    mvt_polyline.Coord.lat_lon(43.252, -126.453),
]

let enc5: str = mvt_polyline.encode_polyline5(route)?
// "_p~iF~ps|U_ulLnnqC_mqNvxq`@"

assert mvt_polyline.is_valid_polyline5(enc5) // zero heap allocations!
let pts: Vec<mvt_polyline.Coord> = mvt_polyline.decode_polyline5(enc5)?

// OSRM / Valhalla / Mapbox precision 6:
let enc6: str = mvt_polyline.encode_polyline6(route)?
// "_izlhA~rlgdF_{geC~ywl@_kwzCn`{nI"
```

### 2. Slippy Map Tiles, Bing Quadkeys & Web Mercator (`EPSG:3857`)

```blood
let tile: mvt_polyline.TileCoord = mvt_polyline.lonlat_to_tile(-46.633308, -23.550520, 12u8)?
// TileCoord { z: 12, x: 1517, y: 2323 }

let qk: str = mvt_polyline.tile_to_quadkey(mvt_polyline.TileCoord.new(3u8, 3u32, 5u32)?)?
// "213"
let back: mvt_polyline.TileCoord = mvt_polyline.quadkey_to_tile("213")?

let (mx, my) = mvt_polyline.lonlat_to_mercator(-46.633308, -23.550520)?
let (lon, lat) = mvt_polyline.mercator_to_lonlat(mx, my)?

// Direct bridge to MVT integer tile space (extent 4096):
let (px, py) = mvt_polyline.lonlat_to_tile_pixel(-46.633308, -23.550520, tile, 4096u32)?
let (lon2, lat2) = mvt_polyline.tile_pixel_to_lonlat(px, py, tile, 4096u32)?
```

### 3. Mapbox Vector Tiles v2.1 Wire Codec + GeoJSON Export

```blood
let feat: mvt_polyline.Feature = mvt_polyline.Feature {
    id: .Some(101u64),
    tags: [
        ("name", .String("Avenida Paulista")),
        ("lanes", .Int(4i64)),
        ("oneway", .Bool(false)),
    ],
    geom_type: .LineString,
    geometry: .LineStrings([[
        mvt_polyline.PointI.new(100i32, 200i32),
        mvt_polyline.PointI.new(1500i32, 1800i32),
    ]]),
}

let roads: mvt_polyline.Layer = mvt_polyline.Layer {
    version: 2u32,
    name: "roads",
    features: [move feat],
    keys: [],
    values: [],
    extent: 4096u32,
}

let wire: Vec<u8> = mvt_polyline.encode_tile(mvt_polyline.Tile { layers: [move roads] })?
let decoded: mvt_polyline.Tile = mvt_polyline.decode_tile(wire.view_of())?

let coord: mvt_polyline.TileCoord = mvt_polyline.TileCoord.new(14u8, 6071u32, 9291u32)?
let geojson: str = mvt_polyline.tile_to_geojson(decoded, coord)?
```

## Module Layout

| File | Responsibility |
|---|---|
| `error.blood` | `Coord`, `PolylineError`, `TileError`, `MvtError`, `MvtLimits`, `GeoJsonOptions` |
| `polyline.blood` | Google Encoded Polyline 5/6 & 1..=11 codec + zero-alloc validators (`is_valid_polyline`, `count_polyline_coords`) |
| `tile.blood` | `TileCoord`, `BBox`, `Direction`, Web Mercator `EPSG:3857`, Morton Quadkeys, hierarchy, neighbors, TMS flip, MVT pixel transforms |
| `mvt_geom.blood` | MVT v2.1 §4.3 `GeomType`, `PointI`, `PolygonI`, `MvtGeometry`, ZigZag 32/64, CommandInteger, 128-bit Shoelace winding, geometry codec |
| `mvt.blood` | Pure Protobuf wire MVT v2.1 `Tile`/`Layer`/`Feature`/`MvtValue` codec (`std.SecureMap` deduplication) + `tile_to_geojson` bridge |

## Parity & Coverage Matrix

| Area | Coverage | Notes |
|---|---|---|
| `georust/polyline` (v0.11.0, `7fc654d`) | **100%+** | Full precision 5/6 + `1..=11` in `i64`; stricter validation (rejects bytes outside `63..=126`, trailing continuation bits, NaN/Inf); zero-alloc `is_valid_polyline` |
| Slippy Map / EPSG:3857 / Bing Quadkey | **100%** | Zoom `0..=30`, Morton bit-interleaving, WGS84 & Mercator bounds, polar clamping (`±85.05112877980659°`), parent/children/neighbors, TMS flip, MVT pixel bridge |
| MVT v2.1 §4.3 Geometry Codec | **100%** | All 6 official §4.3.5 vectors verified; exact 128-bit Shoelace winding; ClosePath preserves cursor; strict command & overflow validation |
| MVT v2.1 Protobuf Wire Codec | **100%** | All 7 `Tile.Value` types; packed & unpacked `tags`/`geometry`; field-order agnostic; unknown field & group skipping; `std.SecureMap` key/value dedup; anti-DoS `MvtLimits` |
| RFC 7946 GeoJSON Bridge | **100%** | `tile_to_geojson` / `layer_to_geojson` via `std.json.Writer`, closed polygon rings, `Point`/`MultiPoint`/`LineString`/`MultiLineString`/`Polygon`/`MultiPolygon`/`null`, validated via `std.json.Value.parse` |

## Zero-Allocation Proofs (`@budget(max_heap_allocs: 0)`)

Verified directly by the Blood BIR VM in `property_budget_tests.blood`:
- `is_valid_polyline` / `is_valid_polyline_bytes` / `count_polyline_coords`
- `lonlat_to_tile`, `lonlat_to_mercator`, `mercator_to_lonlat`
- `quadkey_to_tile`, `quadkey_bytes_to_tile`, `tile_to_quadkey_buf`, `tile_to_morton`, `morton_to_tile`
- `tile_bounds_wgs84`, `tile_bounds_mercator`, `tile_parent`, `tile_children`, `tile_neighbor`, `tms_flip_y`
- `lonlat_to_tile_pixel`, `tile_pixel_to_lonlat`

## Known Limitations

- **Gzip framing not bundled:** Real-world `.mvt`/`.pbf` tiles served over HTTP are often gzip-compressed (`Content-Encoding: gzip`). Callers should decompress with `std.compress` before passing raw Protobuf bytes to `decode_tile` (keeping `mvt_polyline` focused purely on MVT wire bytes).
- **Geometry clipping / simplification:** `mvt_polyline` focuses on lossless encoding, decoding, validation, and coordinate projection; polygon clipping to tile buffers (e.g. Sutherland–Hodgman) and Douglas–Peucker simplification are outside v0.1.0 scope.
- **Protobuf `Value` extensions:** Unknown extension fields (`8..max` on `Value`, `16..max` on `Layer`, `16..8191` on `Tile`) are skipped safely during decoding per Protobuf semantics and are not retained on re-encode.

## Running Verification Gates

```sh
blood check
blood test --engine vm
blood lint
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.2.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `polyline` 0.11.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`14513575418769715345`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 84-mvt-polyline Benchmark Workload (Google Encoded Polyline Precision 5 & 6 Decode + Re-encode)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.260 ms/call | 0.357 ms/call | **Blood 1.37× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1660 KiB | 2004 KiB | -17% |
| **Native ELF binary** (stripped release) | 152.7 KiB | 301.2 KiB | -49% |
| **Release build time** (cold) | 1.2s | 4.8s | 4.0× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.336 ms/call | 0.477 ms/call | **Blood 1.42× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 23.6 KiB / **9.4 KiB** | 21.2 KiB / 8.9 KiB | +6% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 19.2 KiB / **9.0 KiB** | 19.2 KiB / 8.8 KiB | +1% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=24 executed=24 passed=24 failed=0 skipped=0 refused=0` (1.06s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.37× faster natively** (`0.260 ms` vs `0.357 ms`) and **Blood is 1.42× faster in WASM32** (+1% `Oz` gz), with `0 unsafe`, `caps: []`, -49% native ELF, and -17% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License & Credits

Licensed under the [Apache License, Version 2.0](LICENSE).
See [NOTICE.md](NOTICE.md) for full upstream attribution (`georust/polyline`, Mapbox Vector Tile Specification v2.1, Google Encoded Polyline specification, OpenStreetMap Slippy Map, and Microsoft Bing Maps Quadkey).
