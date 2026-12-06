# Developing the contract with BDD

Behavior-driven development (BDD) uses concrete examples to establish a shared understanding of the desired behavior. Agreed examples are documented and automated as tests to guide implementation through short feedback cycles.

AGENTS-spec adapts [Cucumber's three iterative practices](https://cucumber.io/docs/bdd/#three-practices)—Discovery, Formulation and Automation—to its seven engineering stages. The responsibilities, inputs and outputs of these stages are defined in [`docs/architecture.md` § Stage interfaces](architecture.md#stage-interfaces).

## Applying the three practices

### Discovery (01)

Explore the desired behavior through concrete examples and counterexamples, considering normal and exceptional situations. Examine its feasibility, how it could be evaluated and what information or decisions are still missing. This helps expose ambiguities, conflicting expectations and assumptions that require clarification.

Suppose the requester has settled the consequential choices and the agent is authorized to make an easily reversible routine implementation choice. Is proceeding without asking merely permitted, recommended or required? This remains an open product question ([`01-discovery/deliverables/open-questions.md` § Routine local choices](../01-discovery/deliverables/open-questions.md#routine-local-choices)).

Discovery links proposed examples by subject ([`01-discovery/deliverables/example-coverage.md`](../01-discovery/deliverables/example-coverage.md)) to the questions and requester conclusions ([`01-discovery/deliverables/open-questions.md`](../01-discovery/deliverables/open-questions.md)).

### Formulation (02.0)

Express agreed behavior as precise rules and distinguishing examples suitable for automation. Use examples to clarify how the rules apply under particular conditions and distinguish between possible interpretations.

Review conditions and exceptions not covered by the examples before accepting a requirement.

Proposals remain open until the requester or authorized delegate accepts them. Acceptance of a rule does not automatically establish its illustrative examples as defining correct behavior.

The accepted product requirements, applicable constraints and any examples expressly accepted as defining correct behavior are recorded in [`02.0-formulation/deliverables/baseline.md`](../02.0-formulation/deliverables/baseline.md).

### Automation (02.1, 03.0, 03.1, 04 and 05)

Automation turns agreed behavioral expectations into executable tests that guide implementation and provide feedback.

Acceptance (02.1) defines evaluation criteria independently of the mechanisms selected to satisfy the requirements. It pursues coverage of all accepted product requirements and applicable constraints as far as reasonably and technically feasible, independently of checks defined elsewhere. Its criteria must respect any expressly accepted defining examples.

Design (03.0) selects and specifies mechanisms to satisfy the accepted requirements, respecting applicable constraints and decision authority.

Conformance (03.1) defines complementary evaluation criteria for the authorized mechanism specifications. Conformance alone determines which mechanism-specific checks would be redundant given the available Acceptance coverage and justifies their omission.

Candidate (04) realizes the selected mechanisms in the staged consumer artifacts, guided by the applicable Acceptance and Conformance criteria.

Evaluation (05) selects and executes checks against an identified Candidate using the shared evaluation engine and assesses the resulting evidence.

## Test-first iteration

Test-first development establishes what is expected before implementation and uses tests to guide the work rather than merely verify its results.

AGENTS-spec applies this practice at two points:

- **Acceptance (02.1):** Establish how to determine whether a requirement is satisfied before Design (03.0) selects a mechanism to satisfy it.
- **Conformance (03.1):** Establish how to determine whether the contract conforms to the selected mechanism before Candidate (04) realizes it, complementing the applicable Acceptance coverage.

This does not require completing all Acceptance work before starting Design, or all Conformance work before starting Candidate. Engineering activities can overlap and repeat.

Implement executable checks as soon as technically feasible and exercise them during development to guide implementation. If the existing contract already satisfies a newly established expectation, no contract change is needed solely to satisfy that expectation.

Evaluation (05) provides feedback for subsequent iterations. Its findings may reveal shortcomings in the contract, an unsuitable mechanism, an ambiguous requirement or a problem with the evaluation itself.

Route findings according to [`docs/changing-the-contract.md` § Investigate and address findings](changing-the-contract.md#investigate-and-address-findings). Engineering findings may justify reconsidering established decisions. Examples, evaluation definitions and evaluation results do not independently establish or modify accepted requirements or selected mechanisms. Changes to established decisions require explicit direction or existing authorization covering the change.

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

## Resolving methodological questions

Where AGENTS-spec has not established a methodological practice, follow [Cucumber's reference BDD practices](https://cucumber.io/docs/bdd/).

Where reference BDD provides no applicable guidance, draw on established engineering practices. Resolve the question proportionately to its significance, respecting the applicable decision authority ([`docs/authority.md` § Development decisions](authority.md#development-decisions)).

Before adopting a new departure from an applicable reference BDD practice, document:

- The affected practice and the scope and conditions of the departure.
- The reasons for departing from it.
- Alternatives closer to reference BDD and why they are inadequate.
- The consequences of adopting the departure.

For departures affecting verification, also document the evidence required, the assessment method, whether human judgment is required and the limits of the conclusions that can be drawn.

Adoption requires authorization for the methodological departure itself, not merely for the affected work. Record the decision in the corresponding engineering documentation. Record lasting changes to the shared methodology in this document.

Limitations in automating one evaluation case do not justify omitting feasible executable checks in other cases. Future expressly accepted defining examples remain subject to Automation. There is no standing exception to Automation.
