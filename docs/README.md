# Shared engineering documentation

This documentation describes the engineering system used to develop AGENTS-spec. It contains the knowledge necessary to understand, maintain and evolve that system, independently of the work performed within each engineering stage. Each stage maintains its own documentation for the engineering work it performs, and the shared engine maintains its own documentation for the reusable evaluation infrastructure.

The shared documentation describes the intended engineering system. Existing artifacts do not necessarily realize every responsibility yet; stage documentation records consequential gaps and exceptions.

## Recommended learning progression

After the introductory model in [`README.md` § Development pipeline](../README.md#development-pipeline), the following route builds understanding progressively. It is recommended, not a prerequisite for contributing.

1. [`docs/methodology.md`](methodology.md) — Follow how BDD and complementary engineering practices connect desired behavior, development, evidence and the maintenance of knowledge.
2. [`docs/architecture.md`](architecture.md) — Understand how the stages, their interfaces and the shared engine support that work while preserving independent responsibilities and the consumer boundary.
3. [`docs/conventions.md`](conventions.md) — Understand the shared conventions that make the work recognizable and maintainable, and how to select, apply and evolve them.

## Task-oriented reference

| When you need to | Where to start |
| --- | --- |
| Determine which numbered stages your work can rely on | [`docs/architecture.md` § Direction of stage references](architecture.md#direction-of-stage-references) |
| Develop or verify an evaluation definition and assess coverage | [`docs/methodology.md` § Developing and maintaining evaluation definitions](methodology.md#developing-and-maintaining-evaluation-definitions) |
| Change established engineering knowledge, including its representation or location | [`docs/methodology.md` § Changing established engineering knowledge](methodology.md#changing-established-engineering-knowledge) |
| Complete an increment, including one that ends with open questions or confirms existing work | [`docs/methodology.md` § Consolidating engineering knowledge](methodology.md#consolidating-engineering-knowledge) |
| Investigate a finding, including a pass that leaves the intended conclusion unverified | [`docs/methodology.md` § Investigating and addressing findings](methodology.md#investigating-and-addressing-findings) |
| Select a convention or reconsider a shared recommendation | [`docs/conventions.md` § Selecting and evolving conventions](conventions.md#selecting-and-evolving-conventions) |
| Resolve a methodological question or propose a departure | [`docs/methodology.md` § Resolving methodological questions](methodology.md#resolving-methodological-questions) |
| Find shared decisions, their rationale and later changes | [`docs/decisions/README.md`](decisions/README.md) |
| Consult the existing, transitional contract mappings and example sources | [`docs/contract-traces.md`](contract-traces.md) |
