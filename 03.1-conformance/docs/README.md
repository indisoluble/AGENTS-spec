# Working in Conformance

## Complementary evaluation definitions

Identify what the selected Design adds to the applicable accepted requirements and constraints. Examine what each relevant mechanism prescribes and how it interacts with the rest of the solution. For a directly realized provision, consult its canonical source in Formulation. Direct realization alone calls for no complementary check. Refer gaps in requirements-derived coverage to Acceptance. [`03.0-design/README.md`](../../03.0-design/README.md) · [`02.0-formulation/deliverables/baseline.md`](../../02.0-formulation/deliverables/baseline.md)

Refer an unresolved or ambiguous Design choice to Design. If required product behavior remains unsettled, refer it to the responsible upstream owner and record the question in Discovery for a requester decision. [`01-discovery/deliverables/open-questions.md`](../../01-discovery/deliverables/open-questions.md)

For each additional property, determine what the applicable Acceptance definitions can establish together. Consider their purpose, semantics, preconditions, observations, assertions, qualitative criteria, scope and verification capabilities. Two checks can observe the same execution and establish different properties. A particular execution result cannot settle the coverage question. [`02.1-acceptance/deliverables/coverage.md`](../../02.1-acceptance/deliverables/coverage.md)

Conformance alone decides whether actual Acceptance coverage justifies omitting otherwise applicable complementary verification. For each such omission, record the property, the applicable Acceptance criteria and their versions, and why the coverage suffices. Revisit affected checks and omissions when the solution or Acceptance coverage changes.

Where Acceptance coverage of an additional property is partial or missing, derive expectations and criteria for the uncovered portion from Design and the applicable requirements and constraints. Establish them before Candidate realizes the affected part of the solution. Identify where qualified human judgment is needed. Follow [`docs/methodology.md` § Test-first iteration](../../docs/methodology.md#test-first-iteration) for the scope of automation and the timing of implementation and execution.

The coverage record identifies the provisional cases, their interpretation limits and remaining dependency exceptions. [`03.1-conformance/deliverables/coverage.md`](../deliverables/coverage.md)

More detailed local guidance for organizing and maintaining independently Design-derived definitions and the provisional cases remains for a Conformance review.
