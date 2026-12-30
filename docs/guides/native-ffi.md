# Native Linux FFI ABI Guide

This guide describes how to bind the six installed Linux native libraries (`x11`, `wayland-client`, `egl`, `gl`, `vulkan`, `alsa`) plus kernel `evdev` from a Blood `0.0.28` application or adapter package while keeping Bone's core engine 100% pure Blood and OS-independent.

## Architecture: Pure-Blood Core vs. Native Adapters

Bone deliberately keeps `src/` free of `extern service` declarations and `allow_ffi` requirements:

- **Core simulation, physics, assets, software rasterizer, and audio mixer** compile and pass `blood test` in headless CI with zero display server, GPU driver, or audio daemon.
- **Hardware-facing modules** (`src/platform/`, `src/input/evdev.blood`, `src/render/`, `src/audio/`) expose pure-Blood descriptors, state machines, and ABI catalogs (`src/platform/ffi_abi.blood`).
- **Native FFI adapter packages** live *outside* the core (or behind optional consumer packages) and opt into Blood's explicit `allow_ffi` capability gate.

This split ensures downstream games and headless servers only pay the FFI trust boundary for the specific OS libraries they actually link.

## Verified Linux Library Catalog

The catalog in [`src/platform/ffi_abi.blood`](../../src/platform/ffi_abi.blood) encodes the canonical Linux ELF sonames, `pkg-config` names, linker basenames, headers, and Blood capability requirements:

| `FfiLibKind` | `pkg-config` | Verified Version | Canonical Soname | Linker `-l` | Primary Header | Blood Capability |
|---|---|---|---|---|---|---|
| `.X11` | `x11` | `1.8.14` | `libX11.so.6` | `X11` | `X11/Xlib.h` | `Ffi.symbols + allow_ffi` |
| `.WaylandClient` | `wayland-client` | `1.26.0` | `libwayland-client.so.0` | `wayland-client` | `wayland-client.h` | `Ffi.symbols + allow_ffi` |
| `.Egl` | `egl` | `1.5` | `libEGL.so.1` | `EGL` | `EGL/egl.h` | `Ffi.symbols + allow_ffi` |
| `.OpenGL` | `gl` | `1.2` | `libGL.so.1` | `GL` | `GL/gl.h` | `Ffi.symbols + allow_ffi` |
| `.Vulkan` | `vulkan` | `1.4.363` | `libvulkan.so.1` | `vulkan` | `vulkan/vulkan.h` | `Ffi.symbols + allow_ffi` |
| `.Alsa` | `alsa` | `1.2.16.1` | `libasound.so.2` | `asound` | `alsa/asoundlib.h` | `Ffi.symbols + allow_ffi` |
| `.Evdev` | *(none)* | kernel UAPI | `libc.so.6` | `c` | `linux/input.h` | `std.os.Libc + allow_ffi` |

Verify availability on any Linux host with:

```bash
for lib in x11 wayland-client egl gl vulkan alsa; do
    printf "%-16s " "$lib"
    pkg-config --modversion "$lib"
done
```

## Binding Pattern in Blood 0.0.28 (`blood guide ffi`)

Blood gates all foreign calls through explicit manifest declarations and `extern service` interfaces:

1. **Declare `ffi` and `linux` link libraries** in the adapter package's `package.blood`:

   ```blood
   Package {
       name: "bone_linux_native"
       version: "0.1.0"
       src: "src"
       ffi: Ffi {
           symbols: [
               // X11
               "XOpenDisplay"
               "XCloseDisplay"
               // Wayland
               "wl_display_connect"
               "wl_display_disconnect"
               // EGL
               "eglGetDisplay"
               "eglInitialize"
               // OpenGL
               "glClearColor"
               "glClear"
               // Vulkan
               "vkCreateInstance"
               "vkDestroyInstance"
               // ALSA
               "snd_pcm_open"
               "snd_pcm_close"
           ]
           linux: Link {
               libs: ["X11", "wayland-client", "EGL", "GL", "vulkan", "asound"]
           }
       }
   }
   ```

2. **Grant `allow_ffi: true`** from the consuming application manifest:

   ```blood
   deps: [
       Dep { path: "../bone_linux_native", allow_ffi: true }
   ]
   ```

   For root-level policy grants, use `Grant { via: ..., source: ..., allow_ffi: true }`. Only list symbols your adapter actually calls; avoid broad wildcards unless wrapping a large subsystem.

3. **Bind opaque handles and functions via `extern service`**:

   ```blood
   @repr(transparent)
   pub struct XDisplayHandle { priv raw: u64 }

   @repr(transparent)
   pub struct WlDisplayHandle { priv raw: u64 }

   extern service X11Sys {
       fn open_display(name: Option<std.ffi.CStr>) -> Option<XDisplayHandle> = "XOpenDisplay"
       fn close_display(dpy: XDisplayHandle) -> i32 = "XCloseDisplay"
   }

   extern service WaylandSys {
       fn display_connect(name: Option<std.ffi.CStr>) -> Option<WlDisplayHandle> = "wl_display_connect"
       fn display_disconnect(dpy: WlDisplayHandle) = "wl_display_disconnect"
   }

   extern service EglSys {
       fn get_display(native_display: u64) -> u64 = "eglGetDisplay"
       fn initialize(dpy: u64, mut major: i32, mut minor: i32) -> u32 = "eglInitialize"
   }

   extern service GlSys {
       fn clear_color(r: f32, g: f32, b: f32, a: f32) = "glClearColor"
       fn clear(mask: u32) = "glClear"
   }

   extern service VulkanSys {
       fn destroy_instance(instance: u64, allocator: Option<std.ffi.Ptr<u8>>) = "vkDestroyInstance"
   }

   extern service AlsaSys {
       fn pcm_close(pcm: u64) -> i32 = "snd_pcm_close"
   }
   ```

4. **Use `evdev` through `std.os.Libc`** rather than a separate `.so`:

   Linux exposes gamepad and raw input devices at `/dev/input/event*`. Read 24-byte chunks into a buffer and feed them directly into Bone's pure-Blood decoder (`evdev_decode_raw` in `src/input/evdev.blood`).

## Verified C-ABI Struct Layouts (Linux LP64)

The constants in `src/platform/ffi_abi.blood` are verified against Linux x86-64/arm64 LP64 and cross-checked in `src/platform/ffi_abi_tests.blood`:

| Constant | Value (bytes) | Alignment | Layout |
|---|---|---|---|
| `LINUX_LP64_PTR_BYTES` | `8` | `8` | Native pointer width on x86-64/arm64 Linux |
| `LINUX_LP64_TIMEVAL_BYTES` | `16` | `8` | `tv_sec: i64` + `tv_usec: i64` |
| `LINUX_EVDEV_EVENT_BYTES` | `24` | `8` | `timeval` (16B) + `type: u16` + `code: u16` + `value: i32`; matches `EVDEV_EVENT_SIZE` |
| `BNSC_HEADER_BYTES` | `24` | `4` | Magic (4B) + version (2B) + flags (2B) + endian tag (4B) + section count (4B) + payload len (4B) + CRC32 (4B); matches `BNSC_HEADER_SIZE` |
| `GL_VERTEX3D_STRIDE_BYTES` | `32` | `4` | `Vertex3D` tightly packed: `px, py, pz, nx, ny, nz, u, v` (`8 × f32`) |

## Blood FFI Safety Rules

- **Non-null handles**: Wrapping a C pointer in `@repr(transparent) struct H { priv raw: u64 }` traps on `NULL`. Use `Option<H>` whenever a C function can return `NULL`.
- **Scalar out-params**: `mut x: T` passes a non-null `T *` for scalars like `EGLint *major`. Use `Option<MutPtr<T>>` if the C API allows `NULL`.
- **Pin retained buffers**: Blood may free buffers after their last use even if C still holds the pointer. Use `defer keep(v)` (`fn keep<T>(_v: T) {}`) when a C library retains a pointer across calls.
- **No mutable globals**: Store persistent cross-call state in caller-owned `@repr(C)` structs or `std.hot` handles (`try_box_new` / `try_box_new_shared`).
- **Thread safety**: Mark an `extern service` as `shareable` only when the underlying C functions are thread-safe (for example, Vulkan command recording into separate pools or independent ALSA PCM handles).
- **Zero-copy ABI headers**: Annotate shared structs with `@repr(C) @derive(abi.C, Copy)` and generate matching C11 declarations with `abi.C.c_decl(...)` / `abi.c_header(...)`.

## Verification

Run the standard Bone checks after editing ABI metadata or tests:

```bash
blood check && blood test && blood lint
```

See also: `blood guide ffi`, [`src/platform/ffi_abi.blood`](../../src/platform/ffi_abi.blood), [`src/platform/ffi_abi_tests.blood`](../../src/platform/ffi_abi_tests.blood), and [getting-started.md](getting-started.md).
