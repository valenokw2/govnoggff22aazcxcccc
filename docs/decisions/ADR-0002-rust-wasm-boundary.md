# ADR-0002: Rust simulation core behind a Worker/WASM boundary

- **Status:** Proposed
- **Date:** 2026-12-19

## Context

The project needs a browser UI/render thread that remains responsive while simulation updates a growing number of entities and environmental variables. Rust is required for selected performance-sensitive and deterministic rules, but browser APIs and rendering belong in TypeScript.

## Decision

Maintain a pure Rust `sim-core` crate and a thin `sim-wasm` binding crate. Run the generated WASM module in a dedicated module Web Worker. Exchange typed, versioned, batched commands and snapshots. Keep the core native-testable and free of DOM/browser dependencies.

Start with one worker and non-shared memory. Do not introduce WASM threads or SharedArrayBuffer until a measured workload requires them and deployment can satisfy cross-origin isolation requirements.

## Consequences

- Simulation does not block the rendering thread.
- Native Rust tests can validate the majority of simulation rules.
- Worker message and WASM marshaling costs must be included in performance measurements.
- Binary interface layout and units need explicit versioning.
- Some state snapshots may be copied; direct shared-memory views remain a later optimization.

## Revisit when

Profiling demonstrates that the worker/wasm boundary is itself a bottleneck or simulation throughput requires a different scheduling model.
