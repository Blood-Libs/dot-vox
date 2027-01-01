# `dot_vox` — Pure Blood Zero-Alloc MagicaVoxel `.vox` Binary 3D Voxel Codec

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/dot-vox/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/dot-vox/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/dot-vox@v0.1.0 --name dot_vox`
> **Docs & Benchmarks:** [blood-libs.github.io/dot-vox/](https://blood-libs.github.io/dot-vox/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Media, Audio & Layout

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.209 ms | 0.350 ms | **Blood 1.68× faster** |
| WASM32 `Oz` gz | 8.2 KiB | 29.0 KiB | -72% |
| Native ELF / RSS | 160.0 KiB / 1908 KiB | 339.1 KiB / 2240 KiB | -53% ELF |
| LLVM Tests | 17/17 passed (0.97s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation binary codec for the **MagicaVoxel `.vox` (v150 / v200)** 3D voxel
scene format in pure **Blood `v0.0.26`**, inspired by `dust-engine/dot_vox` (`5.2.0`) and
implementing the full official ephtracy MagicaVoxel core & extension specifications.

## Features

- **Full RIFF-like Chunk Tree & Official Chunks:**
  - Header `"VOX "` + version (`150` / `200`), recursive chunk traversal (`VoxChunkIter`, `VoxChunkView.children_iter`).
  - **All 15 official chunks:** `MAIN`, `PACK`, `SIZE`, `XYZI`, `RGBA`, `MATT` (legacy v150 binary materials including bit-7 `isTotalPower` without trailing float), `MATL` (v200 DICT PBR materials: `_type`, `_weight`, `_rough`, `_spec`, `_sp`, `_ior`, `_ri`, `_att`, `_flux`, `_emit`, `_metal`, `_plastic`, `_ldr`, `_g`, `_alpha`, `_trans`, `_d`, `_media`, `_media_type`), `nTRN` (transform node + keyframes `_t`/`_r`/`_f`), `nGRP` (group node), `nSHP` (shape node + model references), `LAYR` (`_name`, `_hidden`, `_color`), `rOBJ` (render objects), `rCAM` (cameras), `NOTE` (palette color names), and `IMAP` (256-byte color index map).
  - Unknown/vendor chunks (such as MagicaVoxel's `rLIT`, `rAIR`, `rLEN`, `POST`, `rDIS`) are skipped safely without failing parsing.
- **Official 256-Color Default Palette & Index Map (`palette.blood`):**
  - Exact 256×RGBA official MagicaVoxel default palette (`DEFAULT_PALETTE_RGBA_U32`) with O(1) zero-alloc lookup via `PaletteView`, plus default identity `IMAP` (`[1, 2, ..., 255, 0]`) via `IndexMapView`.
- **Signed Permutation Matrix `_r` Rotation Algebra (`types.blood`):**
  - Full validation & decoding of all 48 valid `_r` bytes (`Rotation.from_byte`), row-major `to_matrix_i8` / `to_matrix_f32`, column-major `to_cols_f32` (matching `dot_vox::Rotation::to_cols_array_2d`), unit quaternion + uniform flip scale `to_quat_scale`, determinant (`±1`), vector application `apply_i32`, and exact integer-only composition `Rotation.mul`.
- **Dual API — Zero-Alloc Streaming View + High-Level Owned AST:**
  - **`VoxView` (`view.blood`):** `@derive(Copy)` zero-allocation streaming reader (`VoxChunkIter`, `VoxelIter`, `DictIter`, `ModelViewIter`, `MaterialView`, `TransformNodeView`, `FrameIter`, `GroupNodeView`, `ChildIdIter`, `ShapeNodeView`, `ShapeModelIter`, `LayerView`, `RenderObjectView`, `CameraView`, `NoteIter`) with SIMD UTF-8 validation (`std.bytes.validate_utf8`) and DoS count guards — **0 heap allocations** proven via `@budget(max_heap_allocs: 0)`.
  - **`VoxScene` (`scene.blood`):** Owned AST (`Model`, `VoxDict`, `Material`, `LegacyMaterial`, `SceneNode`, `Frame`, `ShapeModel`, `Layer`, `RenderObject`, `Camera`) with typed accessors matching `dot_vox 5.2.0`.
- **Canonical Binary Writer (`writer.blood`):**
  - `VoxWriter` builder & `VoxScene.write_vox` generating spec-compliant v150 and v200 `.vox` files 100% readable by `dot_vox 5.2.0` and MagicaVoxel.
- **Pure & Freestanding:**
  - `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies, zero I/O — works identically on native LLVM, BIR VM, and freestanding `wasm32-unknown-unknown` (`0` host imports).

## Installation

Add `dot_vox` to your `package.blood`:

```blood
Package {
    name: "my_voxel_engine"
    src: "."
    deps: [
        Dep { name: "dot_vox", git: "https://github.com/Blood-Libs/dot-vox", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Zero-Alloc Streaming (`VoxView`)

```blood
let view: dot_vox.VoxView = dot_vox.VoxView.parse(vox_bytes)?
let palette: dot_vox.PaletteView = view.palette()?

let mit: dot_vox.ModelViewIter = view.models()
loop {
    let .Some(model) = mit.next()? else { break }
    let vit: dot_vox.VoxelIter = model.voxels
    loop {
        let .Some(vx) = vit.next() else { break }
        let color: dot_vox.Color = palette.color_at(vx.i)
        let _ = (vx.x, vx.y, vx.z, color)
    }
}
```

### High-Level AST (`VoxScene`) & Writing (`VoxWriter`)

```blood
// Parse full scene into owned AST
let scene: dot_vox.VoxScene = dot_vox.VoxScene.parse(vox_bytes)?
let _ = (scene.version, scene.models.len(), scene.scenes.len(), scene.materials.len())

// Build a canonical v200 .vox file
let w: dot_vox.VoxWriter = dot_vox.VoxWriter.v200()
w.write_model(
    dot_vox.Size { x: 2u32, y: 2u32, z: 2u32 },
    [dot_vox.Voxel { x: 0u8, y: 0u8, z: 0u8, i: 225u8 }],
)?
let encoded: Vec<u8> = w.finish()?
```

## Module Overview

| File | Responsibility |
|---|---|
| `error.blood` | Zero-alloc `@derive(Copy, Eq, Show)` `VoxError` taxonomy, checked arithmetic, LE binary loads, and zero-alloc ASCII integer/vector/float parsers |
| `palette.blood` | `Color`, official 256-color MagicaVoxel `DEFAULT_PALETTE_RGBA_U32`, default `IMAP`, and zero-alloc `PaletteView` / `IndexMapView` |
| `types.blood` | Chunk IDs & `ChunkKind`, `Size`, `Voxel`, `Position`, 48-element Signed Permutation Matrix `Rotation`, and legacy v150 `MattType` / `LegacyMaterial` |
| `view.blood` | Zero-alloc `@derive(Copy)` streaming `VoxView`, `VoxChunkIter`, `VoxelIter`, `DictIter`, `ModelViewIter`, and typed views for all 15 official chunks |
| `scene.blood` | High-level owned `VoxScene` AST, `VoxDict`, `Model`, `Material`, `SceneNode`, `Frame`, `ShapeModel`, `Layer`, `RenderObject`, `Camera` |
| `writer.blood` | Canonical `VoxWriter` builder & `VoxScene.write_vox` v150/v200 encoder |
| `vox_tests.blood` | 14 unit tests covering default palette, canonical wire chunks, full v200 round-trips, legacy `MATT`, nested RIFF chunks, exhaustive 48×48 `Rotation` algebra, ASCII parsers, and all error paths |
| `property_tests.blood` | 3 tests: `@budget(max_heap_allocs: 0)` full-walk proof, `std.Tape` writer round-trip property suite, and zero-trap fuzzing on arbitrary & mutated bytes |

## Parity vs Upstream (`dust-engine/dot_vox` `5.2.0`)

| Feature | `dot_vox 5.2.0` (Rust) | `dot_vox 0.1.0` (Blood) |
|---|---|---|
| `MAIN`, `SIZE`, `XYZI`, `RGBA`, `IMAP` | Yes | Yes (plus zero-alloc views) |
| `nTRN`, `nGRP`, `nSHP`, `LAYR`, `MATL` | Yes | Yes (preserves `node_id` & `layer.id`) |
| `PACK`, `MATT` (v150), `rOBJ`, `rCAM`, `NOTE` | Skipped (`Unknown`) | Fully parsed & written |
| Official 256-color default palette & `IMAP` | Yes | Yes (exact byte-for-byte match) |
| `_r` Signed Permutation Matrix (`to_cols`, `to_quat_scale`, `mul`) | Yes | Yes (48×48 verified + rejects bit 7) |
| Zero-alloc streaming (`@budget(max_heap_allocs: 0)`) | No (`Vec` + `HashMap` allocations) | Yes (`VoxView` = 0 heap allocs) |
| Canonical writer (`write_vox`) | Yes (`std::io::Write`) | Yes (`VoxWriter` + `VoxScene.write_vox`) |
| Freestanding `wasm32-unknown-unknown` (0 host imports) | Requires `default-features = false` | Out of the box (`caps: []`) |

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `dot_vox` 5.2.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`530807686260264794`), ABBA interleaving, and `5×` liveness gates. Full harness and all 172 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 167-dot-vox Benchmark Workload (MagicaVoxel `.vox` v150 / v200 3D Voxel Codec)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.209 ms/call | 0.350 ms/call | **Blood 1.68× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1908 KiB | 2240 KiB | -15% |
| **Native ELF binary** (stripped release) | 160.0 KiB | 339.1 KiB | -53% |
| **Release build time** (cold) | 1.7s | 5.1s | 3.0× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.078 ms/call | 0.837 ms/call | **Blood 10.77× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 22.6 KiB / **8.7 KiB** | 75.0 KiB / 27.8 KiB | -69% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 17.2 KiB / **8.2 KiB** | 65.6 KiB / 29.0 KiB | -72% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=17 executed=17 passed=17 failed=0 skipped=0 refused=0` (0.97s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.68× faster natively** (`0.209 ms` vs `0.350 ms`) and **Blood is 10.77× faster in WASM32** (-72% `Oz` gz), with `0 unsafe`, `caps: []`, -53% native ELF, and -15% Peak RSS.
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

## License

Licensed under the MIT License — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
