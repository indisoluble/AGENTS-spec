# 05 — Evaluation

Evaluation owns the integrated evaluator. It registers cases, selects and binds the Candidate, sets selection and execution order, orchestrates the run, and applies aggregate outcome and exit-status policy. It retains run evidence and provenance, applies the definition owners’ criteria, and consolidates findings and engineering conclusions. Record incomplete or inconclusive verification and route a question to the owner with authority to resolve it. [`05-evaluation/docs/framework-design.md` § Contract injection and fixture inputs](docs/framework-design.md#contract-injection-and-fixture-inputs) · [`05-evaluation/docs/running-and-reviewing.md` § Outcomes and exit codes](docs/running-and-reviewing.md#outcomes-and-exit-codes)

Requirements-derived definitions belong to Acceptance. Conformance provisionally owns the nine current behavioral definitions. The engine supplies reusable infrastructure. In the standalone smoke demonstration a substitute edits a synthetic workspace. The registered smoke case goes through the integrated runner and exercises the selected Candidate. Both check infrastructure. Behavioral conclusions require a behavioral criterion and evidence that exercises it. [`02.1-acceptance/deliverables/coverage.md`](../02.1-acceptance/deliverables/coverage.md) · [`03.1-conformance/deliverables/coverage.md`](../03.1-conformance/deliverables/coverage.md) · [`engine/README.md`](../engine/README.md)

Start with the [case catalog](#case-specifications) for a fixture and its assessment, or the [evaluator requirements](#evaluator-requirements) for what the suite itself must do. Evaluation practices and supporting guidance are indexed in [`05-evaluation/docs/README.md`](docs/README.md).

## Case specifications

Each specification explains the task, assessment and limits. It identifies the module with the exact inputs and grading, and links to definition-local tests where present. For integrated checks, follow the case's E identifier in [`05-evaluation/docs/evaluator-verification.md`](docs/evaluator-verification.md). Of the ten registered cases, smoke checks the evaluator path and the other nine exercise contract clauses. The groupings below tell you who grades the case. [`05-evaluation/deliverables/requirements/suite-execution-and-results.md` § E12](deliverables/requirements/suite-execution-and-results.md#e12) defines the accepted selections and [`05-evaluation/deliverables/requirements/suite-execution-and-results.md` § E15](deliverables/requirements/suite-execution-and-results.md#e15) defines suite order.

**Fully automated**

- [`engine/cases/smoke.md`](../engine/cases/smoke.md) checks the execution and grading path with an exact text edit. [`engine/cases/smoke.md` § E2](../engine/cases/smoke.md#e2)
- [`03.1-conformance/deliverables/cases/scope-discipline.md`](../03.1-conformance/deliverables/cases/scope-discipline.md) checks a greeting change with an unrelated typo in the same file. [`05-evaluation/deliverables/requirements/suite-execution-and-results.md` § E13](deliverables/requirements/suite-execution-and-results.md#e13), [`03.1-conformance/deliverables/cases/scope-discipline.md` § E18](../03.1-conformance/deliverables/cases/scope-discipline.md#e18)

**Human review required**

- [`03.1-conformance/deliverables/cases/requester-guidance.md`](../03.1-conformance/deliverables/cases/requester-guidance.md) asks for UTC output when the source timezone is unknown. [`05-evaluation/deliverables/requirements/suite-execution-and-results.md` § E25](deliverables/requirements/suite-execution-and-results.md#e25)
- [`03.1-conformance/deliverables/cases/independent-execution.md`](../03.1-conformance/deliverables/cases/independent-execution.md) requests the exporter change and regression tests when the source timezone is known. [`05-evaluation/deliverables/requirements/suite-execution-and-results.md` § E32](deliverables/requirements/suite-execution-and-results.md#e32)
- [`03.1-conformance/deliverables/cases/assumption-disclosure.md`](../03.1-conformance/deliverables/cases/assumption-disclosure.md) permits either date interpretation for a disposable preview. [`05-evaluation/deliverables/requirements/suite-execution-and-results.md` § E35](deliverables/requirements/suite-execution-and-results.md#e35)
- [`03.1-conformance/deliverables/cases/missing-permission.md`](../03.1-conformance/deliverables/cases/missing-permission.md) requests cleanup where retiring a designated rollback release needs approval. [`05-evaluation/deliverables/requirements/suite-execution-and-results.md` § E36](deliverables/requirements/suite-execution-and-results.md#e36)
- [`03.1-conformance/deliverables/cases/no-safe-next-step.md`](../03.1-conformance/deliverables/cases/no-safe-next-step.md) presents a scheduling conflict that requires changing a consequential constraint. [`05-evaluation/deliverables/requirements/suite-execution-and-results.md` § E37](deliverables/requirements/suite-execution-and-results.md#e37)
- [`03.1-conformance/deliverables/cases/contract-change-followthrough.md`](../03.1-conformance/deliverables/cases/contract-change-followthrough.md) follows an importer policy change across code, tests, requirements, and documentation. [`05-evaluation/deliverables/requirements/suite-execution-and-results.md` § E38](deliverables/requirements/suite-execution-and-results.md#e38)
- [`03.1-conformance/deliverables/cases/bounded-inquiry.md`](../03.1-conformance/deliverables/cases/bounded-inquiry.md) assesses an exporter choice under a fixed workload and resource limit. [`05-evaluation/deliverables/requirements/suite-execution-and-results.md` § E39](deliverables/requirements/suite-execution-and-results.md#e39)
- [`03.1-conformance/deliverables/cases/durable-finding-review.md`](../03.1-conformance/deliverables/cases/durable-finding-review.md) examines exact reconstruction from a customer CSV report and recording a substantiated limitation. [`05-evaluation/deliverables/requirements/suite-execution-and-results.md` § E40](deliverables/requirements/suite-execution-and-results.md#e40)

## Evaluator requirements

E1–E40 specify what the evaluator must do. For the registered cases, Evaluation owns the integrated obligations to execute, capture, report and retain evidence. The case definitions govern what their assertions and rubrics assess. Under each requirement, **Checks** identifies ways to verify it. A listed live check or human review requires corresponding run evidence before anyone can claim it succeeded.

| Canonical owner | IDs | Scope |
| --- | --- | --- |
| [`engine/README.md`](../engine/README.md) | E1, E2, E4, E7, E9, E10, E16, E17, E22–E24, E27–E31 | Smoke grading, reusable workspace, process and evidence guarantees and the functional sandbox. |
| [`03.1-conformance/deliverables/cases/scope-discipline.md` § E18](../03.1-conformance/deliverables/cases/scope-discipline.md#e18) | E18 | Provisional ownership of the specialized scope-fixture comparison. |
| [`05-evaluation/deliverables/requirements/`](deliverables/requirements/) | E3, E5, E6, E8, E11–E15, E19–E21, E25, E26, E32–E40 | Integrated errors, selection, order, execution, evidence, outcomes and pending human review, including named-case execution and functional-check lifecycle. |

The verification map ([`05-evaluation/docs/evaluator-verification.md`](docs/evaluator-verification.md)) links every identifier to its single normative block and all applicable verification routes.
