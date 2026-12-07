# Working in Conformance

## Complementary evaluation definitions

Derive complementary expectations from the selected Design and applicable accepted requirements and constraints where Acceptance coverage is insufficient for the selected Design. Evaluate the selected Design, including its applicable prescriptions; where it relies on a requirement or constraint for direct realization, use that canonical source directly. Refer an unresolved or ambiguous Design choice to Design. If required product behavior remains unsettled, refer it to the responsible upstream owner and record the question in Discovery for a requester decision. [`03.0-design/README.md`](../../03.0-design/README.md) · [`02.0-formulation/deliverables/baseline.md`](../../02.0-formulation/deliverables/baseline.md) · [`01-discovery/deliverables/open-questions.md`](../../01-discovery/deliverables/open-questions.md)

Write the expectation before Candidate realizes the applicable Design. Exercise executable checks as early as feasible and identify criteria that require subsequent qualified assessment. A mechanism change can require new or revised checks.

Conformance alone identifies and removes redundant verification. Compare the purpose, semantics, preconditions, observations, assertions, scope and verification capabilities of the applicable Acceptance definitions. Two checks can observe the same execution and establish different properties. Redundancy depends on what each definition can establish across its scope. A particular execution result cannot settle the decision. For each omission, record the mechanism property, the applicable Acceptance criterion and version, and why it suffices. Reconsider that decision when the corresponding Acceptance coverage changes. Acceptance remains responsible for feasible requirements coverage independently. [`02.1-acceptance/deliverables/coverage.md`](../../02.1-acceptance/deliverables/coverage.md)

The coverage record identifies the provisional cases, their interpretation limits and remaining dependency exceptions. [`03.1-conformance/deliverables/coverage.md`](../deliverables/coverage.md)

More detailed local guidance for organizing and maintaining independently Design-derived definitions and the provisional cases remains for a Conformance review.
