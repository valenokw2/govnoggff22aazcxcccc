# PELAGIC — Technology Stack and Dependency Decisions

**Review date:** 2026-12-19  
**Status:** Proposed; versions will be pinned when the implementation milestone begins.

## 1. Selected stack

| Area | Selection | Role | Decision |
|---|---|---|---|
| Language — browser | TypeScript | App, UI, renderer integration, world tools, asset flow | Required |
| 3D rendering | Three.js | Only 3D engine/renderer abstraction | Required |
| Dev/build | Vite | Local dev server, HMR, production assets | Required |
| Native simulation | Rust | Deterministic CPU-heavy simulation core | Required where justified |
| Browser runtime | WebAssembly | Run Rust simulation in browser | Required for selected core |
| JS/WASM bridge | wasm-bindgen | Generate JS bindings and expose Rust API | Required |
| WASM packaging | wasm-pack | Reproducible build/package workflow | Preferred; verify Vite integration in spike |
| Parallelism | Web Workers | Isolate simulation from rendering/UI thread | Required for simulation |
| Configuration | JSONC + Zod + jsonc-parser | Commented config files and runtime validation | Proposed |
| Browser persistence | IndexedDB | Versioned local saves and user config overrides | Proposed, via adapter |
| TS unit tests | Vitest | Unit and module tests | Proposed |
| Browser E2E | Playwright | Real-browser integration tests | Proposed |
| Rust quality | cargo test / fmt / clippy | Native tests and static quality checks | Required |
| CI | GitHub Actions | Pull-request validation and artifacts | Proposed |

No React/Vue/Svelte framework is proposed initially. The game is a canvas-first application with a focused HTML/CSS UI; adding a UI framework should require a concrete complexity benefit.

## 2. Three.js and renderer policy

Three.js `WebGLRenderer` uses WebGL 2; current Three.js documentation states WebGL 1 is not supported. It remains the straightforward choice for a stable WebGL 2 application.

Three.js `WebGPURenderer` can automatically fall back to a WebGL 2 backend. It also introduces a different rendering/material direction (including TSL) and is documented with maturity and feature-support caveats. Therefore:
- The first renderer validation target is `WebGLRenderer`.
- `WebGPURenderer` is an opt-in experimental backend.
- A backend adapter owns renderer creation, capability reporting, and backend-specific post-processing.
- Scene/gameplay systems consume renderer-neutral interfaces.
- Backend parity tests cover the exact materials/effects the game depends on.

Official references:
- [Three.js WebGLRenderer](https://threejs.org/docs/pages/WebGLRenderer.html)
- [Three.js WebGPURenderer manual](https://threejs.org/manual/#en/webgpurenderer)

## 3. Rust and WebAssembly

Use a Cargo workspace with two conceptual crates:

- `sim-core`: pure Rust domain and simulation logic. No DOM or browser dependency. Native `cargo test` must cover most rules.
- `sim-wasm`: thin WebAssembly adapter. Exposes a stable API through `wasm-bindgen`; adapts typed input/output and reports ABI versions.

Target `wasm32-unknown-unknown` for browser WASM. Its standard library has important limitations: filesystem operations are unavailable and ordinary `std::thread::spawn` panics on this target. Browser I/O, workers, and persistence belong in host adapters, not in the pure core.

Use the wasm-bindgen `web` output model or the package workflow that the integration spike proves to work with Vite. Do not assume a generated package is compatible simply because it builds. The wasm-bindgen guide documents bundler and no-bundler deployment paths; the exact Vite integration must be verified with an executable prototype.

Run WASM in a dedicated module Web Worker. Do not start with threaded WASM. Shared-memory WASM requires secure, cross-origin-isolated deployment conditions and correct COOP/COEP/CORP behavior. The ordinary single-worker message path must remain functional without those headers.

Official references:
- [Rust wasm32-unknown-unknown target](https://doc.rust-lang.org/rustc/platform-support/wasm32-unknown-unknown.html)
- [wasm-bindgen guide](https://wasm-bindgen.github.io/wasm-bindgen/)
- [wasm-bindgen deployment](https://rustwasm.github.io/docs/wasm-bindgen/reference/deployment.html)
- [wasm-bindgen worker example](https://wasm-bindgen.github.io/wasm-bindgen/examples/wasm-in-web-worker.html)
- [MDN SharedArrayBuffer security requirements](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/SharedArrayBuffer)

## 4. Vite and TypeScript

Use Vite for native ES module development, HMR, and production bundling. Vite transpiles TypeScript but does not type-check it; run `tsc --noEmit` separately in CI and in the required validation script.

Use strict TypeScript settings. Consider project references after module boundaries and build times justify them; they are not required to create artificial package boundaries on day one.

The Vite documentation currently lists Node.js 20.19+ or 22.12+ as the supported baseline for the current guide. Pin the actual Node version in project metadata when package setup is performed and re-check Vite's current requirement at that time.

Official references:
- [Vite guide](https://vite.dev/guide/)
- [Vite TypeScript features](https://vite.dev/guide/features.html)
- [TypeScript project references](https://www.typescriptlang.org/docs/handbook/project-references.html)

## 5. Configuration dependencies

| Dependency | Purpose | Policy |
|---|---|---|
| `zod` | Validate parsed configuration and external input | Only configuration/contracts validation initially |
| `jsonc-parser` | Parse human-edited JSONC configuration with comments | Keep parsing separate from schema validation |

Do not use a generic settings framework. The project owns the schema, parameter metadata, validation messages, provenance, and reload behavior.

## 6. Test and quality dependencies

| Dependency/tool | Purpose | Policy |
|---|---|---|
| `vitest` | TypeScript unit/integration tests | Use for deterministic module tests |
| `@playwright/test` | Browser E2E and cross-browser smoke tests | Keep a small smoke suite on every change |
| ESLint + TypeScript ESLint | Static analysis | Add with TS project setup |
| Prettier | Consistent formatting | Optional; adopt only with repository config |
| `wasm-bindgen-test` | Browser-level Rust/WASM tests | Add for worker/WASM integration checks |

Avoid adding a physics engine, ECS framework, UI framework, state-management library, or large editor framework before a focused technical comparison and license review. Any third-party library must justify size, active maintenance, browser compatibility, performance, API stability, and commercial-use terms.

## 7. Dependency and license policy

Before adding a dependency:
1. Read official documentation and release notes.
2. Inspect current maintenance and supported versions.
3. Verify license from the upstream repository/package metadata.
4. Verify compatibility with TypeScript, Vite, Three.js, Rust/WASM, and target browsers as relevant.
5. Measure bundle and runtime cost where applicable.
6. Record the decision if the library becomes an architectural dependency.

Use lockfiles (`package-lock.json` and `Cargo.lock`) in the repository. Pin direct dependency ranges deliberately and let automated updates run through CI. Do not claim a license is cleared until it has been checked for the exact version distributed.

## 8. Explicitly excluded

- Unity, Unreal Engine, Bevy, or another parallel 3D engine.
- A full native desktop game framework.
- A server-authoritative multiplayer stack; the current game is single-player.
- WASM threads as a baseline.
- Any heavy dependency without an identified requirement and a benchmark.
