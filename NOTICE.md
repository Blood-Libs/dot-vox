# NOTICE

`dot_vox` (`Blood-Libs/dot-vox`) is an independent, clean-room pure Blood implementation of the
MagicaVoxel `.vox` (v150 / v200) binary 3D voxel format codec, featuring a zero-allocation
streaming view (`VoxView`), a high-level owned scene AST (`VoxScene`), and a canonical binary
writer (`VoxWriter`).

## Upstream Reference Studied

- **Project:** `dust-engine/dot_vox` (crate `dot_vox` `5.2.0`)
  - **Repository:** <https://github.com/dust-engine/dot_vox>
  - **Commit SHA studied:** `27673ab` (tag `v5.2.0`)
  - **Original Author:** David Edmonds (`edmonds.d.r@gmail.com`) and contributors
  - **Original License:** `MIT`

## Specifications Implemented

- **MagicaVoxel File Format `.vox` (ephtracy/voxel-model):**
  - Core format (`MagicaVoxel-file-format-vox.txt`): `"VOX "` header + version (`150` / `200`),
    RIFF-like chunk tree (`id: [u8; 4]`, `content_size: u32`, `children_size: u32`), `MAIN`, `PACK`,
    `SIZE`, `XYZI`, `RGBA` (including the official 256-color default palette), and legacy `MATT`
    binary materials (`Diffuse`, `Metal`, `Glass`, `Emissive`, property bitmask bits `0..=7`).
  - Extension format (`MagicaVoxel-file-format-vox-extension.txt`): `STRING`, `DICT`, `ROTATION`
    signed permutation matrix byte (`_r`, 48 elements with 3×3 matrix and quaternion/scale
    decomposition + integer composition), scene graph (`nTRN`, `nGRP`, `nSHP`), `LAYR`, `MATL`
    PBR materials, `rOBJ`, `rCAM`, `NOTE`, and `IMAP`.

This repository contains no Rust source code copied verbatim from the upstream crate; all Blood
source files are original implementations written in Blood `v0.0.26` and licensed under the MIT
License (see `LICENSE`).
