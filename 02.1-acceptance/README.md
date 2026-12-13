# 02.1 — Acceptance

In behavior-driven development (BDD), Automation turns agreed examples into tests that guide development and reveal what the system actually does. [`docs/methodology.md` § Automation (02.1, 03.0, 03.1, 04 and 05)](../docs/methodology.md#automation-021-030-031-04-and-05)

An operating contract can faithfully realize a design and still fail to elicit the intended behavior from a coding agent. In AGENTS-spec, Acceptance's role in Automation is to define how to evaluate the product against its accepted specification, independently of the selected solution.

## From the specification to an evaluation definition

The requester alone decides what to accept in the product specification. Formulation maintains the requirements, constraints and examples covered by those decisions. [`02.0-formulation/README.md` § Formulation outputs](../02.0-formulation/README.md#formulation-outputs)

Acceptance derives evaluation definitions from the accepted specification as a whole. For each requirement or applicable constraint, it determines what should be observable if that provision is satisfied, even when no example illustrates it. This *expectation* preserves the provision's normative strength, conditions and exceptions.

Each example in the accepted specification establishes how a requirement applies in particular circumstances and becomes a test in BDD Automation. If the example illustrates one of several permitted responses, the test must allow the others too.

Acceptance can develop additional scenarios wherever the specification distinguishes permitted outcomes from violations. If that distinction is unclear, revisit the specification with Formulation. Take unsettled questions about product intent to Discovery and the requester, leaving the affected judgments open.

An **evaluation definition** ties the expectation to its basis in the specification. It identifies what to observe under which conditions, sets criteria for judging the observations and explains what the assessment can establish. A behavioral test may need a scenario and fixtures to establish the relevant conditions. For an exact property required of the contract, direct inspection may suffice.

## Guiding development and evaluation

Acceptance establishes the expectation and applicable criteria for each requirement or constraint before Design selects how to satisfy it. The criteria make clear what would count as satisfaction even before a check can run. Changing the mechanism or the wording of the contract alone leaves the expectation intact. [`docs/methodology.md` § Test-first iteration](../docs/methodology.md#test-first-iteration)

Acceptance develops each definition and verifies that it distinguishes permitted outcomes from violations under the specified conditions. It implements executable checks and automated assertions as soon as technically feasible, drawing on the shared engine where needed. Where assessment requires human judgment, qualitative criteria specify what a qualified reviewer should look for.

**Coverage** describes which behaviors and properties in the accepted specification the available definitions can assess and under what conditions. Acceptance maintains the definitions and their coverage as the specification evolves, making partial coverage, gaps and limitations explicit.

Checks derived from a design can overlook a requirement the design itself missed. Acceptance therefore pursues coverage of every accepted requirement and applicable constraint as far as reasonably and technically feasible, regardless of checks elsewhere. [`docs/architecture.md` § Evaluation definitions](../docs/architecture.md#evaluation-definitions)

A check for the usual case can pass while leaving an exception uncovered. Even when a test covers the exception, the conclusions a run supports depend on what was observed. If the exception never arose, the agent's response to it remains unverified.

## Documentation

The supporting guidance on developing, verifying and maintaining evaluation definitions and coverage remains in draft. [`02.1-acceptance/docs/README.md`](docs/README.md)

Until the deliverables review, consult [`02.1-acceptance/deliverables/coverage.md`](deliverables/coverage.md) for existing coverage and gaps.
