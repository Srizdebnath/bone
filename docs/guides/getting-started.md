# Getting Started with Bone

This guide walks through installing the pinned Blood toolchain, verifying the Bone repository, authoring a headless `Scene`, stepping physics, and rendering to the zero-dependency software `Framebuffer`.

## 1. Install Blood 0.0.28

Bone targets Blood `0.0.28` on Linux (`x86_64` or `arm64`, glibc 2.27+, Clang 16+):

```bash
curl -fsSL https://blood-lang.org/install.sh | sh -s -- --version 0.0.28
export PATH="$HOME/.blood/bin:$PATH"
blood --version
```

## 2. Clone and Verify Bone

```bash
git clone https://github.com/Srizdebnath/bone.git
cd bone
blood check
blood test
```

`blood check` validates types, ownership, and contracts across the workspace. `blood test` runs the headless unit test suite with zero display server or GPU required.

## 3. Create a Headless `Scene`

Bone organizes entities in an arena-backed `Scene` with generational `Handle`s (`src/core/scene.blood`):

```blood
let scene = scene_new(scene_id_new(1), "main")
let player = scene_spawn_with_transform(
    mut scene
    "player"
    "actor"
    transform_at(0.0, 1.0, 0.0)
)
let child = scene_spawn(mut scene, "camera_pivot")
let _ = scene_reparent(mut scene, child, player)

assert scene_is_alive(scene, player)
assert scene_alive_count(scene) == 2
```

Destroy subtrees cleanly with `scene_destroy(mut scene, player)`, which bumps slot generations so stale handles are safely rejected.

## 4. Step Physics (2D & 3D)

Bone provides deterministic, pure-simulation 2D and 3D physics with no clock or I/O dependencies.

### 2D Rigid Bodies (`src/physics/p2d/`)

```blood
let ball = rigid_body2d_dynamic_circle(1, vec2(0.0, 5.0), 0.5, 1.0)
ball.velocity = vec2(2.0, 0.0)
ball.restitution = 1.0

let floor = rigid_body2d_static_box(2, vec2(0.0, 0.0), 10.0, 0.5)
rigid_body2d_integrate(mut ball, vec2(0.0, P2D_DEFAULT_GRAVITY_Y), FIXED_DT_F32)

match detect_collision2d(ball, floor, 0, 1) {
    .Some(m) => {
        resolve_contact_impulse2d(mut ball, mut floor, m)
        resolve_contact_position2d(mut ball, mut floor, m)
    }
    .None => {}
}
```

### 3D Character Controller (`src/physics/p3d/`)

```blood
let player = character_controller_3d_new(vec3(0.0, 2.0, 0.0), 0.4, 0.6)
let floor = rigid_body_3d_new(1, .Static, vec3(0.0, -0.5, 0.0), 0.0, .Box(vec3(10.0, 0.5, 10.0)))
let colliders: Vec<RigidBody3D> = []
colliders.push(floor)

character_controller_3d_move(mut player, vec3(3.0, 0.0, 0.0), colliders, FIXED_DT_F32)
```

## 5. Render to the Software `Framebuffer`

The software rasterizer (`src/render/backends/software/framebuffer.blood`) works everywhere—including CI and headless servers:

```blood
let fb = framebuffer_new(160, 90)
let cam = camera_ortho(45.0, 160, 90)
framebuffer_begin_frame(mut fb, cam)

let sr = sprite_renderer_new()
sprite_renderer_push(
    mut sr
    sprite_instance_new(
        vec2(78.0, 43.0)
        vec2(4.0, 4.0)
        rect_unit()
        color4_white()
        sprite_sort_key_new(0, 0.5, 0, 1)
    )
)
framebuffer_render_sprites(mut fb, mut sr)

let px = framebuffer_get_pixel(fb, 80, 45)
assert px == rgba8(255, 255, 255, 255)
```

For 3D scenes, pair `camera_perspective(60.0, width, height)` with a `LightDesc` and `lambert_shade_desc` for Lambert diffuse + ambient shading.

## 6. Explore the Samples

Two headless sample simulations live under `samples/`:

- **`samples/pong2d/`** (`pong_sim.blood`, `pong_tests.blood`): 2D Pong with `RigidBody2D` paddles/ball, `InputState` controls (`W`/`S` and `Up`/`Down`), wall and paddle bounces, scoring, and software `Framebuffer` rendering.
- **`samples/arena3d/`** (`arena_sim.blood`, `arena_tests.blood`): 3D bounded arena with `CharacterController3D`, gravity, jumping (`Space`), arena perimeter bounds, perspective `Camera`, and directional `LightDesc` shading.

## Further Reading

- [Bone-SRS.md](../../Bone-SRS.md) — Functional and non-functional requirements baseline.
- [ARCHITECTURE.md](../architecture/ARCHITECTURE.md) — ADR-001 architecture and subsystem contracts.
- [README.md](../../README.md) — Repository overview and milestone status.
