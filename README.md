# PELAGIC

**Repository:** `govnoggff22aazcxcccc`  
**Game:** PELAGIC  
**Status:** Phase 1 — research, repository audit, and architecture  
**Date:** 2026-12-19

PELAGIC is a browser-based, first-person survival simulation set across a remote tropical Pacific archipelago. The world is designed by hand; procedural systems support detail and variation rather than replacing authored geography.

The project is intentionally not a game prototype yet. The first milestone establishes the technical architecture, build boundaries, configuration model, developer tooling plan, test strategy, and risks before gameplay implementation begins.

## Product direction

- First-person, single-player survival.
- The environment is the primary source of risk: weather, ocean, heat, exposure, fatigue, and wildlife.
- A handcrafted archipelago with volcanic islands, atolls, reefs, lagoons, caves, rivers, and historically plausible abandoned infrastructure.
- Persistent, interconnected world and player state.
- Realistic atmosphere and environmental presentation within browser graphics and hardware limits.

## Technology direction

- **Three.js** for the only 3D scene and rendering layer.
- **TypeScript** for browser application, rendering integration, UI, tools, and orchestration.
- **Vite** for local development, HMR, and production bundling.
- **Rust + WebAssembly** for measured, CPU-heavy simulation workloads.
- **WebGL 2** as the reliable renderer baseline; **WebGPU** is an optional backend after feature and browser validation.
- **Web Workers** to keep simulation work off the UI/render thread.

No Bevy, Unity, Unreal, or second 3D engine is part of the architecture.

## Current repository status

The repository was empty when the initial audit was performed. There was no source code, asset pipeline, build configuration, CI workflow, tests, or existing project behavior to preserve. This repository therefore starts as a documentation-first engineering baseline.

No gameplay implementation or dependency installation is included in this milestone.

## Start here

1. [Initial Repository Audit](docs/INITIAL_REPOSITORY_AUDIT.md)
2. [Technical Architecture](TECHNICAL_ARCHITECTURE.md)
3. [Technology Stack](TECHNOLOGY_STACK.md)
4. [Game Design Document](GAME_DESIGN_DOCUMENT.md)
5. [Development Roadmap](DEVELOPMENT_ROADMAP.md)
6. [Configuration Reference](CONFIGURATION_REFERENCE.md)
7. [Developer Tools](DEVELOPER_TOOLS.md)
8. [Git Sync Design](docs/GIT_SYNC_DESIGN.md)
9. [Testing and Profiling](docs/TESTING_AND_PROFILING.md)
10. [Known Issues](KNOWN_ISSUES.md) and [Technical Debt](TECHNICAL_DEBT.md)

## Development status

| Area | Status |
|---|---|
| Repository audit | Complete: empty-repository baseline |
| Architecture proposal | Documented; awaiting review |
| Dependency installation | Not started |
| Browser application | Not started |
| Rust/WASM integration | Not started |
| Developer environment | Designed, not implemented |
| World and gameplay systems | Not started |
| CI and automated tests | Not started |

## Engineering rule

A subsystem is not considered implemented because it compiles or renders a convincing placeholder. It must have explicit behavior, tests, diagnostics, integration checks, and documented limitations.

See [CHANGELOG.md](CHANGELOG.md) for recorded project changes.
