# PELAGIC — Configuration Reference (CFG)

**Status:** Architecture proposal. Numeric gameplay defaults are intentionally unset until validated by simulation and play tests.

## 1. Design goals

CFG is the single typed source for tunable engine, rendering, world, gameplay, and developer parameters. It must not become a collection of decorative files. Every accepted key must have:
- A schema and type.
- A documented unit and valid range where applicable.
- A default or an explicit statement that it is selected during balancing.
- An owning subsystem.
- A description and diagnostic path.
- A reload policy.
- At least one real consumer before it is considered implemented.

## 2. File format and validation

Proposed format: JSONC. It supports structured values and comments while remaining easy to parse and diff.

Pipeline:
1. Load versioned default JSONC files.
2. Parse with `jsonc-parser`; report syntax errors with file and offset.
3. Merge environment-specific configuration and persisted user overrides using an explicit, deterministic precedence.
4. Validate the merged value against Zod schemas.
5. Apply cross-field invariant checks.
6. Freeze the validated runtime snapshot and publish a config version.
7. Each owning system reads through a typed config provider and reports the version it applied.

Proposed precedence, lowest to highest:
1. Built-in defaults.
2. Environment mode overrides (development or production).
3. User-persisted safe overrides.
4. Temporary developer-session overrides.

A production build must ignore developer-only overrides unless a dedicated, explicit developer build is enabled.

## 3. Configuration domains

| File/domain | Owning subsystem | Examples of future parameters | Reload policy |
|---|---|---|---|
| engine | App lifecycle | fixed-step clock, catch-up cap, diagnostics flags | Restart/system |
| rendering | Renderer | backend preference, resolution scale, antialiasing | Renderer |
| graphics | Visual quality | shadow quality, effect toggles, material quality | Scene/renderer |
| performance | Runtime budgets | LOD thresholds, streaming limits, profiling capture | Live/system |
| world | World manager | world identity, region metadata, coordinate conventions | Restart/world |
| terrain | Terrain | chunk dimensions, height scale, LOD levels | World rebuild |
| ocean | Ocean | wave model parameters, tide model, foam controls | Live/scene |
| atmosphere | Atmosphere | haze, scattering, fog ranges | Live |
| weather | Weather | transition and weather model parameters | Live/system |
| vegetation | Vegetation | density zones, instance limits, wind response | World rebuild |
| lighting | Lighting | sun path, exposure, shadow settings | Live/renderer |
| physics | Physics | collision tolerances and simulation constants | Restart/system |
| player | Player | movement and interaction parameters | Live |
| survival | Survival | physiology rates, thresholds, recovery | Live/simulation |
| inventory | Inventory | mass/volume rules, slot/display policy | Live/system |
| items | Items | item definitions and condition rules | Data reload |
| wildlife | Wildlife | perception and behavior tuning | Live/system |
| audio | Audio | environment mix, attenuation, weather response | Live |
| time | Time | time scale, calendar, day/night model | Live/system |
| buildings | Building | placement rules, structure definitions | Data reload |
| looting | Looting | container tables and placement constraints | Data reload |
| interaction | Interaction | distance, priorities, interaction affordances | Live |
| persistence | Persistence | save schema and recovery policy | Restart |
| developer | Developer tools | panels, overlays, debug command exposure | Restart/dev only |

A subsystem may later split its configuration into multiple files. Avoid one enormous file and avoid one file per scalar.

## 4. Schema metadata

Schema definitions should be paired with a stable metadata registry for Developer Environment rendering:

- `key`: canonical dotted path.
- `type`: number, integer, boolean, string, enum, object, or array.
- `unit`: meters, seconds, degrees, kilograms, ratio, etc.
- `min` / `max` / `step`: when meaningful.
- `description`: human explanation and expected effect.
- `owner`: subsystem.
- `reloadPolicy`: `live`, `system`, `scene`, `world`, or `restart`.
- `developmentOnly`: whether production must omit it.
- `status`: proposed, active, deprecated.

Do not infer reload behavior from the data type. It must be declared by the owning subsystem.

## 5. Runtime update protocol

A config edit is a transaction:
1. Keep the current applied snapshot unchanged.
2. Parse and validate the proposed snapshot.
3. Ask affected systems whether they can apply it live.
4. If valid, create a new immutable config version and apply updates in a declared order.
5. If any system rejects the update, retain the old snapshot and report the rejected subsystem and reason.
6. Persist only validated values.
7. Report whether the change is active now, queued for reload, or requires restart.

Cross-field constraints (for example, min distance cannot exceed max distance) must be validated as a single configuration transaction.

## 6. Example shape

This is an illustrative structure only. Values are omitted until measured and balanced.

```jsonc
{
  "schemaVersion": 1,
  "engine": {
    // Runtime scheduling settings.
  },
  "rendering": {
    // Backend and renderer initialization preferences.
  },
  "world": {
    // Authored world identity and coordinate rules.
  },
  "survival": {
    // Values are tuned with simulation tests, not guessed here.
  }
}
```

## 7. Validation and failure behavior

- Invalid syntax: reject the file and show line/column.
- Unknown key: warning in development; configurable strict failure in CI; no silent ignore.
- Invalid type/range: reject the entire config transaction.
- Unsupported enum: reject and name allowed values.
- Missing optional value: use documented default.
- Missing required value: fail startup with a structured error.
- Failed live apply: retain last known-good active config.
- Schema migration: explicit, versioned migration; never silently rewrite user files.

## 8. Initial implementation acceptance criteria

- Every file in `config/defaults` is loaded in tests.
- Every schema key has metadata and a documented consumer.
- Invalid examples produce stable diagnostics.
- User overrides survive reload in IndexedDB.
- Reload policy is tested per subsystem.
- Development and production configurations are separated.
