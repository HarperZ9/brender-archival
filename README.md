<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/HarperZ9/brender-archival/main/docs/art/hero-dark.svg">
  <img src="https://raw.githubusercontent.com/HarperZ9/brender-archival/main/docs/art/hero-light.svg" alt="brender-archival: Rebuild BRender from pinned source with a build ladder anyone can rerun. Bundles of fine lines carry the work through 5 stations, pin, materialize, build, ladder and package, along a sweeping path into a bright core." width="100%">
</picture>

# brender-archival

Run Argonaut's 1990s BRender 3D engine on a modern 64-bit PC, and rebuild the
original 1998 v1.3.2 source from pinned public commits with a 21-rung verification ladder anyone can rerun.

[![version: 0.3.0](https://img.shields.io/badge/version-0.3.0-e6e1d6?style=flat-square&labelColor=1a1712)](https://github.com/HarperZ9/brender-archival/releases/latest)
[![CI](https://github.com/HarperZ9/brender-archival/actions/workflows/ci.yml/badge.svg)](https://github.com/HarperZ9/brender-archival/actions/workflows/ci.yml)
[![license](https://img.shields.io/badge/license-MIT-e6e1d6?style=flat-square&labelColor=1a1712)](https://github.com/HarperZ9/brender-archival/blob/main/LICENSE)
![python 3.11+](https://img.shields.io/badge/python-3.11%2B-e6e1d6?style=flat-square&labelColor=1a1712)

## Tools Are Philosophy

Software preservation fails when classic rendering engines survive only as unbuildable source dumps, folklore patches, or opaque emulator binaries. True archival stewardship treats historic graphics code with physical and mathematical rigor: pin the exact authorized upstream source, build an out-of-tree clean-room harness without vendoring restricted files, verify every rasterizer stage from fixed-point/float vector math up to rendered pixelmaps, and record SHA-256 receipts so checking stays cheaper than lying.

`brender-archival` serves as the clean-room 1990s software-renderer restoration and archival flagship companion within **[Zain Dana Harper](https://harperz9.github.io)'s** five-flagship [Sovereign Epistemics Stack](https://harperz9.github.io/):

- **[BuildLang v2.1.0](https://github.com/HarperZ9/buildlang):** Self-hosted Stage-2 zero-C compiler (`GAPS=0`), `0`-ULP deterministic math (`N105`), `Debuild` binary lifter (`192,797` funcs/s), and `N106` 5-backend Unified Shader IR.
- **[The Playground / Superframe v2.1.0](https://github.com/HarperZ9/superframe):** Modern real-time rendering and world engine (`40/40` `native/bld/` `0`-ULP C++23 parity, `N102` Hybrid Voxel+Polygon `2.03M` rays/s `0` leaks, `N99` `70.17%` octahedral impostor overdraw reduction, `600/600` 5-backend GPU shaders).
- **[RAW DX12 v7.1.0](https://github.com/HarperZ9/raw):** DirectX 12 physically based renderer (`583/583` runtime checks, `96/96` moving-camera DX12 pass).
- **[The Flywheel v2.2.0](https://github.com/HarperZ9/flywheel):** Deterministic verification and provenance infrastructure (`31` consolidated packages, `115/115` Three-Plate Oracle recall, `Data Forge` `283.7k` rows/s Merkle-sealed).
- **[The Commons / CMMNS v3.12.0](https://github.com/HarperZ9/cmmns):** Public empirical proof corpus (`465,147` multimodal records) and RFC 6962 `cib-verify`.

## What ships in this repository

BRender is the real-time 3D engine Argonaut Software built in the 1990s behind titles such as *Carmageddon*, *Croc*, and *FX Fighter*, later released under the MIT licence. This repository delivers three verified artifacts on top of that public release:

- **brview:** A 64-bit Windows and Linux model viewer that opens BRender's 1998 `.dat`, `.pix`, and `.pal` sample assets with mouse, keyboard, and gamepad orbit controls plus a toggleable 256-colour indexed period rasterizer look.
- **The Keeper's Hour:** An original narrative game built on the engine: the final watch at a coastal lighthouse told through branching dialogue with three endings.
- **Reproducible 1998 v1.3.2 Source Harness:** An out-of-tree CMake materializer around an unmodified checkout of the public v1.3.2 snapshot, verified by a 21-target CTest ladder climbing from vector math and scene-graph transforms up to `softrend` + `pentprim` software rasterization.

Zero proprietary source files, commercial game assets, or restricted SDK materials are stored in this repository.

## Run it (User Quickstart)

Download `brview-<version>-windows-x64.zip` or `brview-<version>-linux-x64.tar.gz`
from [releases](https://github.com/HarperZ9/brender-archival/releases), verify
it against the `.sha256` sidecar beside it, unpack it, and run `brview.exe`
(Windows) or `./brview` (Linux) with no installer required. `Tab` cycles the bundled models,
mouse drag orbits, and `8` toggles the 256-colour indexed look.

```text
brview.exe                    cycle through the bundled models
brview.exe my.dat my.pix      open your own model and texture
brview.exe --force-software   draw with BRender's software rasteriser
```

To render one deterministic frame and exit, set `BRVIEW_SHOT=frame.ppm` and `BRVIEW_SCENE=n`.
*The Keeper's Hour* standalone downloads (`keepers-hour-<version>-windows-x64.zip`,
Linux tarball, and AppImage) sit on the same releases page (~25 minutes per playthrough); source lives in [games/keepers-hour](games/keepers-hour/README.md) (code MIT, narrative and art CC BY 4.0).

Both 64-bit applications build against BRender 1.4 from
[BlazingRenderer/BRender](https://github.com/BlazingRenderer/BRender) (MIT), which ports the 32-bit x86 assembly kernels to portable C and adds SDL and OpenGL drivers, passing the full 21-target CTest ladder on 64-bit hosts. Pin and build details live in [modern/README.md](modern/README.md), and planned milestones sit in [docs/ROADMAP.md](docs/ROADMAP.md).

## Verified scope and platform boundaries

- **64-bit viewer and game (`brview` + *The Keeper's Hour*):** Require OpenGL 3.3, or run CPU-only with `--force-software`. Linux release archives target `glibc 2.38+` (Ubuntu 24.04+, Debian 13+, Fedora 39+).
- **1998 BRender v1.3.2 source rebuild:** Verified as a 32-bit Visual Studio `Win32` `Debug` build (`21/21` CTest targets passing), pairing upstream C directories with clean-room portable C ports of the period Pentium/MMX primitives.
- **23-engine archival corpus:** Alongside the active BRender restoration, this repository curates `342` schema-validated JSON records across `23` historic 3D engines (`22` additional targets held as rights-audited metadata and source dossiers).

## How it compares

- **[BlazingRenderer/BRender](https://github.com/BlazingRenderer/BRender)** is
  the maintained modern engine fork. `brender-archival` pins a verified commit, ships `brview` and *The Keeper's Hour* on top of it, and measures pixel-for-pixel parity against the 1998 v1.3.2 rasterizer (`parity/`).
- **Foone Turing's [BRender-v1.3.2](https://github.com/foone/BRender-v1.3.2)**
  preserves the original 1998 MIT source snapshot as released. `brender-archival` adds the out-of-tree CMake build system, portable C primitive ports, and 21-rung automated CTest verification suite around that unmodified snapshot.
- **Emulators and DOSBox** execute compiled 1990s binaries inside virtualized DOS/Win9x machines. `brender-archival` compiles and tests the engine directly from source on modern hosts so graphics programmers can inspect, instrument, and extend every pipeline stage.

## The 1998 source, rebuilt

From the public BRender v1.3.2 source snapshot (MIT, provenance via Foone
Turing, release authorized by former Argonaut CEO Jez San), pinned at commit
`d88d0ed41122664b9781015b517db64353e16f19`, the materializer generates an
out-of-tree CMake harness that references the source checkout in place.

Verified on 2026-08-27 as a Visual Studio Win32 Debug build:

- 21/21 native CTest targets pass.
- The period-pipeline rung compiles `softrend` and `pentprim` from the upstream tree
  itself, binds `pentprim`'s primitive library, and drives
  `BrZbSceneRender`.
- The period-pipeline rung renders `dat/sph32.dat` as an eight-frame nonblack
  orbit and reports `final_frame_lit=19284 valid=true` for the release media
  source run.
- Release hardening covers generated-C JSON escaping, caller-owned workfile
  protection, material-resolve third-edge initialization, INDEX_8 palette
  lookup, and removal of stale investigation diagnostics.

The period-pipeline textured path through the original v1.3.2 Win32 harness executes cleanly and isolates a measured vertex-layout and state mismatch that currently outputs unlit black pixels on that specific path; textured rendering is fully verified across the portable rungs and the 64-bit BRender 1.4 parity suite (`parity/`). For the v1.3.2 Win32 harness specifically, completed period-pipeline textured output, 64-bit compilation, and original-author endorsement remain outside the claimed rung boundary.

![Eight stages taking pinned upstream source to a running ladder: pin, materialize, compat, configure, build, ladder, capture, package. One upstream commit of the public BRender v1.3.2 source is named in the record. The materializer writes forty files out of tree, none of them copied from upstream: the CMake project, the compatibility C ports that stand in for the period assembly kernels, and the smoke programs. CMake configures a Visual Studio Win32 target against the named source directory, and the FLOAT core is built from eight upstream directories under nine compile definitions. Twenty-one targets then run under CTest, twenty from the generated project plus the period-pipeline rung that binds softrend and pentprim into one process. Frames and transcripts are captured, and the packager hashes everything it stages. The transcript recorded on the twenty-seventh of August 2026 reports twenty-one of twenty-one passed with none failed. Three outcomes: the ladder renders a nonblack orbit, some assembly kernels remain linkage stubs, and a completed textured period render is not claimed.](docs/art/ladder-lane.svg)

| Rung | Verified capability |
|---|---|
| Vector math | scalar and vector core |
| Framework startup | `BrBegin` / `BrEnd` |
| Wireframe | `BrMatrix4Perspective` into a memory pixelmap |
| Scene graph | model actors projected through BRender's v1db transforms |
| Solid shaded | portable C scanline rasterizer, per-face lighting |
| Depth buffer | per-pixel occlusion in the portable rung |
| Textured | perspective-correct texture mapping in the portable rung |
| Datafile models | `BrModelLoad` renders real `.dat` models |
| UV-textured models | loaded model UV coordinates drive texture sampling |
| Multi-part assembly | `BrModelLoadMany` composites the 12-part coupe |
| Gouraud shading | per-vertex normals and smooth gradients |
| Plotter output | hidden-line-removed SVG polylines, pen-plotter ready |
| Asset audit | loaded model geometry, face indices, degenerate faces, and material attachment |
| Pixelmap audit | `BrPixelmapLoad` probes period `.pix` and `.pal` files |
| Material audit | `BrMaterialLoad` identifiers, flags, index_base, and colour-map attachment |
| Pixelmap round trip | `BrPixelmapSave` then reload, with safe caller-owned workfile handling |
| Material resolve | `BrMaterialLoad` material attached to loaded model faces and rendered |
| File-texture sampling | loaded period `.pix` sampled with palette-aware INDEX_8 lookup |
| Game shell | deterministic INIT/LOAD/RUN/TEARDOWN frame loop over loaded assets |
| Host semantic | host file round trips without deleting preexisting caller-owned workfiles |
| Period pipeline | softrend plus pentprim built from upstream, nonblack ZB sphere output |

## Release media

The current public media is generated from verified nonblack render output or
from factual diagrams/cards. Black diagnostic frames and generative imitation
are excluded. Provenance, commands, dimensions, hashes, input attribution,
metrics, and scope boundaries are recorded in
[gallery/release-20260827/provenance-manifest.json](gallery/release-20260827/provenance-manifest.json).

| | |
|---|---|
| ![period pipeline still](gallery/release-20260827/period-pipeline-still.png) | ![period pipeline orbit contact sheet](gallery/release-20260827/period-pipeline-orbit-contact-sheet.png) |
| ![release evidence card](gallery/release-20260827/evidence-card.png) | ![pipeline diagram](gallery/release-20260827/pipeline-diagram.png) |

The social preview card is
[gallery/release-20260827/social-card-1200x630.png](gallery/release-20260827/social-card-1200x630.png).
The full progress sequence is
[gallery/release-20260827/progress-sequence.png](gallery/release-20260827/progress-sequence.png).

## Gallery

These captures are produced by render smokes from BRender's public sample
models. They are public release output, not vendored upstream assets.

| | |
|---|---|
| ![wireframe](gallery/01-wireframe-cube.png) | ![scene graph](gallery/02-scene-graph-cube.png) |
| ![solid shaded](gallery/03-solid-shaded.png) | ![depth buffer](gallery/04-depth-buffer.png) |
| ![textured](gallery/05-texture-mapped.png) | ![datafile models](gallery/06-datafile-models.png) |
| ![uv globe](gallery/07-uv-textured-globe.png) | ![multipart coupe](gallery/08-multipart-coupe.png) |
| ![gouraud sphere](gallery/09-gouraud-sphere.png) | ![teapot plotter](gallery/10-teapot-plotter.png) |

The plotter rung also writes ready-to-plot SVG:
[gallery/10-teapot-plotter.svg](gallery/10-teapot-plotter.svg).

See [docs/BRENDER-ARCHIVAL.md](docs/BRENDER-ARCHIVAL.md) for the full archival packet, provenance records, and reproduction steps.

## Developer Build & Verification Walkthrough

### 1. Reproduce the 1998 BRender v1.3.2 Harness Build

The `engine-revival` CLI comes from [Engine Revival](https://github.com/HarperZ9/engine-revival), pinned in `pyproject.toml` and installed automatically with this repository:

```powershell
python -m pip install -e ".[test]"
engine-revival materialize-brender-harness `
  --source-root <BRender-v1.3.2 checkout> `
  --output-root <harness directory>
cmake -S <harness> -B <build> -A Win32 "-DBRENDER_SOURCE_DIR=<BRender-v1.3.2 checkout>"
cmake --build <build> --config Debug
ctest --test-dir <build> -C Debug --output-on-failure
```

`brender_core_model_smoke <model.dat> <out.ppm>` doubles as a headless `.ppm` renderer for any period `.dat` model.

### 2. Run the Corpus, Artwork, and Python Test Suite

![Eight stages taking a lead from an empty directory to a published page: seed, record, schema, validate, rights, audit, index, publish. The seed command lays out one directory per record kind, twelve of them, covering targets, artifacts, sources, tasks, milestones, accessions, reproductions, snapshots, readiness, builds, harnesses and attempts. Each finding becomes one JSON file. Twelve schemas name the fields a record of that kind must carry, and the validate command reports any record that omits one. Every artifact carries a redistribution status and an access level, and the audit command refuses the combination of restricted material with a publishable level. The index command renders the twenty-three engine targets as one table, and the report command writes the generated pages out of the corpus. Three hundred and forty-two records sit on disk across the twelve kinds, and the audit returns no messages against them on this checkout. Three outcomes: a public record whose page regenerates from it, a reference held as metadata only, or a holding that is not held at all.](docs/art/archive-lane.svg)

```powershell
python -m pip install -e ".[test,media]"
engine-revival seed
engine-revival validate
engine-revival audit-public
engine-revival index
engine-revival report
python tools/check_repo_art.py
python scripts/check_art_receipts.py
python -m pytest -q
```

Findings live as structured JSON records first (`readiness/`, `harnesses/`,
`attempts/`, `reproductions/`, `sources/`, `targets/`), and generated pages
under `docs/generated/` are deterministic views over that corpus.

![A table of twelve rows: what is in the archive, how many of it there are, and where each number is read from. Twelve record kinds are named in RECORD_DIRS, and three hundred and forty-two JSON records sit across their directories, with sources leading at seventy-eight and artifacts and accessions at sixty each. Twenty-three engine targets span fifteen categories: eight carry curated public sources and fifteen carry curated public metadata. Sixty-two of the seventy-eight sources are rated high confidence and sixteen moderate. Five artifacts are marked do-not-redistribute; four are metadata-only and one is public-reference, so none of them is publishable, and their accessions all record no holding. The audit command returns no messages against the whole corpus. Twelve schemas name the required fields. The report command writes two hundred and fourteen files and leaves the tree byte-identical. The BRender ladder runs twenty-one targets under CTest, the materializer generates fifty-one files, and the FLOAT core is built from eight upstream directories under nine compile definitions. Eighty-nine Python tests cover the release media, the packager, the project metadata, the modern build pins, the game script and every number drawn here; the engine-revival package carries its own tests.](docs/art/corpus-table.svg)

### 3. Package a Reproducible Release Stage

```powershell
python scripts/package_brender_release.py `
  --source-root <BRender-v1.3.2 checkout> `
  --output-root <release stage directory>
```

The packager stages the materialized harness, README, CTest transcripts, current
release media, provenance manifest, `SHA256SUMS.txt`, and
`package-receipt.json`, copying zero proprietary source or restricted assets.

## Ecosystem Integration & BuildLang v2.1.0 Migration Bridge

`brender-archival` forms the historical software-rasterization and clean-room parity foundation connecting classic fixed-point/float rendering directly into **[The Playground / Superframe v2.1.0](https://github.com/HarperZ9/superframe)**, **[RAW DX12 v7.1.0](https://github.com/HarperZ9/raw)**, and **[BuildLang v2.1.0](https://github.com/HarperZ9/buildlang)**:

- **`Superframe v2.1.0` (`HarperZ9/superframe`):** Bridges clean-room software rasterization and bit-exact frame parity (`50/61` byte-identical classic scenes in `parity/`) into modern zero-C rendering: `40/40` `native/bld/` shaders with `0`-ULP C++23 parity, `N102` Hybrid Voxel+Polygon watertight ray core (`2.03M` rays/s, `0` leaks), `N99` octahedral impostors (`70.17%` overdraw reduction), and `600/600` certified 5-backend `N106` GPU shaders.
- **`RAW DX12 v7.1.0` (`HarperZ9/raw`):** Connects deterministic frame-loop verification into modern DirectX 12 physically based rendering (`583/583` runtime checks, `96/96` moving-camera DX12 pass).
- **`BuildLang v2.1.0` (`BuildSDK`, `buildc port`, & `Debuild`):** Developers porting C rasterizer primitives (`pentprim`, MMX setup/dither tables, scanline kernels) or analyzing legacy x86 binaries can lift and transpile C/assembly workflows into zero-C `BuildLang v2.1.0` modules using `BuildSDK`, the `buildc port` 12-language transpiler, and `Debuild` (`192,797` funcs/s deterministic binary lifter).

## License

MIT, the same terms Argonaut's BRender v1.3.2 was published under. Copyright
2026 Zain Dana Harper; see [LICENSE](LICENSE). This covers the whole
repository, `gallery/` included.

- The C ports of BRender routines that the harness builds ship in the
  engine-revival package (`engine_revival/brender_compat/`), MIT, with their
  upstream notice. Material from BRender keeps that notice, copyright 1998
  Argonaut Software Limited, also kept here in
  [LICENSES/MIT-BRender.txt](LICENSES/MIT-BRender.txt).
- `gallery/` holds frames rendered with BRender. See
  [gallery/LICENSE-NOTE.md](gallery/LICENSE-NOTE.md).

Releases 0.1.1 and earlier were published under AGPL-3.0-or-later, and 0.2.0
under FSL-1.1-MIT; those copies keep the terms they shipped with. The BRender
source itself is fetched from the public upstream and never vendored here.
Records under `sources/`, `snapshots/`, `artifacts/` and `targets/` describe
other projects; any text they quote stays with its owner.

## Public docs

- [Revival mission](docs/REVIVAL-MISSION.md)
- [BRender archival packet](docs/BRENDER-ARCHIVAL.md)
- [Public boundary](docs/PUBLIC-BOUNDARY.md)
- [Recovery workflow](docs/RECOVERY-WORKFLOW.md)
- [Generated public index](docs/generated/index.md)
- [Generated corpus database](docs/generated/database.json)
- [Generated production readiness](docs/generated/production-readiness.md)
- [Generated harnesses](docs/generated/harnesses.md)
- [Generated attempts](docs/generated/attempts.md)
- [Contributing](CONTRIBUTING.md)

Built by **[Zain Dana Harper](https://harperz9.github.io)** in Seattle as part of the [Sovereign Epistemics Stack](https://harperz9.github.io/): [BuildLang v2.1.0](https://github.com/HarperZ9/buildlang) | [Superframe v2.1.0](https://github.com/HarperZ9/superframe) | [RAW DX12 v7.1.0](https://github.com/HarperZ9/raw) | [The Flywheel v2.2.0](https://github.com/HarperZ9/flywheel) | [CMMNS v3.12.0](https://github.com/HarperZ9/cmmns).
