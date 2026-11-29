# Cross-stage traceability and evidence

## Reading a reference

Read a cross-stage reference according to the question it answers. A link can serve more than one purpose.

| Relationship | Question it answers | Example |
| --- | --- | --- |
| Authority dependency | Which source governs this decision, and within what scope? | An accepted requirement constrains mechanism selection. Its conditions and exceptions apply to the design choice. |
| Traceability relationship | Which items are connected, and what does the connection establish? | A clause-index entry connects a contract clause to its mechanism and supported intent. The link records that correspondence without granting product acceptance to the mechanism. |
| Navigation reference | Where should the reader go next? | A stage README points to a case or a specification. A moved destination calls for a link correction. |

## Tracing a requirement and its evaluation

Trace a claim in two steps. First identify the versioned source that justifies the criterion and the conditions the definition can distinguish. Then identify the Candidate, what was actually observed, and the criterion and assessment used for that run. The first trace describes prospective coverage. The second supports a conclusion only for the conditions exercised. A requester decision can establish a requirement before either trace exists.

| Relationship | What to retain |
| --- | --- |
| Objective or constraint → proposal → accepted behavior | Discovery keeps sources, uncertainty, and decision links. The Formulation baseline ([`02.0-formulation/deliverables/baseline.md`](../02.0-formulation/deliverables/baseline.md)) keeps accepted wording, conditions, exceptions, any expressly accepted defining examples, and a link to [`02.0-formulation/docs/acceptance-record.md`](../02.0-formulation/docs/acceptance-record.md). Preserve provisional IDs and unresolved aspects. Link replacements without erasing earlier status. |
| Accepted intent → design → contract | Shared engineering links accepted intent and its Design mechanism to implementation through the clause index ([`docs/contract-traces.md` § Contract clause index](contract-traces.md#contract-clause-index)). Inherited design without independently accepted intent retains its design authority and trace gap. PR1 permits direct artifact inspection without inventing an intermediary mechanism. Trace metadata stays outside consumer text. |
| Accepted requirement → Acceptance definition | Identify the Formulation rule and version, conditions, constraints and any expressly accepted defining example. Acceptance owns the criterion, method, coverage and limitations independently of the chosen mechanism. |
| Design prescription → Conformance definition | Identify the mechanism and version, applicable requirements and Acceptance coverage considered. Keep a versioned link to the Acceptance criterion for any check omitted as redundant. A change to its coverage reopens that decision even if every prior run passed. |
| Legacy clause → provisional definition | For the existing cases, retain the actual source clause and version, case, technical assertions and rubric. Trace a fixture's application rules separately. A clause-to-mechanism correspondence does not establish independent derivation of the case from Design. |
| Candidate and expectation → observation → review | Run bundles identify candidate bytes/digest, case, settings, observations, assertions, and applicable rubric. Requirements-led claims also identify the accepted requirement/expectation and evaluator versions in a review reference or run-associated record. Retain failed, pending, inconclusive, and unexercised distinctions. |
| Finding → responsible owner | Evaluation records the finding, uncertainty and evidence. Identify the observation, criterion, implementation, or decision called into question and keep insufficient evidence explicit. See [`docs/changing-the-contract.md` § Route a finding](changing-the-contract.md#route-a-finding) for the handoff. |

To interpret older example references, resolve the identifiers in [`02.0-formulation/deliverables/example-coverage.md` § Historical example IDs](../02.0-formulation/deliverables/example-coverage.md#historical-example-ids). Use exact IDs, targets, and applicable versions when recording a trace. Shared terminology alone proves no trace link.

### Current traceability gaps

Discovery distinguishes open product outcomes from requester conclusions awaiting requirements review. The Formulation baseline contains no expressly accepted defining examples. For an inherited prescription with a missing requirement trace, retain the qualification until the authorized owner substantiates the relationship or explicitly accepts its limits. [`01-discovery/deliverables/open-questions.md`](../01-discovery/deliverables/open-questions.md) · [`docs/contract-traces.md` § Contract clause index](contract-traces.md#contract-clause-index)

Acceptance records the gaps against the product baseline. Conformance traces the disputed legacy criteria to their open product questions and records which dependencies still need adjudication. Evaluation identifies the cases and conditions for which a run can supply evidence. [`02.1-acceptance/deliverables/coverage.md`](../02.1-acceptance/deliverables/coverage.md) · [`03.1-conformance/deliverables/coverage.md` § Criteria awaiting a decision](../03.1-conformance/deliverables/coverage.md#criteria-awaiting-a-decision) · [`05-evaluation/docs/evaluation-model.md` § From a clause to a coverage claim](../05-evaluation/docs/evaluation-model.md#from-a-clause-to-a-coverage-claim)

## What evidence can establish

| Evidence | What it establishes |
| --- | --- |
| Contract-text review | Whether the text expresses intended obligations, permissions, conditions, exceptions, and constraints. PR1 primarily uses standalone artifact inspection. |
| Behavioral evaluation | What agents receiving the identified contract did in the cases run, assessed against assertions and human rubrics. |
| Evaluator tests | Specified machinery behavior for execution, observation, grading, reporting, and failures within the checks run. Agent compliance and the semantic validity of expectations require separate evidence. |

Limit claims to the tools, environments, and behavior actually exercised. [`05-evaluation/docs/evaluation-model.md` § Purpose and evaluation model](../05-evaluation/docs/evaluation-model.md#purpose-and-evaluation-model) explains the suite's coverage, variability between runs, human-review limits, and the evidence needed for causal attribution. Missing evidence remains unverified. Claims about O1/O2 benefits require suitable comparative evidence, representative tasks, and requester feedback where relevant. Textual alignment or evaluator success alone cannot establish them. Human review distinguishes evaluator faults, unsuitable expectations or scenarios, contract defects, agent behavior, and unresolved intent before proposing a change.

A run can exercise a revised Candidate before its expectations have been reviewed. A passing assertion can therefore accompany a stale expectation. A case or rubric edit that changes a criterion or how observations are judged changes the assessment. Earlier conclusions remain tied to the captured Candidate and criteria. They do not transfer to a revised contract or assessment.
