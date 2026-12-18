# PELAGIC — Development Roadmap

**Current phase:** Phase 1 — research and architecture.  
**Rule:** Do not begin broad gameplay implementation until architecture and risks are reviewed.

## Phase 1 — Research and Architecture

### Work
- Audit repository and establish baseline.
- Review current Three.js, TypeScript, Rust/WASM, Vite, and browser platform documentation.
- Define TypeScript/Rust ownership and worker boundary.
- Propose monorepo layout and public interfaces.
- Design CFG and Developer Environment.
- Design World Editor data ownership.
- Design safe Git sync and CI.
- Define test and profiling strategy.
- Record risks, unknowns, and dependency policy.

### Exit criteria
- Architecture diagram and layer responsibilities documented.
- Renderer backend strategy and browser fallback documented.
- WASM worker and ABI proposal documented.
- CFG format, validation, precedence, and reload policy documented.
- World document ownership and editor command model documented.
- Git sync safety rules and test strategy documented.
- Open decisions are visible; no fake implementation is presented.

**Status:** Documentation baseline committed. Architecture review remains open.

## Phase 2 — Developer Infrastructure

### Work
- Create the Vite + TypeScript browser shell.
- Configure strict TypeScript and separate type-checking.
- Add Cargo workspace with native-testable simulation core.
- Build a minimal Rust/WASM adapter loaded inside a module Worker.
- Prove Vite/WASM development and production packaging.
- Implement CFG parse, validation, diagnostics, and test fixtures.
- Add structured developer console and initial profiler.
- Add local Git sync agent and GitHub Actions CI.
- Establish a real world document and World Editor foundation.

### Exit criteria
- Clean checkout can install dependencies and run documented scripts.
- Browser app starts and disposes cleanly.
- Rust core passes native tests; WASM loads in worker in supported browsers.
- A typed command crosses TS -> Worker -> WASM and returns a validated result.
- Invalid config is rejected with an actionable error.
- Profiler reports genuine frame and worker metrics.
- Sync agent never overwrites a dirty worktree and only applies verified fast-forward updates.
- CI validates formatting, type checking, Rust checks, tests, and production build.

## Phase 3 — World Prototype

### Work
- Define world coordinates and authored world document schema.
- Establish terrain source and chunk model.
- Build a small handcrafted island blockout.
- Implement chunk lifecycle and streaming.
- Add ocean prototype and water/land transitions.
- Add first-person camera, movement, and collision.
- Establish asset manifests and loading pipeline.

### Exit criteria
- Blockout can be edited, saved, reloaded, and rendered from the same canonical data.
- Player can traverse representative terrain without collision holes.
- Chunk load/unload does not leak resources or create visible seams.
- Ocean and island scale support a tested route.
- Performance baseline is captured on target browser/hardware classes.

## Phase 4 — Environment

### Work
- Lighting and atmosphere.
- Day/night cycle.
- Weather state and visual response.
- Vegetation placement, instancing, LOD, and wind.
- Ocean improvements.
- Environmental audio.

### Exit criteria
- Environment systems share one coherent state.
- Weather affects ocean, visibility, vegetation, and player simulation inputs.
- Visual quality scales down through tested quality profiles.
- No critical GPU resource leak during repeated region transitions.

## Phase 5 — Gameplay

### Work
- Player controller and interaction.
- Survival and physiology.
- Inventory, items, containers, and looting.
- Wildlife behavior.
- Building and shelter.
- Save/load of meaningful dynamic state.

### Exit criteria
- Causal survival interactions have unit and integration tests.
- Item state and inventory constraints persist correctly.
- Wildlife behavior has goals and bounded simulation cost.
- Shelter/fire/water systems respond to environmental conditions.
- Debug tools can inspect and change state through public commands.

## Phase 6 — Content

### Work
- Expand authored archipelago.
- Add handcrafted landmarks and routes.
- Add historically researched infrastructure.
- Add environmental storytelling.
- Populate habitats and resource distributions.

### Exit criteria
- Every major location has a functional/narrative purpose.
- Procedural details are seedable and reproducible.
- Streaming and save data remain stable as world content expands.

## Phase 7 — Persistence, Optimization, and Compatibility

### Work
- Complete save versioning and migrations.
- Profile all major subsystems.
- Optimize CPU, GPU, memory, streaming, and asset loading.
- Validate browsers and supported hardware.
- Stabilize production deployment and rollback.

### Exit criteria
- Save migration, corruption handling, and recovery tests pass.
- Performance budgets are evidence-based and met on declared minimum targets.
- Browser compatibility matrix is current.
- No known critical data-loss or progression-blocking issues.
- Production builds exclude development-only surfaces.

## Change control

A phase may be revisited if measurements or tests invalidate an assumption. A phase is not complete merely because files exist or the project compiles. Each completion report must include changed files, implemented behavior, test evidence, limitations, and the next concrete step.
