# 03.1 — Conformance

Conformance considers the complete selected Design ([`03.0-design/README.md`](../03.0-design/README.md)) alongside the applicable requirements and constraints ([`02.0-formulation/deliverables/baseline.md`](../02.0-formulation/deliverables/baseline.md)). It establishes how to verify additional properties introduced by the solution wherever actual Acceptance coverage is insufficient. A mechanism can add such a property through its interaction with a directly realized requirement, even though direct realization alone adds none.

Conformance owns its scenarios, fixtures, assertions, qualitative criteria, executable definitions and coverage, including gaps and justified omissions. The source and purpose of an expectation determine its owner regardless of granularity or evaluation method. [`docs/architecture.md` § Evaluation definitions](../docs/architecture.md#evaluation-definitions)

The nine cases provisionally housed here still exercise Candidate clauses. Their original criteria and provenance remain in force. Independent derivation from Design and complementary coverage remain outstanding. [`03.1-conformance/deliverables/coverage.md`](deliverables/coverage.md)

The case specifications own fixture semantics, assertion meanings, qualitative criteria, evidence needed to assess them, and interpretation limits. The specialized scope comparison remains here with its fixture-specific exception. [`03.1-conformance/deliverables/cases/scope-discipline.md` § E18](deliverables/cases/scope-discipline.md#e18)

For Conformance practices and supporting guidance, start at [`03.1-conformance/docs/README.md`](docs/README.md).
