# ADR-0001: Browser platform and renderer strategy

- **Status:** Proposed
- **Date:** 2026-12-19

## Context

PELAGIC is a browser-first 3D survival game. It needs broad device reach but also needs a path to newer GPU APIs. The project must not depend on a second game engine.

## Decision

Use Three.js as the sole 3D renderer. Validate the first runtime against WebGL 2 through `WebGLRenderer`. Keep a renderer factory boundary so `WebGPURenderer` can be tested as an optional backend, including its documented WebGL 2 fallback. Do not require WebGPU-only rendering features in gameplay-critical content until parity and compatibility are demonstrated.

## Consequences

- A stable WebGL 2 path can be tested early.
- Backend-specific materials/post-processing must remain encapsulated.
- Some advanced WebGPU features may be unavailable on the baseline path.
- The project must test both backend initialization and the actual content feature set.
- The renderer backend is not exposed to gameplay systems.

## Revisit when

A representative world scene shows a measurable advantage from WebGPU and the target browser matrix can support the required features.
