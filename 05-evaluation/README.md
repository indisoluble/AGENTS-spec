# 05 — Evaluation

An operating contract can describe a procedure precisely and still fail to elicit the intended behavior. A coding agent can also achieve the desired result even if the contract omits a required step.

Evaluation contributes to Automation in behavior-driven development (BDD) by running checks against an identified Candidate and assessing the evidence to guide development. The checks address two questions.

- **Does the Candidate satisfy the accepted product specification?** Acceptance derives expectations from that specification independently of the solution. It establishes how to check each requirement or applicable constraint before Design selects how to meet it.
- **Does the Candidate realize the selected solution correctly?** Conformance identifies additional properties introduced by Design. Where actual Acceptance coverage falls short, it establishes how to check them before Candidate realizes the affected part.

Acceptance and Conformance each own and independently verify their evaluation definitions and maintain their coverage. The definitions specify what to observe, under which conditions and how to judge it. [`docs/methodology.md` § Test-first iteration](../docs/methodology.md#test-first-iteration)

## Conduct and assess evaluations

Within your authorization, choose the Candidate version, conditions and checks that address the question or change at hand. Exercise applicable checks as early as feasible and frequently during development. For missing behavior, begin with the executable test wherever technically feasible. Confirm that any initial failure is due to the missing behavior.

This practice includes developing, verifying and maintaining the **integrated evaluator**. Evaluation owns the suite, its requirements and the policies for registering, selecting and ordering cases. To support focused work, make individual cases and subsets easy to run.

The evaluator binds the selected cases to the identified Candidate and uses the shared engine for execution and evidence capture. The engine and its verification remain independent of all numbered stages. [`engine/README.md`](../engine/README.md)

As the product, definitions or infrastructure change, verify that the suite exercises the intended Candidate and accounts for every required observation and judgment. Tests with simulated agent responses can expose a missing assertion or a reporting error. They cannot establish how an agent behaves with the contract.

## From results to conclusions

The evaluator applies automated assertions and reports individual and aggregate outcomes, errors and pending human review. Execution can succeed while an assertion fails. Even if all assertions pass, assessment remains incomplete until a qualified person applies any required qualitative criteria.

For example, an assertion might confirm that the agent sent a message. Did it clearly warn you before acting? You need the message and the sequence of events to judge that. If the situation requiring a warning never arose, even a completed review leaves that behavior unverified.

Record assessments against the predefined criteria. Limit your engineering conclusions to what the checks cover, the conditions exercised and the evidence available. Report what remains unverified. Repeated success alone establishes neither general reliability nor that the contract caused the behavior.

Keep assessments and evidence tied to the Candidate, evaluator and criteria used in each run. The evaluator must capture and retain evidence as specified, even though raw evidence and individual assessments are ordinarily temporary. Preserve the observations, circumstances, rationale and limitations needed to reconsider conclusions, including original evidence where indispensable.

Investigate findings. A missing observation might call for a change to a definition or to evidence capture. Communicate your conclusions, their basis and limits so the responsible owner can reassess the work independently. Product acceptance, changes to the specification or solution and release permission remain separate requester decisions. [`docs/methodology.md` § Investigating and addressing findings](../docs/methodology.md#investigating-and-addressing-findings)

## Current suite and guidance

You can run one registered case or the whole suite. The evaluator supplies the staged contract directly, leaving bridge loading and behavior without `AGENTS.md` untested. [`04-candidate/deliverables/pre_AGENTS.md`](../04-candidate/deliverables/pre_AGENTS.md) · [`05-evaluation/docs/framework-design.md` § Contract injection and fixture inputs](docs/framework-design.md#contract-injection-and-fixture-inputs)

Acceptance has no definitions yet. Conformance provisionally maintains nine behavioral cases derived substantially from Candidate clauses. Their original criteria, provenance and evidence limits still apply. Checking selected clauses against expectations drawn from those same clauses can miss shortcomings in the contract itself. [`02.1-acceptance/deliverables/coverage.md`](../02.1-acceptance/deliverables/coverage.md) · [`03.1-conformance/deliverables/coverage.md`](../03.1-conformance/deliverables/coverage.md)

- Run, review or maintain evaluations. [`05-evaluation/docs/README.md`](docs/README.md)
- Find cases, specifications and required reviews. [`05-evaluation/docs/running-and-reviewing.md` § Registered evaluations](docs/running-and-reviewing.md#registered-evaluations)
- Inspect the integrated evaluator and its tests. [`05-evaluation/deliverables/evaluation/`](deliverables/evaluation/)

## Evaluator requirements

E1–E40 govern the evaluator. Case definitions specify what the assertions and rubrics assess. Follow each identifier in [`05-evaluation/docs/evaluator-verification.md`](docs/evaluator-verification.md) to its requirement and verification routes. The **Checks** entries describe methods. A claim of successful live verification or human review requires corresponding run evidence.

| Canonical owner | IDs | Scope |
| --- | --- | --- |
| [`engine/README.md`](../engine/README.md) | E1, E2, E4, E7, E9, E10, E16, E17, E22–E24, E27–E31 | Smoke grading, reusable workspace, process and evidence guarantees and the functional sandbox. |
| [`03.1-conformance/deliverables/cases/scope-discipline.md` § E18](../03.1-conformance/deliverables/cases/scope-discipline.md#e18) | E18 | The scope fixture comparison is established. Only its placement with Conformance is provisional. |
| [`05-evaluation/deliverables/requirements/`](deliverables/requirements/) | E3, E5, E6, E8, E11–E15, E19–E21, E25, E26, E32–E40 | Integrated errors, selection, order, execution, evidence, outcomes and pending human review, including named-case execution and functional-check lifecycle. |
