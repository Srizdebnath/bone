# Bone Engine — API Reference Index

> **SRS Traceability:** `DOC-001`  
> **Toolchain:** Blood `0.0.28` (`flat namespace` — every top-level symbol is prefixed by module/subsystem)  
> **Status Audit:** See [IMPLEMENTATION-STATUS.md](../architecture/IMPLEMENTATION-STATUS.md) for the live matrix distinguishing pure-Blood executable modules from descriptor/config layers pending native OS/GPU FFI.

This document is the concise module-by-module API reference for Bone. All file links point directly to the source files inside this repository.

---

## Module Overview

| Module | Directory | Responsibility | Primary SRS IDs |
|---|---|---|---|
| **Core** | [`src/core/`](../../src/core/) | Math PODs, errors, generational handles/`SlotMap`, resource PODs, `Scene`, `SceneIR`, `SceneManager`, `CommandBuffer`, root services | `FR-CORE-002`, `FR-CORE-003`, `FR-CORE-005`, `FR-AST-005`, `FR-AST-007`, `FR-AST-008`, `NFR-REL-002`, `IF-001..003` |
| **Render** | [`src/render/`](../../src/render/) | Pluggable RHI contracts, `Camera`, `SpriteRenderer`, software `Framebuffer` rasterizer, OpenGL & Vulkan backend descriptors/state machines | `FR-REN-001..010` |
| **Physics 2D** | [`src/physics/p2d/`](../../src/physics/p2d/) | Rigid bodies, broad/narrowphase collisions, joints, ray/circle cast, `CharacterController2D` | `FR-PHY-2D` |
| **Physics 3D** | [`src/physics/p3d/`](../../src/physics/p3d/) | Rigid bodies, sphere/box collisions, joints, ray/sphere cast, `CharacterController3D` | `FR-PHY-3D` |
| **Audio** | [`src/audio/`](../../src/audio/) | Spatial 2D/3D software mixer, listener, sources, stereo panning, recording output sink | `FR-AUD-001..006` |
| **Input** | [`src/input/`](../../src/input/) | Double-buffered keyboard, mouse, and gamepad state with deadzone normalization & event injection | `FR-INP-001..005` |
| **Assets** | [`src/assets/`](../../src/assets/) | `AssetDatabase`, BNSC binary cache & CRC32, JSON scene encoder/validator, TGA/PPM/OBJ/ASCII-FBX/WAV importers | `FR-AST-001..008`, `FR-REN-009`, `IF-002`, `IF-003` |
| **Platform** | [`src/platform/`](../../src/platform/) | Backend selector (`BONE_PLATFORM` → Wayland → X11 → Headless), `HeadlessWindow`, X11/Wayland EGL & Vulkan surface configs | `FR-PLT-001..005`, `IF-006` |
| **Samples** | [`samples/`](../../samples/) | Headless 2D (`pong2d`) and 3D (`arena3d`) sample simulations and smoke binaries | `FR-TOL-002` |

---

## 1. Core (`src/core/`)

| File | Key Public Types | Key Public Functions | SRS IDs |
|---|---|---|---|
| [types.blood](../../src/core/types.blood) | `Vec2`, `Vec3`, `Vec4`, `Quat`, `Color4`, `Rect`, `Transform`, `Aabb2D`, `Aabb3D` | `vec2`, `vec2_zero`, `vec2_add`, `vec2_sub`, `vec2_scale`, `vec2_dot`, `vec2_len_sq`, `vec3`, `vec3_zero`, `vec3_one`, `vec3_add`, `vec3_sub` | `ADR-001 §2/§3` |
| [errors.blood](../../src/core/errors.blood) | `ErrorKind`, `BoneError` | `bone_error`, `bone_error_at`, `bone_error_is_recoverable` | `FR-AST-008`, `NFR-REL-002` |
| [handle.blood](../../src/core/handle.blood) | `SceneId`, `Handle`, `PairKey`, `GpuHandle` | `scene_id_new`, `scene_id_invalid`, `scene_id_is_valid`, `handle_new`, `handle_invalid`, `handle_is_valid`, `handle_same_slot`, `pair_key_canonical`, `gpu_handle_new`, `gpu_handle_invalid`, `gpu_handle_is_valid` | `ADR-001 §3` |
| [slotmap.blood](../../src/core/slotmap.blood) | `SlotMeta`, `SlotAllocator` | `next_slot_generation`, `slot_allocator_new`, `slot_allocator_alloc`, `slot_allocator_is_alive`, `slot_allocator_free`, `slot_allocator_alive_count`, `slot_allocator_capacity`, `slot_allocator_handle_at` | `ADR-001 §3` |
| [resources.blood](../../src/core/resources.blood) | `TextureFormat`, `MipLevel`, `TextureData`, `Vertex3D`, `MeshData`, `AudioClipData`, `AssetId` | `texture_data_empty`, `mesh_data_empty`, `audio_clip_duration_secs`, `asset_id_new`, `asset_id_invalid`, `asset_id_from_path` | `FR-AST-007` |
| [scene.blood](../../src/core/scene.blood) | `GameObject`, `Scene` | `scene_new`, `scene_is_alive`, `scene_alive_count`, `scene_spawn`, `scene_spawn_with_transform`, `scene_destroy`, `scene_reparent`, `scene_set_active`, `scene_is_active`, `scene_get_name`, `scene_get_tag`, `scene_get_transform` | `FR-CORE-003` |
| [scene_ir.blood](../../src/core/scene_ir.blood) | `PropValue`, `PropEntry`, `ComponentData`, `GameObjectData`, `SceneData` | `scene_data_empty`, `game_object_data_default` | `FR-AST-005`, `IF-002`, `IF-003` |
| [scene_manager.blood](../../src/core/scene_manager.blood) | `SceneManager` | `scene_manager_new`, `scene_manager_loaded_count`, `scene_manager_get_active_id`, `scene_manager_is_loaded`, `scene_manager_find_by_name`, `scene_manager_load_single`, `scene_manager_load_additive`, `scene_manager_set_active`, `scene_manager_unload`, `scene_manager_spawn_in_scene`, `scene_manager_spawn_in_active` | `FR-CORE-005` |
| [command_buffer.blood](../../src/core/command_buffer.blood) | `SceneCommand`, `CommandBuffer`, `FlushReport` | `command_buffer_new`, `command_buffer_len`, `command_buffer_is_empty`, `command_buffer_clear`, `command_buffer_spawn`, `command_buffer_spawn_full`, `command_buffer_destroy`, `command_buffer_set_active`, `command_buffer_reparent`, `command_buffer_flush` | `ADR-001 §3` |
| [services.blood](../../src/core/services.blood) | `TimeState`, `WindowMode`, `WindowConfig`, `LogLevel`, `EngineMode`, `KeyCode`, `MouseButton`, `InputEvent` | `time_state_new`, `time_state_pause`, `time_state_resume`, `time_state_set_scale`, `time_state_tick`, `time_state_alpha`, `window_config_headless` | `IF-001`, `FR-CORE-002`, `FR-PLT-005` |

Tests: [contracts_tests.blood](../../src/core/contracts_tests.blood), [runtime_tests.blood](../../src/core/runtime_tests.blood).

---

## 2. Render (`src/render/`)

| File | Key Public Types | Key Public Functions | SRS IDs |
|---|---|---|---|
| [rhi.blood](../../src/render/rhi.blood) | `BackendKind`, `RendererConfig`, `FrameStats`, `CameraMode`, `CameraDesc`, `LightKind`, `LightDesc` | `backend_kind_name`, `renderer_config_default`, `renderer_config_headless_software`, `frame_stats_new`, `camera_ortho_default`, `camera_perspective_default`, `fallback_backend_after` | `FR-REN-001..010` |
| [camera.blood](../../src/render/camera.blood) | `Rgba8`, `Camera`, `BackendSelection` | `rgba8`, `color_channel_to_u8`, `color4_to_rgba8`, `camera_new`, `camera_ortho`, `camera_perspective`, `camera_set_viewport`, `camera_aspect_ratio`, `camera_ortho_half_extents`, `camera_clear_color`, `camera_clear_rgba8` | `FR-REN-006`, `FR-REN-010` |
| [sprite.blood](../../src/render/sprite.blood) | `SpriteClip`, `SpriteAnimator`, `SpriteSortKey`, `SpriteInstance`, `SpriteRenderer` | `sprite_clip_new`, `sprite_clip_add_frame`, `sprite_clip_frame_count`, `sprite_clip_duration`, `sprite_animator_new`, `sprite_animator_reset`, `sprite_animator_advance`, `sprite_animator_current_uv`, `sprite_sort_key_new`, `sprite_sort_key_cmp`, `sprite_sort_key_less`, `sprite_instance_new` | `FR-REN-007` |
| [framebuffer.blood](../../src/render/backends/software/framebuffer.blood) | `Framebuffer` | `framebuffer_new`, `framebuffer_in_bounds`, `framebuffer_clear_color`, `framebuffer_clear_depth`, `framebuffer_clear`, `framebuffer_begin_frame`, `framebuffer_begin_frame_with_selection`, `framebuffer_get_pixel`, `framebuffer_get_depth`, `framebuffer_set_pixel`, `alpha_blend_rgba8`, `framebuffer_set_pixel_depth` | `FR-REN-004`, `FR-REN-009` |
| [gl_backend.blood](../../src/render/backends/gl/gl_backend.blood) | `GlShaderKind`, `GlShaderProgramDesc`, `GlConfig`, `GlStateCache`, `GlBackend` | `gl_sprite2d_program_desc`, `gl_mesh3d_lambert_program_desc`, `gl_config_from_renderer`, `gl_config_default`, `gl_state_cache_new`, `gl_state_cache_reset`, `gl_bind_program`, `gl_bind_vao`, `gl_bind_fbo`, `gl_bind_texture`, `gl_try_init` | `FR-REN-001`, `FR-REN-003`, `FR-REN-005`, `FR-REN-010` |
| [vk_backend.blood](../../src/render/backends/vulkan/vk_backend.blood) | `VkSurfaceMode`, `VkDescriptorKind`, `VkDescriptorSetLayoutDesc`, `VkConfig`, `VkBackend` | `vk_global_descriptor_layout`, `vk_material_descriptor_layout`, `vk_config_from_renderer`, `vk_config_default`, `vk_try_init`, `vk_is_headless`, `vk_mark_out_of_date`, `vk_request_resize`, `vk_recreate_swapchain`, `vk_advance_frame`, `vk_begin_frame`, `vk_begin_frame_with_selection` | `FR-REN-001`, `FR-REN-002`, `FR-REN-005`, `FR-REN-010` |

Tests: [sw_tests.blood](../../src/render/backends/software/sw_tests.blood), [backends_tests.blood](../../src/render/backends/backends_tests.blood).

> **Note:** `gl_backend.blood` and `vk_backend.blood` are pure-Blood descriptor, GLSL source, state-cache, and fallback state-machine layers. Native GL/Vulkan driver `dlopen` bindings are not yet linked.

---

## 3. Physics 2D (`src/physics/p2d/`)

| File | Key Public Types | Key Public Functions |
|---|---|---|
| [bodies2d.blood](../../src/physics/p2d/bodies2d.blood) | `BodyType2D`, `Shape2D`, `RigidBody2D` | `rigid_body2d_new`, `rigid_body2d_dynamic_circle`, `rigid_body2d_dynamic_box`, `rigid_body2d_static_circle`, `p2d_vec2_normalize`, `p2d_vec2_len`, `p2d_vec2_cross` |
| [collision2d.blood](../../src/physics/p2d/collision2d.blood) | `ContactManifold2D`, `CollisionEventKind2D`, `CollisionEvent2D`, `PhysicsWorld2D` | `collide_circle_circle`, `collide_box_box`, `collide_circle_box`, `detect_collision2d`, `detect_all_collisions2d`, `resolve_contact_impulse2d`, `resolve_contact_position2d`, `resolve_contacts2d`, `diff_collision_events2d`, `physics_world2d_new` |
| [joints2d.blood](../../src/physics/p2d/joints2d.blood) | `FixedJoint2D`, `DistanceJoint2D`, `RevoluteJoint2D` | `fixed_joint2d_new`, `distance_joint2d_new`, `revolute_joint2d_new`, `solve_fixed_joint2d`, `solve_distance_joint2d`, `solve_revolute_joint2d`, `solve_fixed_joints2d`, `solve_distance_joints2d`, `solve_revolute_joints2d` |
| [queries2d.blood](../../src/physics/p2d/queries2d.blood) | `RayHit2D`, `CharacterController2D` | `raycast2d`, `circle_cast2d`, `character_controller2d_new`, `character_controller2d_move` |

Tests: [p2d_tests.blood](../../src/physics/p2d/p2d_tests.blood).

---

## 4. Physics 3D (`src/physics/p3d/`)

| File | Key Public Types | Key Public Functions |
|---|---|---|
| [bodies3d.blood](../../src/physics/p3d/bodies3d.blood) | `BodyType3D`, `Shape3D`, `RigidBody3D` | `p3d_vec3_len`, `p3d_vec3_normalize`, `p3d_vec3_dist`, `p3d_quat_mul`, `p3d_quat_normalize`, `p3d_quat_rotate_vec3` |
| [collision3d.blood](../../src/physics/p3d/collision3d.blood) | `ContactManifold3D`, `CollisionEventKind3D`, `CollisionEvent3D`, `CollisionEventTracker3D` | `collision_tracker_3d_new`, `collision_tracker_3d_diff`, `collide_sphere_sphere_3d`, `collide_sphere_box_3d`, `collide_box_box_3d`, `detect_contact_3d`, `broadphase_detect_3d`, `resolve_contact_3d`, `positional_correction_3d`, `solve_contacts_3d` |
| [joints3d.blood](../../src/physics/p3d/joints3d.blood) | `FixedJoint3D`, `DistanceJoint3D`, `BallSocketJoint3D` | `fixed_joint_3d_new`, `solve_fixed_joint_3d`, `distance_joint_3d_new`, `solve_distance_joint_3d`, `ball_socket_joint_3d_new`, `solve_ball_socket_joint_3d` |
| [queries3d.blood](../../src/physics/p3d/queries3d.blood) | `RayHit3D`, `CharacterController3D` | `raycast_sphere_3d`, `raycast_aabb_3d`, `raycast_3d`, `spherecast_3d`, `character_controller_3d_new`, `character_controller_3d_is_walkable_slope`, `character_controller_3d_move` |

Tests: [p3d_tests.blood](../../src/physics/p3d/p3d_tests.blood).

---

## 5. Audio (`src/audio/`)

| File | Key Public Types | Key Public Functions | SRS IDs |
|---|---|---|---|
| [mixer.blood](../../src/audio/mixer.blood) | `SpatialMode`, `PlaybackState`, `StereoGain`, `AudioListener`, `AudioSource`, `AudioMixer`, `RecordingAudioOutput` | `stereo_gain`, `audio_listener_default`, `audio_listener_at`, `audio_source_2d`, `audio_source_3d`, `audio_source_awake`, `audio_source_play`, `audio_source_pause`, `audio_source_stop`, `audio_distance_attenuation`, `audio_stereo_pan`, `audio_pan_gains`, `audio_mixer_new`, `audio_mixer_set_master_volume`, `audio_mixer_set_muted`, `audio_compute_source_gains`, `audio_mix_source_into`, `recording_audio_output_new`, `recording_audio_output_write`, `recording_audio_output_peak` | `FR-AUD-001..006` |

Tests: [audio_tests.blood](../../src/audio/audio_tests.blood).

---

## 6. Input (`src/input/`)

| File | Key Public Types | Key Public Functions | SRS IDs |
|---|---|---|---|
| [state.blood](../../src/input/state.blood) | `InputState` | `input_key_code_index`, `input_mouse_button_index`, `input_apply_axis_deadzone`, `input_state_new`, `input_set_deadzone`, `input_inject_event`, `input_begin_frame`, `input_clear`, `input_key_down` | `FR-INP-001..005` |

Tests: [input_tests.blood](../../src/input/input_tests.blood).

---

## 7. Assets (`src/assets/`)

| File | Key Public Types | Key Public Functions | SRS IDs |
|---|---|---|---|
| [database.blood](../../src/assets/database.blood) | `AssetEntry`, `AssetDatabase` | `asset_db_new`, `asset_entry_new`, `asset_db_len`, `asset_db_find`, `asset_db_find_by_path`, `asset_db_upsert`, `asset_db_remove`, `asset_entry_needs_reimport`, `asset_db_needs_reimport`, `asset_db_refresh_mtime` | `FR-AST-004`, `FR-AST-006`, `FR-AST-008` |
| [bnsc.blood](../../src/assets/serialization/binary/bnsc.blood) | `BnscHeader`, `BnscEnvelope` | `bnsc_header_new`, `bnsc_crc32`, `bnsc_crc32_range`, `bnsc_encode_header`, `bnsc_decode_header`, `bnsc_encode_envelope`, `bnsc_decode_envelope` | `FR-AST-005`, `FR-AST-008`, `IF-003` |
| [scene_json.blood](../../src/assets/serialization/json/scene_json.blood) | — | `scene_json_escape`, `scene_json_encode`, `scene_json_validate_basic`, `scene_json_to_bnsc_envelope`, `scene_json_from_bnsc_envelope` | `FR-AST-005`, `IF-002`, `IF-003` |
| [tga.blood](../../src/assets/importers/image/tga.blood) | `TgaHeader` | `tga_read_u16_le`, `tga_decode_header`, `tga_decode` | `FR-AST-001`, `FR-AST-007`, `FR-AST-008` |
| [ppm.blood](../../src/assets/importers/image/ppm.blood) | `PpmToken` | `ppm_encode_rgba8`, `ppm_decode`, `ppm_is_whitespace`, `ppm_is_digit`, `ppm_skip_ws_and_comments`, `ppm_read_u32_token`, `ppm_push_u32_ascii` | `FR-AST-007`, `FR-REN-009`, `DOC-001` |
| [obj.blood](../../src/assets/importers/model/obj.blood) | `ObjVec3`, `ObjVec2`, `ObjFaceCorner` | `obj_parse`, `obj_parse_bytes`, `obj_parse_f32`, `obj_parse_face_corner`, `obj_resolve_index` | `FR-AST-002`, `FR-AST-007`, `FR-AST-008` |
| [fbx_ascii.blood](../../src/assets/importers/model/fbx_ascii.blood) | `FbxAsciiInfo` | `fbx_is_binary`, `fbx_validate_ascii`, `fbx_validate_ascii_str`, `fbx_extract_version`, `fbx_count_geometry_defs` | `FR-AST-002`, `FR-AST-008` |
| [wav.blood](../../src/assets/importers/audio/wav.blood) | — | `wav_read_u16_le`, `wav_read_u32_le`, `wav_match_fourcc`, `wav_pcm16_to_f32`, `wav_decode` | `FR-AST-003`, `FR-AST-007`, `FR-AST-008` |

Tests: [database_tests.blood](../../src/assets/database_tests.blood), [bnsc_tests.blood](../../src/assets/serialization/binary/bnsc_tests.blood), [scene_json_tests.blood](../../src/assets/serialization/json/scene_json_tests.blood), [importers_tests.blood](../../src/assets/importers/importers_tests.blood), [ppm_tests.blood](../../src/assets/importers/image/ppm_tests.blood).

---

## 8. Platform (`src/platform/`)

| File | Key Public Types | Key Public Functions | SRS IDs |
|---|---|---|---|
| [headless_window.blood](../../src/platform/headless/headless_window.blood) | `PlatformBackend`, `HeadlessWindow` | `plt_platform_backend_name`, `plt_parse_platform_override`, `plt_select_platform`, `plt_headless_window_new`, `plt_headless_window_default`, `plt_headless_resize`, `plt_headless_resize_checked`, `plt_headless_set_title`, `plt_headless_set_mode`, `plt_headless_set_resizable`, `plt_headless_set_focused`, `plt_headless_request_close` | `FR-PLT-001`, `FR-PLT-003..005`, `IF-006` |
| [x11_config.blood](../../src/platform/x11/x11_config.blood) | `X11EglConfig`, `X11WindowDesc` | `plt_x11_egl_config_default`, `plt_x11_vk_surface_extensions`, `plt_x11_window_desc_from_config`, `plt_x11_validate_desc` | `FR-PLT-001`, `FR-PLT-002`, `FR-PLT-005` |
| [wayland_config.blood](../../src/platform/wayland/wayland_config.blood) | `WaylandEglConfig`, `WaylandWindowDesc` | `plt_wayland_egl_config_default`, `plt_wayland_vk_surface_extensions`, `plt_wayland_window_desc_from_config`, `plt_wayland_validate_desc` | `FR-PLT-001`, `FR-PLT-002`, `FR-PLT-005` |

Tests: [platform_tests.blood](../../src/platform/platform_tests.blood).

> **Note:** `x11_config.blood` and `wayland_config.blood` define validated descriptors and extension declarations only; native `libX11`, `libwayland-client`, and `libEGL` bindings are planned under `src/platform/egl/` and `src/platform/vk_surface/`.

---

## 9. Samples (`samples/`)

| File | Key Public Types | Key Public Functions | SRS IDs |
|---|---|---|---|
| [pong_sim.blood](../../samples/pong2d/pong_sim.blood) | `PongState` | `pong_clamp_f32`, `pong_state_new`, `pong_reset_ball`, `pong_apply_input`, `pong_clamp_paddle`, `pong_step`, `pong_is_ball_in_court`, `pong_render` | `FR-TOL-002` |
| [pong2d/main.blood](../../samples/pong2d/main.blood) | — | `main` | `FR-TOL-002` |
| [arena_sim.blood](../../samples/arena3d/arena_sim.blood) | `ArenaState` | `arena_clamp_f32`, `arena_make_colliders`, `arena_make_camera`, `arena_make_sun_light`, `arena_state_new`, `arena_compute_desired_vel`, `arena_clamp_bounds`, `arena_update_camera`, `arena_step`, `arena_shade_floor`, `arena_is_within_bounds` | `FR-TOL-002` |
| [arena3d/main.blood](../../samples/arena3d/main.blood) | — | `main` | `FR-TOL-002` |

Tests: [pong_tests.blood](../../samples/pong2d/pong_tests.blood), [arena_tests.blood](../../samples/arena3d/arena_tests.blood).
