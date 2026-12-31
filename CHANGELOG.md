# Changelog

All notable changes to `dot_vox` (`Blood-Libs/dot-vox`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Error Taxonomy & Zero-Alloc Binary/ASCII Utilities (`error.blood`):**
  - `@derive(Copy, Eq, Show)` `VoxError` covering truncation, integer overflow, magic/MAIN validation,
    chunk bounds, fixed chunk lengths, DoS count guards (`XYZI`, `DICT`, `STRING`, scene nodes),
    UTF-8 validation, `_r` rotation validation, legacy `MATT` validation, and writer constraints.
  - Checked `u64` math, LE binary loaders (`i32`/`f32`), and zero-alloc ASCII integer, triple
    (`_t`, `_color`), and `f32` parsers.
- **Official MagicaVoxel Palette & Index Map (`palette.blood`):**
  - Exact 256-color official MagicaVoxel default palette (`DEFAULT_PALETTE_RGBA_U32`) and default
    identity `IMAP` (`[1, 2, ..., 255, 0]`), backed by zero-alloc `PaletteView` and `IndexMapView`.
- **Core Geometry, `_r` Rotation Algebra & Legacy `MATT` (`types.blood`):**
  - All 15 official chunk IDs (`MAIN`, `PACK`, `SIZE`, `XYZI`, `RGBA`, `MATT`, `MATL`, `nTRN`,
    `nGRP`, `nSHP`, `LAYR`, `rOBJ`, `rCAM`, `NOTE`, `IMAP`) and `ChunkKind`.
  - Complete 48-element Signed Permutation Matrix `Rotation` (`from_byte`, `to_matrix_i8`,
    `to_matrix_f32`, `to_cols_f32`, `to_quat_scale`, `determinant`, `mul`, `apply_i32`).
  - Compact 44-byte `@derive(Copy)` `LegacyMaterial` (`MATT`) covering all 4 material models and
    property bits `0..=7` (including bit-7 `isTotalPower` without trailing float payload).
- **Zero-Allocation Streaming Codec (`view.blood`):**
  - `@derive(Copy)` `VoxView`, `VoxChunkIter`, `VoxChunkView`, `VoxelIter`, `DictIter`,
    `ModelViewIter`, `MaterialView`, `TransformNodeView`, `FrameIter`, `GroupNodeView`,
    `ChildIdIter`, `ShapeNodeView`, `ShapeModelIter`, `LayerView`, `RenderObjectView`, `CameraView`,
    and `NoteIter` with SIMD UTF-8 validation and `@budget(max_heap_allocs: 0)` proofs.
- **High-Level Owned AST (`scene.blood`) & Canonical Writer (`writer.blood`):**
  - `VoxScene`, `VoxDict`, `Model`, `Material`, `SceneNode`, `Frame`, `ShapeModel`, `Layer`,
    `RenderObject`, `Camera` with typed PBR/scene accessors matching `dot_vox 5.2.0`.
  - `VoxWriter` builder & `VoxScene.write_vox` generating spec-compliant v150/v200 `.vox` files.
- **Verification Suite (`vox_tests.blood`, `property_tests.blood`):**
  - 17 tests (unit, exhaustive 48×48 rotation algebra, `@budget(max_heap_allocs: 0)` proof,
    `std.Tape` round-trip property suite, and zero-trap fuzzing), plus verified against real
    MagicaVoxel v150/v200 fixtures (`placeholder.vox`, `axes.vox`, etc.) and full 262.35 KiB
    benchmark fixture parity.
