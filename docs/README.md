# Shared engineering documentation

This documentation describes the engineering system used to develop AGENTS-spec. It contains the knowledge necessary to understand, maintain and evolve that system, independently of the work performed within each engineering stage. Each stage maintains its own documentation for the engineering work it performs, and the shared engine maintains its own documentation for the reusable evaluation infrastructure.

The shared documentation describes the intended engineering system. Existing artifacts do not necessarily realize every responsibility yet; stage documentation records consequential gaps and exceptions.

## Recommended learning progression

After the introductory model in [`README.md` § Development pipeline](../README.md#development-pipeline), the following route builds understanding progressively. It is recommended, not a prerequisite for contributing.

1. [`docs/methodology.md`](methodology.md) — Understand how engineering work is approached and performed.
2. [`docs/architecture.md`](architecture.md) — Understand the precise responsibilities, interfaces and boundaries that support that approach.
3. [`docs/conventions.md`](conventions.md) — Understand the shared rules and recommended practices.

## Task-oriented reference

| When you need to | Where to start |
| --- | --- |
| Prepare or perform an engineering change | [`docs/making-engineering-changes.md`](making-engineering-changes.md) |
| Investigate relevant decisions and their rationale | [`docs/decisions.md`](decisions.md) |
| Consult the existing, transitional contract mappings and example sources | [`docs/contract-traces.md`](contract-traces.md) |
