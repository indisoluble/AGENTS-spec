# 03.1 — Conformance

Suppose a coding agent must report which revision it checked. It could save the revision when the check starts or recover it later from a history of runs. Either approach could produce a correct report. If Design selects the first approach, checking the report alone cannot tell us whether the operating contract instructs the agent to use it.

In behavior-driven development (BDD), Conformance contributes to Automation by establishing how to check that the contract faithfully realizes the selected Design. Acceptance independently defines how to check satisfaction of the product specification. Even a faithful realization can fail to elicit the desired behavior. To assess effectiveness, we need evidence of how agents act under the relevant conditions. [`docs/architecture.md` § Evaluation definitions](../docs/architecture.md#evaluation-definitions)

## What needs complementary verification?

Consider the complete selected solution alongside the applicable accepted requirements and constraints. Some inherited prescriptions remain binding even though their independent trace to requirements is incomplete. [`03.0-design/README.md` § Design outputs](../03.0-design/README.md#design-outputs) · [`02.0-formulation/README.md` § Formulation outputs](../02.0-formulation/README.md#formulation-outputs)

A mechanism can introduce additional properties through its own prescriptions, its integration or its interactions with other provisions. Direct realization alone adds none. Gaps in verifying a requirement itself belong with Acceptance.

The source and purpose of an expectation determine its owner, regardless of granularity or evaluation method. Both stages could examine the same report, one for correct attribution and the other for a particular form of attribution that Design prescribes.

Conformance uses two related practices. You can begin with either or exercise them together.

- **Develop evaluation definitions.** Derive expectations from binding Design choices within their scope, leaving room for permitted realizations. Verify that the checks distinguish those realizations from violations.
- **Maintain evaluation definitions and coverage.** Establish what the available Acceptance definitions can assess together. Conformance alone determines whether they suffice for an additional property and justifies each omission of complementary verification. Cover the remaining distinctions and revisit both checks and omissions as their foundations change.

Before Candidate realizes the affected part of the solution, identify its additional properties and establish expectations and applicable criteria wherever actual Acceptance coverage falls short. Work independently of Candidate wording. [`docs/methodology.md` § Test-first iteration](../docs/methodology.md#test-first-iteration)

## What Conformance establishes

Conformance owns and verifies its definitions, including any scenarios, fixtures, assertions, qualitative criteria and executable checks. This responsibility holds even when checks use facilities from the shared engine.

Coverage explains which additional properties can be assessed, under what conditions, with what limitations and where gaps remain. A justified omission explains why existing verification suffices. Coverage alone cannot establish that a particular contract conforms. Evaluation applies the criteria to evidence for that contract.

A finding can expose a defective check, an unclear Design prescription or a question about the required outcome. Take the relevant observations and their limits to the responsible owner. A change of mechanism can retire an expectation even while the requirement remains in force.

## Documentation and current deliverables

For practical guidance and the limits on maintaining existing cases, see [`03.1-conformance/docs/README.md`](docs/README.md).

Conformance provisionally owns nine behavioral cases derived substantially from Candidate clauses. Their original criteria, provenance and evidence limits remain in force. Independent derivation from Design, complementary coverage and permanent ownership remain open. [`03.1-conformance/deliverables/coverage.md`](deliverables/coverage.md)
