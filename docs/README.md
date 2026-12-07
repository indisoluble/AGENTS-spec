# Shared engineering documentation

This documentation describes the engineering system used to develop AGENTS-spec. It contains the knowledge necessary to understand, maintain and evolve that system, independently of the work performed within each engineering stage.

The shared documentation describes the intended engineering system. Existing artifacts do not necessarily realize every responsibility yet; stage documentation records consequential gaps and exceptions. Each stage maintains its own documentation for the engineering work it performs. The shared engine similarly maintains its own documentation for the reusable evaluation infrastructure.

## Engineering documentation

| Document | Purpose |
| --- | --- |
| [`docs/architecture.md`](architecture.md) | Structure of the engineering system, stage responsibilities, interfaces and dependencies. |
| [`docs/pipeline.md`](pipeline.md) | Engineering methodology, principles and their application throughout the pipeline. |
| [`docs/conventions.md`](conventions.md) | Mandatory and recommended shared engineering conventions, including documentation and decision records. |
| [`docs/traceability.md`](traceability.md) | Relationships between contract instructions and the objectives, requirements, constraints and design choices that justify them. |
| [`docs/changing-the-contract.md`](changing-the-contract.md) | Identifying affected knowledge, addressing the consequences of changes and investigating engineering findings. |
| [`docs/contract-traces.md`](contract-traces.md) | Traceability index for the contract and its underlying engineering decisions. |
| [`docs/decisions.md`](decisions.md) | System-wide architectural decisions and their rationale. |
