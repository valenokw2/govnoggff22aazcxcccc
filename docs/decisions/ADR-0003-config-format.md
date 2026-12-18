# ADR-0003: JSONC configuration with runtime schema validation

- **Status:** Proposed
- **Date:** 2026-12-19

## Context

Configuration must be editable, documented, validated, versioned, and exposed through an integrated developer panel. Plain JSON is machine-friendly but has no comments; a custom configuration language would add unnecessary implementation work.

## Decision

Use JSONC files for default, development, and production configuration. Parse with `jsonc-parser`, validate with typed Zod schemas, and maintain a project-owned metadata registry for units, descriptions, ownership, and reload policy. Persist validated user overrides in IndexedDB behind a storage adapter.

## Consequences

- Files remain readable and diff-friendly.
- Comments can document design intent.
- Parse errors can point to line/column.
- Schema validation is separate from syntax parsing.
- The editor must not expose schema fields that lack a real subsystem consumer.
- Cross-field invariants need explicit validation.

## Revisit when

The configuration workload demonstrates a concrete requirement JSONC cannot meet or the developer editor needs a richer source format.
