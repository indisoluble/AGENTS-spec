# Working in Conformance

For the purpose and outputs of Conformance, see [`03.1-conformance/README.md`](../README.md). The techniques common to both definition owners are in [`docs/methodology.md` § Developing and maintaining evaluation definitions](../../docs/methodology.md#developing-and-maintaining-evaluation-definitions).

## Complementary evaluation definitions

For each additional Design property, Conformance decides whether the applicable Acceptance definitions already establish it. To justify an omission or identify what still needs checking, see [`03.1-conformance/docs/maintaining-conformance.md` § Determine what Acceptance covers](maintaining-conformance.md#determine-what-acceptance-covers).

- Distinguish a binding choice or interaction from direct realization, an illustration or an open question. [`03.1-conformance/docs/maintaining-conformance.md` § Identify what Design adds](maintaining-conformance.md#identify-what-design-adds)
- Choose how to check a prescription and challenge the definition with alternative realizations. [`03.1-conformance/docs/maintaining-conformance.md` § Check a mechanism and its interactions](maintaining-conformance.md#check-a-mechanism-and-its-interactions)
- Reassess checks and omissions after a change, including replacement of a mechanism. [`03.1-conformance/docs/maintaining-conformance.md` § Follow changes through checks and omissions](maintaining-conformance.md#follow-changes-through-checks-and-omissions)
- Investigate an unexpected result and take it to the responsible owner. [`03.1-conformance/docs/maintaining-conformance.md` § Investigate a discrepancy](maintaining-conformance.md#investigate-a-discrepancy)

Find the selected solution through [`03.0-design/README.md` § Documentation](../../03.0-design/README.md#documentation). Check its basis in [`02.0-formulation/deliverables/baseline.md`](../../02.0-formulation/deliverables/baseline.md) and the available verification in [`02.1-acceptance/deliverables/coverage.md`](../../02.1-acceptance/deliverables/coverage.md).

## Working with the provisional cases

Start with [`03.1-conformance/deliverables/coverage.md`](../deliverables/coverage.md). The case specifications own fixture semantics, assertion meanings, qualitative criteria, evidence needs and interpretation limits. The linked modules own the exact prompts, fixtures, graders and human rubrics. Preserve the original criteria and their basis even where a current prescription appears to support the same judgment. [`03.1-conformance/deliverables/coverage.md` § Establishing complementary coverage](../deliverables/coverage.md#establishing-complementary-coverage)

- Check which judgments remain unsettled. [`03.1-conformance/deliverables/coverage.md` § Criteria awaiting a decision](../deliverables/coverage.md#criteria-awaiting-a-decision)
- Distinguish a citation giving historical provenance from a clause needed to decide a verdict. Some rubrics also rely on Evaluation's evidence layout and review procedures. For the limits and closure conditions of these exceptions, see [`03.1-conformance/deliverables/coverage.md` § Remaining dependency exceptions](../deliverables/coverage.md#remaining-dependency-exceptions). They permit no new dependencies.
- The local test of the durable-finding rubric's links also depends on specific retained evidence paths. Its disposition remains open. [`03.1-conformance/deliverables/conformance/tests/test_findings.py`](../deliverables/conformance/tests/test_findings.py)
- [E18](../deliverables/cases/scope-discipline.md#e18) is an established evaluator requirement. Its placement here is provisional because the comparison exempts only the fixture's first-line greeting value. Its reference to integrated verification remains under review.
