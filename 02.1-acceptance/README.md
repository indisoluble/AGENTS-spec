# 02.1 — Acceptance

In behavior-driven development (BDD), Automation turns agreed examples into tests that guide development and reveal what the system actually does. [`docs/methodology.md` § Automation (02.1, 03.0, 03.1, 04 and 05)](../docs/methodology.md#automation-021-030-031-04-and-05)

An operating contract can faithfully realize a design and still fail to elicit the intended behavior from a coding agent. In AGENTS-spec, Acceptance's role in Automation is to define how to evaluate the product against its accepted specification, independently of the selected solution.

## From the specification to an evaluation definition

The requester alone decides what to accept in the product specification. Formulation maintains the requirements, constraints and examples covered by those decisions. [`02.0-formulation/README.md` § Formulation outputs](../02.0-formulation/README.md#formulation-outputs)

Each example specifies how a requirement applies in particular circumstances. To turn it into a test, Acceptance determines what should be observable if the requirement is met. This *expectation* preserves the strength, conditions and exceptions of the requirement and any applicable constraints. If the example illustrates one of several permitted responses, the test must allow the others too.

A requirement can apply beyond the situations its examples describe. Acceptance can develop additional scenarios wherever the specification distinguishes permitted outcomes from violations. If that distinction is unclear, revisit the specification with Formulation. Take unsettled questions about product intent to Discovery and the requester, leaving the affected judgments open.

An **evaluation definition** ties the expectation to its basis in the specification. It identifies what to observe under which conditions, sets criteria for judging the observations and explains what the assessment can establish. A behavioral test may need a scenario and fixtures to establish the relevant conditions. For an exact property required of the contract, direct inspection may suffice.

## Guiding development and evaluation

Acceptance establishes the expectation and criteria for each requirement or constraint before Design selects how to satisfy it. Design can then compare alternative solutions against the same criteria. Changing the mechanism or the wording of the contract alone leaves the expectation intact. [`docs/methodology.md` § Test-first iteration](../docs/methodology.md#test-first-iteration)

The criteria can guide implementation even before a check can run. Acceptance develops and verifies the definitions, drawing on the shared engine where needed. It implements executable checks and automated assertions as soon as technically feasible. Where assessment requires human judgment, qualitative criteria specify what a reviewer should look for.

A check can pass for the usual case while leaving an exception unexamined. **Coverage** describes which parts of the specification the available definitions can assess and under what conditions. Acceptance maintains the definitions and their coverage as the specification evolves, making partial coverage and gaps explicit.

Checks derived from a design can overlook a requirement the design itself missed. Acceptance therefore pursues coverage of every accepted requirement and applicable constraint as far as reasonably and technically feasible, regardless of checks elsewhere.

Each stage judges whether Acceptance's outputs suffice for its work. Conformance uses actual Acceptance coverage to identify what else to check against the selected Design. It alone decides whether that coverage makes a further check unnecessary and must justify each omission for the property concerned. [`docs/architecture.md` § Evaluation definitions](../docs/architecture.md#evaluation-definitions)

Where coverage falls short, Conformance establishes complementary criteria before Candidate realizes that part of the solution. Candidate uses both sets of criteria to guide implementation. Running the applicable checks frequently during development provides feedback and helps detect regressions.

Evaluation integrates the definitions, runs the checks against an identified Candidate using the shared engine and retains the evidence. It assesses that evidence against the criteria, reports findings and limits its conclusions to what the evidence supports. For instance, a test may cover an exception, yet a run in which the exception never arose leaves the agent's response to it unverified.

## Documentation

The supporting guidance on developing, verifying and maintaining evaluation definitions and coverage remains in draft. [`02.1-acceptance/docs/README.md`](docs/README.md)

Until the deliverables review, consult [`02.1-acceptance/deliverables/coverage.md`](deliverables/coverage.md) for existing coverage and gaps.
