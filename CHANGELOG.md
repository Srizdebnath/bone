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

### Wave 4 — Real 3D Software Rasterizer, JSON Decoder, EGL/VkSurface & PPM Codec (`WP-17..WP-20`)
- **WP-17** (`feat/w4-egl-vksurface`): Added EGL 1.4/1.5 context config (`GL 3.3 Core`, RGBA8/D24S8, vsync) and `VkSurfacePlan` extension negotiation (`X11`, `Wayland`, `Headless`).
- **WP-18** (`feat/w4-json-decode`): Added recursive-descent JSON `SceneData` decoder with full unescaping (`\"`, `\\`, `\/`, `\b`, `\f`, `\n`, `\r`, `\t`, `\uXXXX`) and verified full `SceneData -> JSON -> BNSC -> JSON -> SceneData` round-trip equality.
- **WP-19** (`feat/w4-mesh3d-sw`): Added pure-Blood 3D software mesh rasterizer (`SwMat4`, perspective/ortho, unit cube 24v/36i, backface culling, barycentric depth buffer, Lambert diffuse + ambient shading, `FrameStats`).
- **WP-20** (`feat/w4-docs-ppm`): Added binary Netpbm PPM P6 RGBA8 encoder/decoder and `docs/api/REFERENCE.md` API index (`DOC-001`).
- Verification: `blood check` ok, **120/120** tests passed, `blood lint` 0 errors / 0 warnings, `pong2d.main` and `arena3d.main` exit `0`.

### Wave 5 — glTF 2.0/GLB, Real 3D Cube Render, Unified EngineRuntime & Release Workflow (`WP-21..WP-24`)
- **WP-21** (`feat/w5-gltf-parser`): Added real GLB 2.0 binary container decoder (`JSON`/`BIN` chunks, bounds checks) and glTF 2.0 JSON metadata validator (`FR-AST-002`, `FR-AST-008`).
- **WP-22** (`feat/w5-arena-render-ppm`): Rendered a real lit 3D unit cube in `samples/arena3d/arena_render.blood` using `sw3d_rasterize_mesh`, verified backface culling stats (`draw_calls == 1`, `triangles == 2`, `vertices == 6`), and exported verified binary PPM P6 bytes.
- **WP-23** (`feat/w5-engine-loop`): Added unified `EngineRuntime` 7-phase deterministic frame loop (`SYNC -> INPUT -> PHYSICS -> AUDIO -> RENDER/SKIP`) unifying `TimeState`, `SceneManager`, `CommandBuffer`, `InputState`, `AudioMixer`, and `FrameStats` (`ADR-001 §5`).
- **WP-24** (`feat/w5-release-docs`): Added tag-driven `.github/workflows/release.yml` (`v*`, least-privilege `contents: read`/`write`, `SHA256SUMS.txt`, Linux sample binaries) and updated `docs/architecture/IMPLEMENTATION-STATUS.md`.
- Verification: `blood check` ok, **137/137** tests passed, `blood lint` 0 errors / 0 warnings, `pong2d.main` and `arena3d.main` exit `0`.

### Wave 6 — Broadphase Sweep-and-Prune, Wavefront MTL Parser & E2E Integration (`WP-26..WP-28`)
- **WP-26** (`feat/w6-bvh-broadphase`): Added exact deterministic 2D/3D sweep-and-prune broadphase (`bp_aabb2d_pairs`, `bp_aabb3d_pairs`) and sorted region queries (`bp_query_aabb2d`, `bp_query_aabb3d`) verified permutation-invariant (`FR-PHY-002/005/009`).
- **WP-27** (`feat/w6-mtl-parser`): Added Wavefront `.mtl` material library parser (`newmtl`, `Ka`, `Kd`, `d`, `Tr`, `map_Kd`) with lookup helper and typed error rejection (`FR-AST-002`, `FR-AST-008`).
- **WP-28** (`feat/w6-engine-integration`): Added 4 cross-subsystem E2E integration tests (`OBJ -> sw3d -> PPM P6`, `EngineRuntime -> Scene -> JSON -> BNSC -> JSON -> SceneData`, `EngineRuntime -> Input -> AudioMixer -> RecordingAudioOutput`, and 60-frame bit-identical deterministic dual-run replay).
- Verification: `blood check` ok, **154/154** tests passed, `blood lint` 0 errors / 0 warnings, `pong2d.main` and `arena3d.main` exit `0`.

### Wave 7 — Mipmaps, Texture Sampler, 2D Sprite Quad Batcher & Perf Budgets (`WP-29..WP-31`)
- **WP-29** (`feat/w7-mipmap-sampler`): Added RGBA8 2×2 box-filter mipmap chain generator and Nearest/Bilinear sampler with `ClampToEdge`, `Repeat`, and `MirroredRepeat` wrap modes (`FR-AST-007`).
- **WP-30** (`feat/w7-batch2d`): Added deterministic 2D sprite quad batcher coalescing consecutive same-texture sprites, splitting on texture switch or `max_quads_per_batch` overflow, with `flip_x`/`flip_y` UV handling (`FR-REN-006/010`).
- **WP-31** (`feat/w7-bench-budget`): Added `NFR-PERF-001..003` frame and binary-load budget evaluator (`render <= 8ms`, `physics <= 4ms`, `audio <= 1ms`, `logic <= 3.6ms`, `total <= 16.666ms`, `load < 500ms`).
- Verification: `blood check` ok, **174/174** tests passed, `blood lint` 0 errors / 0 warnings, `pong2d.main` and `arena3d.main` exit `0`.

### Wave 8 — PNG/JPEG/OGG Headers, Direct BNSC Scene Codec, Linux evdev & Final Docs (`WP-32..WP-35`)
- **WP-32** (`feat/w8-img-aud-headers`): Added PNG `IHDR`, JPEG `SOF0/SOF2`, and OGG Vorbis identification header decoders/validators (`FR-AST-001/003/008`).
- **WP-33** (`feat/w8-bnsc-scene`): Added direct little-endian binary `SceneData <-> BNSC` serializer/deserializer with IEEE-754 float bit encoding, typed `PropValue` tags, and CRC32 verification (`IF-003`, `NFR-PERF-003`).
- **WP-34** (`feat/w8-evdev-decoder`): Added Linux 64-bit 24-byte `struct input_event` `evdev` decoder with key/mouse/gamepad/scroll mapping and `ABS_*` axis normalization (`FR-INP-003/004`).
- **WP-35** (`feat/w8-final-docs`): Updated `docs/api/REFERENCE.md` and `docs/architecture/IMPLEMENTATION-STATUS.md`; removed remaining obsolete `.gitkeep` files in populated directories.
- Verification: `blood check` ok, **191/191** tests passed, `blood lint` 0 errors / 0 warnings, `pong2d.main` and `arena3d.main` exit `0`.
- **Tagged release:** `v0.1.0`.

### Wave 9 — Zero Lint Findings & Linux C-ABI Catalog (`WP-36..WP-37`)
- **WP-36** (`feat/w9-zero-advice`): Eliminated all 8 remaining `blood lint` advice notices (`large_copy_struct` removed from `Camera`/`PongState`/`RigidBody2D`/`RigidBody3D`; `bool_param_flag` grouped into `AudioPlaybackFlags`/`DisplayEnv`/`BackendAvailability`). Result: **`ok: 0 lint findings`**.
- **WP-37** (`feat/w9-ffi-abi`): Added pure-Blood Linux C-ABI library catalog (`x11`, `wayland-client`, `egl`, `gl`, `vulkan`, `alsa`, `evdev`) with verified LP64 struct layout tests and `docs/guides/native-ffi.md`.
- Verification: `blood check` ok, **197/197** tests passed, **`ok: 0 lint findings`**, `pong2d.main` and `arena3d.main` exit `0`.
