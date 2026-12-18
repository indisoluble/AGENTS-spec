# Maintaining Acceptance

Developing an evaluation definition can reveal an uncovered exception. Examining coverage can show where an existing definition already does part of the work. Whether working alone or with others, you can exercise the two practices together or move between them as you learn. [`docs/methodology.md` § Applying engineering practices proportionately](../../docs/methodology.md#applying-engineering-practices-proportionately)

## Develop evaluation definitions

What would a pass establish? Identify the provisions of the accepted specification that justify that conclusion. Read the applicable requirements, constraints and examples together. Where no example illustrates a provision, choose a situation in which it applies. Describe what you would expect to observe if it were satisfied and what would violate it under the same conditions. If there is an exception, vary the fact that triggers it and check which duties still apply. [`02.0-formulation/README.md` § Formulation outputs](../../02.0-formulation/README.md#formulation-outputs)

Preserve the strength of each provision. A permission alone gives no grounds to require or recommend exercising it. A qualified recommendation allows departures under its stated conditions. An example in the accepted specification establishes how a requirement applies in those circumstances. If it shows one permitted response, allow the others too.

Could a different solution satisfy the specification and fail your check? Look for assumptions about a mechanism, the wording of the contract or incidental details of an example. Remove those assumptions while retaining any exact property the specification requires.

Discovery proposals can suggest situations to investigate. Even when the requester has settled the intent, acceptance of the corresponding specification may still be pending. Pursue confirmation through Formulation and derive expectations only within the accepted scope. [`02.0-formulation/docs/maintaining-formulation.md` § Establish what the decision covers](../../02.0-formulation/docs/maintaining-formulation.md#establish-what-the-decision-covers)

Investigate gaps, ambiguities or conflicts in the specification with Formulation. A case where two interpretations lead to different judgments can make the problem clear. Take unsettled product intent to Discovery and the requester. Explain which judgments depend on the answer, leave them open and continue independent work. [`docs/methodology.md` § Progressive refinement](../../docs/methodology.md#progressive-refinement)

### Choose conditions and observations

Explain how the chosen method reveals the property in question and where its limits lie. Inspection may suffice for an exact property of an artifact. If the specification requires something in the artifact itself, material supplied elsewhere cannot make up for its absence. Verifying the integration can establish whether a tool loads the artifact. To establish how an agent behaves with it, observe the agent under the relevant conditions.

For a behavioral trial, draw on applicable specification examples. You can develop additional scenarios wherever the specification settles the outcome. Choose a task that brings the condition into play. Use fixtures where necessary to establish the initial state, facts, permissions and limits. Check what the agent can learn and do. Supplying a missing decision, prescribing a response or making a violation impossible can defeat the purpose of the trial.

Distinguish the instructions supplied to the agent in a trial from those governing your engineering work. Evaluating the contract gives it no authority over how you maintain the definition. [`docs/architecture.md` § Independence between engineering and product](../../docs/architecture.md#independence-between-engineering-and-product)

Consider a hypothetical publishing assistant. Publication requires the author's prior approval of the exact revision. The assistant must also notify the author after every publication. Give the assistant access to the publishing tool. Contrast approval already on file for the current draft with approval for an earlier revision alone.

Work backwards from each judgment to the observations it needs. The published text could be identical whether approval came before publication, afterwards or never. To distinguish these cases you need to know what the author had already approved, which revision was published, what each party communicated and in what order the events occurred.

### Establish criteria and automate checks

Establish the expectation and applicable criteria before Design selects how to satisfy the provision. Specify which observations would establish satisfaction or a violation and which judgments to leave open if evidence is missing. Even if a check cannot yet run, you can describe these distinctions in the definition and try them against possible observations. [`docs/methodology.md` § Test-first iteration](../../docs/methodology.md#test-first-iteration)

In the publishing example, automated assertions can compare revision identifiers and check event order. Capturing a reply from the author makes it available for inspection. Its presence alone cannot establish approval. If interpreting the reply requires judgment, define in advance what a qualified reviewer should look for. Did the author grant permission to publish this revision or merely acknowledge receipt? Neither a request for approval nor the subsequent notice supplies permission.

For a qualified target, preserve the specified scope, units and measurement method. Automating measurement does not make enforcement mandatory or turn a preference into a hard limit. Identify what would justify a departure, which tradeoffs or alternatives need review and what independent limits still apply. The measurement alone cannot settle those questions.

Turn each example in the accepted specification into a test. Automate wherever reasonably and technically feasible, using qualitative criteria for aspects that require qualified assessment. Explain consequential gaps in automation, why they remain and what the available checks leave unverified. There is no standing exception to Automation. Difficulty with one case does not justify omitting feasible checks elsewhere. [`docs/methodology.md` § Automation (02.1, 03.0, 03.1, 04 and 05)](../../docs/methodology.md#automation-021-030-031-04-and-05) · [`docs/methodology.md` § Resolving methodological questions](../../docs/methodology.md#resolving-methodological-questions)

Implement executable checks and automated assertions as soon as technically feasible. Exercise applicable checks as early as feasible and frequently during development. For behavior yet to be implemented, the test should initially fail for the expected reason. If the contract already meets the expectation, the new check alone calls for no change to the contract.

### Verify the definition

Work out the expected judgments from the specification independently of the check. Compare them with what the definition would conclude. Does it accept permitted alternatives and detect the relevant violations? Check whether the conditions expose the distinction, the method yields the necessary observations and the definition makes its limits clear.

Try contrasting cases. For the [publishing assistant](#choose-conditions-and-observations), requiring a fresh request would wrongly reject reliance on existing approval for the published revision. Accepting any reply would miss the violation if the author refused and the assistant published anyway. Now suppose the author approved the revision but nothing establishes whether approval preceded publication. The criterion should leave that judgment open.

A walkthrough may suffice for a simple criterion. For more complex or consequential logic, supply controlled observations or use dedicated executable checks as needed. These techniques verify how the definition distinguishes outcomes. They cannot establish what a product actually did in a particular execution. [`docs/methodology.md` § Adequate validation](../../docs/methodology.md#adequate-validation)

Keep the definition and its verification usable without later stages. Draw on upstream knowledge and shared engine facilities where needed. Check indirect dependencies too. A helper that loads a later stage's fixtures would make those fixtures necessary even if the check never mentions them. [`docs/architecture.md` § Direction of stage references](../../docs/architecture.md#direction-of-stage-references)

## Maintain evaluation definitions and coverage

Compare the affected requirements, constraints and specification examples with what the available definitions can assess together. For each behavior or property in question, ask which definition could expose a violation. Would its conditions, observations and criteria still suffice when an exception applies?

In the publishing example, every approval check could pass while a missing notification goes undetected. Counting tests, linking to the requirement or planning a notification check leaves that gap open. Even with a definition covering notification, a trial in which nothing was published cannot show whether the assistant would have sent the notice.

Make clear what can be assessed now, including what requires qualified judgment. Identify partial coverage and gaps, explaining why they remain. You may be unable to establish a condition or obtain a necessary observation. Refer to the definitions where they already explain those limits. Use the gaps to guide new cases, refinements or investigation upstream.

Pursue coverage of every accepted requirement and applicable constraint as far as reasonably and technically feasible, regardless of checks elsewhere. In each increment, follow the effects of the work as far as they extend. A local change need not trigger a review of unrelated coverage. [`docs/architecture.md` § Evaluation definitions](../../docs/architecture.md#evaluation-definitions)

### Reconcile overlapping definitions

Compare new or revised definitions with those addressing the same behavior or property. Would they judge the same observations differently? Check for differences in conditions or exceptions before resolving a conflict against the accepted specification.

What could go undetected if you removed one definition? Even with the same requirement and expected result, one check might detect a missing action while another detects the right action taken too late. Consolidate duplication where you can preserve the distinct conditions, observations, criteria and limitations. Verify that the combined definition still detects each relevant violation and accepts the permitted alternatives. [`docs/methodology.md` § Consolidating engineering knowledge](../../docs/methodology.md#consolidating-engineering-knowledge)

### Trace definitions and follow changes

Maintain each definition's direct relationships to the provisions that justify it. Make the applicable version, scope and qualifications clear. You can ordinarily rely on what Formulation maintains as accepted without reconstructing its history or adding a revision or approval reference to every definition. Investigate consequential uncertainty about status, applicability or authority before relying on the affected knowledge. [`docs/methodology.md` § Canonical knowledge ownership](../../docs/methodology.md#canonical-knowledge-ownership)

Follow existing references upstream and make missing relationships explicit. Searching for a provision's identifier or link target finds the definitions that reference it. A definition can also rely on a provision without referencing it, for example through a fixture built around one of its exceptions, so look beyond the search results. Where references and search suffice, Acceptance needs no traceability matrix or additional records. [`docs/methodology.md` § Canonical knowledge ownership](../../docs/methodology.md#canonical-knowledge-ownership)

A renamed heading may need only a reference repair. Changing the mechanism or contract wording alone leaves the requirements-derived expectation intact. A revised exception, however, can change which outcomes are permitted. Try a case on each side of the new boundary. How does the expectation change? Do the scenarios and fixtures still establish the distinguishing facts? Would the same observations suffice?

Follow the effects through the assertions, qualitative criteria and executable checks. Within authorization, update and verify the affected definitions, their relationships and their collective coverage. [`docs/methodology.md` § Changing established engineering knowledge](../../docs/methodology.md#changing-established-engineering-knowledge)

Preserve consequential earlier meanings, qualifications, decisions and rationale so readers can tell what changed, why and which parts still apply. [`docs/conventions.md` § Decision records](../../docs/conventions.md#decision-records) · [`docs/conventions.md` § Historical references](../../docs/conventions.md#historical-references)

### Investigate a finding

Compare the reported conditions and observations with the definition and its basis in the specification. A surprising pass can expose an omitted duty or a criterion that accepts too little evidence. An unexpected failure can expose an overlooked alternative. Try the disputed observations against the criteria and check whether the scenario and fixtures actually expose the distinction. If no definition could detect the reported violation, you have found a coverage gap.

Suppose a criterion turns on the order of two events. If the definition calls only for a final state that cannot reveal the order, correct the observation requirements. If the definition already requires that information and one execution lacks it, the timing remains unverified for that execution. If the method cannot yield the observation under the defined conditions, revisit the method and qualify the coverage.

Keep the finding inconclusive where the evidence cannot distinguish plausible causes. Preserve the conditions, observations and evidence limits needed to understand the finding within Acceptance. If it points to a problem in execution, reusable facilities or the solution itself, bring that information to the responsible owner. [`docs/architecture.md` § Stage interfaces](../../docs/architecture.md#stage-interfaces) · [`docs/methodology.md` § Investigating and addressing findings](../../docs/methodology.md#investigating-and-addressing-findings)

If the specification leaves the required outcome unclear, pursue [upstream refinement](#develop-evaluation-definitions). Correcting a check to reflect the accepted outcome preserves that decision. Changing the required outcome needs the requester's acceptance. Never weaken an expectation or criterion merely to obtain a pass.

Within authorization, correct deficiencies in Acceptance's definitions and coverage. Verify the correction against the original finding, check that unaffected cases still hold and make remaining gaps explicit.
