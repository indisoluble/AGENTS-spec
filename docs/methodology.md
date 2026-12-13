# Engineering methodology

Developing AGENTS-spec means working out what behavior the operating contract should promote, expressing instructions that support it, and establishing what those instructions actually achieve. Behavior-driven development (BDD) connects these concerns through concrete examples: exploring a situation makes expectations discussable, documenting the agreed example makes them precise, and automating it lets the expectation guide implementation and provide repeatable feedback.

AGENTS-spec adopts [Cucumber's reference BDD practices](https://cucumber.io/docs/bdd/) rather than defining its own development cycle. Reference BDD enhances an existing development process with three practices—Discovery, Formulation and Automation—exercised in small, rapid iterations, returning to an earlier practice whenever more information is needed. It emphasizes collaboration across roles so that the people imagining and delivering a system build a shared understanding of the problem and the desired behavior, and it produces documentation that is automatically checked against the system's behavior.

Intuitively, the work resembles a loop: decide what we want, define how we will check it, develop or adapt the solution, run the checks, learn from what they show, and revisit what we want in light of that learning. The loop conveys the purpose of the practices; it is not an additional process or a fixed sequence of activities. Learning also comes from conversation, investigation and examples before any test exists, and revisiting what we want often confirms it rather than changing it. Throughout, the work establishes and changes engineering knowledge that must remain usable.

Three kinds of guidance shape that work, and this document keeps them distinct:

- **Reference BDD** supplies the methodological foundation and governs wherever AGENTS-spec has not established its own practice.
- **AGENTS-spec's application of BDD** gives exploratory proposals and the accepted product specification distinct owners. It separates expectations derived from that specification from expectations about the selected solution.
- **Complementary engineering practices** keep the work manageable, its conclusions supported by adequate evidence and its knowledge maintainable.

People can develop and maintain AGENTS-spec individually or together. The same methodology, architecture, practices and conventions apply in either case, with or without AI assistance.

The seven stages introduced in [`README.md` § Development pipeline](../README.md#development-pipeline) distribute responsibility for this work; they are not seven successive methodological steps.

## Applying engineering practices proportionately

Apply established engineering methodologies, practices, standards and conventions in proportion to the needs and complexity of developing and maintaining AGENTS-spec. Where a practice allows flexibility, choose the simplest techniques and representations that serve its purpose and preserve the necessary precision, traceability, verifiability and other relevant engineering guarantees.

Distinguish engineering practices where doing so helps contributors understand and perform the work. Keep procedures and documentation to what the work requires, using separate activities, intermediate deliverables or procedural checkpoints only where needed. Organize and apply practices in ways that suit both individual and collaborative work. Contributors can exercise related practices together where appropriate while completing the necessary work, preserving each practice's guarantees and applicable test-first relationships, and obtaining required requester decisions.

Exercise that flexibility within applicable reference BDD practices, mandatory conventions and established decisions. Follow the existing provisions for resolving methodological questions, obtaining authorization for departures and selecting conventions. [Resolving methodological questions](#resolving-methodological-questions) · [`docs/conventions.md` § Selecting and evolving conventions](conventions.md#selecting-and-evolving-conventions)

## Applying the three practices

### Discovery (01)

In reference BDD, people explore what a system *could* do through structured conversations about concrete examples. The purpose is to understand user needs, identify behavioral rules, clarify the scope of the work and expose gaps in understanding.

Applying this practice to AGENTS-spec means exploring the behavior that the operating contract should promote in coding agents. The resulting understanding provides the basis for Formulation. As with the other BDD practices in AGENTS-spec, people can do this work individually or collaboratively.

Proposed examples and later evaluation results can inform product decisions. The requester retains authority to make those decisions.

For the responsibilities, outputs and documentation of Discovery in AGENTS-spec, see [`01-discovery/README.md`](../01-discovery/README.md).

### Formulation (02.0)

In reference BDD, Formulation establishes what the system *should* do. People document agreed examples in a structured form they can read and automate, then check that the examples express their shared understanding. In AGENTS-spec, use concrete examples from Discovery or develop them during Formulation to confirm what a requirement means in practice. State the facts that affect the outcome and preserve the alternatives the requirement permits. Review conditions and exceptions beyond the examples. If a case exposes an unsettled choice about product behavior, return the question to Discovery.

Formulation maintains the accepted product specification. A requester decision may cover one requirement, several requirements, a constraint or a revision of the specification. The same decision covers examples within its scope. Preserve the scope, conditions, exceptions and qualifications of what the requester accepted. Readers must be able to tell from the current specification what applies and what remains open without reconstructing its acceptance history.

Recording, moving or linking a proposal, phrasing it as a duty, implementing it or obtaining a passing evaluation cannot establish or extend the requester's acceptance. [`02.0-formulation/deliverables/baseline.md`](../02.0-formulation/deliverables/baseline.md)

### Automation (02.1, 03.0, 03.1, 04 and 05)

Automation reveals what the system *actually* does. In reference BDD, each agreed, documented example is connected to the system as a test; the test initially fails because the behavior is not yet implemented, and implementation then makes it pass. The automated examples continue to guide later changes and detect regressions.

AGENTS-spec keeps this test-first approach. Acceptance derives expectations from the accepted specification, including the behavior expressed by requirements and their examples. It can develop additional scenarios and fixtures wherever the specification settles the expected outcome. Design selects the solution. Conformance supplies complementary expectations about that solution, Candidate realizes it, and Evaluation runs the checks and assesses the evidence. These responsibilities work together within Automation.

The distinction matters because a requirement can outlast the mechanism selected to satisfy it. As a hypothetical illustration, not an accepted product example, suppose a requirement says that an agent's investigations must stay bounded. Design might select a procedure that includes announcing an investigation limit, then later replace it with a different procedure. The expectation that investigations stay bounded remains valid throughout; an expectation about announcing a limit applies only while that mechanism is selected. AGENTS-spec therefore keeps expectations derived from requirements separate from expectations about the selected solution.

This division lets implementation be guided by both the required outcomes and the selected way of achieving them, without allowing the solution to redefine success. The precise responsibilities, coverage obligations and realization boundaries belong to [`docs/architecture.md` § Design and realization](architecture.md#design-and-realization) and [`docs/architecture.md` § Evaluation definitions](architecture.md#evaluation-definitions).

## Test-first iteration

Test-first development establishes what is expected before implementation and uses tests to guide the work rather than merely verify its results. An *expectation* states what should be observed if a requirement is met or the selected Design is correctly realized. Evaluation criteria make that expectation assessable through assertions or qualitative criteria.

AGENTS-spec applies this practice at two points:

- **Acceptance (02.1):** Establish how to determine whether a requirement is satisfied before Design (03.0) selects how to address it.
- **Conformance (03.1):** Establish how to determine whether the contract conforms to the selected Design before Candidate (04) realizes it, complementing the applicable Acceptance coverage.

These points order the work for each requirement or part of the solution, not for whole stages. One increment might establish Acceptance expectations for a requirement, decide in Design how the solution addresses it, add Conformance expectations where Acceptance coverage is insufficient for that decision, realize the result in Candidate and evaluate it. Increments can overlap and repeat, and later work can reopen earlier work. This does not require completing all Acceptance work before starting Design, or all Conformance work before starting Candidate.

Design remains responsible for the complete selected solution while establishing it incrementally. This does not require complete upfront specification, a single comprehensive document, frozen handoffs, or a separate Design entry, disposition record or ADR for every requirement. Candidate retains appropriate realization discretion, but deciding how to address a requirement not yet addressed by the selected solution is Design work. [`docs/architecture.md` § Design and realization](architecture.md#design-and-realization)

Implement executable checks as soon as technically feasible and exercise them during development to guide implementation. If the existing contract already satisfies a newly established expectation, no contract change is needed solely to satisfy that expectation.

Feedback can lead to revisiting an expectation, changing the solution, improving an evaluation or retaining what already works. It does not require changing requirements in every iteration. Useful feedback depends both on choosing work small enough to understand and on obtaining evidence strong enough to support its conclusions.

### Bounded engineering work

Manageable increments let engineering advance while keeping the relationship between a change and its effects understandable. Organize work into focused increments, adjusting the depth of investigation, reasoning, implementation and validation to its complexity and consequences.

An increment's bounds serve its intended objective; they are not a reason to omit necessary consequences. Include the changes and verification needed to achieve that objective correctly and consistently, without introducing unrelated changes. Identify consequential problems outside its scope for subsequent consideration.

Prefer coherent, independently reviewable increments. Record temporary inconsistencies and unfinished work that remain to be addressed. When developing executable components, maintain a working and testable state between increments wherever feasible.

Correctness, completeness and consistency take precedence over minimizing work or resource consumption. Proportionality concerns how much investigation and evidence the work needs, not whether an inconvenient obligation can be dropped.

### Adequate validation

The value of an increment is not established by finishing its edits or obtaining a passing check. Validation must establish that the intended outcome has been achieved and that unaffected behavior and guarantees have been preserved, using methods appropriate to the change's nature, scope and consequences.

An evaluation definition brings together criteria and any scenario or fixtures needed to apply them. Executable checks automate the parts that can be run and assessed automatically. Execution produces evidence of what happened; an assessment applies the criteria to that evidence. Evaluation draws findings and engineering conclusions from those assessments. Capturing a response, for example, does not by itself establish what the response means.

Establish executable checks wherever reasonably and technically feasible and exercise applicable checks frequently during development to obtain early feedback and detect regressions. Not every criterion can be assessed automatically, so complement executable checks with other verification methods where necessary. Where human assessment is necessary, define the qualitative criteria before implementation and use qualified human judgment to assess the evidence.

For example, an executable check can establish that an agent produced a response whether it asked for a missing timezone or guessed it. Human assessment is required to determine whether the agent sought clarification and deferred the dependent implementation. This is the distinction illustrated by [`03.1-conformance/deliverables/cases/requester-guidance.md` § Human review and interpretation](../03.1-conformance/deliverables/cases/requester-guidance.md#human-review-and-interpretation), not a general exemption from automation.

Assess the sufficiency and reliability of the evidence obtained, and report what executable checks cannot establish. Identify failed, unavailable or omitted necessary checks and distinguish pre-existing problems from those introduced by the change. If evidence remains insufficient after review, record the affected properties as unverified. A pass cannot support a conclusion beyond what the check and available evidence establish.

Validation failures and implementation difficulties do not justify weakening requirements or evaluation criteria merely to obtain passing results.

Validation also examines the relevant consistency of affected knowledge and artifacts, identifying outstanding inconsistencies. That is not repository-wide certification or a mandatory final documentation phase: the need to maintain knowledge arises whenever work establishes or changes it, as the next section explains. What validation reveals—a failure, an inconsistency or a gap in the evidence—becomes a finding to investigate, as described in [Investigating and addressing findings](#investigating-and-addressing-findings).

## Maintaining engineering knowledge

Discovery, design, implementation and evaluation all establish knowledge: an understanding of a need, a decision, a requirement, a specification, an evaluation definition or evidence about a realization. Further work may change that understanding. Keeping it usable requires knowing where it is maintained, how it relates to other knowledge, how it is communicated and why consequential choices were made.

Maintain affected knowledge as it evolves. This does not require synchronizing every artifact after each individual edit. Temporary inconsistencies and unfinished work must remain explicit, and validation of an increment must check the consistency relevant to its outcome.

### Progressive refinement

Engineering knowledge develops through progressive refinement within and across its responsible scopes. When developing more specific knowledge, ensure that its foundations are sufficiently complete and precise for the knowledge being established.

If the work exposes a consequential gap, ambiguity or inconsistency in its foundations, investigate and address it with the responsible knowledge owner. Continue upstream as far as necessary rather than compensating for inadequate foundations downstream. Distinguish such deficiencies from details legitimately determined within the current scope.

Preserve unresolved questions and their consequences. Continue independent work where possible, and use investigation and exploration to inform unresolved upstream decisions without presuming their outcomes.

When foundational knowledge changes, reconsider the affected knowledge and its relationships.

### Canonical knowledge ownership

Each piece of engineering knowledge has a canonical owner: the scope responsible for maintaining it. Knowing the owner tells contributors where the knowledge is maintained and where a change to it belongs. Determine the owner from the knowledge's responsibility and scope, regardless of whether the knowledge is represented in documentation, code, tests, fixtures, configuration or another artifact. The architecture defines the responsibilities of the engineering system. [`docs/architecture.md` § Stage interfaces](architecture.md#stage-interfaces)

Ownership identifies who maintains knowledge, not who decides it. Formulation maintains the product specification, and the requester decides what to accept. Neither a document's location nor its artifact type confers that authority. Do not impose a universal precedence among artifact types.

Make clear what knowledge is established, within what scope and under which conditions and qualifications. Distinguish it from proposals, unresolved questions, provisional conclusions and superseded knowledge. Contributors can ordinarily rely on knowledge maintained as established by its canonical owner without a separate record solely to demonstrate its establishment. Investigate consequential uncertainty about its status or authority before relying on it.

Related knowledge can take several forms. Requirements, evaluation expectations, mechanism specifications and implementations can coexist as distinct representations serving different responsibilities. Prefer reuse, references or derivation over independently maintained duplication: separate copies of the same knowledge, maintained without clear canonical ownership or maintenance relationships, can silently diverge. Necessary copies are also appropriate when their canonical ownership and maintenance relationships are clear.

Do not introduce abstractions merely because artifacts resemble one another, or create Markdown representations solely to duplicate knowledge already maintained adequately elsewhere.

Ownership alone does not explain the consequences of changing knowledge. A requirement can inform several expectations and parts of a solution, while one mechanism can address several requirements. Maintain these relationships so contributors can trace knowledge backward to its origins and rationale and forward to the dependents a change may affect. This traceability supports understanding, investigation and change-impact analysis. Each owner maintains the actual relationships of its knowledge to applicable upstream knowledge, preserving their source scope, conditions and qualifications.

Relationships can be traversed in either direction without making earlier work depend on later stages. For example, following a requirement to the mechanism that addresses it does not make Formulation depend on Design; Design maintains that relationship to its upstream requirement.

Distinguish engineering relationships from three other kinds of connection:

- **Historical provenance** explains where knowledge came from; it is not an operative dependency.
- **Navigation references** help readers find related knowledge.
- **Evidence supporting satisfaction** helps assess whether a requirement is met. A correspondence between artifacts does not establish requirement satisfaction, complete realization or achievement of an objective.

Keep missing traceability explicit; it does not invalidate an established decision.

### Appropriate documentation

Maintained knowledge must also be understandable to the people using it. Documentation communicates the meaning, conditions and limitations that an artifact alone may not convey. Document engineering knowledge to the extent warranted by its significance, complexity and consequences, and maintain consistency between artifacts and their associated documentation, respecting canonical ownership and established decisions.

An optional integrated index may serve as a secondary representation when a demonstrated practical engineering need warrants it; the respective owners remain responsible for the relationships it represents. Organize it with the same reader-oriented guidance as other documentation. [`docs/conventions.md` § Reader-oriented documentation](conventions.md#reader-oriented-documentation)

### Recording and respecting decisions

An explanation of the current solution may not preserve why it was chosen over an alternative or under which conditions that choice remains valid. Record significant engineering decisions and preserve their rationale so later work can use that knowledge rather than reconstruct it. Record proposals before a decision is made when doing so supports informed decision-making or preserves consequential engineering knowledge. An established significant decision requires a durable record even when implementation is deferred. Routine implementation choices and exploratory discussions do not necessarily require separate records.

The requester retains sole engineering decision authority. Existing authorization can leave implementation choices to those doing the work. Respect established decisions as made. Do not extend, restrict or reinterpret them without authorization.

The shared conventions describe how decisions are represented, organized and discovered. [`docs/conventions.md` § Decision records](conventions.md#decision-records)

## Investigating and addressing findings

Evaluations, reviews and investigations are how the work learns what it has actually achieved, and the knowledge described above is what that learning may change. A finding is a reason to examine what is known, not necessarily a reason to change it. Start with the available evidence: establish what it demonstrates, under which conditions and criteria, and what remains uncertain. A failing evaluation can reveal a defect, an inconsistency or an unresolved question; a passing evaluation can still leave the intended conclusion unsupported. If the evidence cannot distinguish plausible explanations, keep the finding inconclusive.

Distinguish where a problem manifests from where its cause originates. A failure appears in Evaluation's results, but its cause may lie in the contract, the selected solution, a requirement, an evaluation definition or the execution infrastructure. Identify the affected knowledge and its canonical owner by responsibility and scope, not by the location of the symptom. The stage responsibilities are available directly in [`docs/architecture.md` § Stage interfaces](architecture.md#stage-interfaces).

Route the finding to that owner with its evidence and limitations. A fixture that supplies information meant to be missing calls the definition into question; an observation failure calls execution or evidence capture into question; a mismatch between specified and realized behavior concerns Design and Candidate. Unsettled product intent returns to Discovery and the requester, with Formulation maintaining any subsequently accepted requirement. These possibilities guide investigation, not a presumption that one of them must be the cause.

For example, a check that an agent produced a response to a task with a missing timezone may pass without showing whether the agent asked for clarification or guessed. Review the response and the criterion; if the necessary evidence is absent or inconclusive, report the gap rather than infer correct behavior. Further investigation or verification may be warranted without any change to the contract.

Findings do not independently establish or modify accepted requirements or selected mechanisms. Neither do examples, evaluation definitions or results. A finding may justify reconsidering an established decision, but changing it requires explicit direction or existing authorization covering the change. The owner maintains the affected knowledge; owning it does not confer authority to change what it establishes. Requirement acceptance, mechanism selection, implementation authorization and release permission remain separate decisions; for example, a finding may show that a requirement should change, but the change still needs the requester's acceptance.

When a necessary change is identified, use [Changing established engineering knowledge](#changing-established-engineering-knowledge) to establish its authority and address its consequences. Verify any correction against the finding and applicable criteria, preserving unaffected guarantees. Identify failed, unavailable or omitted necessary checks, unresolved inconsistencies and remaining evidence gaps; insufficiently supported conclusions remain unverified. A finding that needs no change can still leave a question or limitation worth preserving.

## Changing established engineering knowledge

A change starts with what is being changed, not merely the file to edit. Identify the requirement, decision, specification or other knowledge concerned and its canonical owner, using responsibility and scope across documentation, code, tests, fixtures, configuration and other representations. Establish the applicable version, status, scope, conditions and qualifications before deciding what the change means. [`docs/architecture.md` § Stage interfaces](architecture.md#stage-interfaces)

Separate the authority to maintain the record from the authority to change what it establishes. Respect established decisions as made: changing them requires explicit direction or existing authorization covering the change, not an inferred permission from a finding. The requester accepts requirements; Formulation records them. Requirement acceptance, mechanism selection, implementation authorization and release permission are distinct decisions. An accepted requirement change, for example, does not by itself authorize implementing or releasing every resulting change.

An editorial change that preserves accepted meaning needs no new product decision. Renaming a heading, for example, requires updating the links, labels and fragments that cite it. A change to what counts as correct behavior requires a product decision covering that change, whether it is expressed in a requirement, a constraint or an example. Derived expectations, the selected solution and its realization may then need reassessment.

Follow the affected knowledge back to its origins and rationale and forward to its dependents: the knowledge and deliverables that rely on it. Consider known direct dependents whose assumptions are implicit or unlinked, as well as recorded relationships; an absent correspondence does not imply an absent dependency. Assess whether each dependent remains valid under the relevant conditions, exceptions and evidence qualifications. A dependency does not necessarily require a modification.

Update affected knowledge and deliverables within authorization, preserving behavior, meaning, interfaces and guarantees outside the intended scope. Continue examining dependents wherever a change has further consequences. Maintain the relevant relationships and documentation with their owners, and preserve significant decisions and their rationale. Where necessary work remains outside authorization or the increment, identify it rather than silently expanding scope or treating the inconsistency as resolved.

Identify and exercise verification appropriate to the change's nature, scope and consequences. Verify the intended outcome, unaffected guarantees and relevant consistency of affected knowledge and artifacts; distinguish introduced problems from pre-existing ones. Identify failed, unavailable or omitted necessary checks, temporary inconsistencies, unfinished consequential work and remaining verification gaps. Properties lacking sufficient evidence remain unverified; do not weaken requirements or evaluation criteria to obtain a pass. [Test-first iteration](#test-first-iteration) and [Adequate validation](#adequate-validation) explain how this verification guides the work rather than merely following it.

## Resolving methodological questions

Experience can raise questions about how to perform the work, as well as about the product. Reliance on an established methodology means those questions do not require inventing a new process. Where AGENTS-spec has not established a methodological practice, follow [Cucumber's reference BDD practices](https://cucumber.io/docs/bdd/).

Where reference BDD provides no applicable guidance, draw on established engineering practices. Resolve the question proportionately to its significance, respecting established decisions and the scope of the work.

Shared conventions support this work by making recurring choices consistent and discoverable. Their selection, applicability and evolution belong to [`docs/conventions.md` § Selecting and evolving conventions](conventions.md#selecting-and-evolving-conventions). Choosing a suitable alternative convention is not authorization to depart from the adopted methodology.

Before adopting a new departure from an applicable reference BDD practice, document:

- The affected practice and the scope and conditions of the departure.
- The reasons for departing from it.
- Alternatives closer to reference BDD and why they are inadequate.
- The consequences of adopting the departure.

For departures affecting verification, also document the evidence required, the assessment method, whether human judgment is required and the limits of the conclusions that can be drawn.

Adoption requires authorization for the methodological departure itself, not merely for the affected work. Record the decision in the corresponding engineering documentation. Record lasting changes to the shared methodology in this document.

Automation applies to the examples in the accepted specification. Limitations in automating one case do not justify omitting feasible executable checks in other cases. There is no standing exception to Automation.
