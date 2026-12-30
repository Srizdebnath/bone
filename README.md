# Bone

**A headless, code-driven, Unity-class 2D/3D game engine built from scratch in [Blood](https://github.com/anomalyco/blood).**

[![Bone CI](https://github.com/Srizdebnath/bone/actions/workflows/ci.yml/badge.svg)](https://github.com/Srizdebnath/bone/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Language: Blood](https://img.shields.io/badge/Language-Blood%200.0.28-crimson.svg)](https://github.com/anomalyco/blood)
[![SRS: v1.0](https://img.shields.io/badge/SRS-v1.0%20Finalized-success.svg)](Bone-SRS.md)
[![ADR: Accepted](https://img.shields.io/badge/Architecture-ADR--001%20Accepted-informational.svg)](docs/architecture/ARCHITECTURE.md)
[![Platform: Linux](https://img.shields.io/badge/Platform-Linux%20x86--64%20%7C%20arm64-lightgrey.svg)](Bone-SRS.md#33-non-functional-requirements-nfr)

---

## Launch Video

[![Watch the Bone v0.1.0 launch video (72s, 1080p)](assets/media/bone-launch-poster.jpg)](assets/media/bone-launch.mp4)

> Click the poster above to watch **[`assets/media/bone-launch.mp4`](assets/media/bone-launch.mp4)** (`1920×1080`, `30 fps`, `72s`, `7.2 MB` — ElevenLabs voiceover & SFX, custom D-minor synthwave soundtrack).

---

## Overview

**Bone** is a standalone engine library and runtime with **no GUI editor** — games, scenes, and components are authored purely in Blood code and JSON configuration, compiled to native machine code (or WebAssembly in future targets) with Blood's compile-time ownership safety and zero garbage collection pauses.

### Key Features

- **Code-only workflow** — Unity-style `GameObject` / `Transform` / `Component` hierarchy, single & additive scene loading.
- **Headless-first** — Runs with no display (`OffscreenSoftware` or `NullSimOnly`) for simulation servers, CI, and tests.
- **Pluggable 2D + 3D rendering** — Unified RHI interface with three backends: **OpenGL 3.3+**, **Vulkan 1.x**, and a zero-dependency **software rasterizer** (automatic fallback).
- **Custom 2D & 3D physics** — Built from scratch with rigid bodies, broadphase/narrowphase collision, sequential-impulse solver, joints, raycasts/spherecasts, and 2D/3D character controllers.
- **Service-based testability** — 7 root Blood services (`ClockService`, `RngService`, `FsService`, `WindowService`, `AudioOutputService`, `InputService`, `LoggerService`) injected via `needs`/`provide`.
- **Audio & input** — Spatial 2D/3D audio API on Blood's `audio` package; keyboard, mouse, and Linux `evdev` gamepad input with programmatic event injection.
- **Asset pipeline** — Extended import support (PNG/JPEG/TGA, glTF 2.0/OBJ+MTL/ASCII FBX, WAV/OGG), `mtime`+hash invalidation, JSON authoring + little-endian `BNSC` binary runtime cache.

---

## Architecture

Full specification: [docs/architecture/ARCHITECTURE.md](docs/architecture/ARCHITECTURE.md) (ADR-001) · [Bone-SRS.md](Bone-SRS.md)

### 1. Layered Architecture & Dependency DAG

Sibling subsystems never import each other — they depend strictly on `WP-0` contracts and are orchestrated by `Core Runtime`.

```mermaid
graph TD
    Game["Game Code"]
    Core["Core Runtime"]
    Phys["Physics 2D and 3D"]
    Ren["Render RHI and Backends"]
    Aud["Audio Mixer and Spatial"]
    Inp["Input State and Injection"]
    Ast["Assets and Serialization"]
    Plt["Platform Linux and Headless"]
    Ctr["WP-0 Core Contracts"]
    Blood["Blood std and packages"]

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

Deterministic 7-phase loop with a 60 Hz fixed-timestep accumulator (`max 5 substeps per frame`).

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

    Loop->>Cmd: 1 SYNC flush mutations
    Loop->>Ast: 2 ASSETS_DRAIN commit ready jobs
    Loop->>Inp: 3 INPUT pump and swap buffers
    Loop->>Game: 4 GAMEPLAY on_update
    loop Fixed Steps 60 Hz
        Loop->>Game: on_fixed_update
        Loop->>Phy: 5 PHYSICS step and diff events
    end
    Loop->>Aud: 6 AUDIO mix 48 kHz buffer
    Loop->>Ren: 7 RENDER submit snapshot
```

### 3. Scene Ownership, SlotMap & Hierarchy Model

Arena-backed generational handles eliminate reference cycles and GC pauses while keeping O(1) hierarchy mutations.

```mermaid
classDiagram
    class SceneManager {
        +active_scene
        +loaded_scenes
        +load_scene()
        +load_additive()
    }
    class Scene {
        +scene_id
        +slots
        +objects
        +commands
    }
    class GameObject {
        +name
        +tag
        +active
        +hierarchy_depth
        +first_child
        +prev_sibling
        +next_sibling
    }
    class Handle {
        +scene_id
        +index
        +generation
    }
    SceneManager --> Scene : owns
    Scene --> GameObject : stores
    GameObject --> Handle : links
```

### 4. Renderer Backend Selection & Fallback State Machine

Automatic graceful degradation ensures Bone always runs — even with no GPU or display server.

```mermaid
stateDiagram-v2
    [*] --> ReadConfig
    ReadConfig --> NullSimOnly : headless sim only
    ReadConfig --> TryVulkan : prefer Vulkan
    ReadConfig --> TryOpenGL : prefer OpenGL
    ReadConfig --> Software : prefer Software

    TryVulkan --> VulkanActive : init ok
    TryVulkan --> TryOpenGL : init failed

    TryOpenGL --> OpenGLActive : init ok
    TryOpenGL --> Software : init failed

    Software --> SoftwareActive : zero OS deps
    NullSimOnly --> [*]
    VulkanActive --> [*]
    OpenGLActive --> [*]
    SoftwareActive --> [*]
```

### 5. Asset Pipeline & Dual-Format Scene Serialization

Two-stage `mtime` + hash invalidation feeds pluggable importers and a canonical `SceneData` IR with JSON ↔ binary round-trip equality.

```mermaid
graph LR
    Src["Source Assets"]
    DB["AssetDatabase"]
    Imp["Asset Importers"]
    IR["Backend Neutral Data"]
    Json["Scene JSON v1"]
    SceneIR["SceneData IR"]
    Bin["BNSC Binary Cache"]

    Src --> DB
    DB --> Imp
    Imp --> IR
    Json --> SceneIR
    SceneIR --> Json
    SceneIR --> Bin
    Bin --> SceneIR
```

### 6. Parallel Work-Package Delivery Plan

Conflict-free branch architecture: `WP-0` freezes contracts, then Wave 1 (`WP-1..WP-7`) and Wave 2 (`WP-8..WP-12`) run concurrently on isolated git worktrees.

```mermaid
graph LR
    WP0["WP-0 contracts"]
    W1["Wave 1: WP-1 to WP-7"]
    W2["Wave 2: WP-8 to WP-12"]
    Main["main branch and CI"]

    WP0 --> W1
    W1 --> Main
    Main --> W2
    W2 --> Main
```

---

## Repository Structure

```text
bone/
├── .github/workflows/ci.yml       # Blood 0.0.28 check + test CI gate
├── Bone-SRS.md                    # Finalized SRS v1.0 baseline
├── DECISIONS.md                   # Stakeholder Q&A decision log
├── CHANGELOG.md                   # Semantic versioning changelog
├── LICENSE                        # MIT License
├── THIRD-PARTY-NOTICES.md         # Blood & first-party package notices
├── workspace.blood                # Blood workspace manifest (pinned 0.0.28)
├── package.blood                  # Bone package manifest
├── docs/
│   ├── architecture/              # ADR-001 (ARCHITECTURE.md)
│   ├── guides/                    # Getting started guides
│   └── api/                       # Generated API reference
├── src/
│   ├── core/                      # Contracts, SlotMap, Scene, CommandBuffer, SceneManager
│   ├── render/                    # RHI, Camera, Sprite, backends/ (gl, vulkan, software)
│   ├── physics/                   # p2d/, p3d/, queries/, character/
│   ├── audio/                     # AudioSource, AudioListener, Mixer, 3D spatialization
│   ├── input/                     # Double-buffered keyboard, mouse, gamepad, injection
│   ├── assets/                    # AssetDatabase, importers/, serialization/ (json, binary)
│   └── platform/                  # x11/, wayland/, egl/, vk_surface/, headless/
├── samples/
│   ├── pong2d/                    # 2D sample game
│   └── arena3d/                   # 3D sample game
└── tests/                         # Integration & verification scaffolds
```

## Milestones

| Milestone | Scope | Status |
|---|---|---|
| **M0** | Engine core (contracts, SlotMap, Scene, CommandBuffer, SceneManager, headless, CI) | **Complete** (`90/90` tests green) |
| **M1** | 2D vertical path (sprites, software rasterizer, input, 2D physics, audio, assets, `pong2d`) | **Complete** (Wave 2 merged) |
| **M2** | 3D vertical path (Lambert, 3D physics, GL/Vulkan backends, BNSC binary, `arena3d`) | **Complete** (Wave 2 merged) |
| **M3** | Hardening & performance (60 FPS budgets, backend fallback, property/model tests) | Planned |
| **M4** | v1.0 acceptance (2D + 3D sample games, docs, Linux x86-64/arm64 pass) | Planned |

## Getting Started

```bash
# Install Blood 0.0.28 (Linux x86-64 / arm64, glibc 2.27+, Clang 16+)
curl -fsSL https://blood-lang.org/install.sh | sh -s -- --version 0.0.28
export PATH="$HOME/.blood/bin:$PATH"

# Verify Bone
blood check
blood test
```

## License

MIT — see [LICENSE](LICENSE).
