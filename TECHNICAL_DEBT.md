# Technical Debt Register

**Initial state:** No application code existed during the first audit. There is no implementation debt recorded yet.

This register tracks deliberate compromises and debt introduced after implementation begins.

| ID | Area | Debt / compromise | Why accepted | Owner / review trigger | Status |
|---|---|---|---|---|---|
| TD-001 | WASM packaging | Vite integration is not yet proven | Must validate with a minimal end-to-end spike before finalizing | Phase 2 WASM spike | Open |
| TD-002 | Renderer backend | WebGPU remains optional/experimental in project policy | Preserve broad WebGL2 compatibility while testing future renderer | Renderer parity milestone | Open |
| TD-003 | Config values | Gameplay tuning defaults are not committed | Avoid arbitrary values before simulation tests | First survival vertical slice | Open |
| TD-004 | Performance | Numeric budgets remain TBD | No representative scene or hardware matrix exists | First world prototype | Open |

Do not use this file as a generic todo list. Every entry needs a reason, owner or review trigger, and a condition for resolution.
