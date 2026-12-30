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
