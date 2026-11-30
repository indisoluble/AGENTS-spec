# Shared engineering documentation

The project overview introduces `AGENTS.md` and the pipeline that develops it. [`README.md`](../README.md)

This collection explains the engineering concepts and practices shared across the stages. It gives you context for reading about an individual stage and a place to look up cross-stage guidance directly.

## Foundations

Stage dependencies describe what engineering work can rely on. For reading, choose an entry point based on what you want to understand.

| What it explains | Where to read |
| --- | --- |
| How the stages, shared engine, and consumer package fit together, including each stage's inputs, outputs, and responsibilities. | [`docs/architecture.md`](architecture.md) · [`docs/architecture.md` § Stage interfaces](architecture.md#stage-interfaces) |
| How behavior-driven development builds shared expectations from concrete examples and guides iteration with checks. | [`docs/pipeline.md`](pipeline.md) |
| Who can make development decisions, how records get their authority, and what governs an agent when the contract is in use. | [`docs/authority.md`](authority.md) |
| How to follow a requirement through design, instructions, and evaluation, and what the available evidence can establish. | [`docs/traceability.md`](traceability.md) |

## Cross-stage changes

- Start a contract change by identifying who maintains the affected knowledge and which decision governs it. [`docs/changing-the-contract.md` § Find the owner and the decision](changing-the-contract.md#find-the-owner-and-the-decision)
- Investigate an evaluation result and find who can address it. [`docs/changing-the-contract.md` § Route a finding](changing-the-contract.md#route-a-finding)
- Investigate an installation or instruction-loading issue. [`docs/changing-the-contract.md` § Route a delivery or loading issue](changing-the-contract.md#route-a-delivery-or-loading-issue)

## Shared references and procedures

| What do you need to know or do? | Where to start |
| --- | --- |
| Look up a Candidate clause or the mechanism behind a proposed example. | [`docs/contract-traces.md`](contract-traces.md) |
| Review the adoption and practical guides. | [`04-candidate/docs/maintaining-candidate.md` § Reviewing consumer documentation](../04-candidate/docs/maintaining-candidate.md#reviewing-consumer-documentation) |
| Find the owner for a specification, its rationale, or a decision record. | [`docs/documentation.md`](documentation.md) |
| Decide what to write, which concerns matter, and whether it needs a separate file. | [`docs/writing-documentation.md`](writing-documentation.md) |
| Find documentation affected by a change or verify that a reader can use it. | [`docs/maintaining-documentation.md`](maintaining-documentation.md) |
| Find the rationale, status, or successor of an architectural decision. | [`docs/decisions.md` § Architecture decisions](decisions.md#architecture-decisions) · [`03.0-design/docs/decisions.md` § Architecture decisions](../03.0-design/docs/decisions.md#architecture-decisions) · [`engine/docs/framework-design.md` § Architecture decisions](../engine/docs/framework-design.md#architecture-decisions) · [`05-evaluation/docs/framework-design.md` § Architecture decisions](../05-evaluation/docs/framework-design.md#architecture-decisions) |
