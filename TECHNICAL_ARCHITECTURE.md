# PELAGIC — Technical Architecture

**Status:** Proposed architecture for review. No runtime implementation exists yet.  
**Last reviewed:** 2026-12-19

## 1. Architectural rules

- Three.js is the only 3D renderer and scene system.
- TypeScript owns browser-facing application code, rendering orchestration, UI, tools, asset delivery, world authoring, and persistence adapters.
- Rust owns deterministic, stateful, CPU-heavy simulation rules after those workloads are measured and selected.
- Rust simulation runs in a Web Worker through WebAssembly; it must not block the browser render thread.
- Simulation rules have one authoritative implementation. TypeScript presents commands and snapshots; it does not reimplement the same rules.
- All cross-layer interfaces are explicit, versioned, testable, and batched.
- A module may depend on stable interfaces of another layer, not its private implementation.
- Rendering and developer tools are not allowed to become owners of gameplay state.

## 2. Proposed system view

```mermaid
flowchart TD
  Browser[Browser host]
  UI[Application UI and input]
  Engine[Game application orchestration]
  Render[Three.js rendering layer]
  World[World data and streaming]
  Tools[Developer Environment]
  Persist[Persistence adapters]
  Worker[Simulation Web Worker]
  WASM[Rust/WASM adapter]
  Core[Rust simulation core]
  Config[Validated CFG]
  Assets[Asset pipeline]

  Browser --> UI
  UI --> Engine
  Engine --> Render
  Engine --> World
  Engine --> Worker
  Engine --> Persist
  Tools --> Engine
  Tools --> World
  Tools --> Config
  Config --> Engine
  Config --> Worker
  World --> Render
  Assets --> Render
  Worker --> WASM
  WASM --> Core
  Core --> WASM
  WASM --> Worker
  Worker --> Engine
  Persist <--> Engine
```

## 3. Layer responsibilities

| Layer | Owns | Must not own |
|---|---|---|
| Browser application | Startup, lifecycle, input routing, app state, screen flow | Simulation formulas or raw renderer internals |
| Rendering | Three.js scene, camera, materials, lighting, visual effects, LOD presentation | Canonical world/player state |
| Gameplay orchestration | Commands, system lifecycle, time coordination, state presentation | DOM-specific logic or duplicate Rust rules |
| Rust simulation core | Deterministic world/player/entity state transitions and CPU-heavy calculations | DOM, WebGL/WebGPU, file access, direct browser APIs |
| WASM adapter | Stable JS-facing API, input/output buffers, ABI version | Gameplay policy duplicated outside the core |
| World management | Authored world documents, spatial indexes, chunk lifecycle, streaming requests | Rendering implementation details |
| Data/configuration | Parsing, schema validation, defaults, config provenance and reload policy | Arbitrary mutation of live system internals |
| Developer tools | Diagnostics, editor commands, inspection, controlled overrides | Bypassing system APIs |
| Persistence | Save slots, serialization, schema versions, migration | Gameplay decisions |
| Asset management | Asset manifests, loading, caching, validation and lifecycle | Gameplay rules |

## 4. TypeScript/Rust boundary

### Ownership

Rust's `sim-core` is the authority for state transitions that are selected for native simulation: player physiology, environment-to-player effects, time-dependent state, item condition transitions, and wildlife state updates. The final boundary is to be confirmed by a vertical-slice prototype and profiling.

TypeScript owns input sampling, camera and animation presentation, scene graph state, world editor document manipulation, UI state, browser storage adapters, and rendering interpolation.

Static configuration is parsed and validated in TypeScript, then sent to Rust as a versioned initialization/configuration payload. Rust validates critical invariants again at the boundary; it must not trust arbitrary bytes from a browser worker message.

### Transport model

- Simulation executes in one dedicated module Web Worker first.
- The worker loads the generated WASM module and owns the Rust simulation instance.
- The main thread sends typed commands and input snapshots in batches.
- The worker returns batched events and compact state snapshots.
- The main thread interpolates presentation state between simulation snapshots.
- Use transferable `ArrayBuffer` instances where ownership can move.
- Use typed arrays for numeric payloads; avoid JSON in high-frequency tick paths.
- Do not perform one WASM call per entity or per scalar. One batch should represent a simulation step or a coherent command batch.
- Define an ABI version and explicit units, coordinate conventions, integer widths, and field order before exposing binary layouts.

The first implementation should favor a simple typed-array boundary. Direct shared-memory views, custom pointer protocols, and multi-threaded WASM are deferred until profiling justifies their complexity.

### Timing

Simulation uses a fixed-step clock independent from render frame rate. The renderer may run at the display refresh rate and interpolate between the latest completed simulation states. Catch-up work is bounded to avoid a spiral of death; excessive lag is surfaced in diagnostics rather than silently hidden.

The simulation tick rate is a configurable design decision. A starting value must be selected and measured during the first vertical slice, not treated as a permanent architecture constant.

### Determinism

Given the same versioned initial state, seed, ordered commands, and fixed-step sequence, core simulation tests should produce equivalent results. Any use of randomness must come through an explicit seeded RNG owned by the Rust core. Wall-clock time and browser APIs must not leak into deterministic core logic.

## 5. Rendering strategy

The initial reliable path is Three.js `WebGLRenderer` on WebGL 2. WebGL 1 is not a supported path in current Three.js releases.

A separate renderer factory may expose an opt-in `WebGPURenderer` backend. Three.js documents an automatic WebGL 2 fallback in that renderer, but also documents maturity and feature-parity caveats. Do not make a WebGPU-only material, compute, or post-processing feature a required game capability until an equivalent fallback or an explicit platform requirement exists.

Backend-specific code must remain behind rendering interfaces. Gameplay and world data must not branch on WebGL versus WebGPU.

## 6. Event and command flow

Use typed commands for requests that change authoritative state and typed events for facts that have occurred.

Examples:
- Commands: `SetWeatherOverride`, `MoveWorldObject`, `AddInventoryItem`, `SetTimeOfDay`.
- Events: `WeatherChanged`, `PlayerConditionChanged`, `ItemStateChanged`, `ChunkLoaded`.

The command handler validates intent, invokes the owning system, and returns success or a structured error. Events are published only after an accepted state transition. Avoid a global untyped event bus; events must have schemas, ownership, and lifecycle semantics.

## 7. World and coordinate conventions

- One world unit represents one meter unless an import adapter explicitly converts source units.
- Three.js world is Y-up; X/Z are the horizontal plane.
- All world data uses a documented origin and a stable local coordinate convention.
- Large-world precision strategy must be validated before choosing final island dimensions. Floating-origin or region-local coordinates are options, not preemptive complexity.
- Chunk identity must be stable across sessions and independent from load order.
- Editor operations modify the canonical versioned world document, not disposable render meshes.

## 8. Persistence and data ownership

The world document owns authored geography and authored object placement. Simulation state owns dynamic world/player state. The render scene is a projection of those sources and can be rebuilt.

Persistence adapters serialize versioned snapshots. The initial browser backend should use IndexedDB behind a storage interface. Save migration must be deterministic and separately tested. A partially written save must not replace the last valid save.

## 9. Proposed repository layout

```text
/
├── apps/
│   └── web/
│       ├── index.html
│       └── src/
│           ├── app/
│           ├── rendering/
│           ├── gameplay/
│           ├── world/
│           ├── ui/
│           ├── devtools/
│           ├── persistence/
│           ├── workers/
│           └── assets/
├── crates/
│   ├── sim-core/
│   └── sim-wasm/
├── config/
│   ├── defaults/
│   └── schemas/
├── data/
│   └── world/
├── docs/
│   ├── decisions/
│   ├── audit/
│   └── validation/
├── tools/
│   └── dev-sync/
├── tests/
│   ├── fixtures/
│   ├── integration/
│   └── performance/
├── package.json
├── Cargo.toml
└── README.md
```

The directories are a target layout, not existing folders. Create directories only when their first real module is added.

## 10. Error handling and diagnostics

- Errors cross module boundaries as typed result objects with stable codes and human-readable messages.
- Worker startup, WASM initialization, configuration load, asset load, and save operations each have timeout/failure states.
- Recoverable failures retain the last valid configuration/save/render backend where possible.
- Log records contain timestamp, severity, subsystem, event code, message, and optional structured context.
- Production logging must not expose local filesystem paths, tokens, or private data.
- Diagnostics are first-class interfaces so the developer tools can inspect state without reaching into private fields.

## 11. Lifecycle

1. Parse and validate static configuration.
2. Resolve browser capabilities and select the renderer backend.
3. Initialize renderer and asset manifest.
4. Start the simulation worker and verify ABI/config versions.
5. Load or create the world document and save state.
6. Start systems and the render loop.
7. On shutdown or page suspension, stop new commands, flush safe persistence work, release GPU resources, and terminate workers.

This order may evolve after an executable startup spike, but all steps must have explicit failure and teardown behavior.

## 12. Architecture acceptance criteria

- No runtime source module imports private implementation from an unrelated layer.
- Rust core can be tested natively without a browser.
- Worker/WASM communication is versioned and batch-oriented.
- Renderer backend can be selected without changing gameplay logic.
- Configuration changes are validated and report whether reload/restart is required.
- Developer tools use public diagnostic/command APIs.
- A saved world can be loaded without relying on a previous render scene.
