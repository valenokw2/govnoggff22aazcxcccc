# Known Issues and Open Risks

This file records known project limitations and unresolved questions. It must distinguish confirmed issues from unvalidated assumptions.

## Confirmed repository state

- The repository contained no source files before the documentation baseline.
- No build, tests, browser runtime, WASM package, asset pipeline, or CI workflow exists yet.
- No compatibility or performance claims have been validated by running the project.

## Open technical risks

| ID | Risk / unknown | Impact | Validation |
|---|---|---|---|
| R-001 | Exact Vite + wasm-pack/wasm-bindgen output integration has not been tested | High | Phase 2 browser/production WASM spike |
| R-002 | Three.js WebGL2/WebGPU material and post-processing parity is unproven | High | Renderer comparison scene and backend tests |
| R-003 | WebGPU is not available in all target browsers and requires secure context | Medium/High | Capability matrix and HTTPS deployment tests |
| R-004 | Threaded WASM needs secure cross-origin isolation headers | Medium | Keep single-worker baseline; test headers only if threads are later justified |
| R-005 | Browser APIs do not expose portable exact GPU/VRAM and JS heap metrics | Medium | Profiler must label metrics by source and confidence |
| R-006 | Archipelago dimensions, island count, chunk size, and route scale are undecided | High | Authored blockout and traversal test |
| R-007 | Physics/collision implementation has not been selected | High | Compare options against terrain, water, and player-controller requirements |
| R-008 | Asset formats, compression, texture budgets, and licensing pipeline are undecided | High | Asset pipeline spike and license checklist |
| R-009 | Local Git sync must safely handle branch divergence, untracked files, and untrusted commits | High | Test dirty/diverged worktrees and isolated staging worktree |
| R-010 | Survival rates and thresholds are not yet balanced | Medium | Simulation tests and playtest telemetry |

## Product questions

- How large is the playable archipelago?
- What is the initial survival situation and traversal capability?
- Which historical installations are researched locations versus fictional composites?
- What is the target minimum browser and hardware class?
- What save-slot, autosave, and recovery behavior is expected?

## Reporting rule

When an item is resolved, link the implementing commit or decision record and retain a short resolution note. Do not delete a risk merely because a workaround exists.
