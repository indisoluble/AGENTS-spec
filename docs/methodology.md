# Engineering methodology

Behavior-driven development (BDD) uses concrete examples to establish a shared understanding of the desired behavior. Agreed examples are documented and automated as tests to guide implementation through short feedback cycles.

AGENTS-spec adapts [Cucumber's three iterative practices](https://cucumber.io/docs/bdd/#three-practices)—Discovery, Formulation and Automation—to the seven engineering stages introduced in [`README.md` § Development pipeline](../README.md#development-pipeline). This document explains how engineering work is approached and performed across those stages. Their precise responsibilities and interfaces are defined in [`docs/architecture.md` § Stage interfaces](architecture.md#stage-interfaces).

## Applying the three practices

### Discovery (01)

Explore the desired behavior through concrete examples and counterexamples, considering normal and exceptional situations. Examine its feasibility, how it could be evaluated and what information or decisions are still missing. This helps expose ambiguities, conflicting expectations and assumptions that require clarification.

### Formulation (02.0)

Express agreed behavior as precise rules and distinguishing examples suitable for automation. Use examples to clarify how the rules apply under particular conditions and distinguish between possible interpretations.

Review conditions and exceptions not covered by the examples before accepting a requirement.

Proposals remain open until accepted as requirements. Accepting a rule does not automatically establish its illustrative examples as defining correct behavior; an example defines correct behavior only when it is expressly accepted as doing so.

The accepted product requirements, applicable constraints and any examples expressly accepted as defining correct behavior are recorded in [`02.0-formulation/deliverables/baseline.md`](../02.0-formulation/deliverables/baseline.md).

### Automation (02.1, 03.0, 03.1, 04 and 05)

Automation turns agreed behavioral expectations into executable tests that guide implementation and provide feedback. In reference BDD, these tests come from the agreed, documented examples. AGENTS-spec keeps this test-first approach while distinguishing what a requirement demands from how the selected solution meets it.

The distinction matters because a requirement can outlast the mechanism selected to satisfy it. As a hypothetical illustration, not an accepted product example, suppose a requirement says that an agent's investigations must stay bounded. Design might select a procedure that includes announcing an investigation limit, then later replace it with a different procedure. The expectation that investigations stay bounded remains valid throughout; an expectation about announcing a limit applies only while that mechanism is selected. AGENTS-spec therefore keeps expectations derived from requirements separate from expectations about the selected solution.

Contributors use the Automation stages together:

- **Acceptance (02.1)** defines evaluation criteria from accepted requirements and constraints, independently of selected mechanisms and Candidate wording. It pursues coverage of all accepted product requirements and applicable constraints as far as reasonably and technically feasible, independently of checks defined elsewhere. Its criteria must respect any expressly accepted defining examples.
- **Design (03.0)** determines how the selected solution addresses applicable accepted requirements and constraints, respecting their scope and decision authority. It specifies mechanisms where needed. Where Design decides that a requirement or constraint as recorded in Formulation is sufficient, it may rely on it directly instead (*direct realization*).
- **Conformance (03.1)** defines complementary evaluation criteria from the selected Design and applicable requirements where Acceptance coverage is insufficient for the selected Design. Conformance alone determines which mechanism-specific checks would be redundant given the applicable Acceptance coverage and justifies their omission.
- **Candidate (04)** realizes the selected solution specification in the staged consumer artifacts, guided by the applicable Acceptance and Conformance criteria. It may consult Formulation directly and retains appropriate discretion within established decisions and authorization.
- **Evaluation (05)** selects and executes checks against an identified Candidate using the shared evaluation engine and assesses the resulting evidence.

The work connects expectations to conclusions, rather than treating every evaluation as an automated test:

- An *expectation* states what should be observed if a requirement is met or the selected Design is correctly realized. *Evaluation criteria* make it assessable through assertions or qualitative criteria.
- An *evaluation definition* brings together the criteria and any scenario or fixtures needed to apply them. *Executable checks* automate the parts that can be run and assessed automatically.
- Executing evaluations against a Candidate produces *evidence* of what happened. An *assessment* applies the criteria to that evidence; Evaluation draws findings and engineering conclusions from the assessments.

Not every criterion can be assessed automatically. Qualified human judgment complements executable checks during test-first iteration.

The architecture defines these responsibilities and their boundaries precisely. [`docs/architecture.md` § Design and realization](architecture.md#design-and-realization) · [`docs/architecture.md` § Evaluation definitions](architecture.md#evaluation-definitions)

### Example: an open question

An unresolved Discovery question shows why proposed behavior must remain distinct from accepted requirements. Suppose the requester has settled the consequential choices, and the agent is authorized to make an easily reversible routine implementation choice. Is proceeding without asking merely permitted, or under some conditions also recommended or even required? And would asking for approval in that situation fall short of the intended behavior, even if the agent completes the work correctly?

This remains an open product question ([`01-discovery/deliverables/open-questions.md` § Routine local choices](../01-discovery/deliverables/open-questions.md#routine-local-choices)). Neither a proposed example nor an evaluation result can settle it in the requester's place or establish an accepted requirement. Discovery links proposed examples by subject ([`01-discovery/deliverables/example-coverage.md`](../01-discovery/deliverables/example-coverage.md)) to the questions and requester conclusions ([`01-discovery/deliverables/open-questions.md`](../01-discovery/deliverables/open-questions.md)).

## Test-first iteration

Test-first development establishes what is expected before implementation and uses tests to guide the work rather than merely verify its results.

AGENTS-spec applies this practice at two points:

- **Acceptance (02.1):** Establish how to determine whether a requirement is satisfied before Design (03.0) selects how to address it.
- **Conformance (03.1):** Establish how to determine whether the contract conforms to the selected Design before Candidate (04) realizes it, complementing the applicable Acceptance coverage.

These points order the work for each requirement or part of the solution, not for whole stages. One increment might establish Acceptance expectations for a requirement, decide in Design how the solution addresses it, add Conformance expectations where Acceptance coverage is insufficient for that decision, realize the result in Candidate and evaluate it. Increments can overlap and repeat, and later work can reopen earlier work. This does not require completing all Acceptance work before starting Design, or all Conformance work before starting Candidate.

Working incrementally does not divide responsibility for the solution. Design remains responsible for the complete specification of the selected solution and exercises that responsibility incrementally: it does not require complete upfront specification, a single comprehensive Design document, frozen handoffs, or a separate Design entry, disposition record or ADR for every requirement. Candidate need not receive specifications for every routine realization detail. When realization reaches a requirement that the selected solution does not yet address, however, deciding how to address it is Design work rather than an independent Candidate choice. [`docs/architecture.md` § Design and realization](architecture.md#design-and-realization)

Implement executable checks as soon as technically feasible and exercise them during development to guide implementation. If the existing contract already satisfies a newly established expectation, no contract change is needed solely to satisfy that expectation.

Evaluation (05) provides feedback for subsequent iterations. Its findings may reveal shortcomings in the contract, an unsuitable mechanism, an ambiguous requirement or a problem with the evaluation itself.

Route findings according to [`docs/making-engineering-changes.md` § Investigate and address findings](making-engineering-changes.md#investigate-and-address-findings). Engineering findings may justify reconsidering established decisions. Examples, evaluation definitions and evaluation results do not independently establish or modify accepted requirements or selected mechanisms. Changes to established decisions require explicit direction or existing authorization covering the change.

Not all aspects of coding-agent behavior can be reliably assessed through executable checks. Where human assessment is necessary, define the qualitative criteria before implementation and use qualified human judgment to assess the evidence.

For example, an executable check can establish that an agent produced a response, regardless of whether it asked for a missing timezone or guessed it. Human assessment is required to determine whether the agent sought clarification and deferred the dependent implementation. See [`03.1-conformance/deliverables/cases/requester-guidance.md` § Human review and interpretation](../03.1-conformance/deliverables/cases/requester-guidance.md#human-review-and-interpretation).

Report what executable checks cannot establish. If the available evidence remains insufficient after review, record what remains unverified. Address the resulting verification gaps through the same finding-routing procedure.

## Bounded engineering work

Organize engineering work into focused, manageable increments. Adjust the depth of investigation, reasoning, implementation and validation to the complexity and consequences of the work.

Keep each increment focused on its intended objective, including the changes and verification necessary to achieve it correctly and consistently. Identify consequential problems outside its scope for subsequent consideration.

Prefer coherent, independently reviewable increments. Record temporary inconsistencies and unfinished work that remain to be addressed. When developing executable components, maintain a working and testable state between increments wherever feasible.

Correctness, completeness and consistency take precedence over minimizing the amount of work or resources consumed.

## Adequate validation

Validate engineering changes according to their nature, scope and consequences. Establish that the intended outcome has been achieved and that unaffected behavior and guarantees have been preserved.

Establish executable checks wherever reasonably and technically feasible. Exercise applicable checks frequently during development to obtain early feedback and detect regressions. Complement executable checks with other verification methods where necessary.

Assess the sufficiency of the evidence obtained. Identify failed, unavailable or omitted necessary checks and distinguish pre-existing failures from those introduced by the change. Properties for which sufficient evidence is unavailable remain unverified.

Validation failures and implementation difficulties do not justify weakening requirements or evaluation criteria merely to obtain passing results.

## Canonical knowledge ownership

Each piece of engineering knowledge has a canonical owner: the scope responsible for maintaining it. Knowing the owner tells contributors where the knowledge is maintained and where a change to it belongs. Determine the owner from the knowledge's responsibility and scope, regardless of whether the knowledge is represented in documentation, code, tests, fixtures, configuration or another artifact. The architecture defines the responsibilities of the engineering system. [`docs/architecture.md` § Stage interfaces](architecture.md#stage-interfaces)

Ownership identifies who maintains knowledge, not who decides it. For example, Formulation owns the record of accepted product requirements, but the requester or an authorized delegate accepts them. Do not impose a universal precedence among artifact types.

Related knowledge can take several forms. Requirements, evaluation expectations, mechanism specifications and implementations can coexist as distinct representations serving different responsibilities. Prefer reuse, references or derivation over independently maintained duplication: separate copies of the same knowledge, maintained without clear canonical ownership or maintenance relationships, can silently diverge. Necessary copies are also appropriate when their canonical ownership and maintenance relationships are clear.

Do not introduce abstractions merely because artifacts resemble one another, or create Markdown representations solely to duplicate knowledge already maintained adequately elsewhere.

Maintain the relationships between engineering knowledge so that contributors can trace it backward to its origins and rationale, and forward to the dependents a change may affect. These relationships arise from the system's responsibilities and interfaces; their navigability supports understanding, investigation and change-impact analysis. Each owner maintains the actual relationships of its knowledge to applicable upstream knowledge, preserving their source scope, conditions and qualifications.

Relationships can be traversed in either direction without making earlier work depend on later stages. For example, following a requirement to the mechanism that addresses it does not make Formulation depend on Design; Design maintains that relationship to its upstream requirement.

Distinguish engineering relationships from three other kinds of connection:

- **Historical provenance** explains where knowledge came from; it is not an operative dependency.
- **Navigation references** help readers find related knowledge.
- **Evidence supporting satisfaction** helps assess whether a requirement is met. A correspondence between artifacts does not establish requirement satisfaction, complete realization or achievement of an objective.

Keep missing traceability explicit; it does not invalidate an established decision.

## Appropriate documentation

Document engineering knowledge to the extent warranted by its significance, complexity and consequences. Maintain consistency between engineering artifacts and their associated documentation, respecting canonical knowledge ownership and established decisions.

An optional integrated index may serve as a secondary representation when a demonstrated practical engineering need warrants it; the respective owners remain responsible for the relationships it represents. Organize it with the same reader-oriented guidance as other documentation. [`docs/conventions.md` § Reader-oriented documentation](conventions.md#reader-oriented-documentation)

## Recording and respecting decisions

Record significant engineering decisions and preserve their rationale. Record proposals before a decision is made when doing so supports informed decision-making or preserves consequential engineering knowledge. An established significant decision requires a durable record even when implementation is deferred. Routine implementation choices and exploratory discussions do not necessarily require separate records.

Respect established decisions as made. Do not extend, restrict or reinterpret them without authorization.

The shared conventions describe how decisions are represented, organized and discovered. [`docs/conventions.md` § Decision records](conventions.md#decision-records)

## Engineering conventions

Select conventions in this order of preference:

1. Follow applicable mandatory shared conventions.
2. Prefer suitable recommended shared conventions.
3. Where no suitable shared convention exists, prefer recognized external standards or established engineering practices.
4. Establish a project-specific convention where existing alternatives are unsuitable.

This order is not a mandatory investigation procedure. It does not replace the BDD methodology or the guidance for methodological departures below.

Establish a generally applicable convention as a shared recommendation when it is introduced, even if initially used by one stage. Specialized conventions remain with their responsible scopes. When a stage adopts a generally applicable alternative to a shared recommendation, make the alternative discoverable alongside that recommendation. [`docs/conventions.md`](conventions.md)

Reconsider shared recommendations when engineering experience suggests an alternative may better suit AGENTS-spec, rather than judging by technical superiority or the number of stages using it alone. Replacing a shared recommendation requires a requester decision; replacement does not automatically require migrating existing artifacts.

## Resolving methodological questions

Where AGENTS-spec has not established a methodological practice, follow [Cucumber's reference BDD practices](https://cucumber.io/docs/bdd/).

Where reference BDD provides no applicable guidance, draw on established engineering practices. Resolve the question proportionately to its significance, respecting established decisions and the scope of the work.

Before adopting a new departure from an applicable reference BDD practice, document:

- The affected practice and the scope and conditions of the departure.
- The reasons for departing from it.
- Alternatives closer to reference BDD and why they are inadequate.
- The consequences of adopting the departure.

For departures affecting verification, also document the evidence required, the assessment method, whether human judgment is required and the limits of the conclusions that can be drawn.

Adoption requires authorization for the methodological departure itself, not merely for the affected work. Record the decision in the corresponding engineering documentation. Record lasting changes to the shared methodology in this document.

Limitations in automating one evaluation case do not justify omitting feasible executable checks in other cases. Future expressly accepted defining examples remain subject to Automation. There is no standing exception to Automation.
