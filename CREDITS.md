# Credits and upstream notes

## Upstream project

The form of this specification — a "build-spec pack": send BUILD.md to your own Muse and have it build a Space from the spec — was inspired by the upstream project:

- **Muse OS** (original) — https://github.com/fuzionix/muse-os
  The original desktop-style Muse Space build-spec project (files, terminal, editor, previews, live system status), published under the MIT license.
- **Muse OS Dafeiyu Desktop** (DIY variant) — https://github.com/shimis-8888/muse-os-dafeiyu
  A customized variant of the same idea; its build specification and code are MIT-licensed, its image assets are not covered by that license.

The spec text in this repository was written from scratch and does not copy the upstream wording. If your own derivative work reuses upstream spec text or code, keep the upstream MIT copyright notice and credit the source.

## Licensing notes

- Specifications, documentation, and example code in this repository: MIT (see `LICENSE`).
- The built-in neutral placeholder theme variables (`themes/neutral/theme.json`): released with the repository under MIT; use and modify freely.
- Theme assets such as wallpapers and icons: **not covered by any license here**. This repository distributes no third-party wallpapers or icons. Use assets you created yourself or are licensed to use, and check their terms yourself (for example, official game artwork usually permits personal, non-commercial use only and may not be redistributed).

## Interaction references

The Dock magnification distance-falloff model follows public write-ups of the macOS Dock implementation (cosine bell falloff, measuring distance at un-magnified positions, real-layout reflow). Parameters are in `specs/dock.md`.
