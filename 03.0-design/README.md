# 03.0 — Design

An operating contract can state an outcome precisely without giving a coding agent enough guidance to achieve it consistently. Design determines how the contract will meet the accepted requirements within the applicable constraints. Sometimes a direct instruction suffices. Sometimes the agent needs a *mechanism*, such as a procedure for choosing what to do when several duties apply at once.

Design contributes to Automation in behavior-driven development (BDD). Acceptance establishes expectations and criteria for the provision at hand before Design selects how to address it. Design works from the accepted specification, independently of the evaluation definitions. A check derived from a requirement can expose a shortcoming even when the contract faithfully realizes the selected solution. [`docs/methodology.md` § Test-first iteration](../docs/methodology.md#test-first-iteration)

## Developing and specifying the solution

Start with the requirements, constraints and examples that Formulation maintains as accepted, together with the applicable Design decisions. Discovery's objectives and rationale can help explain why a distinction matters. If the required outcome is unclear, pursue clarification upstream rather than settling it through a choice of mechanism. [`02.0-formulation/README.md` § Formulation outputs](../02.0-formulation/README.md#formulation-outputs) · [`01-discovery/README.md` § Discovery outputs](../01-discovery/README.md#discovery-outputs)

Consider whether the provision can be realized directly or an existing mechanism already meets the need. Where a solution choice needs investigation, compare credible alternatives in concrete situations. A mechanism that works in isolation can interfere with another instruction. Examine the combined effect and revisit the affected choices as evidence or requirements change.

The requester decides which solution to adopt. Explain what it requires and why, including where it relies directly on Formulation. A requirement can remain in force through several changes of mechanism.

## Design outputs

Design owns the **complete specification of the selected solution**. Contributors develop it incrementally. It must contain or reference enough knowledge to realize the solution faithfully and assess that fidelity without leaving consequential solution choices to whoever writes the instructions. This requires neither a single document nor a finished design up front. [`docs/architecture.md` § Design and realization](../docs/architecture.md#design-and-realization)

The specification connects provisions to the mechanisms, decisions and rationale that address them. It distinguishes binding choices from illustrations and details left to realization. An accepted choice binds within its scope, at its stated strength and subject to its conditions and exceptions, until an authorized decision changes it. Selection does not make a mechanism an enduring product requirement or show that it has been implemented, realized correctly or proven effective.

Some prescriptions inherited from the earlier contract lack an independent trace to accepted requirements. They remain established Design choices. The gaps limit what can be claimed about their origins and about coverage of the specification.

Design is an engineering specification. The delivered `AGENTS.md` must itself contain the complete reusable operating contract, subject to the tool's actual instruction hierarchy and permissions. Design explanations add no operating duties.

## Documentation

For practical guidance, engineering decisions and the product records awaiting migration, see [`03.0-design/docs/README.md`](docs/README.md).

| Current deliverables | What they explain |
| --- | --- |
| [`03.0-design/deliverables/contract-design.md` § Three interacting layers](deliverables/contract-design.md#three-interacting-layers) | How the work cycle, progression guards and triggered rules compose. The document also defines the contract's boundaries and vocabulary. |
| [`03.0-design/deliverables/contract-design.md` § Crosscutting Concepts](deliverables/contract-design.md#crosscutting-concepts) | Where to find the prescriptions and rationale for planning and learning, inquiry, requester decisions and reporting, engineering and validation, and knowledge and documentation. |
| [`03.0-design/deliverables/mechanisms/work-cycle.md` § How the design works in a task](deliverables/mechanisms/work-cycle.md#how-the-design-works-in-a-task) | A worked example of the mechanisms in combination. |
| [`03.0-design/deliverables/methods-and-references.md`](deliverables/methods-and-references.md) | Method selection, assigned sources, exclusions and limits on consultation. |
| [`03.0-design/deliverables/delivery-and-portability.md`](deliverables/delivery-and-portability.md) | Guide roles, bridge behavior, loading headroom and wording trade-offs. |
