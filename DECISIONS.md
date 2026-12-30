# Engine SRS — Decision Log

Working title: engine name TBD (Round 2). Language name: **Blood** (details pending Round 2).

## Round 1 — answered (2026-12-30)

| # | Topic | Decision |
|---|-------|----------|
| 1 | Scope | Unity-class general-purpose game engine, built 100% from scratch. Engine name must NOT be "Blood" (TBD). |
| 2 | Headless meaning | **A — No GUI at all.** Pure code-driven engine: no editor, no runtime UI; games authored entirely in code/config. |
| 3 | First platform | **A — Linux** (desktop/server) first; portable design so other platforms come cheaply. |
| 4 | Core language | **"Blood" programming language** — custom language (new vs existing, paradigm, and execution model to be pinned down in Round 2). |
| 5 | First game type | **C — Both 2D and 3D** supported from the start. |
| 6 | Rendering | **D — Pluggable renderer interface**, multiple backends from the start (concrete first backends TBD in Round 2). |

## Round 2 — answered (2026-12-30)

| # | Topic | Decision |
|---|-------|----------|
| 1 | Engine name | **Bone** |
| 2 | Blood language | **Existing language** by anomaly — https://github.com/anomalyco/blood (MIT). Bone is written in Blood. |
| 3 | Paradigm | Resolved by Blood itself: general-purpose, multi-paradigm; structs + services; `@derive` codegen. |
| 4 | Execution model | Resolved by Blood itself: **compiles to native code and WebAssembly**; ownership-checked memory safety (no GC); structured concurrency. |
| 5 | Scene/object model | **A — Unity-style GameObject hierarchy** (parented entities + components), code-only authoring. |
| 6 | Physics | **A — custom-built 2D + 3D rigid-body physics from scratch** inside Bone. |
| 7 | Render backends | **D — all three from the start: OpenGL, Vulkan, and a software rasterizer**, behind a pluggable renderer interface. |

### Blood facts relevant to the SRS (from github.com/anomalyco/blood)

- MIT licensed; early pre-alpha (no backward compat before 1.0) — SRS must pin/track a Blood version.
- Builds to native (Linux x86-64/arm64, macOS Apple Silicon, Windows experimental) and WebAssembly.
- Linux needs: glibc 2.27+, Clang 16+; `BLOOD_CPU=generic` for older CPUs; wasm-ld for WASM builds.
- Testing: `blood test` with service replacement (`provide`), property-based tests, model checking (`pkg/verify`); incremental `blood check`.
- Tooling: `blood` CLI (build/check/lint/test/bench/profile), package mgmt (`package.blood` / `workspace.blood`), language server, editor support (VS Code, Zed, Neovim, Sublime).
- Reusable first-party packages: `image`, `audio`, `color`, `math`, `motion`, data formats (toml/yaml/csv/cbor/msgpack/proto/md), compression (zstd/gzip/lz4/...), `http`, `sql`.
- Structured concurrency: tasks race/parallel/time-limited; scopes join — maps to a job/task system for the engine.

## Round 3 — answered (2026-12-30)

| # | Topic | Decision |
|---|-------|----------|
| 1 | Window/surface | **A — Bone ships a minimal platform window layer** (Linux: X11/Wayland + EGL). Games ask for a window; headless/offscreen also supported. |
| 2 | Asset formats | **B — Extended set**: PNG, glTF (+OBJ), WAV/OGG, plus JPEG, TGA, FBX-style, more audio formats. |
| 3 | Serialization | **C — Both**: JSON for authoring + binary format for runtime caching. |
| 4 | Audio | **B — Built on Blood's first-party `audio` package**; Bone adds the game-facing audio API. |
| 5 | Performance | **A — 60 FPS reference target** (~16.6 ms frame budget) + per-subsystem budgets. |
| 6 | Testing | **A — Blood-native only**: unit + property-based + model checking (`verify`). |
| 7 | Licensing | **A — MIT**. |
| 8 | Delivery | **C — Milestone ladder**: core → 2D → 3D → physics/audio polish → sample games (one 2D, one 3D) as v1 acceptance criteria. |

**Assumption (no objection raised):** build system = Blood's own tooling (`blood` CLI, `package.blood`/`workspace.blood`, `blood check`/`blood test`).

→ Next step: draft full SRS into `Bone-SRS.md`.