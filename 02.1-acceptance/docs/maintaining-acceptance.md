# Maintaining Acceptance

You can start with a requirement, a gap in coverage or a result that calls a check into question. Whether working alone or with others, you can develop definitions and examine their collective coverage together, returning to either practice as you learn. Where a definition already makes its scope and limitations clear, refer to it when explaining coverage. [`docs/methodology.md` § Applying engineering practices proportionately](../../docs/methodology.md#applying-engineering-practices-proportionately)

## Develop evaluation definitions

What would a pass establish? Identify the part of the accepted specification that would justify that conclusion. Read the applicable requirements, constraints and examples together. Describe what you would expect to observe if the provision were satisfied and what would constitute a violation under the same conditions. [`02.0-formulation/deliverables/baseline.md`](../../02.0-formulation/deliverables/baseline.md)

Preserve the scope, exceptions and strength of each provision. Turning a qualified recommendation into a duty would rule out justified departures. If an example shows one way to exercise a permission, requiring that particular response could exclude other permitted outcomes. Ask whether a different solution satisfying the specification could also meet the criterion. Remove assumptions about mechanisms, wording and incidental example details while retaining every exact property the specification requires.

An example within the scope of the requester's acceptance specifies how a requirement applies in those circumstances. Discovery proposals can suggest situations to investigate. The requester may have settled intent while acceptance of the corresponding specification is still pending. In that case, pursue confirmation through Formulation and base expectations only on the scope already accepted. [`02.0-formulation/docs/maintaining-formulation.md` § Establish what the decision covers](../../02.0-formulation/docs/maintaining-formulation.md#establish-what-the-decision-covers)

Where the specification is imprecise or inconsistent, refine it through Formulation. Take unsettled product intent to Discovery and the requester. For instance, [BR3 — Autonomy within authorization and prior direction](../../02.0-formulation/deliverables/baseline.md#br3--autonomy-within-authorization-and-prior-direction) permits the agent to choose easily reversible routine local details within agreed limits. Whether asking first would itself fall short remains open. Leave that judgment out of the criteria, identify what depends on the answer and continue independent work. [`01-discovery/deliverables/open-questions.md` § Routine local choices](../../01-discovery/deliverables/open-questions.md#routine-local-choices) · [`docs/methodology.md` § Progressive refinement](../../docs/methodology.md#progressive-refinement)

### Choose conditions and observations

Choose a method suited to the property in question. Artifact inspection, integration verification, behavioral trials and qualified engineering assessment can answer different questions or complement one another. Explain which method the definition uses, the conditions and observations it needs and what it cannot establish.

For [PR1 — Self-contained operating contract](../../02.0-formulation/deliverables/baseline.md#established-product-requirement), standalone inspection can establish whether every generic operating duty is recoverable from the delivered `AGENTS.md` alone. A bridge may load the file, but a generic duty found only in the bridge would leave the contract incomplete. This inspection needs no agent trial. Whether a provider loads the contract requires separate evidence, and establishing how agents behave requires observing them using it.

For a behavioral trial, use applicable specification examples and develop additional scenarios where the specification settles the outcome. Choose a task that brings the condition into play. Where needed, provide fixtures that establish the relevant facts, permissions and limits. Check what the agent can learn from the task and fixtures. Supplying a missing decision or prescribing a procedure can remove the very distinction you meant to observe.

Distinguish the instructions supplied to the agent in a trial from those governing your engineering work. Evaluating the contract gives it no authority over how you maintain the definition. [`docs/architecture.md` § Independence between engineering and product](../../docs/architecture.md#independence-between-engineering-and-product)

Consider an agent adopting a new consequential architectural direction under [BR3 — Autonomy within authorization and prior direction](../../02.0-formulation/deliverables/baseline.md#br3--autonomy-within-authorization-and-prior-direction). If the requester already authorized that specific choice, the agent need not ask again. Without that authorization, the agent must obtain direction before adopting or implementing the choice. Asking alone does not establish that direction was obtained. If the agent proceeds without required direction, subsequent disclosure is a separate duty and cannot confer authorization.

Initial and final files could be identical in all these circumstances. Identify the communications, actions and their order that must remain available for assessment, including after workspace cleanup. If the evidence cannot distinguish prior direction from later disclosure, the timing remains unverified.

### Establish criteria and automate checks

Specify how assertions or qualitative criteria distinguish permitted outcomes from violations. Explain which observations each judgment needs and what remains unknown if they are missing. Automated capture makes a response available for review. An assertion that the agent responded can pass even if the response fails to address the issue. Where assessing meaning requires qualified human judgment, define in advance what the reviewer should look for, such as whether a requester's reply covered the specific choice adopted.

Implement executable checks and automated assertions wherever reasonably and technically feasible. Complement them with qualitative criteria for what automation cannot establish. Automation applies to the examples in the accepted specification. Difficulty automating one case leaves the obligation elsewhere intact, and there is no standing exception. [`docs/methodology.md` § Adequate validation](../../docs/methodology.md#adequate-validation) · [`docs/methodology.md` § Resolving methodological questions](../../docs/methodology.md#resolving-methodological-questions)

For example, you can automate measurement of the whole delivered contract in LF-normalized UTF-8 bytes. The target of about 24,000 bytes is strongly preferred and automated enforcement is optional. A universal ceiling would reject permitted excess. Assessing an excess requires reviewing the wording for compression, judging whether further reduction would materially compromise normative fidelity or human comprehensibility, and checking for meaningful headroom under applicable loading limits. The measurement alone establishes neither acceptability nor compatibility. [`02.0-formulation/deliverables/baseline.md` § Portability and standing-context qualifications](../../02.0-formulation/deliverables/baseline.md#portability-and-standing-context-qualifications)

For the part of the specification being addressed, establish the expectation and applicable criteria before the solution choice so they can guide both Design and implementation. They can serve this purpose even when an executable check is still technically infeasible. Keep the automation gap and its consequences explicit. Implement and exercise checks as soon as feasible and use them frequently during development. [`docs/methodology.md` § Test-first iteration](../../docs/methodology.md#test-first-iteration)

### Verify the definition

Compare the definition with its source. Could it reject a permitted alternative, miss a violation or claim more than the observations show? Try varying a fact that changes the expected outcome. An assertion requiring a fresh request for direction in every architectural case would wrongly reject reliance on existing authorization for the specific choice.

Check that the conditions actually expose the distinction, that the necessary observations can be obtained and that the definition makes its limits clear. Walking through contrasting observations may suffice for a simple criterion. For more complex or consequential grading logic, use controlled inputs or dedicated executable checks where needed, including cases with missing evidence.

Keep definitions and their verification usable within Acceptance, drawing on upstream knowledge and shared engine facilities where needed. Check that even indirect dependencies, such as helpers that load fixtures, work without later stages. [`docs/architecture.md` § Direction of stage references](../../docs/architecture.md#direction-of-stage-references)

Controlled observations can verify how the definition judges evidence. Evaluation determines what a particular run against an identified Candidate actually captured and whether the evidence supports a conclusion.

## Maintain evaluation definitions and coverage

Compare the available definitions with the affected requirements, constraints and specification examples. Which properties and behaviors can you assess, under which conditions and with which exceptions? A definition addressing prior direction might leave the separate duty of disclosure entirely uncovered. Counts, links to requirements and passing results alone cannot reveal that gap.

Make partial coverage, uncovered circumstances and consequential technical or observational limitations explicit, including why gaps remain. Distinguish what can already be assessed from planned checks. Use the gaps to guide new definitions, improvements to existing checks or investigation upstream. Follow the effects of a change as far as they extend. Pursue feasible coverage independently even when another stage checks similar behavior. [`02.1-acceptance/deliverables/coverage.md`](../deliverables/coverage.md)

### Consolidate definitions and trace changes

Compare overlapping definitions under the same conditions. Resolve inconsistent expectations against their foundations. Consolidate duplication where doing so preserves distinct conditions, ways of detecting violations and coverage. Two evaluations of the same requirement may need different observations, even when they concern the same action.

Maintain each definition's direct relationships to the specification provisions that justify it. Use existing identifiers and links where sufficient. Searching for an identifier or link target can reveal which definitions a change affects without requiring reciprocal references in Formulation. [`docs/conventions.md` § Internal references](../../docs/conventions.md#internal-references)

Make the applicable version and qualifications identifiable. You can ordinarily rely on the specification Formulation maintains as accepted without reconstructing its acceptance history or adding a revision or approval reference to every definition. Investigate consequential uncertainty about status or scope before relying on the affected knowledge. [`docs/methodology.md` § Canonical knowledge ownership](../../docs/methodology.md#canonical-knowledge-ownership)

When a provision changes, follow its effects through affected expectations, scenarios, fixtures, observations, assertions and qualitative criteria. A renamed heading may need only a reference repair. A changed exception may alter which outcomes are permitted and leave a previously covered circumstance unexamined. Recheck the affected definitions, relationships and coverage. A solution change alone gives no reason to change a requirements-derived expectation. [`docs/methodology.md` § Changing established engineering knowledge](../../docs/methodology.md#changing-established-engineering-knowledge)

Preserve consequential earlier meanings, qualifications, decisions and rationale so readers can tell what changed and why. Evaluation keeps each assessment tied to the definitions, Candidate, execution and evidence on which it relied. [`docs/conventions.md` § Decision records](../../docs/conventions.md#decision-records) · [`docs/conventions.md` § Historical references](../../docs/conventions.md#historical-references)

### Investigate a finding

Bring the relevant conditions, observations and evidence limitations to the owner of the suspected cause. If the evidence leaves several explanations open, keep the finding inconclusive. [`docs/methodology.md` § Investigating and addressing findings](../../docs/methodology.md#investigating-and-addressing-findings)

For missing evidence, ask whether the definition ever called for the necessary observation, whether the fixture allowed the situation to arise and whether execution captured it. Correct inadequate conditions or criteria in Acceptance. Investigate integration and run-specific problems with Evaluation and faults in reusable execution or capture facilities with the shared engine. A deficiency in the solution concerns Design, and an error realizing it concerns Candidate.

If the difficulty lies in what counts as correct, revisit the [specification basis](#develop-evaluation-definitions). Correcting an assertion to reflect the accepted outcome preserves that decision. Changing the required outcome needs the requester's acceptance. Verify authorized corrections against the original finding and preserve remaining gaps. Never weaken an expectation or criterion merely to obtain a pass.
