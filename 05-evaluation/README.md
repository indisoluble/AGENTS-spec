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

Suppose the accepted specification requires advance warning but the contract leaves the timing open. If you derive the expectation from the contract alone, the check could accept a late warning and miss the omission in the contract.

Record assessments against the predefined criteria. Limit your engineering conclusions to what the checks cover, the conditions exercised and the evidence available. Report what remains unverified. Repeated success alone establishes neither general reliability nor that the contract caused the behavior.

Keep assessments and evidence tied to the Candidate, evaluator and criteria used in each run. The evaluator must capture and retain evidence as specified, even though raw evidence and individual assessments are ordinarily temporary. Preserve the observations, circumstances, rationale and limitations needed to reconsider conclusions, including original evidence where indispensable.

Investigate findings. A missing observation might call for a change to a definition or to evidence capture. Communicate your conclusions, their basis and limits so the responsible owner can reassess the work independently. Product acceptance, changes to the specification or solution and release permission remain separate requester decisions. [`docs/methodology.md` § Investigating and addressing findings](../docs/methodology.md#investigating-and-addressing-findings)

## Current suite and guidance

You can run one registered case or the whole suite. The evaluator supplies the staged contract directly, leaving bridge loading and behavior without `AGENTS.md` untested. [`04-candidate/deliverables/pre_AGENTS.md`](../04-candidate/deliverables/pre_AGENTS.md) · [`05-evaluation/docs/framework-design.md` § Contract injection and fixture inputs](docs/framework-design.md#contract-injection-and-fixture-inputs)

- Run, review or maintain evaluations. [`05-evaluation/docs/README.md`](docs/README.md)
- Find cases, specifications and required reviews. [`05-evaluation/docs/running-and-reviewing.md` § Registered evaluations](docs/running-and-reviewing.md#registered-evaluations)
- Check coverage, gaps and limitations. [`02.1-acceptance/deliverables/coverage.md`](../02.1-acceptance/deliverables/coverage.md) · [`03.1-conformance/deliverables/coverage.md`](../03.1-conformance/deliverables/coverage.md)
- Inspect the integrated evaluator and its tests. [`05-evaluation/deliverables/evaluation/`](deliverables/evaluation/)

## Evaluator requirements

E1–E40 govern the evaluator. Case definitions specify what the assertions and rubrics assess. Follow an identifier below to its requirement. Use the **Checks** entries as starting points and inspect what the tests actually exercise. A claim of successful live verification or human review requires corresponding run evidence. [`05-evaluation/docs/maintaining-evaluator.md` § Verify the current evaluator](docs/maintaining-evaluator.md#verify-the-current-evaluator)

| Canonical owner | IDs | Scope |
| --- | --- | --- |
| [`engine/README.md`](../engine/README.md) | [E1](../engine/requirements/workspace-and-observation.md#e1), [E2](../engine/cases/smoke.md#e2), [E4](../engine/requirements/agent-execution.md#e4), [E7](../engine/requirements/agent-execution.md#e7), [E9](../engine/requirements/evidence-and-capture.md#e9), [E10](../engine/requirements/agent-execution.md#e10), [E16](../engine/requirements/workspace-and-observation.md#e16), [E17](../engine/requirements/workspace-and-observation.md#e17), [E22](../engine/requirements/workspace-and-observation.md#e22), [E23](../engine/requirements/evidence-and-capture.md#e23), [E24](../engine/requirements/evidence-and-capture.md#e24), [E27](../engine/requirements/evidence-and-capture.md#e27), [E28](../engine/requirements/functional-checks.md#e28), [E29](../engine/requirements/functional-checks.md#e29), [E30](../engine/requirements/functional-checks.md#e30), [E31](../engine/requirements/functional-checks.md#e31) | Smoke grading, reusable workspace, process and evidence guarantees and the functional sandbox. |
| [`03.1-conformance/deliverables/cases/scope-discipline.md`](../03.1-conformance/deliverables/cases/scope-discipline.md) | [E18](../03.1-conformance/deliverables/cases/scope-discipline.md#e18) | The scope fixture comparison is established. Only its placement with Conformance is provisional. [DEC-013 — Ownership of integrated evaluator requirements](../docs/decisions/DEC-013-ownership-of-integrated-evaluator-requirements.md#dec-013--ownership-of-integrated-evaluator-requirements) |
| [`05-evaluation/deliverables/requirements/`](deliverables/requirements/) | [E3](deliverables/requirements/agent-execution.md#e3), [E5](deliverables/requirements/workspace-and-observation.md#e5), [E6](deliverables/requirements/agent-execution.md#e6), [E8](deliverables/requirements/evidence-and-capture.md#e8), [E11](deliverables/requirements/suite-execution-and-results.md#e11), [E12](deliverables/requirements/suite-execution-and-results.md#e12), [E13](deliverables/requirements/suite-execution-and-results.md#e13), [E14](deliverables/requirements/suite-execution-and-results.md#e14), [E15](deliverables/requirements/suite-execution-and-results.md#e15), [E19](deliverables/requirements/workspace-and-observation.md#e19), [E20](deliverables/requirements/workspace-and-observation.md#e20), [E21](deliverables/requirements/evidence-and-capture.md#e21), [E25](deliverables/requirements/suite-execution-and-results.md#e25), [E26](deliverables/requirements/suite-execution-and-results.md#e26), [E32](deliverables/requirements/suite-execution-and-results.md#e32), [E33](deliverables/requirements/suite-execution-and-results.md#e33), [E34](deliverables/requirements/evidence-and-capture.md#e34), [E35](deliverables/requirements/suite-execution-and-results.md#e35), [E36](deliverables/requirements/suite-execution-and-results.md#e36), [E37](deliverables/requirements/suite-execution-and-results.md#e37), [E38](deliverables/requirements/suite-execution-and-results.md#e38), [E39](deliverables/requirements/suite-execution-and-results.md#e39), [E40](deliverables/requirements/suite-execution-and-results.md#e40) | Integrated errors, selection, order, execution, evidence, outcomes and pending human review, including named-case execution and functional-check lifecycle. |
