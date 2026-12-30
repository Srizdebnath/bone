# Changelog

All notable changes to **Bone** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] - 2026-12-30 (M0 In Progress)

### Added
- Finalized `Bone-SRS.md` v1.0 baseline (47 functional requirements, 6 interface requirements, 12 non-functional requirements).
- Accepted `docs/architecture/ARCHITECTURE.md` (ADR-001) after dual independent architecture proposals and lead review.
- Published 6 Mermaid architecture diagrams in `README.md` (dependency DAG, frame loop, scene ownership, renderer fallback, asset pipeline, parallel work-package plan).
- Initialized repository directory structure for Core, Rendering (OpenGL/Vulkan/Software), Physics (2D/3D), Audio, Input, Assets, Platform, Samples, Docs, and Tests.
- Added MIT license, third-party notices, Blood workspace/package manifests, and initial README.
- **WP-1 Core Runtime** (`origin/feat/core-runtime`): Implemented `SlotMap`, `Scene` hierarchy, `CommandBuffer`, `SceneManager`, and runtime tests.
- **WP-2 Physics 2D** (`origin/feat/physics-2d`): Implemented deterministic 2D physics (bodies, collision detection, joints, queries, and tests).
- **WP-3 Physics 3D** (`origin/feat/physics-3d`): Implemented deterministic 3D physics (bodies, collision detection, joints, queries, and tests).
- **WP-4 Render Core & Software Backend** (`origin/feat/render-core-sw`): Added camera, sprite rendering, software framebuffer backend, and tests.
- **WP-5 Input** (`origin/feat/input`): Implemented double-buffered `InputState`, deadzone/axis handling, and unit tests (`FR-INP-001..005`).
- **WP-6 Audio** (`origin/feat/audio`): Added audio mixer, 2D/3D spatialization, recording sink, and unit tests (`FR-AUD-001..006`).
- **WP-7 Assets & Serialization** (`origin/feat/assets-serial`): Added `BNSC` binary cache header/CRC32 and `AssetDatabase` 2-stage invalidation with tests.
- **CI & Docs** (`a9aec89`): Added Blood 0.0.28 GitHub Actions workflow (`.github/workflows/ci.yml`) and fixed Mermaid diagram syntax in `README.md`.
- **WP-8 Assets JSON** (`origin/feat/assets-json`): Added JSON scene parser/serializer (`scene_json.blood`) and unit tests.
- **WP-9 Assets Importers** (`origin/feat/assets-importers`): Added WAV audio, TGA image, OBJ+MTL and ASCII FBX model importers with unit tests.
- **WP-10 Linux Platform** (`origin/feat/platform-linux`): Added headless window, X11/Wayland backend configs, and platform tests.
- **WP-11 Render Backends** (`origin/feat/render-backends`): Added OpenGL and Vulkan backend implementations and backend tests.
- **WP-12 Samples & Docs** (`origin/feat/samples-docs`): Added `docs/guides/getting-started.md`, `samples/pong2d`, and `samples/arena3d` simulations with tests.

### Wave 3 — Hardening, Real Sample Binaries & Audit (`WP-14..WP-16`)
- Wired `samples/pong2d/main.blood` and `samples/arena3d/main.blood` to execute real 10-frame headless simulations (`blood run pong2d.main` and `blood run arena3d.main` both exit `0`).
- Eliminated all **10 `blood lint` warnings** (0 warnings remaining; `scene_json_escape`/`scene_json_encode`/`scene_json_to_bnsc_envelope` return typed `Result<..., BoneError>`, dead `fbx_count_str` removed, `@derive(Copy)` added to `ErrorKind` and `TextureFormat`, 16 obsolete `.gitkeep`s removed).
- Added 7 new unit tests across `core`, `input`, `audio`, `physics/p2d`, and `physics/p3d` covering previously untested public APIs (**97/97** tests passing).
- Hardened `.github/workflows/ci.yml` with strict `blood lint` and real `pong2d.main` / `arena3d.main` build + run smoke checks.
- Added honest implementation audit matrix in `docs/architecture/IMPLEMENTATION-STATUS.md`.
