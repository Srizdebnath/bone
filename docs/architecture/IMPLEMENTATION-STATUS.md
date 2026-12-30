# Bone Engine — Implementation Status & Honesty Audit

| Field | Value |
|---|---|
| Audit Date | 2026-12-30 |
| Baseline Commit | `main` @ `6dc6cd8` (Wave 4 integrated: WP-17..WP-20) |
| Toolchain | Blood `0.0.28` (`#de7e0ab5, store vintage #b6a0044a`) |
| Workspace Verification | `blood check`: `ok: check` (exit 0) |
| Unit Test Suite | `blood test`: `120 / 120` passed, `0` failed, `0` skipped, `0` refused |
| Sample Smoke Build/Run | `samples/pong2d/main.blood`, `samples/arena3d/main.blood` build & run real 10-frame headless simulations (exit 0) |
| Lint Status | `blood lint`: `0` errors, `0` warnings (exit 0; 8 advice-level notices) |

This document is an **evidence-based audit matrix** distinguishing fully implemented, unit-tested pure-Blood subsystems from descriptor/config/state-cache layers that do not yet link native OS/GPU FFI drivers, and from planned empty directories.

---

## Summary Matrix

| Category | Count | Meaning |
|---|---|---|
| **100% Real & Unit-Tested Pure-Blood** | 13 areas | Executable logic in pure Blood, directly exercised by `blood test` (no mocks pretending hardware ran) |
| **Config / State-Cache / Descriptor Layers** | 6 modules | Real validated descriptors, GLSL sources, state caches, extension negotiation plans, and fallback state machines; **no native `dlopen`/FFI driver bindings yet** |
| **Planned Empty / Partial Directories** | 3 directories | Empty `.gitkeep` placeholders or subdirectories awaiting first-party packages (`image`, `audio`, `verify`) |

---

## 1. 100% Real & Unit-Tested Pure-Blood Subsystems

All modules below contain real, deterministic pure-Blood logic verified by `blood test` (`120/120` passing).

| Subsystem | Paths | Test File(s) | Verified Capabilities |
|---|---|---|---|
| **Core Contracts & Runtime** | `src/core/{types,errors,handle,slotmap,resources,scene,scene_ir,scene_manager,command_buffer,services}.blood` | `src/core/contracts_tests.blood`, `src/core/runtime_tests.blood` | Generational `SlotMap`, `Handle` validity & canonical pair ordering, `BoneError` & `SceneIR` defaults, fixed-timestep accumulator & pause, `Scene` spawn/reparent/depth/cycle-rejection/cascade-destroy, `SceneManager` active + additive scenes, deferred `CommandBuffer` flush |
| **Physics 2D** | `src/physics/p2d/{bodies2d,collision2d,joints2d,queries2d}.blood` | `src/physics/p2d/p2d_tests.blood` | Semi-implicit Euler integration, circle bounce restitution & position correction, box-box collision & friction, `Fixed`/`Distance`/`Revolute` joints, raycast & circlecast, `CharacterController2D` (gravity, ground, step offset), canonical `Enter`/`Stay`/`Exit` event diffing, bit-identical determinism |
| **Physics 3D** | `src/physics/p3d/{bodies3d,collision3d,joints3d,queries3d}.blood` | `src/physics/p3d/p3d_tests.blood` | Euler integration & AABB bounds, sphere-sphere/sphere-box/box-box collisions & restitution/friction, `Fixed`/`Distance`/`BallAndSocket` joints, raycast & spherecast, `CharacterController3D` (gravity, slope, slide), canonical event diffing, deterministic replay |
| **Software Rasterizer & Render Core** | `src/render/{rhi,camera,sprite}.blood`, `src/render/backends/software/{framebuffer,mesh3d}.blood` | `src/render/backends/software/{sw_tests,mesh3d_tests}.blood`, `src/render/backends/backends_tests.blood` | Zero-OS-dep `Framebuffer` clear, depth test (`less`), bounds safety, top-left edge-rule triangle rasterization, alpha blending, Lambert directional/point shading; 3D software mesh rasterizer (`mesh3d.blood`: `SwMat4`, perspective/ortho projections, unit cube 24v/36i, backface culling, barycentric depth buffer, Lambert diffuse + ambient shading, `FrameStats`); `Sprite` sort keys & animation advance/clamp; `Camera` helpers & fallback chain termination at `Software` |
| **Input State & Injection** | `src/input/state.blood` | `src/input/input_tests.blood` | Keyboard press/hold/release transitions, mouse movement delta/scroll/buttons, gamepad deadzone clamping & normalization, multi-frame edge invariants & clear, synthetic event injection |
| **Audio Software Mixer & Spatializer** | `src/audio/mixer.blood` | `src/audio/audio_tests.blood` | `AudioSource` play/pause/stop/`play_on_awake` transitions, master mute & 2D volume scaling, 3D distance attenuation monotonicity, stereo pan left/right sign symmetry, output clamping & recording audio output sink |
| **BNSC Binary Envelope & CRC32** | `src/assets/serialization/binary/bnsc.blood` | `src/assets/serialization/binary/bnsc_tests.blood` | IEEE CRC32 vector match, BNSC header encode/decode round-trip, payload envelope round-trip with CRC32 verification, rejection of bad magic/version/endianness/checksum/truncation |
| **Scene JSON Encoder & Decoder** | `src/assets/serialization/json/{scene_json,scene_json_decode}.blood` | `src/assets/serialization/json/{scene_json_tests,scene_json_decode_tests}.blood` | Empty & multi-object hierarchy encoding with typed `Result<..., BoneError>` error handling, recursive-descent JSON `SceneData` decoder with full escape/unescape (`\"`, `\\`, `\/`, `\b`, `\f`, `\n`, `\r`, `\t`, `\uXXXX`), schema version validation, rejection of invalid/truncated/wrong-version input, full `SceneData → JSON → BNSC → JSON → SceneData` round-trip equality |
| **AssetDatabase** | `src/assets/database.blood` | `src/assets/database_tests.blood` | Deterministic non-zero path hash `AssetId`, missing-entry reimport trigger, two-stage invalidation, upsert in place & remove |
| **TGA, PPM, OBJ, ASCII-FBX & WAV Codecs/Importers** | `src/assets/importers/image/{tga,ppm}.blood`, `src/assets/importers/model/{obj,fbx_ascii}.blood`, `src/assets/importers/audio/wav.blood` | `src/assets/importers/importers_tests.blood`, `src/assets/importers/image/ppm_tests.blood` | TGA 24-bit bottom-left flip & 32-bit top-left alpha/id-field handling; binary Netpbm **PPM P6** RGBA8 encoder/decoder (`ppm.blood`, alpha = 255); OBJ triangles, quad fan triangulation, negative indices, `v//vn`; ASCII FBX subset metadata extraction & binary FBX rejection (`UnsupportedFormat`); WAV mono/stereo 16-bit PCM decode, odd-sized chunk skip, malformed header rejection |
| **HeadlessWindow & Platform Selector** | `src/platform/headless/headless_window.blood` | `src/platform/platform_tests.blood` | Window lifecycle properties & resize validation, FIFO event queue push/drain, platform selector priority (`BONE_PLATFORM` → `WAYLAND_DISPLAY` → `DISPLAY` → `Headless`) |
| **Sample Simulations** | `samples/pong2d/{pong_sim,main}.blood`, `samples/arena3d/{arena_sim,main}.blood` | `samples/pong2d/pong_tests.blood`, `samples/arena3d/arena_tests.blood` | `pong2d` input/clamping/bounces/scoring/software-framebuffer rendering; `arena3d` gravity/floor/WASD/wall-clamping/jump/camera-light shading. Both `main.blood` entry points execute real 10-frame headless simulations (`blood run` exits `0`) |
| **API Reference Documentation** | `docs/api/REFERENCE.md` | — (`DOC-001`) | Complete module/API reference index published in Wave 4 covering Bone's implemented public interfaces |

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

## 3. Planned Empty & Partial Directories

| Directory | Status | Notes |
|---|---|---|
| `src/assets/importers/image/` | Partial (`tga.blood`, `ppm.blood` real) | Pure-Blood TGA importer and binary Netpbm PPM P6 codec are implemented and tested; **PNG/JPEG wrappers are pending** `blood pkg add image` (see `package.blood`) |
| `src/physics/character/` | Empty (`.gitkeep` only) | Placeholder directory; `CharacterController2D` and `CharacterController3D` currently live under `src/physics/p2d/` and `src/physics/p3d/` |
| `src/physics/queries/` | Empty (`.gitkeep` only) | Placeholder directory; 2D/3D raycast and spherecast/circlecast currently live in `src/physics/p2d/queries2d.blood` and `src/physics/p3d/queries3d.blood` |

---

## 4. Known CI & Lint Observations

- **`blood check`**: Passes cleanly (`ok: check`, exit `0`).
- **`blood test`**: `120 / 120` tests pass (`exit 0`) with zero display server or GPU required.
- **`blood build` / `blood run`**: Real 10-frame headless simulations built and run on `samples/pong2d/main.blood` and `samples/arena3d/main.blood` (`exit 0`).
- **`blood lint`** (strict in [`.github/workflows/ci.yml`](../../.github/workflows/ci.yml) and [`.github/workflows/release.yml`](../../.github/workflows/release.yml)): Exits `0` with **0 errors and 0 warnings**. Remaining output consists solely of 8 advice-level notices:
  - `large_copy_struct` (4): `Camera`, `PongState`, `RigidBody2D`, `RigidBody3D`.
  - `bool_param_flag` (4): `audio_source_2d`, `audio_source_3d`, `plt_select_platform`, `select_backend_with_availability`.
- **First-party package deps**: `package.blood` currently lists empty `deps` and `test_deps`; `audio`, `image`, `math`, and `verify` from Blood `0.0.28` are not yet added.
- **Root test subdirectories**: `tests/{unit,integration,property,verify}/` currently contain only `.gitkeep` placeholders; active unit tests are co-located alongside source modules as `*_tests.blood`.
