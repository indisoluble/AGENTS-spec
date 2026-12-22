# Maintaining Conformance

You can start with a Design choice, a gap in coverage or a finding about an existing check. Developing a definition can reveal that Acceptance already covers part of the work. Establishing or reassessing coverage can expose a distinction that needs a new definition. [`docs/methodology.md` § Developing and maintaining evaluation definitions](../../docs/methodology.md#developing-and-maintaining-evaluation-definitions)

## Identify what Design adds

Could a solution satisfy the accepted specification and still depart from a choice that Design makes binding? Read the selected Design alongside the applicable requirements, constraints and examples. For direct realization, follow the reference to Formulation. Silence about a requirement can indicate a missing solution choice. [`03.0-design/README.md` § Design outputs](../../03.0-design/README.md#design-outputs) · [`02.0-formulation/README.md` § Formulation outputs](../../02.0-formulation/README.md#formulation-outputs)

Establish what the requester authorized, including the applicable version, any adaptations and what remains open to realization. Who must act, under which conditions and exceptions? What is merely permitted or recommended? Use the rationale to understand a prescription. An intended benefit or an illustration alone gives no grounds to require a particular outcome or wording. [`03.0-design/docs/maintaining-design.md` § Specify the selected solution](../../03.0-design/docs/maintaining-design.md#specify-the-selected-solution)

An inherited prescription remains binding within its established scope even where its independent trace to requirements is incomplete. Verify it on that basis. Keep the gap explicit and pursue it with Design without inferring a requirement from the mechanism.

Consider a **hypothetical reporting requirement**. Every reported result must identify the revision checked. Either a full identifier or an unambiguous abbreviation suffices. A second requirement, realized directly, makes reporting successes optional and requires reporting every failure even if a retry succeeds.

Suppose Design requires the agent to capture the full revision identifier when each check starts. For each result it reports, the agent must keep the identifier with the result until reporting and use the full identifier in the report. Grouping results under revision headings is one illustration. A table can realize the same choice. Recovering the identifier from history only at reporting time could satisfy the requirement while missing the prescribed capture step.

Examine how mechanisms work together and with directly realized provisions. Suppose a check fails. The agent edits the work, retries successfully and only then reports the failure in a summary grouped by check name. Checking that the failure appears addresses the directly realized duty. Does grouping the runs preserve the full identifier captured at the start of the failed run? That question concerns the interaction.

Refer missing or ambiguous solution choices to Design and questions about the specification to Formulation. Show how alternative readings would change a verdict. Record unsettled questions of product intent in Discovery for a requester decision. Leave dependent judgments open and continue independent work. [`01-discovery/deliverables/open-questions.md`](../../01-discovery/deliverables/open-questions.md)

## Determine what Acceptance covers

Examine the applicable Acceptance definitions individually and together. Start with their purpose and actual limits. Try a violation of the Design choice. Which scenario would expose it? Do its fixtures establish the necessary conditions? Which assertion or qualitative criterion would distinguish it, and how has that capability been verified? A link, a planned check or a passing run cannot answer those questions. [`02.1-acceptance/deliverables/coverage.md`](../../02.1-acceptance/deliverables/coverage.md)

When combining judgments, check that their conditions are compatible. If the property concerns an interaction, can you connect the observations to the same events and artifact versions? Two sound judgments about different executions can leave that interaction open.

- **No additional property.** Direct realization alone calls for no complementary check and leaves nothing to omit. Refer gaps in requirements-derived coverage to Acceptance.
- **Sufficient coverage.** Conformance alone can justify omitting otherwise applicable complementary verification. For each omission, record the property, the applicable Acceptance criteria and their versions, and why they suffice under the relevant conditions.
- **Partial coverage.** Identify the exact condition or distinction still unverified and develop complementary verification for it.
- **Missing or uncertain coverage.** Give no credit for an unsupported capability. Develop the applicable complementary checks and explain any remaining gaps and limitations.

In the [reporting example](#identify-what-design-adds), refer any gap in checking the duty to report failures to Acceptance. Now suppose the summary includes both the failure and the successful retry. Reporting the success is optional. Once reported, it too must identify the revision checked.

Suppose one Acceptance criterion checks the failed result and another checks the retry. Each separately establishes whether the identifier is a full match, an unambiguous abbreviation or wrong. Either of the first two satisfies the requirement. Only the full match satisfies Design.

If both definitions assess the same pair of runs across the edit and match each result to its own revision, Conformance can cite those versions of the two criteria to justify omitting duplicate checks of full identifiers for that pair. Together they already establish whether both identifiers are full matches. The overall Acceptance verdict alone would lose that distinction.

If only the retry criterion distinguishes the forms, define the missing check for the failure. An existing observation of the report may support this additional assessment. Simply capturing the report establishes no such distinction. Even the two detailed judgments together leave open when the agent obtained the identifiers, whether it retained them and what the contract instructed it to do.

Make the extent and limits of coverage clear with the definitions and justifications. Neither a separate disposition for every provision nor a traceability matrix is required. [`docs/architecture.md` § Evaluation definitions](../../docs/architecture.md#evaluation-definitions)

## Check a mechanism and its interactions

Before Candidate realizes the affected part, identify the additional properties and establish expectations and applicable criteria wherever Acceptance coverage is insufficient. Derive them from Design and the applicable specification independently of Candidate wording. Implement the executable checks and automated assertions, drawing on shared engine facilities where needed. Follow [`docs/methodology.md` § Test-first iteration](../../docs/methodology.md#test-first-iteration) for automation scope and the timing of implementation and execution.

When inspecting the [reporting mechanism](#identify-what-design-adds), ask whether the instructions require capture at the start of each check. Must the agent keep each result it reports linked to its revision until reporting? Allow any wording that preserves those duties.

Here the failure still awaits reporting, so its association must survive the retry. A qualified reviewer can examine whether grouping by check name could cause the summary to attribute the failure to the retry's revision. If the agent had already reported the failure, the retry would impose no further retention duty.

If a tool supplies the identifier, an integration check can establish which revision it supplies at the start. To assess agent conduct, use a scenario with the two runs across an edit. Choose distinct revisions and keep the check name the same. An automated assertion can compare recorded capture events with the start of each run. Follow the association through to the report. A correct final identifier alone cannot establish timely capture.

Work out the expected judgments from Design independently of the check. Try two short instruction samples that prescribe the same timing but use different report layouts. Both should pass the timing criterion. A sample allowing capture only at reporting time should fail it. For a behavioral check, try controlled observations of timely capture, late capture and a history that cannot establish the order. Leave the last judgment open.

Verify the definition without the actual Candidate or integrated execution. Check indirect dependencies too. A fixture can supply a controlled history of both runs. Requiring Evaluation's evidence layout to interpret it would introduce a prohibited dependency. [`docs/architecture.md` § Direction of stage references](../../docs/architecture.md#direction-of-stage-references)

## Follow changes through checks and omissions

Maintain each definition's direct relationships to the prescriptions, requirements and constraints that justify it. Preserve their scope, versions and qualifications. Follow references in both directions and look for implicit assumptions. A fixture with one result per check name, for instance, can hide the effect of a new retry rule. [`docs/methodology.md` § Canonical knowledge ownership](../../docs/methodology.md#canonical-knowledge-ownership)

Revisit affected definitions and omissions when Design, the specification, Acceptance coverage, fixtures, observations or assessment capabilities change. If a revised Acceptance criterion now reports only whether the revision is identifiable, the [earlier justification](#determine-what-acceptance-covers) for omitting the full-identifier check no longer holds for that result. Develop the missing verification and make any remaining gap explicit.

If Design replaces capture at the start with recovery from run history, retire the capture expectation within the scope of the replacement. Check whether the history preserves both runs across an edit. Reconsider the interaction with summarization and retain any still-applicable full-identifier checks or justified omissions. The attribution requirement survives. Preserve the earlier decision, rationale, criteria and evidence limits so readers can interpret earlier findings under the original choice.

When combining Conformance checks, verify that the result still detects each relevant violation, including ones that arise only in combination. Keep independently derived expectations with their owners even when they concern the same report. [`docs/methodology.md` § Assessing collective coverage](../../docs/methodology.md#assessing-collective-coverage) · [`docs/methodology.md` § Changing established engineering knowledge](../../docs/methodology.md#changing-established-engineering-knowledge)

## Investigate a discrepancy

Could a faithful realization produce the reported result? Rejecting a table because it lacks revision headings can reveal a check that enforces an illustration. A pass despite late capture can expose a criterion that examines only the report. If the definition requires timing evidence, distinguish a method unable to supply it from a gap in one execution. [`docs/methodology.md` § Verifying a definition](../../docs/methodology.md#verifying-a-definition)

Trace apparently conflicting judgments to their sources and conditions. A valid abbreviation can satisfy the requirement and violate the selected Design. If two Conformance checks disagree about the same layout, compare the prescriptions and versions each relies on. Take incompatible prescriptions to Design, as well as cases where faithful realization could still defeat a requirement.

Refer a realization mismatch to Candidate, an Acceptance deficiency to Acceptance, an execution or assessment problem to Evaluation and a reusable facility defect to the engine owner.

Preserve the relevant conditions, observations, criteria and evidence limits where the responsible owner can investigate independently. Keep the cause open when the evidence cannot distinguish explanations. Within authorization, correct Conformance deficiencies, verify the correction against the finding and recheck affected coverage and omissions. [`docs/methodology.md` § Investigating and addressing findings](../../docs/methodology.md#investigating-and-addressing-findings)
