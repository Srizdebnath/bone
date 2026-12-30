# Bone Engine — Architecture Decision Record (ADR-001)

| Field | Value |
|---|---|
| Status | Accepted (Baseline v1.0) |
| Date | 2026-12-30 |
| SRS Baseline | [`Bone-SRS.md`](../../Bone-SRS.md) v1.0 |
| Blood Toolchain | `blood_version = ">=0.1.0 <0.2.0"` |
| License | MIT |

## 1. Context & Architectural Principles

Bone is a headless-first, code-driven, Unity-class 2D/3D game engine written 100% in Blood (no editor, no runtime GUI, no GC). First-party Blood package reuse is restricted to `audio`, `image`, `math`, and `verify` (declared in `package.blood`).

Core principles:
1. **Acyclic, interface-separated modules** for fast incremental `blood check`.
2. **Testability by design**: all OS/hardware/non-deterministic boundaries are substitutable Blood services (`needs`/`provide`).
3. **Headless-first**: full support for both `OffscreenSoftware` rendering and `NullSimOnly` (no renderer) operation.
4. **Deterministic simulation**: fixed 60 Hz physics + canonical ID sorting + barriered structured concurrency.
5. **Zero crashes on bad input**: all load/import/backend failures return typed `Result<T, EngineError>` values.

## 2. Layered Dependency DAG

```text
Game Code (samples/pong2d, samples/arena3d, user games)
    │
    ▼
Core Runtime (src/core runtime: loop, SceneManager, Scene, CommandBuffer)
    │
    ├──► Physics  (src/physics: p2d, p3d, queries, character)  [pure, zero I/O]
    ├──► Render   (src/render: rhi, 2D/3D pipelines, gl/vulkan/software)
    ├──► Audio    (src/audio: mixer, spatialization, Bone Audio API)
    ├──► Input    (src/input: double-buffered state, event queue, evdev)
    ├──► Assets   (src/assets: AssetDatabase, importers, JSON + BNSC binary)
    └──► Platform (src/platform: x11, wayland, egl, vk_surface, headless)
    │
    ▼
Core Contracts & RHI Interface (WP-0: handles, errors, services, POD resources, SceneData IR, rhi.blood)
    │
    ▼
Blood std + first-party packages (audio, image, math, verify)
```

Sibling subsystems (`physics`, `render`, `audio`, `input`, `assets`, `platform`) **never import each other**. They communicate exclusively through WP-0 contract types orchestrated by `core` runtime.

## 3. Ownership, Memory & Handle Model

- **Scene arenas**: per-`Scene` generational `SlotMap<T>` backed by contiguous storage; no GC pauses.
- **Scene handles**: `Handle<T> { scene_id: u16, index: u32, generation: u32 }`.
- **RHI handles**: opaque newtypes (`BufferHandle`, `TextureHandle`, `ShaderHandle`, `PipelineHandle`, `RenderTargetHandle`, `SurfaceHandle`) wrapping `GpuHandle { backend_id: u8, index: u32, generation: u32 }`.
- **Hierarchy**: intrusive doubly-linked child lists (`first_child`, `prev_sibling`, `next_sibling`, `hierarchy_depth`) on `GameObject` (storing `name`, `tag`, `active`, `Transform`).
- **Structural mutations**: deferred through `CommandBuffer` and flushed deterministically at sync points.
- **Multi-scene**: `SceneManager` supports one active scene plus additively loaded scenes (`FR-CORE-005`).
- **Component lifecycle**: `on_awake`, `on_start`, `on_enable`, `on_disable`, `on_update`, `on_fixed_update`, `on_destroy` with owning `Handle<GameObject>` and `SceneId`.

## 4. Root Blood Services (`needs`/`provide`)

All 7 root services live as traits in `src/core/services.blood`:
1. `ClockService` — monotonic time (`f64`), delta time, `time_scale`, `pause`/`resume`, `is_paused`.
2. `RngService` — deterministic seeded PRNG.
3. `FsService` — filesystem read/write/stat/watch (in-memory fake for tests).
4. `WindowService` — window create/resize/close, `WindowConfig { title, width, height, resizable, mode }`, event pump, native surface descriptor.
5. `AudioOutputService` — PCM output sink wrapping Blood `audio` (`Null`/`RecordingAudioOutput` fakes).
6. `InputService` — double-buffered keyboard/mouse/gamepad state + `inject_event(InputEvent)`.
7. `LoggerService` — structured diagnostic logging.

`PhysicsWorld` requires **zero** services (pure function of state + inputs + fixed `dt: f32`).

## 5. Execution Loop & Structured Concurrency

Fixed-timestep accumulator loop (`FIXED_DT = 1.0 / 60.0` `f64`, frame delta clamp `0.25s`, max `5` substeps/frame):
1. `SYNC` — flush `CommandBuffer`, update scene graph lifetimes.
2. `ASSETS_DRAIN` — drain completed background asset import jobs deterministically.
3. `INPUT` — pump `WindowService`/`evdev` (or synthetic queue) into double-buffered `InputService`.
4. `GAMEPLAY` — run component `on_update` hooks.
5. `PHYSICS` — run `0..5` fixed steps (`dt = 1/60` `f32`): `on_fixed_update`, broadphase/narrowphase/solver, canonical `(min_id, max_id)` collision event diffing (`Enter` / `Stay` / `Exit`).
6. `AUDIO` — update listener/sources, 3D attenuation + constant-power stereo pan, 512-frame @ 48 kHz mixer to `AudioOutputService`.
7. `RENDER` — build interpolated `RenderSnapshot` (skipped in `NullSimOnly` mode), submit `CommandList` to active RHI backend, collect `FrameStats`.

Parallelism uses Blood structured concurrency with **join barriers before frame end**:
- Transform propagation parallelized by `hierarchy_depth` level.
- Physics islands sorted by canonical ID and solved in parallel.
- Render command list building parallelized per bucket.
- Asset decoding runs on background scoped jobs, committed only in `ASSETS_DRAIN`.

## 6. Subsystem Decisions

### 6.1 Rendering (`src/render`)
- `rhi.blood`: device, surface/swapchain, buffers, textures, shaders, pipelines, render targets, `CommandList`, `FrameStats { backend_name, draw_calls, triangles, vertices, frame_time_us, fallback_occurred }`, `RendererConfig`.
- Selection order: `config.backend -> BONE_RENDERER -> Vulkan -> OpenGL -> Software`; automatic fallback to `Software` on init failure (`FR-REN-005`). `NullSimOnly` disables rendering entirely.
- **OpenGL 3.3+**: EGL, GLSL 330, state cache, FBO readback.
- **Vulkan 1.x**: `VkInstance` 1.1+, slab allocator, `FRAMES_IN_FLIGHT = 2`, 2 descriptor sets, SPIR-V, headless `VkImage` readback.
- **Software rasterizer**: half-space edge-function, top-left fill rule, perspective-correct `1/w`, 64×64 tile-parallel option + deterministic single-thread mode, **zero OS deps**.
- **2D pipeline**: `SpriteRenderer`, `SpriteAnimator`, sort key `(layer, order, z, tex, entity_id)`, 4096-quad batcher.
- **3D pipeline**: `MeshRenderer`, `Material` (base color + diffuse texture), `Light` (directional/point/spot, Lambert diffuse + ambient, `MAX_LIGHTS = 16`), opaque front-to-back, transparent back-to-front.
- **Camera**: unified `Camera` component supporting `Perspective` and `Orthographic`, clear color/depth/flags, priority.

### 6.2 Physics (`src/physics`)
- Custom 2D (`p2d`) and 3D (`p3d`) rigid-body engines: `Dynamic`, `Kinematic`, `Static` bodies.
- Broadphase: Dynamic AABB Tree BVH.
- Narrowphase: analytical + SAT (2D circles/boxes/polygons); GJK + EPA (3D spheres/boxes/capsules/convex meshes).
- Solver: sequential impulse (PGS) + semi-implicit Euler (`A16`), restitution & friction.
- Joints: 2D (`Fixed`, `Distance`, `Revolute`); 3D (`Fixed`, `Distance`, `BallAndSocket`).
- Queries: 2D & 3D `raycast` and `spherecast` returning hit object, point, normal, distance.
- Character controllers: **both** `CharacterController2D` and `CharacterController3D` (collide-and-slide, gravity, slope handling, step offset).
- Events: canonical `(min_id, max_id)` pair diffing delivering `Enter`, `Stay`, `Exit`.

### 6.3 Audio (`src/audio`)
- Built on Blood's first-party `audio` package via `AudioOutputService`.
- Full-load PCM `AudioClip` (Q4).
- `AudioListener` & `AudioSource` (2D/3D, `play_on_awake`, `looping`, explicit `play/stop/pause/resume`).
- 3D spatialization: distance attenuation + constant-power stereo pan relative to listener.
- `AudioMixer`: per-source volume + master volume; 512-frame @ 48 kHz mixing buffer.

### 6.4 Input & Platform (`src/input`, `src/platform`)
- Linux selection order: `BONE_PLATFORM -> WAYLAND_DISPLAY -> DISPLAY -> Headless`.
- `x11`, `wayland`, `egl`, `vk_surface`, `headless` backends.
- Keyboard/mouse from X11/Wayland; gamepads from Linux `evdev`; `inject_event` for headless/testing.

### 6.5 Assets & Serialization (`src/assets`)
- `AssetDatabase` using `FsService` + `ClockService` with 2-stage `mtime` + `xxh64` hash invalidation.
- Pluggable `AssetImporter<T>` producing backend-agnostic `TextureData` (RGBA8 + optional mipmaps), `MeshData` (pos/normal/UV), `AudioClipData` (PCM).
- Formats: Images (PNG, JPEG, TGA); Models (glTF 2.0, OBJ+MTL, ASCII FBX subset — binary FBX returns typed error); Audio (WAV, OGG Vorbis; FLAC stretch goal).
- `SceneData` IR with versioned JSON authoring schema (v1) and little-endian `BNSC` binary runtime cache (32B header + magic + version + CRC32 + section directory), guaranteeing `json -> ir -> bin -> ir == json -> ir`.

## 7. Performance Budgets & Verification

- Target: 60 FPS (`16.6 ms`): render `≤ 8 ms`, physics `≤ 4 ms`, audio `≤ 1 ms`, gameplay/other `≤ 3.6 ms`; binary scene load `< 500 ms`.
- Blood-native testing only (`VER-001`): unit (`tests/unit/`), property (`tests/property/`), `pkg/verify` model checking (`tests/verify/`), integration (`tests/integration/`).
