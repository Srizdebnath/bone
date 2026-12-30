# Bone

**A headless, code-driven, Unity-class 2D/3D game engine built from scratch in [Blood](https://github.com/anomalyco/blood).**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Language: Blood](https://img.shields.io/badge/Language-Blood-crimson.svg)](https://github.com/anomalyco/blood)
[![SRS: v1.0](https://img.shields.io/badge/SRS-v1.0%20Finalized-success.svg)](Bone-SRS.md)
[![Platform: Linux](https://img.shields.io/badge/Platform-Linux%20x86--64%20%7C%20arm64-lightgrey.svg)](Bone-SRS.md#33-non-functional-requirements-nfr)

---

## Overview

**Bone** is a standalone engine library and runtime with **no GUI editor** — games, scenes, and components are authored purely in Blood code and JSON configuration, compiled to native machine code (or WebAssembly in future targets) with Blood's compile-time ownership safety and zero garbage collection pauses.

### Key Features

- **Code-only workflow** — Unity-style `GameObject` / `Transform` / `Component` hierarchy, single & additive scene loading.
- **Headless-first** — Runs with no display for simulation servers, CI, and offscreen rendering.
- **Pluggable 2D + 3D rendering** — Unified renderer interface with three backends: **OpenGL 3.3+**, **Vulkan**, and a **software rasterizer** (automatic fallback).
- **Custom 2D & 3D physics** — Built from scratch with rigid bodies, collisions, joints, raycasts/spherecasts, and character controllers.
- **Service-based testability** — Clock, filesystem, randomness, audio output, and windowing exposed as Blood services (`needs`/`provide`).
- **Audio & input** — Game-facing spatial audio API on Blood's `audio` package; keyboard, mouse, and Linux evdev gamepad input with synthetic injection.
- **Asset pipeline** — Extended import support (PNG/JPEG/TGA, glTF 2.0/OBJ/ASCII FBX-style, WAV/OGG), JSON authoring + binary runtime cache.

## Repository Structure

```text
bone/
├── Bone-SRS.md              # Finalized SRS v1.0 baseline
├── DECISIONS.md             # Stakeholder Q&A decision log
├── CHANGELOG.md             # Semantic versioning changelog
├── LICENSE                  # MIT License
├── THIRD-PARTY-NOTICES.md   # Blood & first-party package notices
├── workspace.blood          # Blood workspace manifest
├── package.blood            # Bone package manifest (pinned Blood version)
├── docs/                    # Architecture, API reference, getting started
├── src/
│   ├── core/                # Game loop, Time service, Scene, GameObject, Transform, Component
│   ├── render/              # Renderer interface, Camera, Sprite, Mesh, Material, Light
│   │   └── backends/        # gl/, vulkan/, software/
│   ├── physics/             # Shared math & events, p2d/, p3d/, character/, queries/
│   ├── audio/               # AudioSource, AudioListener, Mixer, 3D spatialization
│   ├── input/               # Keyboard, mouse, gamepad, evdev, synthetic injection
│   ├── assets/              # AssetDatabase, cache, importers/, serialization/ (json, binary)
│   └── platform/            # Window abstraction, x11/, wayland/, egl/, vk_surface/, headless/
├── samples/
│   ├── pong2d/              # M4 2D sample game
│   └── arena3d/             # M4 3D sample game
└── tests/                   # Unit, property-based, and verify/model tests
```

## Architecture

> Architecture diagrams (Mermaid) will be published here after the architecture planning & review phase completes.

## Milestones

| Milestone | Scope | Status |
|---|---|---|
| **M0** | Engine core (loop, time, scenes, hierarchy, headless, software skeleton) | In progress |
| **M1** | 2D vertical path (sprites, window layer, input, 2D physics, audio, assets) | Planned |
| **M2** | 3D vertical path (meshes, OpenGL + Vulkan backends, 3D physics, glTF/OBJ/FBX, binary cache) | Planned |
| **M3** | Hardening & performance (60 FPS budgets, backend fallback, property/model tests) | Planned |
| **M4** | v1.0 acceptance (2D + 3D sample games, docs, Linux x86-64/arm64 pass) | Planned |

## Getting Started

> Note: Bone requires the [Blood toolchain](https://github.com/anomalyco/blood) (`glibc 2.27+`, `Clang 16+`).

```bash
blood check
blood test
```

## License

MIT — see [LICENSE](LICENSE).
