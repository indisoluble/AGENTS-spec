# Engineering review progress

Temporary coordination record for handovers between review conversations. Remove it when the review is complete.

The accepted starting baseline for this review increment of `indisoluble/AGENTS-spec` on `clarify` is `23c0336ad16cebab1693129c984a7e70d3870cd2`. The integrated review corrections started from `69bdfb7613cd5509f41982f7d4d99d1c9bead512`.

## Review strategy

Apply [progressive refinement](docs/methodology.md#progressive-refinement) and [proportionality](docs/methodology.md#applying-engineering-practices-proportionately) across both passes. Preserve established shared conventions.

1. **First pass.** Review each stage's README and supporting guidance. Establish its purpose, responsibilities, upstream knowledge, principal practices and feedback paths. Explain its outputs precisely enough for subsequent stages to use them and identify when to refine upstream knowledge. Limit deliverable edits to individually authorized corrections or necessary reference maintenance.
2. **Second pass.** Review, develop and reconcile the actual deliverables. Refine stage guidance and decide organization, local identification, representations, navigation and migration only as the work warrants. Reconsider Discovery's accepted organizational choices only if actual needs emerge.

## Review position

- Shared Documentation, Discovery and Formulation remain accepted, including the shared decisions on [specification-level acceptance](docs/decisions.md#specification-level-acceptance) and [progressive refinement](docs/decisions.md#progressive-refinement-of-engineering-knowledge). The [Formulation README](02.0-formulation/README.md) passed independent review.
- The shared clarification on [reliance on established engineering knowledge](docs/decisions.md#reliance-on-established-engineering-knowledge), including removal of the obligation to preserve every reviewed specification version, passed independent review.
- Formulation's [supporting guidance](02.0-formulation/docs/README.md) passed independent review at the historical starting baseline.
- The requester accepted the independent integrated review of Shared, Discovery and Formulation. It found no blockers and confirmed that the documentation sufficiently establishes responsibilities, interfaces, canonical ownership and independence. Deliverable completeness remains subject to the second pass.
- The corrections for [N1 — partial specification acceptance](02.0-formulation/docs/maintaining-formulation.md#establish-what-the-decision-covers) and [N2 — collaborative Discovery](01-discovery/README.md) passed independent review and were accepted at `1659612f2636f50e82cd3d0d602efc86454a57b6`.
- **Acceptance (02.1) is the current first-pass review stage.** The completed independent assessment of the proposed approach supports proceeding on the accepted foundations. Acceptance's substantive documentation review remains outstanding. Subsequent stages still await substantive review following limited cross-stage reconciliation for specification-level acceptance.

### Acceptance review approach

Shared Documentation establishes the pipeline's logic, intent, goals, common principles and architectural guarantees, including the relationships among stages. The independent assessment found no consequential shared passage requiring wholesale relocation to Acceptance. Identify and redistribute stage-specific knowledge during the corresponding stage reviews so it has a single canonical owner. [`docs/methodology.md` § Canonical knowledge ownership](docs/methodology.md#canonical-knowledge-ownership)

Producing stages establish their outputs, including their meaning, qualifications, limitations and intended uses. Consuming stages determine whether those outputs are sufficient for their engineering work and explain how to use them. Preserve stage independence, including the prohibition on indirect operative dependencies on later stages through Shared Documentation. [`docs/architecture.md` § Stage interfaces](docs/architecture.md#stage-interfaces) · [`docs/architecture.md` § Direction of stage references](docs/architecture.md#direction-of-stage-references)

Apply the documentation practices and precedents established in Discovery and Formulation, allowing engineering practices and file organization to follow the needs of each stage. Review Acceptance's purpose, responsibilities, principal engineering practices for independent requirements-derived evaluation, upstream knowledge, outputs and coverage, interfaces and feedback paths. Establish what its outputs must communicate and support to be sufficient for downstream work. Address their physical or executable representation only if the review reveals a demonstrated need. [`02.1-acceptance/docs/README.md`](02.1-acceptance/docs/README.md)

## Formulation agreements

The four related practices are to formulate requirements and constraints, explore concrete examples, review and confirm the specification, and maintain the specification. [`02.0-formulation/docs/maintaining-formulation.md`](02.0-formulation/docs/maintaining-formulation.md)

- **Notation.** Prefer [EARS](docs/conventions.md#requirements-notation) where suitable for behavior, EARS or precise natural language for properties, precise prose or another suitable representation for constraints, and Given/When/Then for examples.
- **Traceability.** Link requirements to their source Discovery rules and rules to objectives, avoiding redundant links. Preserve other direct foundations and many-to-many relationships. Use existing identifiers, hyperlinks and repository search in either direction. Refine insufficient foundations upstream.
- **Acceptance provenance.** Formulation maintains the specification the requester accepts, including examples within the decision's scope. No separate approval reference per entry or reconstruction of acceptance history is required for ordinary use. Preserve significant decisions, rationale and consequential provenance. [Canonical knowledge ownership](docs/methodology.md#canonical-knowledge-ownership) · [Decision records](docs/conventions.md#decision-records)

## Acceptance agreements

Acceptance establishes how to evaluate satisfaction of the accepted product specification independently of the selected solution. It develops and verifies evaluation definitions and independently pursues feasible coverage of the accepted specification.

Evaluation definitions convey their applicable foundations in the accepted specification, expectations, evaluation conditions (including necessary scenarios and fixtures), evaluation criteria (including automated assertions and qualitative criteria), and limitations. Decisions about fields and technical representation remain open. Acceptance maintains knowledge of which aspects of the specification can be evaluated with its definitions and which remain uncovered or only partially assessable. A separate coverage deliverable or traceability matrix is needed only where the work warrants one.

The requester agreed to two principal practices. Contributors can exercise them together or iterate between them as the work warrants, using separate steps or checkpoints only where needed.

1. **Develop evaluation definitions.** Derive expectations, develop definitions, automate wherever feasible and verify the definitions.
2. **Maintain evaluation definitions and coverage.** Consolidate knowledge, examine coverage and gaps, maintain traceability and refine definitions as their foundations evolve.

Detailed engineering guidance remains subject to the Acceptance review.

The shared clarification and the corresponding adjustment to Formulation's introduction address the concern about procedural overhead. Formulation retains its four established practices. Each stage distinguishes practices according to what helps contributors understand and perform its work. [`docs/methodology.md` § Applying engineering practices proportionately](docs/methodology.md#applying-engineering-practices-proportionately)

## Subsequent documentation reviews

Each review will determine whether any changes are warranted.

- **Design.** Complete solution specification, requirements traceability and the intended role of the 28 non-normative illustrations. Reconsider the [instruction to consult requirement acceptance sources](03.0-design/docs/maintaining-design.md#start-from-the-outcome). [Design and realization](docs/architecture.md#design-and-realization) · [Design illustrations](03.0-design/docs/design-illustrations.md)
- **Conformance.** Complementary evaluation practices and justification of omissions. [Complementary evaluation definitions](03.1-conformance/docs/README.md#complementary-evaluation-definitions)
- **Candidate.** Consumer-package boundary and realization responsibilities. [Candidate stage and consumer package](docs/architecture.md#candidate-stage-and-consumer-package) · [Candidate README](04-candidate/README.md)
- **Evaluation.** Evaluation provenance, ownership and maintenance practices. Identify and remove unnecessary statements about the current status of Discovery's example inventory. [Evaluation model](05-evaluation/docs/evaluation-model.md#from-a-clause-to-a-coverage-claim)
- **Shared engine.** Determine its place in the review and the appropriate scope. [Shared evaluation engine](docs/architecture.md#shared-evaluation-engine)
- **Evaluation-definition guidance.** The independent assessment identified development guidance to revisit in the Evaluation maintenance guide. Develop requirements-derived guidance in Acceptance and Design-derived guidance in Conformance during their respective reviews. During the Evaluation review, examine the remaining guidance and consolidate it by canonical ownership. Generally applicable practices may belong in Shared Documentation where warranted. Integration, execution, evidence and assessment guidance stays with Evaluation or the shared engine according to their established responsibilities. [`05-evaluation/docs/maintaining-evaluations.md` § Establish the expectation](05-evaluation/docs/maintaining-evaluations.md#establish-the-expectation)
- **Deferred proposal — Evaluation-definition representation and evaluation-library abstraction.** Consider a library-independent interface owned by the shared engine that would let Acceptance and Conformance express evaluation definitions primarily as declarative knowledge, potentially by importing and initializing shared data structures. The proposal aims to separate evaluation knowledge from execution infrastructure, encapsulate the current library (Pydantic Evals), and express scenarios, fixtures, expectations and qualitative criteria with minimal procedural code while retaining specialized executable logic where needed. Reduced coupling could make the library easier to replace.

  Defer the adoption decision, technical feasibility assessment, interface design, data structures, representations, library encapsulation and migration strategy until at least the Evaluation review. Consider the shared engine's responsibilities and review scope then. Under the established architecture, Acceptance and Conformance own their executable evaluation definitions, and Evaluation integrates and executes them against the selected Candidate. [`docs/architecture.md` § Evaluation definitions](docs/architecture.md#evaluation-definitions)

## Second-pass references

- **Discovery deliverables.** Organization and identifier migration, example consolidation and preservation of consequential historical provenance. [Discovery migration record](01-discovery/docs/deliverable-conventions.md#current-records-and-deferred-migration) · [Historical example sources](docs/contract-traces.md#sources-for-the-proposed-examples)
- **Discovery terminology.** Consider shortening “proposed behavioral rules” to “proposed rules” only if actual work reveals that the term is too restrictive. No separate rule taxonomy or predefined scope is needed.
- **Discovery objectives.** Existing priorities and the limits of their recorded rationale. [Established objectives](01-discovery/deliverables/objectives-and-rationale.md#established-objectives)
- **Historically qualified examples.** [EX-AC-005](01-discovery/deliverables/proposed-examples/authorization-and-communication.md#ex-ac-005--disclose-a-material-assumption-at-the-applicable-reporting-occasion) · [EX-AC-007](01-discovery/deliverables/proposed-examples/authorization-and-communication.md#ex-ac-007--normally-ask-about-other-unsettled-material-choices) · [EX-AC-010](01-discovery/deliverables/proposed-examples/authorization-and-communication.md#ex-ac-010--frame-substantial-work-without-creating-an-approval-gate) · [EX-VL-004](01-discovery/deliverables/proposed-examples/validation-and-learning.md#ex-vl-004--failure-is-not-permission-to-lower-the-bar) · [Source qualifications](docs/contract-traces.md#sources-for-the-proposed-examples)
- **Formulation deliverables.** Reconcile the [product baseline](02.0-formulation/deliverables/baseline.md) with Discovery knowledge, including proposed examples. Make the implications of [unresolved product questions](01-discovery/deliverables/open-questions.md#unresolved-outcomes) explicit for each affected requirement. Verify that readers can understand legacy requirements independently of selected solutions. Consider organization, local identification and migration for requirements, constraints and specification examples as needed. Update deliverable navigation in [`02.0-formulation/README.md` § Documentation](02.0-formulation/README.md#documentation) once the organization is agreed.
- **Formulation records.** Decide the disposition of the [historical acceptance record](02.0-formulation/docs/acceptance-record.md) and [example coverage matrix](02.0-formulation/deliverables/example-coverage.md). Preserve consequential history, qualifications and evidence limits. Repair affected references, including those using legacy identifiers, and verify that reviewed cases remain identifiable.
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
