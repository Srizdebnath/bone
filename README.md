# Bone

**A headless, code-driven, Unity-class 2D/3D game engine built from scratch in [Blood](https://github.com/anomalyco/blood).**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Language: Blood](https://img.shields.io/badge/Language-Blood-crimson.svg)](https://github.com/anomalyco/blood)
[![SRS: v1.0](https://img.shields.io/badge/SRS-v1.0%20Finalized-success.svg)](Bone-SRS.md)
[![ADR: Accepted](https://img.shields.io/badge/Architecture-ADR--001%20Accepted-informational.svg)](docs/architecture/ARCHITECTURE.md)
[![Platform: Linux](https://img.shields.io/badge/Platform-Linux%20x86--64%20%7C%20arm64-lightgrey.svg)](Bone-SRS.md#33-non-functional-requirements-nfr)

---

## Overview

**Bone** is a standalone engine library and runtime with **no GUI editor** — games, scenes, and components are authored purely in Blood code and JSON configuration, compiled to native machine code (or WebAssembly in future targets) with Blood's compile-time ownership safety and zero garbage collection pauses.

### Key Features

- **Code-only workflow** — Unity-style `GameObject` / `Transform` / `Component` hierarchy, single & additive scene loading.
- **Headless-first** — Runs with no display (`OffscreenSoftware` or `NullSimOnly`) for simulation servers, CI, and tests.
- **Pluggable 2D + 3D rendering** — Unified RHI interface with three backends: **OpenGL 3.3+**, **Vulkan 1.x**, and a zero-dependency **software rasterizer** (automatic fallback).
- **Custom 2D & 3D physics** — Built from scratch with rigid bodies, BVH broadphase, SAT/GJK+EPA narrowphase, PGS sequential-impulse solver, joints, raycasts/spherecasts, and 2D/3D character controllers.
- **Service-based testability** — 7 root Blood services (`ClockService`, `RngService`, `FsService`, `WindowService`, `AudioOutputService`, `InputService`, `LoggerService`) injected via `needs`/`provide`.
- **Audio & input** — Spatial 2D/3D audio API on Blood's `audio` package; keyboard, mouse, and Linux `evdev` gamepad input with programmatic event injection.
- **Asset pipeline** — Extended import support (PNG/JPEG/TGA, glTF 2.0/OBJ+MTL/ASCII FBX, WAV/OGG), `mtime`+`xxh64` invalidation, JSON authoring + little-endian `BNSC` binary runtime cache.

---

## Architecture

Full specification: [docs/architecture/ARCHITECTURE.md](docs/architecture/ARCHITECTURE.md) (ADR-001) · [Bone-SRS.md](Bone-SRS.md)

### 1. Layered Architecture & Dependency DAG

Sibling subsystems never import each other — they depend strictly on `WP-0` contracts and are orchestrated by `Core Runtime`.

```mermaid
flowchart TD
    Game["Game Code (samples/pong2d, samples/arena3d)"]
    Core["Core Runtime (Loop, SceneManager, CommandBuffer)"]
    Phys["Physics (2D + 3D, Pure)"]
    Ren["Render (RHI, GL, Vulkan, Software)"]
    Aud["Audio (Mixer, Spatial 3D)"]
    Inp["Input (Keyboard, Mouse, evdev)"]
    Ast["Assets (Database, Importers, JSON/BNSC)"]
    Plt["Platform (X11, Wayland, EGL, VkSurface, Headless)"]
    Ctr["WP-0 Core Contracts & RHI Interface"]
    Blood["Blood std & pkgs (audio, image, math, verify)"]

    Game --> Core
    Core --> Phys
    Core --> Ren
    Core --> Aud
    Core --> Inp
    Core --> Ast
    Core --> Plt
    Phys --> Ctr
    Ren --> Ctr
    Aud --> Ctr
    Inp --> Ctr
    Ast --> Ctr
    Plt --> Ctr
    Ctr --> Blood
```

### 2. Frame Lifecycle & Fixed-Timestep Accumulator

Deterministic 7-phase loop with `FIXED_DT = 1/60s` (`f64` accumulator, max 5 substeps/frame) and barriered structured concurrency.

```mermaid
sequenceDiagram
    participant Loop as Frame Loop
    participant Cmd as CommandBuffer
    participant Ast as AssetDatabase
    participant Inp as InputService
    participant Game as Components
    participant Phy as PhysicsWorld
    participant Aud as AudioMixer
    participant Ren as Renderer RHI

    Loop->>Cmd: 1. SYNC (flush structural mutations)
    Loop->>Ast: 2. ASSETS_DRAIN (commit ready jobs)
    Loop->>Inp: 3. INPUT (pump events, swap buffers)
    Loop->>Game: 4. GAMEPLAY (on_update)
    loop 0..5 fixed steps (FIXED_DT = 1/60s)
        Loop->>Game: on_fixed_update
        Loop->>Phy: 5. PHYSICS (step + event diff)
    end
    Loop->>Aud: 6. AUDIO (mix 512 frames @ 48 kHz)
    Loop->>Ren: 7. RENDER (interpolated snapshot)
```

### 3. Scene Ownership, SlotMap & Hierarchy Model

Arena-backed generational handles eliminate reference cycles and GC pauses while keeping O(1) hierarchy mutations.

```mermaid
classDiagram
    class SceneManager {
        +active_scene: SceneId
        +additive_scenes: Vec~SceneId~
        +load_scene(id)
        +load_additive(id)
    }
    class Scene {
        +id: u16
        +game_objects: SlotMap~GameObject~
        +transforms: SlotMap~Transform~
        +commands: CommandBuffer
    }
    class GameObject {
        +name: String
        +tag: String
        +active: bool
        +hierarchy_depth: u32
        +first_child: Handle~GameObject~
        +prev_sibling: Handle~GameObject~
        +next_sibling: Handle~GameObject~
    }
    class Handle {
        +scene_id: u16
        +index: u32
        +generation: u32
    }
    SceneManager "1" --> "*" Scene
    Scene "1" *-- "*" GameObject
    GameObject --> Handle : references
```

### 4. Renderer Backend Selection & Fallback State Machine

Automatic graceful degradation ensures Bone always runs — even with no GPU or display server.

```mermaid
stateDiagram-v2
    [*] --> ReadConfig
    ReadConfig --> NullSimOnly : mode is HeadlessSimOnly
    ReadConfig --> TryVulkan : config or env selects Vulkan
    ReadConfig --> TryOpenGL : config or env selects OpenGL
    ReadConfig --> Software : config or env selects Software

    TryVulkan --> VulkanActive : init ok
    TryVulkan --> TryOpenGL : init failed (auto fallback)

    TryOpenGL --> OpenGLActive : init ok
    TryOpenGL --> Software : init failed (fallback_occurred = true)

    Software --> SoftwareActive : zero OS deps
    NullSimOnly --> [*]
    VulkanActive --> [*]
    OpenGLActive --> [*]
    SoftwareActive --> [*]
```

### 5. Asset Pipeline & Dual-Format Scene Serialization

Two-stage `mtime` + `xxh64` invalidation feeds pluggable importers and a canonical `SceneData` IR with guaranteed JSON ↔ binary round-trip equality.

```mermaid
flowchart LR
    Src["Source Assets (PNG, JPEG, TGA, glTF, OBJ, ASCII FBX, WAV, OGG)"]
    DB["AssetDatabase (mtime + xxh64)"]
    Imp["Pluggable AssetImporter"]
    IR["Backend-Agnostic Data (RGBA8, MeshData, PCM)"]
    Json["Scene JSON (v1 authoring)"]
    SceneIR["SceneData IR"]
    Bin["BNSC Binary Cache (32B header + CRC32)"]

    Src --> DB --> Imp --> IR
    Json <--> SceneIR
    SceneIR <--> Bin
```

### 6. Parallel Work-Package Delivery Plan

Conflict-free branch architecture: `WP-0` freezes contracts, then `WP-1..WP-10` execute concurrently on disjoint directories before merging through the maintainer gate.

```mermaid
flowchart LR
    WP0["WP-0: core-contracts"]
    WP1["WP-1: core-runtime"]
    WP2["WP-2: platform-linux"]
    WP3["WP-3: input"]
    WP4["WP-4: audio"]
    WP5["WP-5: assets-serial"]
    WP6["WP-6: physics-2d"]
    WP7["WP-7: physics-3d"]
    WP8["WP-8: render-core-sw"]
    WP9["WP-9: render-gl"]
    WP10["WP-10: render-vulkan"]
    WP11["WP-11: samples-docs"]
    Main["Maintainer Gate (main)"]

    WP0 --> WP1
    WP0 --> WP2
    WP0 --> WP3
    WP0 --> WP4
    WP0 --> WP5
    WP0 --> WP6
    WP0 --> WP7
    WP0 --> WP8
    WP0 --> WP9
    WP0 --> WP10
    WP1 --> WP11
    WP6 --> WP11
    WP7 --> WP11
    WP8 --> WP11
    WP1 --> Main
    WP2 --> Main
    WP3 --> Main
    WP4 --> Main
    WP5 --> Main
    WP6 --> Main
    WP7 --> Main
    WP8 --> Main
    WP9 --> Main
    WP10 --> Main
    WP11 --> Main
```

---

## Repository Structure

```text
bone/
├── Bone-SRS.md                    # Finalized SRS v1.0 baseline
├── DECISIONS.md                   # Stakeholder Q&A decision log
├── CHANGELOG.md                   # Semantic versioning changelog
├── LICENSE                        # MIT License
├── THIRD-PARTY-NOTICES.md         # Blood & first-party package notices
├── workspace.blood                # Blood workspace manifest
├── package.blood                  # Bone package manifest (pinned Blood version)
├── docs/
│   ├── architecture/              # ADR-001 (ARCHITECTURE.md)
│   ├── guides/                    # Getting started guides
│   └── api/                       # Generated API reference
├── src/
│   ├── core/                      # Contracts, SlotMap, Loop, Scene, GameObject, Transform, Component
│   ├── render/                    # RHI, Camera, Sprite, Mesh, Material, Light, backends/ (gl, vulkan, software)
│   ├── physics/                   # p2d/, p3d/, queries/, character/
│   ├── audio/                     # AudioSource, AudioListener, Mixer, 3D spatialization
│   ├── input/                     # Keyboard, mouse, gamepad, evdev, synthetic injection
│   ├── assets/                    # AssetDatabase, cache, importers/, serialization/ (json, binary)
│   └── platform/                  # x11/, wayland/, egl/, vk_surface/, headless/
├── samples/
│   ├── pong2d/                    # M4 2D sample game
│   └── arena3d/                   # M4 3D sample game
└── tests/                         # unit/, property/, verify/, integration/
```

## Milestones

| Milestone | Scope | Status |
|---|---|---|
| **M0** | Engine core (contracts, loop, time, scenes, hierarchy, headless, software skeleton) | In progress |
| **M1** | 2D vertical path (sprites, window layer, input, 2D physics, audio, assets) | Planned |
| **M2** | 3D vertical path (meshes, OpenGL + Vulkan backends, 3D physics, glTF/OBJ/FBX, binary cache) | Planned |
| **M3** | Hardening & performance (60 FPS budgets, backend fallback, property/model tests) | Planned |
| **M4** | v1.0 acceptance (2D + 3D sample games, docs, Linux x86-64/arm64 pass) | Planned |

## Getting Started

```bash
# Install Blood (Linux x86-64 / arm64, glibc 2.27+, Clang 16+)
curl -fsSL https://blood-lang.org/install.sh | sh

# Verify Bone
blood check
blood test
```

## License

MIT — see [LICENSE](LICENSE).
