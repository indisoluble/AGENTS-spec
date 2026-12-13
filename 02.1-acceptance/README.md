# 02.1 — Acceptance

In behavior-driven development (BDD), Automation connects agreed examples to the system as tests that guide implementation and reveal what the system actually does. AGENTS-spec shares this work among Acceptance, Design, Conformance, Candidate and Evaluation. [`docs/methodology.md` § Automation (02.1, 03.0, 03.1, 04 and 05)](../docs/methodology.md#automation-021-030-031-04-and-05)

Acceptance establishes how to evaluate whether the operating contract satisfies the accepted product specification. The requester alone decides what to accept. Formulation maintains the specification. [`02.0-formulation/README.md` § Formulation outputs](../02.0-formulation/README.md#formulation-outputs)

## Defining evaluations

Use the requirements, applicable constraints and examples in the accepted specification to determine what would show satisfaction or a violation. Where the specification leaves a consequential distinction unclear, revisit it with Formulation. Unsettled questions about desired behavior return to Discovery and the requester.

The source and purpose of an expectation distinguish Acceptance from Conformance. Acceptance derives expectations from the specification independently of selected mechanisms and Candidate wording. These expectations can concern an agent's behavior or an exact property of the delivered contract. Conformance defines complementary checks of how the contract realizes the selected Design.

Establish the expectation and applicable criteria before Design selects how to address that part of the specification. Develop and verify the evaluation definition, implementing and exercising executable checks as soon as feasible. This work can proceed incrementally and draw on reusable facilities from the shared engine. [`docs/methodology.md` § Test-first iteration](../docs/methodology.md#test-first-iteration)

Acceptance independently pursues coverage of every accepted requirement and applicable constraint as far as reasonably and technically feasible, regardless of checks supplied elsewhere.

## Acceptance outputs

An **evaluation definition** connects an expectation to its basis in the specification. It explains what to observe under which conditions, how to assess those observations and what the assessment can establish. Acceptance owns and maintains these definitions, including their scenarios, fixtures, criteria and executable checks where applicable.

**Coverage** describes which aspects of the specification the available definitions can evaluate together. Gaps and limitations help contributors see where more work is needed. Even a successful run of every available check can leave parts of a requirement unexamined.

Each stage using these outputs determines whether they suffice for its work. [`docs/architecture.md` § Evaluation definitions](../docs/architecture.md#evaluation-definitions)

- Design uses the expectations and criteria to guide solution choices.
- Conformance alone decides whether actual Acceptance coverage of a particular Design property makes an additional check unnecessary.
- Candidate uses the criteria to guide realization of the solution.
- Evaluation applies the definitions to an identified Candidate and retains the execution evidence. It assesses that evidence against the criteria, reports findings and draws engineering conclusions within the limits of the evidence and the definitions.

## Documentation

For guidance on developing, verifying and maintaining definitions and examining coverage, see [`02.1-acceptance/docs/README.md`](docs/README.md).

To see how far the available definitions meet these responsibilities and which gaps remain, consult [`02.1-acceptance/deliverables/coverage.md`](deliverables/coverage.md).
