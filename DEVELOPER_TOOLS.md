# PELAGIC — Integrated Developer Environment

**Status:** Planned system; no developer UI exists yet.  
**Visibility:** Development builds only by default.

## 1. Principles

Developer tools are part of the game application but must not become part of production gameplay UI. They use the same world data and system APIs as gameplay. No debugger may mutate private fields, write directly to render meshes as canonical data, or fake a state change.

All commands are typed, logged, permission-gated by build mode, and reversible where appropriate.

## 2. Entry and layout

- Toggle developer environment with a configurable shortcut.
- Use dockable panels and resizable layouts.
- Maintain a compact overlay mode for live profiling.
- Persist panel layout locally, separately from game saves.
- Clearly show build mode, current world/save ID, and active renderer backend.
- Provide a read-only mode when a tool is not safe to use during active simulation.

## 3. Developer Console

Required capabilities:
- Structured log stream with severity, subsystem, time, and event code.
- Filters for subsystem, severity, search term, and session.
- Error and warning history with stack/context when available.
- System lifecycle and health status.
- Rust/WASM initialization, ABI version, worker health, queue depth, and last tick duration.
- Loaded module and asset status.
- Configuration source, validation state, and applied config version.
- Exportable diagnostic report with sensitive values removed.

Console APIs must be structured and bounded. Avoid unbounded in-memory logs.

## 4. World Editor

The editor edits the exact world document consumed by runtime.

Required functions:
- Top-down map view and 3D viewport.
- Pan, zoom, orbit, and coordinate readout.
- Object selection, creation, removal, transform, scale, and rotation.
- Point-of-interest and route editing.
- Building and vegetation placement.
- Biome/density zone editing.
- Terrain height/material editing.
- Height, collision, navigation, chunk, and streaming overlays.
- Save, validation, undo, redo, and change history.

The editor uses command objects such as `CreateWorldObject`, `TransformWorldObject`, and `SetTerrainSample`. Commands validate, mutate the canonical document, produce undo data, and mark affected derived data dirty. The editor must not own a second scene model.

The viewport may render the world document through Three.js, but render objects are projections. Saving serializes document/domain records, not arbitrary scene graph internals.

## 5. Map Debugger

Overlay modes:
- Terrain height and slope.
- Collision shapes.
- Navigation data.
- Chunk bounds and lifecycle state.
- Object and vegetation density.
- Streaming requests and failures.
- Estimated memory per chunk.
- Region/world coordinates.
- Spatial query results.

Each overlay must have a named data provider and report unavailable data instead of rendering misleading defaults.

## 6. Gameplay Debugger

Initial command set:
- Teleport player.
- Spawn/remove a known item by stable definition ID.
- Change in-game time.
- Set weather using a valid weather preset.
- Set selected player parameters.
- Inspect player simulation state.
- Inspect wildlife and world objects.
- Apply a temporary configuration override.

All state-changing actions go through gameplay command APIs. Every command displays success/failure and is recorded in the developer log. Debug mutations should be clearly marked in save metadata during development.

## 7. Performance Profiler

Required metrics:
- FPS and frame time distribution.
- Main-thread CPU work and selected subsystem scopes.
- Worker round-trip time, simulation tick duration, queue backlog.
- WASM memory buffer size and growth events.
- Draw calls, triangles, geometries, and textures reported by Three.js.
- Active objects and loaded chunks.
- Asset load times and streaming activity.
- GPU timings only where a supported timer/timestamp mechanism exists.

Do not label approximations as exact measurements. Browser JavaScript heap and physical GPU/VRAM usage are not uniformly exposed. The UI must distinguish available, estimated, and unavailable values.

## 8. Configuration panel

The panel is generated from the CFG metadata registry. It must show:
- Description, owner, type, unit, bounds, and default.
- Current active value and pending edit.
- Validation result.
- Reload policy.
- Which subsystem acknowledged the new config version.
- Whether restart/rebuild is required.

A UI slider is not evidence that the subsystem consumes the setting. Every displayed setting must be connected to a tested config consumer.

## 9. Git Development Dashboard

Show:
- Active branch and local commit.
- Latest remote commit.
- Applied commit.
- Sync state and last poll time.
- Working-tree status and pending local changes.
- Validation/build/test status.
- HMR or reload status.
- Duration and structured error details.
- Whether rollback to the last known-good state is available.

The dashboard talks to a separate local development agent over loopback. Browser code must never execute arbitrary shell commands or store Git credentials.

## 10. Security and production separation

- Compile developer tools out of normal production builds where possible.
- Do not expose spawn/teleport/config mutation endpoints in production.
- Bind the local dev agent only to loopback and require an unpredictable per-session token.
- Restrict CORS to the known local application origin.
- Never expose GitHub tokens, credential-manager data, local paths, or environment secrets in logs.
- Make destructive editor actions undoable or require explicit confirmation.

## 11. Acceptance criteria

The Developer Environment is accepted only when each panel is backed by a real provider, its state is tested, commands go through owning systems, and unavailable metrics are clearly identified.
