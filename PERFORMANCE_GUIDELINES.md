# PELAGIC — Performance Guidelines

**Status:** Measurement policy; no performance budget has been claimed yet.

## 1. Principle

Measure first, locate the bottleneck, change one variable, and measure again. Do not optimize from intuition or rely on a single average FPS number.

## 2. Frame-time accounting

Capture:
- Frame time distribution: median, p95, p99, and worst spikes over a defined capture window.
- Main-thread update and render submission time.
- Simulation worker tick duration and message latency.
- Asset decode/upload and chunk streaming times.
- GPU time only where the backend exposes a trustworthy timer.

Average FPS alone hides stutter. Record frame-time histograms and dropped/late simulation steps.

## 3. Three.js counters

Use Three.js renderer diagnostics where available, including draw calls, triangle counts, active geometries, and texture counts. These are renderer-side counters, not complete physical GPU-memory measurements.

Check counters across repeated scene creation and disposal to catch resource leaks.

## 4. Browser measurement limits

- JavaScript heap metrics are browser-specific and not uniformly exposed. Treat non-standard APIs such as Chromium's `performance.memory` as optional diagnostics.
- WASM memory can be approximated from the exported `WebAssembly.Memory.buffer.byteLength`; this is allocated linear memory, not necessarily live application payload size.
- Physical VRAM and total GPU memory are not generally exposed through a portable web API.
- GPU timings require optional extensions or backend timestamp-query support and may be unavailable or disjoint.
- If a metric is unavailable, display “unavailable,” not zero.

## 5. Rendering and content strategy

- Use instancing for repeated vegetation and small props.
- Use frustum and distance culling.
- Use LOD for terrain, vegetation, and repeated objects.
- Keep material and texture variation within an explicit draw-call/bandwidth budget.
- Stream assets and chunks by predicted relevance.
- Reuse geometries/materials where ownership allows.
- Dispose GPU resources on unload; do not assume removing a mesh releases its geometry/material/texture.
- Avoid generating thousands of independent heavyweight scene objects.

## 6. Simulation strategy

- Keep fixed-step simulation off the render thread.
- Batch inputs, entity updates, and output snapshots.
- Avoid JSON and repeated allocations in high-frequency paths.
- Use deterministic seeded simulation for reproducible benchmarks.
- Limit catch-up work and expose backlog metrics.
- Use Rust only for workloads where measurement demonstrates a benefit; WASM boundary and copying costs count as part of the benchmark.

## 7. Streaming and memory

- Define explicit chunk lifecycle and ownership.
- Track active, loading, and evicting chunk counts.
- Record estimated CPU-side asset sizes and WASM linear-memory size.
- Use bounded caches with eviction policy.
- Stress-test rapid travel, teleportation, repeated load/unload, save/load, and tab visibility changes.
- Keep a high-water mark and leak regression test for long-running sessions.

## 8. Benchmark matrix

Before production budgets are set, select representative environments:
- Minimum supported integrated GPU/browser configuration.
- Mid-range laptop/desktop configuration.
- Higher-end discrete GPU configuration.
- At least one lower-memory system.
- Current stable versions of the target browsers.

Record OS, browser version, graphics backend, GPU, CPU, display resolution, power mode, and test scene. Avoid publishing an unqualified “runs at X FPS” claim.

## 9. Performance budgets

Numeric budgets are intentionally TBD until the first world/terrain/ocean vertical slice exists. Set budgets for:
- Frame time and stutter.
- Main-thread work.
- Simulation tick and worker latency.
- Draw calls and triangle count.
- Active memory and peak memory.
- Chunk transition time.
- Asset load/decode time.

Every budget must name test hardware, browser, scene, capture method, and pass threshold.
