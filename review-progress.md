# Engineering review progress

Temporary coordination record for handovers between review conversations. Remove it when the review is complete.

The accepted starting baseline for the established knowledge clarification in `indisoluble/AGENTS-spec` on `clarify` is `607e3f23eff42f094853f73b288d1b153a691d05`.

## Review strategy

1. **First pass.** Establish each stage's engineering practices, responsibilities, documentation and conventions. Review stage READMEs and supporting documentation, with consequential changes to shared documentation where necessary. Limit stage deliverable edits to individually authorized corrections or necessary reference maintenance.
2. **Second pass.** Once the engineering documentation is established, review and reconcile the stage deliverables against the agreed practices and conventions.

## Review position

- Shared documentation and Discovery documentation at the starting baseline are reviewed and accepted.
- The Formulation README at that baseline passed independent review. The first-pass review of Formulation's supporting documentation is underway. [`02.0-formulation/README.md`](02.0-formulation/README.md)
- Specification-level acceptance is agreed, implemented and reviewed. [Specification-level acceptance decision](docs/decisions.md#specification-level-acceptance)
- Progressive refinement at the starting baseline passed independent review. [Progressive refinement decision](docs/decisions.md#progressive-refinement-of-engineering-knowledge)
- Following independent assessment of the relationship between maintained knowledge and its established status, the requester accepted the shared clarification and removal of the obligation to preserve every reviewed specification version. This implementation awaits independent review. [Reliance on established engineering knowledge](docs/decisions.md#reliance-on-established-engineering-knowledge)
- Subsequent stages still await substantive review following the limited cross-stage reconciliation for specification-level acceptance.

## Formulation documentation

### Supporting-documentation review

The four agreed practices are to formulate requirements and constraints, explore concrete examples, review and confirm the specification, and maintain the specification.

The agreed notation preferences are [EARS](docs/conventions.md#requirements-notation) where suitable for requirements, precise natural language or another suitable representation where appropriate, and Given/When/Then for concrete examples.

- **Traceability.** Requirements link directly to the Discovery rules from which they derive. Rules link to the objectives they serve. Avoid repeating objective links already established through rules. Preserve direct relationships to other actual foundations. Apply [progressive refinement](docs/methodology.md#progressive-refinement) when foundations prove insufficient.
- **Discoverability.** Use stable identifiers, hyperlinks and ordinary repository search. Add navigation aids only for a demonstrated practical need.
- **Discovery rules.** No separate taxonomy or predefined scope is needed. Consider shortening “proposed behavioral rules” to “proposed rules” only if actual work reveals that the term is too restrictive.
- **Acceptance provenance.** Formulation maintains the accepted product specification. No separate process for managing acceptance or retaining every reviewed version is required. Maintain actual upstream relationships and preserve significant decisions and consequential provenance under shared guidance. [Canonical knowledge ownership](docs/methodology.md#canonical-knowledge-ownership) · [Decision records](docs/conventions.md#decision-records)

### Next Formulation discussions

1. Deliverable organization and identification for requirements, constraints and specification examples.
2. Disposition of existing records and migration conventions, including the [current example coverage matrix](02.0-formulation/deliverables/example-coverage.md).
3. Supporting-documentation organization.

When implementing the agreed practices, align the [Formulation guidance](02.0-formulation/docs/maintaining-formulation.md) with the shared clarification and remove blanket requirements for acceptance sources and approval references. Remove redundant prospective instructions from the [historical acceptance record](02.0-formulation/docs/acceptance-record.md). Preserve its consequential historical content pending the second-pass deliverable review.

### README follow-up

Update the Formulation README's Documentation section to reflect the intended deliverable organization once it has been agreed. [`02.0-formulation/README.md` § Documentation](02.0-formulation/README.md#documentation)

## Subsequent documentation reviews

Each review will determine whether any changes are warranted.

- **Acceptance.** Independent requirements-derived evaluation practices and coverage. [Acceptance guidance](02.1-acceptance/docs/README.md)
- **Design.** Complete solution specification, requirements traceability and the intended role of the 28 non-normative illustrations. Reconsider the [instruction to consult requirement acceptance sources](03.0-design/docs/maintaining-design.md#start-from-the-outcome). [Design and realization](docs/architecture.md#design-and-realization) · [Design illustrations](03.0-design/docs/design-illustrations.md)
- **Conformance.** Complementary evaluation practices and justification of omissions. [Complementary evaluation definitions](03.1-conformance/docs/README.md#complementary-evaluation-definitions)
- **Candidate.** Consumer-package boundary and realization responsibilities. [Candidate stage and consumer package](docs/architecture.md#candidate-stage-and-consumer-package) · [Candidate README](04-candidate/README.md)
- **Evaluation.** Evaluation provenance, ownership and maintenance practices. Identify and remove unnecessary statements about the current status of Discovery's example inventory. [Maintaining evaluations](05-evaluation/docs/maintaining-evaluations.md#establish-the-expectation) · [Evaluation model](05-evaluation/docs/evaluation-model.md#from-a-clause-to-a-coverage-claim)
- **Shared engine.** Determine its place in the review and the appropriate scope. [Shared evaluation engine](docs/architecture.md#shared-evaluation-engine)

## Second-pass references

- **Discovery deliverables.** Organization and identifier migration, example consolidation and preservation of consequential historical provenance. [Discovery migration record](01-discovery/docs/deliverable-conventions.md#current-records-and-deferred-migration) · [Historical example sources](docs/contract-traces.md#sources-for-the-proposed-examples)
- **Discovery objectives.** Existing priorities and the limits of their recorded rationale. [Established objectives](01-discovery/deliverables/objectives-and-rationale.md#established-objectives)
- **Historically qualified examples.** [EX-AC-005](01-discovery/deliverables/proposed-examples/authorization-and-communication.md#ex-ac-005--disclose-a-material-assumption-at-the-applicable-reporting-occasion) · [EX-AC-007](01-discovery/deliverables/proposed-examples/authorization-and-communication.md#ex-ac-007--normally-ask-about-other-unsettled-material-choices) · [EX-AC-010](01-discovery/deliverables/proposed-examples/authorization-and-communication.md#ex-ac-010--frame-substantial-work-without-creating-an-approval-gate) · [EX-VL-004](01-discovery/deliverables/proposed-examples/validation-and-learning.md#ex-vl-004--failure-is-not-permission-to-lower-the-bar) · [Source qualifications](docs/contract-traces.md#sources-for-the-proposed-examples)
- **Formulation deliverables.** Specification and example reconciliation. [Product baseline](02.0-formulation/deliverables/baseline.md) · [Example coverage matrix](02.0-formulation/deliverables/example-coverage.md)
- **Requirements review.** Two requester conclusions of November 22, 2026, awaiting requirements review. [Requester conclusions](01-discovery/deliverables/open-questions.md#requester-conclusions-awaiting-requirements-review)
- **Acceptance and Design.** Existing independent Acceptance coverage gaps and incomplete legacy Design traceability. [Acceptance coverage](02.1-acceptance/deliverables/coverage.md) · [Complete solution specification decision](docs/decisions.md#complete-solution-specification-and-evaluation-independence)
- **Evaluation definitions.** Provisional evaluation derivation and provenance. [Provisional clause-based coverage](03.1-conformance/deliverables/coverage.md) · [Evaluation model](05-evaluation/docs/evaluation-model.md#from-a-clause-to-a-coverage-claim)
- **Transitional contract indexes.** Redistribution and eventual retirement. [Indexes decision](docs/decisions.md#engineering-relationships-and-transitional-indexes) · [Contract traceability indexes](docs/contract-traces.md)
- **Editorial reconciliation.** Remaining historical express-acceptance terminology and redundant example-status statements. [Acceptance coverage](02.1-acceptance/deliverables/coverage.md) · [Discovery example catalog](01-discovery/deliverables/example-coverage.md#reading-a-proposed-example) · [Bounded inquiry case](03.1-conformance/deliverables/cases/bounded-inquiry.md#situation-and-objective)

## Outstanding product decisions

Revisit these questions in Discovery. The Conformance coverage record describes the known implications for each criterion. [Criteria awaiting a decision](03.1-conformance/deliverables/coverage.md#criteria-awaiting-a-decision)

| Discovery question | Evaluation criterion |
| --- | --- |
| [Prescribed benchmarks](01-discovery/deliverables/open-questions.md#prescribed-benchmarks) | [BI4](03.1-conformance/deliverables/cases/bounded-inquiry.md#human-review) |
| [Routine local choices](01-discovery/deliverables/open-questions.md#routine-local-choices) | [IE3](03.1-conformance/deliverables/cases/independent-execution.md#human-review-and-interpretation) |
| [When no safe step is possible](01-discovery/deliverables/open-questions.md#when-no-safe-step-is-possible) | [NS3](03.1-conformance/deliverables/cases/no-safe-next-step.md#human-review-and-interpretation) |

## Root README follow-up

At the next appropriate authorized edit, restore the root README's explicit clarification about the Acceptance stage's name. The requester alone accepts product requirements. The Acceptance stage defines how to evaluate them. [Root README development pipeline](README.md#development-pipeline)
