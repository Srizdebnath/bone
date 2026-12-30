# Bone Game Engine — Software Requirements Specification

| Field | Value |
|---|---|
| Document | Bone Engine SRS |
| Version | 1.0 (finalized baseline) |
| Date | 2026-12-30 |
| Status | Finalized v1.0 — every requirement derived from stakeholder Q&A (Appendix A); baseline assumptions `(A#)` confirmed in Appendix B; open questions resolved in Appendix D |
| License | MIT |

---

## 1. Introduction

### 1.1 Purpose

This Software Requirements Specification defines the requirements for **Bone**, a headless, code-driven, general-purpose game engine of Unity-class scope, built entirely from scratch in the **Blood** programming language (https://github.com/anomalyco/blood).

It is intended for Bone's developers and contributors, and serves as the baseline for design, implementation, testing, and acceptance.

### 1.2 Scope

Bone is an engine **library/runtime**, not an application with a UI. Games are authored entirely in Blood code and configuration. Bone v1 covers:

- Engine core: game loop, time, scene management, GameObject/component hierarchy (Unity-style)
- 2D **and** 3D rendering via a pluggable renderer interface with three backends: OpenGL (3.3+), Vulkan, and a software rasterizer
- Custom-built 2D and 3D rigid-body physics from scratch
- Audio via a game-facing API built on Blood's first-party `audio` package
- Input: keyboard, mouse, gamepad (Linux-first)
- Asset import (extended format set) and scene serialization (JSON authoring + binary runtime cache)
- A minimal platform window layer for Linux (X11/Wayland + EGL), with headless/offscreen operation as a first-class mode

v1 **excludes** (see Appendix C): visual editor/GUI, visual scripting, built-in netcode, mobile/console ports, advanced lighting (shadows, GI, PBR), VR/AR.

### 1.3 Definitions, acronyms, and abbreviations

| Term | Definition |
|---|---|
| **Bone** | The game engine specified in this document |
| **Blood** | The general-purpose programming language by anomaly that Bone is written in; compiles to native code and WebAssembly; MIT licensed |
| **GameObject** | A named node in a scene hierarchy; holds a Transform and zero or more Components |
| **Component** | A unit of behavior/data attached to a GameObject (Unity-style component model) |
| **Scene** | A container of GameObjects; the unit of loading/unloading |
| **Backend** | A concrete renderer implementation behind the pluggable renderer interface |
| **Headless** | Running with no display/window (offscreen rendering, server simulation) |
| **Service** | Blood's dependency-injection mechanism (`needs`/`provide`) used for testable engine subsystems |
| **WASM** | WebAssembly; a Blood compilation target |
| **EGL** | OpenGL/Vulkan context-creation API used by the window layer |
| **FR / NFR / IF** | Functional / Non-functional / Interface requirement identifiers |

### 1.4 References

- Blood language repository: https://github.com/anomalyco/blood (MIT; early pre-alpha, no backward compatibility before 1.0)
- Blood website: https://blood-lang.org
- Blood agent skill: `skills/blood/SKILL.md` in the Blood repository
- Decision log: `DECISIONS.md` in this workspace (Appendix A reproduces it)
- This SRS follows the structure of IEEE 830/29148 (purpose/scope, overall description, specific requirements, other requirements, appendices)

### 1.5 Overview

Section 2 describes the product overall (perspective, features, users, constraints, assumptions). Section 3 states the specific requirements: functional (FR-*, grouped by subsystem), external interfaces (IF-*), and non-functional (NFR-*). Section 4 covers documentation and verification. Section 5 defines the milestone ladder and v1 acceptance criteria. Appendices record the decision log (A), flagged assumptions (B), out-of-scope items (C), and open questions (D).

---

## 2. Overall Description

### 2.1 Product perspective

Bone is a standalone engine library written in Blood. A game is a Blood program that depends on Bone as a package and composes engine subsystems in code. There is no editor, no visual tooling, and no built-in runtime UI in v1.

```
┌─────────────────────────────────────────────┐
│  Game code (written in Blood)               │
│  Scenes · GameObjects · Components · Logic  │
├─────────────────────────────────────────────┤
│  Bone engine core                           │
│  Loop · Time · Scene mgr · Hierarchy        │
│  ┌────────┬─────────┬───────┬────────────┐  │
│  │Render  │Physics  │Audio  │Input/Assets │  │
│  │(3      │(2D+3D   │(Blood │(devices,    │  │
│  │backends)│scratch)│audio) │importers)   │  │
│  └────────┴─────────┴───────┴────────────┘  │
├─────────────────────────────────────────────┤
│  Platform layer (Linux-first, portable)     │
│  Window: X11/Wayland · EGL · evdev          │
│  Graphics: OpenGL 3.3+ / Vulkan / software  │
├─────────────────────────────────────────────┤
│  Blood toolchain                            │
│  blood CLI · package.blood · blood test     │
└─────────────────────────────────────────────┘
```

Relationships:

- **Bone ↔ Blood:** Bone is written in Blood and ships as a Blood package (`package.blood`). It may reuse Blood first-party packages where decided (notably `audio`); all engine subsystems themselves are built from scratch.
- **Bone ↔ games:** games depend on Bone, not vice versa. The engine API is pure Blood, exposing services (`needs`/`provide`) so game and engine tests can substitute clock, randomness, audio output, and window.
- **Bone ↔ platform:** the platform layer isolates OS specifics (X11/Wayland, EGL, evdev, GL/Vulkan drivers) behind portable interfaces; Linux x86-64/arm64 is the v1 acceptance target.

### 2.2 Product features (summary)

1. **Code-only engine workflow** — no editor; scenes, components, and games authored in Blood and JSON configuration.
2. **Unity-style scene model** — GameObject hierarchy with Transform + Components; single and additive scene loading.
3. **Pluggable rendering** — one renderer interface, three backends (OpenGL 3.3+, Vulkan, software rasterizer); software backend guarantees operation with no GPU.
4. **2D + 3D from day one** — sprites/orthographic cameras for 2D; meshes/perspective cameras/lighting for 3D.
5. **Custom physics** — 2D and 3D rigid bodies, collisions, joints, raycasts, character controllers, built from scratch in Bone.
6. **Audio on Blood's `audio` package** — sources, listeners, 3D spatialization, mixing via a game-facing API.
7. **Asset pipeline** — extended import set (PNG/JPEG/TGA, glTF/OBJ/FBX-style, WAV/OGG+), JSON scene authoring with binary runtime cache.
8. **Headless-first** — runs with no display (offscreen/software rendering, simulation servers); window layer optional.
9. **Testability by design** — Blood-native unit, property-based, and model-checking tests; engine services are substitutable.
10. **MIT licensed**, Linux-first with portable design.

### 2.3 User characteristics

| User class | Description | Expected skills |
|---|---|---|
| Game developer (primary) | Writes Blood games against the Bone API | Blood proficiency, basic 3D math |
| Engine contributor (secondary) | Extends/fixes Bone subsystems | Blood, graphics/physics fundamentals |
| Integrator (tertiary) | Runs Bone games headless (servers, CI, embedded) | Linux sysadmin basics |

There are **no non-programmer users** in v1: no editor means every interaction with the engine happens through code and configuration files.

### 2.4 Constraints

| ID | Constraint |
|---|---|
| CON-1 | The engine is built 100% from scratch in **Blood**; reuse is limited to Blood std/first-party packages where explicitly chosen (e.g., `audio`). |
| CON-2 | **No GUI components** in v1: no editor, no visual tooling, no built-in runtime UI widgets. |
| CON-3 | **Linux first** (x86-64 and arm64). Other platforms must remain possible via Blood's targets without core redesign, but are not v1 acceptance criteria. |
| CON-4 | Blood is **early pre-alpha** (no backward compatibility before 1.0). Bone must pin a specific Blood version and treat upgrades as planned migration work. |
| CON-5 | Build system is **Blood's own tooling**: `blood` CLI, `package.blood`/`workspace.blood`, `blood check`, `blood test`. |
| CON-6 | Bone is released under the **MIT license**; third-party dependencies must be recorded (e.g., THIRD-PARTY-NOTICES). |
| CON-7 | Blood toolchain prerequisites on Linux: glibc 2.27+, Clang 16+; CPU baseline Intel Haswell / AMD Zen or newer (or `BLOOD_CPU=generic`); WASM builds need `wasm-ld`. |

### 2.5 Assumptions and dependencies

| ID | Assumption / dependency |
|---|---|
| ASM-1 | Developers have a POSIX shell and the Blood toolchain installed (`curl -fsSL https://blood-lang.org/install.sh | sh`). |
| ASM-2 | v1 runtime hosts provide X11 or Wayland plus EGL-capable GL/Vulkan drivers for windowed mode; headless/software mode works without any of these. |
| ASM-3 | A Vulkan loader and driver are present for the Vulkan backend; the software backend is the guaranteed fallback. |
| ASM-4 | Blood's `audio` package provides platform audio output (ALSA/PulseAudio class) on Linux; Bone does not reimplement OS audio. |
| ASM-5 | Games are also written in Blood (single-language workflow). `(A1)` |
| ASM-6 | The Blood version pinned by Bone is stable enough for the v1 duration; Bone tracks Blood releases and re-runs its test suite on each bump. |

---

## 3. Specific Requirements

### 3.1 Functional requirements

#### 3.1.1 Core runtime & scene model (FR-CORE)

| ID | Requirement |
|---|---|
| FR-CORE-001 | The engine shall provide a game loop that, per frame, runs: gameplay update → physics step(s) → render, with a **fixed-timestep simulation** (default 60 Hz, accumulator-driven) and a **variable render timestep**. `(A10)` |
| FR-CORE-002 | The engine shall expose a time service (delta time, fixed-step accumulator, time scale, pause/resume) as a Blood **service** so tests can substitute a deterministic clock. |
| FR-CORE-003 | The engine shall provide a **Unity-style GameObject hierarchy**: named GameObjects with a Transform (position/rotation/scale), parent–child relationships, an active flag, and add/remove/enable/disable of Components. |
| FR-CORE-004 | The engine shall allow user-defined **Components** (Blood types) attached to GameObjects, with lifecycle hooks (at minimum: awake/start, per-update, destroy — Blood-idiomatic equivalents acceptable) and access to the owning GameObject and scene. |
| FR-CORE-005 | The engine shall provide **scene management**: scenes constructed from JSON (A11) or pure code, loaded/unloaded at runtime, supporting a single active scene plus **additively loaded** scenes. `(A13)` |
| FR-CORE-006 | The engine shall use Blood's **structured concurrency** for internal parallel work (e.g., physics islands, render command building, asset import), with task scopes joined before the frame completes and deterministic results given deterministic inputs. `(A8)` |
| FR-CORE-007 | The engine shall run **headless**: with no display or window, using offscreen/software rendering and/or simulation-only operation, on Linux x86-64 and arm64. |

#### 3.1.2 Rendering (FR-REN)

| ID | Requirement |
|---|---|
| FR-REN-001 | The engine shall define a **pluggable renderer interface** (device, surface/swapchain, buffers, textures, pipelines/shaders, draw commands, frame presentation) that all backends implement. |
| FR-REN-002 | The engine shall provide an **OpenGL 3.3+ backend** implementing FR-REN-001. |
| FR-REN-003 | The engine shall provide a **Vulkan backend** implementing FR-REN-001. |
| FR-REN-004 | The engine shall provide a **software rasterizer backend** (no GPU required) implementing FR-REN-001, usable for headless/offscreen rendering and as universal fallback. |
| FR-REN-005 | The engine shall allow backend selection via configuration at startup, with **automatic fallback to the software backend** when the requested backend cannot initialize. |
| FR-REN-006 | The engine shall support **2D rendering**: sprite (textured quad) rendering with order/depth sorting, an orthographic 2D camera, and sprite-frame animation. `(A14)` |
| FR-REN-007 | The engine shall support **3D rendering**: mesh rendering, perspective cameras, materials (base color + diffuse texture), and lights of type directional, point, and spot using a Lambert-style diffuse + ambient shading model. `(A2)` |
| FR-REN-008 | The engine shall provide a **Camera component** covering both modes: perspective (FOV, near/far) and orthographic (size), plus clear color/depth configuration. |
| FR-REN-009 | The engine shall render either to a **window surface** (via the platform layer, FR-PLT) or to an **offscreen framebuffer/texture** (headless use). |
| FR-REN-010 | The renderer shall expose per-frame statistics (draw calls, triangle count, backend name, frame time) for profiling against NFR-PERF budgets. |

#### 3.1.3 Physics (FR-PHY) — custom-built, from scratch in Bone

| ID | Requirement |
|---|---|
| FR-PHY-001 | The engine shall provide **2D rigid-body physics**: bodies of type dynamic/kinematic/static; shapes circle, box, and polygon; gravity; and time integration. |
| FR-PHY-002 | The engine shall provide 2D collision detection and response: broadphase + narrowphase collision, with restitution and friction. |
| FR-PHY-003 | The engine shall provide 2D joints: fixed, distance, and revolute (hinge). |
| FR-PHY-004 | The engine shall provide **3D rigid-body physics**: bodies of type dynamic/kinematic/static; shapes sphere, box, capsule, and convex mesh; gravity; and time integration. |
| FR-PHY-005 | The engine shall provide 3D collision detection and response with restitution and friction. |
| FR-PHY-006 | The engine shall provide 3D joints: fixed, distance, and ball-and-socket. |
| FR-PHY-007 | The engine shall provide **raycast and spherecast** queries in 2D and 3D, returning hit object, point, normal, and distance. |
| FR-PHY-008 | The engine shall provide a **character controller** for 2D and 3D: kinematic movement with gravity, slope handling, and step offset. |
| FR-PHY-009 | Physics shall step on the fixed simulation timestep (FR-CORE-001) and be **deterministic** given identical inputs and step order, so it is property/model-testable. `(A8)` |
| FR-PHY-010 | The engine shall deliver collision events (enter/stay/exit) between collider pairs to game code via component callbacks or Blood-idiomatic equivalents. |

#### 3.1.4 Audio (FR-AUD) — game-facing API built on Blood's `audio` package

| ID | Requirement |
|---|---|
| FR-AUD-001 | The engine shall provide a game-facing audio API **built on Blood's first-party `audio` package**: load/decode, play, stop, pause. `(A4)` |
| FR-AUD-002 | The engine shall provide **AudioSource components** on GameObjects supporting 2D and 3D sound, with play-on-awake / explicit-trigger options. |
| FR-AUD-003 | The engine shall provide **3D spatialization**: per-source position with distance attenuation and stereo pan relative to the listener. (Doppler and advanced effects are v1+ candidates.) |
| FR-AUD-004 | The engine shall provide an **AudioListener** component (typically on the camera) defining the listener position/orientation for spatialization. |
| FR-AUD-005 | The engine shall provide a **mixer**: per-source volume and a master volume control. |
| FR-AUD-006 | The audio output shall be a substitutable Blood **service**, so tests run without real audio hardware (Blood `provide` pattern). |

#### 3.1.5 Input (FR-INP)

| ID | Requirement |
|---|---|
| FR-INP-001 | The engine shall provide **keyboard input**: per-frame key state plus key events (pressed/released), exposed as a code API. |
| FR-INP-002 | The engine shall provide **mouse input**: button states/events, cursor position, and scroll wheel (windowed mode via the platform layer). |
| FR-INP-003 | The engine shall provide **gamepad input**: button states/events and analog axes. (Haptics deferred to v1+.) |
| FR-INP-004 | On Linux, input shall be sourced from X11/Wayland for keyboard/mouse and evdev for gamepads. `(A5)` |
| FR-INP-005 | The input system shall support **programmatic event injection** so simulations and tests can run headless with synthetic input. |

#### 3.1.6 Assets & serialization (FR-AST)

| ID | Requirement |
|---|---|
| FR-AST-001 | The engine shall import **images**: PNG, JPEG, and TGA. Decoders may reuse Blood's `image` package behind a pluggable importer interface, or be from-scratch. `(A7)` |
| FR-AST-002 | The engine shall import **3D models**: glTF 2.0, OBJ (+ MTL), and an FBX-style ASCII-subset importer. `(A3)` |
| FR-AST-003 | The engine shall import **audio**: WAV and OGG Vorbis (FLAC is a stretch goal). |
| FR-AST-004 | The engine shall provide an asset-loading API with **caching**, using Blood services for filesystem/clock so loaders are testable with in-memory substitutes. |
| FR-AST-005 | Scenes shall serialize to **JSON for authoring** and to a **binary format for runtime caching**, representing the same data model (versioned schemas). `(A11)` `(A12)` |
| FR-AST-006 | The engine shall maintain an **asset database** that re-imports assets when their source changes (hash- or mtime-based invalidation). |
| FR-AST-007 | Importers shall produce engine texture/mesh/audio data (e.g., RGBA8 textures with optional mipmaps; meshes with position/normal/UV), independent of any single render backend. |
| FR-AST-008 | Import and load failures shall be reported as Blood **result/error values**, never crash the engine. |

#### 3.1.7 Platform & windowing (FR-PLT)

| ID | Requirement |
|---|---|
| FR-PLT-001 | The engine shall ship a **minimal platform window layer for Linux** with X11 and Wayland backends: window creation, resize, close, and event pumping into the input system. |
| FR-PLT-002 | The platform layer shall create render contexts: **EGL** for the OpenGL backend and a **Vulkan surface** from the window for the Vulkan backend. |
| FR-PLT-003 | The engine shall support a **headless configuration** with no window at all (offscreen rendering and/or simulation-only). |
| FR-PLT-004 | The platform layer shall be a **portable abstraction** so macOS/Windows implementations can be added later without core changes (not a v1 acceptance criterion). |
| FR-PLT-005 | Windows shall support minimal properties: title, size, resizable flag, and fullscreen/borderless mode. |

#### 3.1.8 Tooling & samples (FR-TOL)

| ID | Requirement |
|---|---|
| FR-TOL-001 | Bone shall ship as a **Blood package** consumable through `package.blood`/`workspace.blood`, declaring its pinned compatible Blood version (CON-4, CON-5). |
| FR-TOL-002 | The delivery shall include **two sample games**: one 2D and one 3D, exercising the engine end-to-end (v1 acceptance criteria, A9). |
| FR-TOL-003 | The delivery shall include **documentation**: API reference (generated from Blood doc comments), a getting-started guide, and an architecture overview. |
| FR-TOL-004 | Engine and samples shall pass `blood check` and `blood test` cleanly on the v1 acceptance platforms. |
| FR-TOL-005 | Bone shall follow **semantic versioning** with a maintained changelog. |

### 3.2 External interface requirements (IF)

| ID | Requirement |
|---|---|
| IF-001 | The public **Bone API shall be pure Blood**: `Scene`, `GameObject`, `Transform`, `Component` lifecycle, renderer interfaces, physics types, `AudioSource`/`AudioListener`, input API, and asset loaders — documented with Blood doc comments. Engine subsystems shall be exposed as Blood **services** (`needs`/`provide`) so clock, filesystem, randomness, audio output, and window can be substituted in tests. |
| IF-002 | **Scene JSON schema** (versioned): GameObjects (name, tag, active flag), Transform (position/rotation/scale), component list (type + properties), and asset references. Scenes may be hand-authored or generated by game code. `(A11)` |
| IF-003 | **Binary runtime cache format**: versioned header, little-endian, self-describing; must round-trip equal to the JSON scene data model. `(A12)` |
| IF-004 | **Hardware/platform interfaces**: OpenGL 3.3+, Vulkan 1.x, X11, Wayland, EGL, evdev; audio output delegated to Blood's `audio` package (ALSA/PulseAudio-class backends). |
| IF-005 | **Blood version pinning**: `package.blood` declares the compatible Blood version range; every Blood version bump re-runs the full Bone test suite before adoption. `(ASM-6)` |
| IF-006 | **Headless integration interface**: Bone must be embeddable in a server/simulation process with no display — loop + physics + logic run without any rendering surface. |

### 3.3 Non-functional requirements (NFR)

#### Performance

| ID | Requirement |
|---|---|
| NFR-PERF-001 | The engine shall meet a **60 FPS reference target** (16.6 ms frame budget) on mid-range Linux hardware for the v1 sample games. |
| NFR-PERF-002 | Per-subsystem frame budgets (proposed, `(A6)`): rendering ≤ 8 ms, physics ≤ 4 ms, audio ≤ 1 ms, gameplay/other ≤ 3.6 ms — measurable via FR-REN-010 statistics. |
| NFR-PERF-003 | A reference scene shall load from the binary cache in **< 500 ms** on reference hardware. `(A15)` |

#### Reliability

| ID | Requirement |
|---|---|
| NFR-REL-001 | Memory safety shall come from Blood's **compile-time ownership checking**; no garbage collector pauses on gameplay paths (Blood has no GC). |
| NFR-REL-002 | Invalid scene JSON or asset files shall produce **error values and diagnostics**, never engine crashes (extends FR-AST-008). |
| NFR-REL-003 | **Graceful degradation**: if OpenGL or Vulkan cannot initialize, the engine falls back to the software backend and reports the active backend. |

#### Portability

| ID | Requirement |
|---|---|
| NFR-PORT-001 | v1 acceptance platforms: **Linux x86-64 and arm64** (glibc 2.27+, Clang 16+ toolchain; `BLOOD_CPU=generic` compatible). |
| NFR-PORT-002 | The design shall keep **WebAssembly and other native targets** achievable through Blood without Bone core redesign (non-acceptance for v1). |

#### Maintainability & verification hooks

| ID | Requirement |
|---|---|
| NFR-MAINT-001 | Core algorithms (physics integration, serialization round-trips, scene-graph operations) shall be verified with Blood-native **unit, property-based, and model-checking (`verify`) tests**. |
| NFR-MAINT-002 | The engine shall preserve Blood's **incremental checking** workflow: `blood check` on a small change stays fast for engine-sized codebases. |
| NFR-MAINT-003 | Subsystems shall be **interface-separated** (renderer, physics, audio, input, assets) with OS-specific code confined to the platform layer, so backends can be swapped or added independently. |

#### Licensing

| ID | Requirement |
|---|---|
| NFR-LIC-001 | Bone shall be released under the **MIT license**, with third-party dependencies recorded in a notices file. |

---

## 4. Other Requirements

### 4.1 Documentation (DOC)

| ID | Requirement |
|---|---|
| DOC-001 | The delivery shall include an **API reference** generated from Blood doc comments, regenerated with each release. |
| DOC-002 | The delivery shall include a **getting-started guide**: install Blood, add the Bone package, author a first scene (code + JSON), run windowed and headless. |
| DOC-003 | The delivery shall include an **architecture overview**: subsystem map, renderer/physics/audio interfaces, threading model (Blood structured concurrency), and asset pipeline flow. |

### 4.2 Verification (VER)

| ID | Requirement |
|---|---|
| VER-001 | Verification shall use **Blood-native testing only** (Round 3 decision): unit tests, property-based tests, and model checking via `pkg/verify`. Every subsystem shall have tests; core algorithms additionally get property/model tests (NFR-MAINT-001). |
| VER-002 | **Acceptance** = the two sample games (FR-TOL-002) run windowed and headless, meet NFR-PERF targets, and `blood check` + `blood test` pass cleanly on Linux x86-64 and arm64. `(A9)` |
| VER-003 | *(Non-normative recommendation, not required in v1:)* a CI pipeline running `blood check`/`blood test` on every commit would catch regressions early and may be adopted post-v1. |

---

## 5. Milestones & Delivery (milestone ladder)

Delivery follows the milestone ladder chosen in Round 3 (core → 2D → 3D → polish → sample games).

| ID | Milestone | Scope | Acceptance criteria |
|---|---|---|---|
| **M0** | Engine core | Game loop + fixed timestep (FR-CORE-001/002), GameObject/Transform/Component model (FR-CORE-003/004), scene management JSON+code (FR-CORE-005), headless operation (FR-CORE-007), software-renderer skeleton, Blood package packaging (FR-TOL-001) | A headless Blood app builds a scene, attaches components, and steps the loop with a deterministic substituted clock; unit tests pass; `blood check`/`blood test` green |
| **M1** | 2D vertical path | 2D rendering: sprites, ortho camera, sprite animation (FR-REN-006); window layer X11/Wayland + EGL (FR-PLT-001/002/005); keyboard/mouse input (FR-INP-001/002/004); 2D physics: bodies, collisions, joints, raycasts (FR-PHY-001/002/003/007/010); audio on Blood `audio` package: sources, listener, mixer (FR-AUD-001..005); image + audio import (FR-AST-001/003) | A windowed 2D scene with moving sprites, collisions, and sound holds ~60 FPS on reference hardware; the same scene runs headless via the software backend |
| **M2** | 3D vertical path | 3D rendering: meshes, perspective camera, materials, 3 light types (FR-REN-007/008); OpenGL 3.3+ and Vulkan backends (FR-REN-002/003) behind the same interface (FR-REN-001); 3D physics: shapes, joints, spherecast, character controller (FR-PHY-004/005/006/007/008); model import glTF/OBJ/FBX-style (FR-AST-002); binary scene cache (IF-003, FR-AST-005) | A lit 3D scene renders correctly on both OpenGL and Vulkan backends with equivalent visuals/behavior; a 3D physics demo (e.g., character walking on sloped, jointed geometry) runs at target frame rate |
| **M3** | Hardening & performance | All three backends production-quality (FR-REN-004/005 fallback); extended asset set complete (FR-AST-006/007/008); performance validation against NFR-PERF-001/002/003; reliability hardening (NFR-REL-002/003); property + model-checking tests for physics and serialization (NFR-MAINT-001) | Reference scene hits subsystem budgets (A6); backend fallback demonstrated by forcing GL/Vulkan failure; property/model tests pass for physics determinism and JSON↔binary round-trip |
| **M4** | v1 acceptance | Two sample games — one 2D, one 3D (FR-TOL-002); full documentation (DOC-001..003, FR-TOL-003); MIT licensing + third-party notices (NFR-LIC-001); semver release tag (FR-TOL-005) | Both sample games run windowed and headless on Linux x86-64/arm64, meet the 60 FPS target, ship with docs, and the full test suite is green `(A9)` |

**Versioning note:** Bone tracks Blood's pre-alpha reality (CON-4): expect Bone `0.x` releases through M0–M3, with the M4-tagged release as the v1 milestone. Blood version bumps follow IF-005 (full test suite re-run before adoption).

---

## Appendix A — Decision log (source of every requirement)

All requirements above derive from three rounds of stakeholder Q&A (recorded in `DECISIONS.md`).

**Round 1 — identity & scope**

| # | Topic | Decision |
|---|---|---|
| R1-1 | Scope | Unity-class general-purpose engine, built 100% from scratch; engine name ≠ "Blood" |
| R1-2 | "Headless" | **No GUI at all** — pure code-driven; no editor; games authored in code/config |
| R1-3 | First platform | **Linux** first (desktop/server); portable design |
| R1-4 | Language | **Blood** (existing language by anomaly) |
| R1-5 | Game types | **Both 2D and 3D** from the start |
| R1-6 | Rendering | **Pluggable renderer interface**, multiple backends |

**Round 2 — architecture**

| # | Topic | Decision |
|---|---|---|
| R2-1 | Engine name | **Bone** |
| R2-2 | Blood | Existing MIT language: github.com/anomalyco/blood; native + WASM targets; ownership memory safety (no GC); structured concurrency; service-based testing; `@derive` codegen |
| R2-3/4 | Paradigm / execution model | Resolved by Blood itself |
| R2-5 | Scene model | **Unity-style GameObject hierarchy** (code-only authoring) |
| R2-6 | Physics | **Custom 2D + 3D rigid-body physics from scratch** |
| R2-7 | Render backends | **All three from the start**: OpenGL, Vulkan, software rasterizer |

**Round 3 — constraints & delivery**

| # | Topic | Decision |
|---|---|---|
| R3-1 | Windows | **Bone ships a minimal platform window layer** (Linux X11/Wayland + EGL) |
| R3-2 | Asset formats | **Extended set**: PNG, glTF (+OBJ), WAV/OGG + JPEG, TGA, FBX-style, more audio |
| R3-3 | Serialization | **JSON authoring + binary runtime cache** |
| R3-4 | Audio | **Built on Blood's `audio` package** |
| R3-5 | Performance | **60 FPS** reference target + per-subsystem budgets |
| R3-6 | Testing | **Blood-native only**: unit + property-based + model checking |
| R3-7 | Licensing | **MIT** |
| R3-8 | Delivery | **Milestone ladder** → sample games (one 2D, one 3D) as v1 acceptance |
| — | Build system | Blood's own tooling (`blood` CLI, `package.blood`) — assumed, no objection |

## Appendix B — Confirmed baseline assumptions

All assumptions below are adopted as the **SRS v1.0 baseline** (subject to revision via change control):

| ID | Assumption |
|---|---|
| A1 | Single-language workflow: games are written in Blood too |
| A2 | v1 lighting = directional/point/spot with Lambert diffuse + ambient; no shadows/GI/PBR in v1 |
| A3 | "FBX-style" = simple ASCII FBX subset importer; binary FBX deferred |
| A4 | OS audio output delegated to Blood's `audio` package (ALSA/PulseAudio-class); Bone adds the game API + spatialization |
| A5 | Linux input: X11/Wayland for keyboard/mouse, evdev for gamepads |
| A6 | Subsystem frame budgets: render ≤ 8 ms, physics ≤ 4 ms, audio ≤ 1 ms, logic/other ≤ 3.6 ms (sum = 16.6 ms) |
| A7 | Image decoding may reuse Blood's `image` package behind a pluggable importer interface |
| A8 | Simulation determinism: physics + logic deterministic given identical inputs/step order; rendering may be non-deterministic |
| A9 | v1 acceptance = milestone M4: two sample games + docs + green tests |
| A10 | Fixed-timestep simulation at 60 Hz default with accumulator; variable render timestep |
| A11 | Scene JSON hand-authored or code-generated (no editor); versioned schema |
| A12 | Binary cache: little-endian, versioned header, round-trips equal to the JSON model |
| A13 | Additive (multi-scene) loading included in v1 (Unity-class default) |
| A14 | Sprite-frame animation in v1; skeletal animation deferred to v1+ |
| A15 | Reference scene loads from binary cache in < 500 ms (proposed target) |
| A16 | Physics solver default: sequential impulse (projected Gauss–Seidel) with semi-implicit Euler integration (proposed) |

## Appendix C — Out of scope for v1

- Visual editor / GUI tooling of any kind (CON-2)
- Visual scripting or data-flow graph systems
- Built-in netcode / multiplayer framework
- Mobile (iOS/Android) and console ports
- VR/AR support
- Advanced lighting: shadow maps, global illumination, PBR pipeline (A2)
- Skeletal animation / animation state machines (A14 — sprite-frame only in v1)
- Compressed texture formats (e.g., ASTC/BCn) — v1 ships RGBA8 + optional mipmaps
- Gamepad haptics; audio Doppler and advanced DSP effects
- Binary FBX import (A3)
- WebAssembly as a v1 acceptance target (achievable via Blood, NFR-PORT-002)
- CI pipeline as a hard requirement (recommended, non-normative — VER-003)

## Appendix D — Resolved open questions

| ID | Question | Resolution (v1.0) |
|---|---|---|
| Q1 | Confirm skeletal animation stays deferred past v1? | **Confirmed:** Deferred past v1 (A14). |
| Q2 | Confirm physics solver default (sequential impulse, semi-implicit Euler)? | **Confirmed:** Sequential impulse + semi-implicit Euler (A16). |
| Q3 | Confirm v1 textures = RGBA8 + optional mipmaps, no compressed formats? | **Confirmed:** RGBA8 + optional mipmaps only in v1. |
| Q4 | Should long music tracks stream from disk in v1, or is full-load audio enough? | **Confirmed:** Full-load audio in v1; disk streaming deferred to v1+. |
| Q5 | Initial Bone version: `0.1.0` at M0 through `1.0.0` at M4, or stay `0.x` while Blood is pre-alpha? | **Confirmed:** `0.1.0` at M0 → `1.0.0` at M4, with IF-005 Blood version pinning. |

---

*Bone SRS v1.0 (finalized baseline). Every requirement traces to Appendix A; baseline assumptions (Appendix B) and resolved questions (Appendix D) are locked for implementation. Change history is tracked alongside `DECISIONS.md` and `CHANGELOG.md`.*