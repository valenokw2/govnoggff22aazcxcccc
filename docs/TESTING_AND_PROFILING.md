# Testing and Profiling Strategy

**Status:** Planned. No automated test suite exists yet.

## 1. Quality gate

A feature is not complete when it compiles. It must satisfy behavior, integration, failure-handling, persistence, performance, and browser-runtime requirements appropriate to the feature.

## 2. TypeScript tests

- Use Vitest for pure unit tests and fast module-level integration tests.
- Test config parsing, validation, merge precedence, reload transactions, typed commands, event contracts, world document validation, spatial indexing, asset manifests, and persistence migrations.
- Keep browser globals behind adapters so core logic is testable in Node.
- Run `tsc --noEmit` separately; Vite's TypeScript transform is not a type checker.

## 3. Rust tests

- `cargo fmt --check`
- `cargo clippy --workspace --all-targets -- -D warnings`
- `cargo test --workspace`
- Deterministic tests for fixed-step simulation, seeded randomness, edge cases, and serialization.
- Property tests may be introduced for numeric invariants where they provide clear value.
- Test the pure simulation crate natively before testing its WASM adapter.

## 4. WASM and Worker integration

- Build the wasm target in CI.
- Verify the generated JS bindings and module load.
- Start the real browser Worker and initialize the WASM simulation.
- Send a typed command and verify the result and ABI/schema versions.
- Test malformed payloads, worker initialization failure, worker termination, error propagation, and recovery.
- Use browser-based `wasm-bindgen-test` where appropriate.
- Test the non-threaded baseline independently from any optional shared-memory path.

## 5. Browser E2E

Use Playwright for a small reliable smoke suite across the declared browser matrix:
- App boot and teardown.
- Renderer initialization and capability reporting.
- Worker/WASM startup.
- Config failure panel and recovery.
- Developer mode separation.
- World document load/save.
- Editor command, undo, redo, and persistence.
- Save creation, reload, migration, and corruption handling.
- Basic player movement and collision once implemented.

GPU-heavy visual tests should use tolerant image comparison and explicit reference hardware/software; do not make flaky pixel tests the only correctness gate.

## 6. Cross-layer and regression tests

For every feature that crosses a layer:
- Validate the interface schema.
- Test accepted command flow.
- Test rejected command flow.
- Test event ordering and ownership.
- Test resource teardown.
- Test save/load where state is persistent.
- Record a deterministic reproduction seed and input sequence for regressions.

## 7. Profiling

Use named scopes and consistent capture windows. Separate:
- Main-thread rendering/application work.
- Simulation worker processing.
- Worker message latency.
- WASM memory allocation/growth.
- World streaming and asset decode.
- GPU time when supported.

Record the scene, world seed, browser, OS, CPU, GPU, display resolution, backend, quality profile, and power mode with every benchmark.

## 8. CI job outline

1. Formatting and lint.
2. TypeScript strict typecheck.
3. Config schema/fixture validation.
4. Native Rust fmt, clippy, and tests.
5. WASM compile and binding check.
6. Unit and integration tests.
7. Browser smoke tests.
8. Production build.
9. Optional performance smoke test with broad regression detection.

Keep the critical PR suite fast. Schedule longer browser matrix and performance tests separately if they become costly.

## 9. Completion report

Every milestone report should state:
- Changed files and purpose.
- Behavior implemented.
- Commands/tests executed and actual outcomes.
- Browser/backend/hardware used.
- Measured performance and capture method.
- Known failures and limitations.
- Remaining technical debt.
- Next concrete task.
