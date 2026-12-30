# Bone Engine — Implementation Status & Honesty Audit

| Field | Value |
|---|---|
| Audit Date | 2026-12-30 |
| Baseline Commit | `main` @ `d723c2c` (Wave 7 integrated: WP-29..WP-31; **30 merged branches**) |
| Toolchain | Blood `0.0.28` (`#de7e0ab5, store vintage #b6a0044a`) |
| Workspace Verification | `blood check`: `ok: check` (exit 0) |
| Unit Test Suite | `blood test`: `174 / 174` passed, `0` failed, `0` skipped, `0` refused |
| Sample Smoke Build/Run | `samples/pong2d/main.blood`, `samples/arena3d/main.blood` build & run real 10-frame headless simulations (exit 0) |
| Lint Status | `blood lint`: `0` errors, `0` warnings (exit 0; 8 advice-level notices) |
| CI & Release Workflows | [`.github/workflows/ci.yml`](../../.github/workflows/ci.yml) (check/test/lint/smoke) and [`.github/workflows/release.yml`](../../.github/workflows/release.yml) (tag-driven `v*` releases with `SHA256SUMS.txt` and Linux sample binaries) |

This document is an **evidence-based audit matrix** distinguishing fully implemented, unit-tested pure-Blood subsystems from descriptor/config/state-cache layers that do not yet link native OS/GPU FFI drivers, and from remaining planned directories/package dependencies.

---

## Summary Matrix

| Category | Count | Meaning |
|---|---|---|
| **100% Real & Unit-Tested Pure-Blood** | 18 areas | Executable logic in pure Blood, directly exercised by `blood test` (`174/174` passing, no mocks pretending hardware ran) |
| **Config / State-Cache / Descriptor Layers** | 6 modules | Real validated descriptors, GLSL sources, state caches, extension negotiation plans, and fallback state machines; **no native `dlopen`/FFI driver bindings yet** |
| **Planned Empty / Partial Directories** | 2 areas | Empty `.gitkeep` placeholders (`src/physics/character/`, `tests/*/`), plus image/audio wrappers awaiting `blood pkg add` |

---

## 1. 100% Real & Unit-Tested Pure-Blood Subsystems

All modules below contain real, deterministic pure-Blood logic verified by `blood test` (`174/174` passing).

| Subsystem | Paths | Test File(s) | Verified Capabilities |
|---|---|---|---|
| **Core Contracts & Runtime** | `src/core/{types,errors,handle,slotmap,resources,scene,scene_ir,scene_manager,command_buffer,services}.blood` | `src/core/contracts_tests.blood`, `src/core/runtime_tests.blood` | Generational `SlotMap`, `Handle` validity & canonical pair ordering, `BoneError` & `SceneIR` defaults, fixed-timestep accumulator & pause, `Scene` spawn/reparent/depth/cycle-rejection/cascade-destroy, `SceneManager` active + additive scenes, deferred `CommandBuffer` flush |
| **Unified Engine Runtime** | `src/core/engine.blood` | `src/core/engine_tests.blood` | Deterministic 7-phase frame loop (`SYNC -> INPUT -> PHYSICS -> AUDIO -> RENDER/SKIP`) unifying `TimeState`, `SceneManager`, `CommandBuffer`, `InputState`, `AudioMixer`, and `FrameStats` (`ADR-001 §5`) |
| **Performance Budget Evaluator** | `src/core/bench_budget.blood` | `src/core/bench_budget_tests.blood` | `NFR-PERF-001..003` frame-stage and binary-load budget checks (`render <= 8ms`, `physics <= 4ms`, `audio <= 1ms`, `logic <= 3.6ms`, `total <= 16.666ms`, `load < 500ms`) |
| **Cross-Subsystem E2E Integration** | `src/core/integration_tests.blood` | `src/core/integration_tests.blood` | `OBJ -> sw3d -> PPM P6`, `EngineRuntime -> Scene -> JSON -> BNSC -> JSON -> SceneData`, `EngineRuntime -> Input -> AudioMixer -> RecordingAudioOutput`, and 60-frame bit-identical dual-run deterministic replay |
| **Physics 2D** | `src/physics/p2d/{bodies2d,collision2d,joints2d,queries2d}.blood` | `src/physics/p2d/p2d_tests.blood` | Semi-implicit Euler integration, circle bounce restitution & position correction, box-box collision & friction, `Fixed`/`Distance`/`Revolute` joints, raycast & circlecast, `CharacterController2D` (gravity, ground, step offset), canonical `Enter`/`Stay`/`Exit` event diffing, bit-identical determinism |
| **Physics 3D** | `src/physics/p3d/{bodies3d,collision3d,joints3d,queries3d}.blood` | `src/physics/p3d/p3d_tests.blood` | Euler integration & AABB bounds, sphere-sphere/sphere-box/box-box collisions & restitution/friction, `Fixed`/`Distance`/`BallAndSocket` joints, raycast & spherecast, `CharacterController3D` (gravity, slope, slide), canonical event diffing, deterministic replay |
| **Broadphase Queries** | `src/physics/queries/broadphase.blood` | `src/physics/queries/broadphase_tests.blood` | Exact deterministic 2D/3D sweep-and-prune pair detection (`bp_aabb2d_pairs`, `bp_aabb3d_pairs`) and sorted AABB region queries (`bp_query_aabb2d`, `bp_query_aabb3d`), verified permutation-invariant (`FR-PHY-002/005/009`) |
| **Software Rasterizer & Render Core** | `src/render/{rhi,camera,sprite}.blood`, `src/render/backends/software/{framebuffer,mesh3d}.blood` | `src/render/backends/software/{sw_tests,mesh3d_tests}.blood`, `src/render/backends/backends_tests.blood` | Zero-OS-dep `Framebuffer` clear, depth test (`less`), bounds safety, top-left edge-rule triangle rasterization, alpha blending, Lambert directional/point shading; 3D software mesh rasterizer (`mesh3d.blood`: `SwMat4`, perspective/ortho projections, unit cube 24v/36i, backface culling, barycentric depth buffer, Lambert diffuse + ambient shading, `FrameStats`); `Sprite` sort keys & animation advance/clamp; `Camera` helpers & fallback chain termination at `Software` |
| **2D Sprite Quad Batcher** | `src/render/batch2d.blood` | `src/render/batch2d_tests.blood` | Deterministic 2D sprite quad batching coalescing consecutive same-texture sprites, splitting on texture switch or `max_quads_per_batch` overflow, with `flip_x`/`flip_y` UV handling (`FR-REN-006/010`) |
| **Mipmap & Texture Sampler** | `src/render/texture_sampler.blood` | `src/render/texture_sampler_tests.blood` | RGBA8 2×2 box-filter mipmap chain generator and Nearest/Bilinear sampler with `ClampToEdge`, `Repeat`, and `MirroredRepeat` wrap modes (`FR-AST-007`) |
| **Input State & Injection** | `src/input/state.blood` | `src/input/input_tests.blood` | Keyboard press/hold/release transitions, mouse movement delta/scroll/buttons, gamepad deadzone clamping & normalization, multi-frame edge invariants & clear, synthetic event injection |
| **Audio Software Mixer & Spatializer** | `src/audio/mixer.blood` | `src/audio/audio_tests.blood` | `AudioSource` play/pause/stop/`play_on_awake` transitions, master mute & 2D volume scaling, 3D distance attenuation monotonicity, stereo pan left/right sign symmetry, output clamping & recording audio output sink |
| **BNSC Binary Envelope & CRC32** | `src/assets/serialization/binary/bnsc.blood` | `src/assets/serialization/binary/bnsc_tests.blood` | IEEE CRC32 vector match, BNSC header encode/decode round-trip, payload envelope round-trip with CRC32 verification, rejection of bad magic/version/endianness/checksum/truncation |
| **Scene JSON Encoder & Decoder** | `src/assets/serialization/json/{scene_json,scene_json_decode}.blood` | `src/assets/serialization/json/{scene_json_tests,scene_json_decode_tests}.blood` | Empty & multi-object hierarchy encoding with typed `Result<..., BoneError>` error handling, recursive-descent JSON `SceneData` decoder with full escape/unescape (`\"`, `\\`, `\/`, `\b`, `\f`, `\n`, `\r`, `\t`, `\uXXXX`), schema version validation, rejection of invalid/truncated/wrong-version input, full `SceneData → JSON → BNSC → JSON → SceneData` round-trip equality |
| **AssetDatabase** | `src/assets/database.blood` | `src/assets/database_tests.blood` | Deterministic non-zero path hash `AssetId`, missing-entry reimport trigger, two-stage invalidation, upsert in place & remove |
| **Asset Importers & Codecs** | `src/assets/importers/image/{tga,ppm}.blood`, `src/assets/importers/model/{obj,mtl,fbx_ascii,gltf}.blood`, `src/assets/importers/audio/wav.blood` | `src/assets/importers/{importers_tests,image/ppm_tests,model/mtl_tests,model/gltf_tests}.blood` | TGA 24/32-bit decode; binary Netpbm **PPM P6** RGBA8 encoder/decoder; OBJ triangles/quads/negative indices/`v//vn`; Wavefront **MTL** material library parser (`newmtl`, `Ka`, `Kd`, `d`, `Tr`, `map_Kd`); ASCII FBX metadata extraction & binary FBX rejection; **GLB 2.0** binary container decoder (`JSON`/`BIN` chunks, bounds checks) & **glTF 2.0** JSON validator; WAV mono/stereo 16-bit PCM decode |
| **HeadlessWindow & Platform Selector** | `src/platform/headless/headless_window.blood` | `src/platform/platform_tests.blood` | Window lifecycle properties & resize validation, FIFO event queue push/drain, platform selector priority (`BONE_PLATFORM` → `WAYLAND_DISPLAY` → `DISPLAY` → `Headless`) |
| **Sample Simulations & 3D Render** | `samples/pong2d/{pong_sim,main}.blood`, `samples/arena3d/{arena_sim,arena_render,main}.blood` | `samples/pong2d/pong_tests.blood`, `samples/arena3d/{arena_tests,arena_render_tests}.blood` | `pong2d` input/clamping/bounces/scoring/software-framebuffer rendering; `arena3d` gravity/floor/WASD/wall-clamping/jump/camera-light shading plus lit 3D unit cube render and binary PPM P6 export (`arena_render.blood`). Both `main.blood` entry points execute real 10-frame headless simulations (`blood run` exits `0`) |

---

## 2. Config / State-Cache / Descriptor Layers (Native OS/GPU FFI Not Yet Linked)

These modules implement real, unit-tested configuration structs, validation logic, shader strings, state caches, extension plans, and fallback state machines in pure Blood, **but do not yet invoke native C/OS/GPU libraries (`dlopen` / FFI bindings)**.

| Module | Path | Test File | What Is Real Today | What Is Not Yet Linked |
|---|---|---|---|---|
| **X11 Platform Config** | `src/platform/x11/x11_config.blood` | `src/platform/platform_tests.blood` | `X11EglConfig`, `X11WindowDesc`, `VK_KHR_xlib_surface` / `EGL_KHR_platform_x11` extension declarations, default `DISPLAY` fallback, dimension/extension validation | `libX11.so.6` / `libEGL.so.1` `dlopen`, window creation, event polling, native handle retrieval |
| **Wayland Platform Config** | `src/platform/wayland/wayland_config.blood` | `src/platform/platform_tests.blood` | `WaylandEglConfig`, `WaylandWindowDesc`, `VK_KHR_wayland_surface` / `EGL_KHR_platform_wayland` extension declarations, default `wayland-0` / `app_id` fallback, validation | `libwayland-client.so.0` / `libwayland-egl.so.1` `dlopen`, `xdg-shell` surface creation, seat input polling |
| **EGL Context Config** | `src/platform/egl/egl_context.blood` | `src/platform/egl/egl_tests.blood` | Pure-Blood EGL 1.4/1.5 context & framebuffer configuration (`GL 3.3 Core`, RGBA8/D24S8, `Window`/`Pbuffer`/`Surfaceless` surface kinds, swap interval), attribute list builders, typed `BoneError` validation | `libEGL.so.1` `dlopen`, `eglGetDisplay`/`eglInitialize`/`eglCreateContext`/`eglSwapBuffers` calls |
| **Vulkan Surface Plan** | `src/platform/vk_surface/vk_surface.blood` | `src/platform/vk_surface/vk_surface_tests.blood` | `VkSurfacePlan` extension negotiation & validation across `X11` (`VK_KHR_xlib_surface`), `Wayland` (`VK_KHR_wayland_surface`), and `Headless` backends | `libvulkan.so` `vkCreateXlibSurfaceKHR` / `vkCreateWaylandSurfaceKHR` native surface creation |
| **OpenGL 3.3+ Backend** | `src/render/backends/gl/gl_backend.blood` | `src/render/backends/backends_tests.blood` | `GlConfig`, embedded GLSL 330 core shaders (`Sprite2D`, `Mesh3DLambert`), `GlStateCache` redundant-switch suppression across program/VAO/FBO/texture slots, `gl_try_init` error/fallback contract | EGL/GLX context creation, GL function loader, shader compilation, VAO/VBO/FBO draw calls & readback |
| **Vulkan 1.x Backend** | `src/render/backends/vulkan/vk_backend.blood` | `src/render/backends/backends_tests.blood` | `VkConfig` (`FRAMES_IN_FLIGHT = 2`, 2 descriptor set layout descriptors), `Swapchain` vs `HeadlessImage` mode, frame-in-flight cycling, `swapchain_out_of_date` resize/recreate state machine, `vk_try_init` error/fallback contract | `libvulkan.so` loader, `VkInstance`/`VkDevice`/swapchain creation, SPIR-V pipelines, command buffers, slab allocator, `VkImage` readback |

---

## 3. Remaining Planned Items & Honest Boundary

| Area | Status | Notes |
|---|---|---|
| **Native C/OS/GPU FFI** | Not yet linked | No `dlopen`/FFI calls to `libX11`, `libwayland-client`, `libEGL`, `libGL`, `libvulkan`, or OS audio/evdev devices yet; all hardware-facing modules are validated descriptor/state-machine layers |
| **First-party Blood packages** | Pending `blood pkg add` | `package.blood` currently lists empty `deps` and `test_deps`; `audio`, `image` (PNG/JPEG), `math`, and `verify` from Blood `0.0.28` are not yet added |
| `src/physics/character/` | Empty (`.gitkeep` only) | Placeholder directory; `CharacterController2D` and `CharacterController3D` currently live under `src/physics/p2d/` and `src/physics/p3d/` |
| `tests/{unit,integration,property,verify}/` | Empty (`.gitkeep` only) | Active unit & E2E tests are co-located alongside source modules as `*_tests.blood` (including `src/core/integration_tests.blood`) |

---

## 4. Verification & CI/Release Status

- **`blood check`**: Passes cleanly (`ok: check`, exit `0`).
- **`blood test`**: `174 / 174` tests pass (`exit 0`) with zero display server or GPU required.
- **`blood build` / `blood run`**: Real 10-frame headless simulations built and run on `samples/pong2d/main.blood` and `samples/arena3d/main.blood` (`exit 0`).
- **`blood lint`** (strict in [`.github/workflows/ci.yml`](../../.github/workflows/ci.yml) and [`.github/workflows/release.yml`](../../.github/workflows/release.yml)): Exits `0` with **0 errors and 0 warnings** (8 advice-level notices: 4 `large_copy_struct`, 4 `bool_param_flag`).
- **Release Pipeline**: Tag-driven [`.github/workflows/release.yml`](../../.github/workflows/release.yml) (`v*`) builds Linux sample binaries and publishes `SHA256SUMS.txt` with least-privilege permissions.
- **API Reference**: [docs/api/REFERENCE.md](../api/REFERENCE.md) updated to cover all Wave 0–7 modules (`DOC-001`).
- **Cleanup**: Removed obsolete `.gitkeep` files from populated directories (`src/audio/`, `src/input/`, `src/physics/p2d/`, `src/physics/p3d/`).
