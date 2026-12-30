# Bone Engine — Implementation Status & Honesty Audit

| Field | Value |
|---|---|
| Audit Date | 2026-12-30 |
| Toolchain | Blood `0.0.28` (`#de7e0ab5, store vintage #b6a0044a`) |
| Workspace Verification | `blood check`: `ok: check` (exit 0) |
| Unit Test Suite | `blood test`: `90 / 90` passed, `0` failed, `0` skipped, `0` refused |
| Sample Smoke Build/Run | `samples/pong2d/main.blood`, `samples/arena3d/main.blood` build & run (exit 0) |
| Lint Status | `blood lint`: non-fatal in CI (exits 1 due to current warnings; see below) |

This document is an **evidence-based audit matrix** distinguishing fully implemented, unit-tested pure-Blood subsystems from descriptor/config/state-cache layers that do not yet link native OS/GPU FFI drivers, and from planned empty directories.

---

## Summary Matrix

| Category | Count | Meaning |
|---|---|---|
| **100% Real & Unit-Tested Pure-Blood** | 12 areas | Executable logic in pure Blood, directly exercised by `blood test` (no mocks pretending hardware ran) |
| **Config / State-Cache / Descriptor Layers** | 4 modules | Real validated descriptors, GLSL sources, state caches, and fallback state machines; **no native `dlopen`/FFI driver bindings yet** |
| **Planned Empty / Partial Directories** | 5 directories | Empty `.gitkeep` placeholders or subdirectories awaiting first-party packages (`image`, `audio`, `verify`) or native surface bindings |

---

## 1. 100% Real & Unit-Tested Pure-Blood Subsystems

All modules below contain real, deterministic pure-Blood logic verified by `blood test` (`90/90` passing).

| Subsystem | Paths | Test File(s) | Verified Capabilities |
|---|---|---|---|
| **Core Contracts & Runtime** | `src/core/{types,errors,handle,slotmap,resources,scene,scene_ir,scene_manager,command_buffer,services}.blood` | `src/core/contracts_tests.blood`, `src/core/runtime_tests.blood` | Generational `SlotMap`, `Handle` validity & canonical pair ordering, `BoneError` & `SceneIR` defaults, fixed-timestep accumulator & pause, `Scene` spawn/reparent/depth/cycle-rejection/cascade-destroy, `SceneManager` active + additive scenes, deferred `CommandBuffer` flush |
| **Physics 2D** | `src/physics/p2d/{bodies2d,collision2d,joints2d,queries2d}.blood` | `src/physics/p2d/p2d_tests.blood` | Semi-implicit Euler integration, circle bounce restitution & position correction, box-box collision & friction, `Fixed`/`Distance`/`Revolute` joints, raycast & circlecast, `CharacterController2D` (gravity, ground, step offset), canonical `Enter`/`Stay`/`Exit` event diffing, bit-identical determinism |
| **Physics 3D** | `src/physics/p3d/{bodies3d,collision3d,joints3d,queries3d}.blood` | `src/physics/p3d/p3d_tests.blood` | Euler integration & AABB bounds, sphere-sphere/sphere-box/box-box collisions & restitution/friction, `Fixed`/`Distance`/`BallAndSocket` joints, raycast & spherecast, `CharacterController3D` (gravity, slope, slide), canonical event diffing, deterministic replay |
| **Software Rasterizer & Render Core** | `src/render/{rhi,camera,sprite}.blood`, `src/render/backends/software/framebuffer.blood` | `src/render/backends/software/sw_tests.blood`, `src/render/backends/backends_tests.blood` | Zero-OS-dep `Framebuffer` clear, depth test (`less`), bounds safety, top-left edge-rule triangle rasterization, alpha blending, Lambert directional/point shading, `Sprite` sort keys & animation advance/clamp, `Camera` helpers & fallback chain termination at `Software` |
| **Input State & Injection** | `src/input/state.blood` | `src/input/input_tests.blood` | Keyboard press/hold/release transitions, mouse movement delta/scroll/buttons, gamepad deadzone clamping & normalization, multi-frame edge invariants & clear, synthetic event injection |
| **Audio Software Mixer & Spatializer** | `src/audio/mixer.blood` | `src/audio/audio_tests.blood` | `AudioSource` play/pause/stop/`play_on_awake` transitions, master mute & 2D volume scaling, 3D distance attenuation monotonicity, stereo pan left/right sign symmetry, output clamping & recording audio output sink |
| **BNSC Binary Envelope & CRC32** | `src/assets/serialization/binary/bnsc.blood` | `src/assets/serialization/binary/bnsc_tests.blood` | IEEE CRC32 vector match, BNSC header encode/decode round-trip, payload envelope round-trip with CRC32 verification, rejection of bad magic/version/endianness/checksum/truncation |
| **Scene JSON Encoder & Validator** | `src/assets/serialization/json/scene_json.blood` | `src/assets/serialization/json/scene_json_tests.blood` | Empty & multi-object hierarchy encoding with components/props, string escaping (quotes, backslashes, control chars), schema version validation, rejection of invalid/truncated/wrong-version input, JSON-in-BNSC envelope round-trip |
| **AssetDatabase** | `src/assets/database.blood` | `src/assets/database_tests.blood` | Deterministic non-zero path hash `AssetId`, missing-entry reimport trigger, two-stage invalidation, upsert in place & remove |
| **TGA, OBJ, ASCII-FBX & WAV Importers** | `src/assets/importers/image/tga.blood`, `src/assets/importers/model/{obj,fbx_ascii}.blood`, `src/assets/importers/audio/wav.blood` | `src/assets/importers/importers_tests.blood` | TGA 24-bit bottom-left flip & 32-bit top-left alpha/id-field handling; OBJ triangles, quad fan triangulation, negative indices, `v//vn`; ASCII FBX subset metadata extraction & binary FBX rejection (`UnsupportedFormat`); WAV mono/stereo 16-bit PCM decode, odd-sized chunk skip, malformed header rejection |
| **HeadlessWindow & Platform Selector** | `src/platform/headless/headless_window.blood` | `src/platform/platform_tests.blood` | Window lifecycle properties & resize validation, FIFO event queue push/drain, platform selector priority (`BONE_PLATFORM` → `WAYLAND_DISPLAY` → `DISPLAY` → `Headless`) |
| **Sample Simulations** | `samples/pong2d/{pong_sim,main}.blood`, `samples/arena3d/{arena_sim,main}.blood` | `samples/pong2d/pong_tests.blood`, `samples/arena3d/arena_tests.blood` | `pong2d` input/clamping/bounces/scoring/software-framebuffer rendering; `arena3d` gravity/floor/WASD/wall-clamping/jump/camera-light shading. Note: both `main.blood` entry points are currently minimal `return 0` smoke stubs; simulation logic is exercised in tests |

---

## 2. Config / State-Cache / Descriptor Layers (Native OS/GPU FFI Not Yet Linked)

These modules implement real, unit-tested configuration structs, validation logic, shader strings, state caches, and fallback state machines in pure Blood, **but do not yet invoke native C/OS/GPU libraries (`dlopen` / FFI bindings)**.

| Module | Path | What Is Real Today | What Is Not Yet Linked |
|---|---|---|---|
| **X11 Platform Config** | `src/platform/x11/x11_config.blood` | `X11EglConfig`, `X11WindowDesc`, `VK_KHR_xlib_surface` / `EGL_KHR_platform_x11` extension declarations, default `DISPLAY` fallback, dimension/extension validation | `libX11.so.6` / `libEGL.so.1` `dlopen`, window creation, event polling, native handle retrieval |
| **Wayland Platform Config** | `src/platform/wayland/wayland_config.blood` | `WaylandEglConfig`, `WaylandWindowDesc`, `VK_KHR_wayland_surface` / `EGL_KHR_platform_wayland` extension declarations, default `wayland-0` / `app_id` fallback, validation | `libwayland-client.so.0` / `libwayland-egl.so.1` `dlopen`, `xdg-shell` surface creation, seat input polling |
| **OpenGL 3.3+ Backend** | `src/render/backends/gl/gl_backend.blood` | `GlConfig`, embedded GLSL 330 core shaders (`Sprite2D`, `Mesh3DLambert`), `GlStateCache` redundant-switch suppression across program/VAO/FBO/texture slots, `gl_try_init` error/fallback contract | EGL/GLX context creation, GL function loader, shader compilation, VAO/VBO/FBO draw calls & readback |
| **Vulkan 1.x Backend** | `src/render/backends/vulkan/vk_backend.blood` | `VkConfig` (`FRAMES_IN_FLIGHT = 2`, 2 descriptor set layout descriptors), `Swapchain` vs `HeadlessImage` mode, frame-in-flight cycling, `swapchain_out_of_date` resize/recreate state machine, `vk_try_init` error/fallback contract | `libvulkan.so` loader, `VkInstance`/`VkDevice`/swapchain creation, SPIR-V pipelines, command buffers, slab allocator, `VkImage` readback |

---

## 3. Planned Empty & Partial Directories

| Directory | Status | Notes |
|---|---|---|
| `src/platform/egl/` | Empty (`.gitkeep` only) | Planned native EGL context/surface FFI wrapper |
| `src/platform/vk_surface/` | Empty (`.gitkeep` only) | Planned native Vulkan surface creation (`VK_KHR_xlib_surface` / `VK_KHR_wayland_surface`) wrapper |
| `src/assets/importers/image/` | Partial (`tga.blood` real) | Pure-Blood TGA importer is implemented and tested; **PNG/JPEG wrappers are pending** `blood pkg add image` (see `package.blood`) |
| `src/physics/character/` | Empty (`.gitkeep` only) | Placeholder directory; `CharacterController2D` and `CharacterController3D` currently live under `src/physics/p2d/` and `src/physics/p3d/` |
| `src/physics/queries/` | Empty (`.gitkeep` only) | Placeholder directory; 2D/3D raycast and spherecast/circlecast currently live in `src/physics/p2d/queries2d.blood` and `src/physics/p3d/queries3d.blood` |

---

## 4. Known CI & Lint Observations

- **`blood check`**: Passes cleanly (`exit 0`).
- **`blood test`**: `90 / 90` tests pass (`exit 0`) with zero display server or GPU required.
- **`blood build` / `blood run`**: Smoke-tested on `samples/pong2d/main.blood` and `samples/arena3d/main.blood` (`exit 0`).
- **`blood lint`** (configured as non-fatal `continue-on-error: true` in [`.github/workflows/ci.yml`](../../.github/workflows/ci.yml)): Currently exits `1` due to warnings:
  - `unwired_export`: public functions in `samples/pong2d/pong_sim.blood` and `samples/arena3d/arena_sim.blood` are called by tests but not yet wired into the minimal `main.blood` entry points.
  - `empty_catch_swallow`: `catch` arms returning `""` in `src/assets/serialization/json/scene_json.blood` (lines 69 and 229).
  - Advice-level notices (`large_copy_struct`, `unmarked_copy`, `bool_param_flag`) across `core`, `physics`, `audio`, `render`, and `platform`.
- **First-party package deps**: `package.blood` currently lists empty `deps` and `test_deps`; `audio`, `image`, `math`, and `verify` from Blood `0.0.28` are not yet added.
- **Root test subdirectories**: `tests/{unit,integration,property,verify}/` currently contain only `.gitkeep` placeholders; active unit tests are co-located alongside source modules as `*_tests.blood`.
