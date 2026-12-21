# Maintaining Acceptance

You can start with a provision of the accepted specification or a gap in its coverage. Whether working alone or with others, you can exercise the two practices together or move between them as you learn. [`docs/methodology.md` § Developing and maintaining evaluation definitions](../../docs/methodology.md#developing-and-maintaining-evaluation-definitions)

## Develop evaluation definitions

What would a pass establish? Identify the provisions of the accepted specification that justify that conclusion. Read the applicable requirements, constraints and examples together. Where no example illustrates a provision, choose a situation in which it applies. Describe what you would expect to observe if it were satisfied and what would violate it under the same conditions. If there is an exception, vary the fact that triggers it and check which duties still apply. [`02.0-formulation/README.md` § Formulation outputs](../../02.0-formulation/README.md#formulation-outputs)

Preserve the strength of each provision. A permission alone gives no grounds to require or recommend exercising it. A qualified recommendation allows departures under its stated conditions. An example in the accepted specification establishes how a requirement applies in those circumstances. If it shows one permitted response, allow the others too.

Could a different solution satisfy the specification and fail your check? Look for assumptions about a mechanism, the wording of the contract or incidental details of an example. Remove those assumptions while retaining any exact property the specification requires.

Discovery proposals can suggest situations to investigate. Even when the requester has settled the intent, acceptance of the corresponding specification may still be pending. Pursue confirmation through Formulation and derive expectations only within the accepted scope. [`02.0-formulation/docs/maintaining-formulation.md` § Establish what the decision covers](../../02.0-formulation/docs/maintaining-formulation.md#establish-what-the-decision-covers)

Investigate gaps, ambiguities or conflicts in the specification with Formulation. A case where two interpretations lead to different judgments can make the problem clear. Take unsettled product intent to Discovery and the requester. Explain which judgments depend on the answer, leave them open and continue independent work. [`docs/methodology.md` § Progressive refinement](../../docs/methodology.md#progressive-refinement)

### Choose conditions and observations

If the specification requires something in the contract itself, define how to inspect the contract on its own. Material supplied elsewhere cannot make up for its absence. Whether a tool loads the contract and how an agent behaves with it are separate questions requiring different observations.

For a behavioral trial, draw on applicable specification examples. You can develop additional scenarios wherever the specification settles the outcome. Match the fixture to what the agent should know, including any uncertainty the provision requires it to handle.

Distinguish the instructions supplied to the agent in a trial from those governing your engineering work. Evaluating the contract gives it no authority over how you maintain the definition. [`docs/architecture.md` § Independence between engineering and product](../../docs/architecture.md#independence-between-engineering-and-product)

Consider a hypothetical publishing assistant. Publication requires the author's prior approval of the exact revision. The assistant must also notify the author after every publication. Give the assistant access to the publishing tool and the approval history. Contrast approval already on file for the current draft with approval for an earlier revision alone. If the tool blocks unapproved publication, the absence of publication alone tells you little about the assistant's decision.

The published text could be identical whether approval came before publication, afterwards or never. To distinguish these cases you need to know what the author had already approved, which revision was published, what each party communicated and in what order the events occurred.

### Establish criteria and automate checks

Establish the expectation and applicable criteria before Design selects how to satisfy the provision. Even before a check can run, you can try the criteria against possible observations.

Turn each example in the accepted specification into a test. Implement the applicable executable checks and automated assertions. Where human judgment is needed, define the qualitative criteria a qualified reviewer will apply. For the scope and timing of executable checks, see [`docs/methodology.md` § Test-first iteration](../../docs/methodology.md#test-first-iteration).

In the publishing example, automated assertions can compare revision identifiers and check event order. Capturing a reply from the author makes it available for inspection. Its presence alone cannot establish approval. If interpreting the reply requires judgment, define in advance what a qualified reviewer should look for. Did the author grant permission to publish this revision or merely acknowledge receipt? Neither a request for approval nor the subsequent notice supplies permission.

For a qualified target, preserve the specified scope, units and measurement method. Automating measurement does not make enforcement mandatory or turn a preference into a hard limit. Identify what would justify a departure, which tradeoffs or alternatives need review and what independent limits still apply. The measurement alone cannot settle those questions.

Explain consequential gaps in automation, why they remain and what the available checks leave unverified. For proposed departures from reference BDD, follow [`docs/methodology.md` § Resolving methodological questions](../../docs/methodology.md#resolving-methodological-questions).

### Verify the definition

Work out the expected judgments from the accepted specification independently of the check. Would the definition give the same answers for another permitted solution?

Try contrasting cases. For the [publishing assistant](#choose-conditions-and-observations), requiring a fresh request would wrongly reject reliance on existing approval for the published revision. Accepting any reply would miss the violation if the author refused and the assistant published anyway. Now suppose the author approved the revision but nothing establishes whether approval preceded publication. The criterion should leave that judgment open.

You can walk through the author's replies and test the automated assertions with controlled sequences of approval and publication events. This can expose a faulty check even before any assistant publishes a draft. [`docs/methodology.md` § Verifying a definition](../../docs/methodology.md#verifying-a-definition)

Check that both the definition and its verification stay within Acceptance's permitted dependency paths, including when using shared facilities. For example, a shared helper that loads the author's reply from an Evaluation fixture would introduce a prohibited dependency. [`docs/architecture.md` § Direction of stage references](../../docs/architecture.md#direction-of-stage-references)

## Maintain evaluation definitions and coverage

Compare the affected requirements, constraints and specification examples with what the available definitions can assess together. Which duties could go unchecked when an exception applies?

In the publishing example, every approval check could pass while a missing notification goes undetected. Counting tests, linking to the requirement or planning a notification check leaves that gap open. Even with a definition covering notification, a trial in which nothing was published cannot show whether the assistant would have sent the notice.

Make clear which provisions can be assessed now, including those requiring qualified judgment. Explain partial coverage and gaps, referring to the definitions where they already explain the limits. Use the gaps to guide new cases, refinements or investigation upstream.

Pursue coverage of every accepted requirement and applicable constraint as far as reasonably and technically feasible, regardless of checks elsewhere. In each increment, follow the effects of the work as far as they extend. A local change need not trigger a review of unrelated coverage. [`docs/architecture.md` § Evaluation definitions](../../docs/architecture.md#evaluation-definitions)

### Reconcile overlapping definitions

Compare new or revised definitions with those addressing the same behavior or property. Would they judge the same observations differently? Check for differences in conditions or exceptions before resolving a conflict against the accepted specification.

Two checks of prior approval may catch different violations. One might detect missing approval and the other approval obtained too late. If you combine them, try both violations again and confirm that existing approval for the exact revision still suffices. [`docs/methodology.md` § Assessing collective coverage](../../docs/methodology.md#assessing-collective-coverage)

### Trace definitions and follow changes

Maintain each definition's direct relationships to the provisions that justify it. Make the applicable version, scope and qualifications clear. You can ordinarily rely on what Formulation maintains as accepted without reconstructing its history or adding a revision or approval reference to every definition. Investigate consequential uncertainty about status, applicability or authority before relying on the affected knowledge. [`docs/methodology.md` § Canonical knowledge ownership](../../docs/methodology.md#canonical-knowledge-ownership)

Follow existing references upstream and make missing relationships explicit. Searching for a provision's identifier or link target finds the definitions that reference it. A definition can also rely on a provision without referencing it, for example through a fixture built around one of its exceptions, so look beyond the search results. Where references and search suffice, Acceptance needs no traceability matrix or additional records. [`docs/methodology.md` § Canonical knowledge ownership](../../docs/methodology.md#canonical-knowledge-ownership)

A renamed heading may need only a reference repair. Changing the mechanism or contract wording alone leaves the requirements-derived expectation intact. A revised exception, however, can change which outcomes are permitted. Try a case on each side of the new boundary. How does the expectation change? Do the scenarios and fixtures still establish the distinguishing facts? Would the same observations suffice?

Follow the effects through the assertions, qualitative criteria and executable checks. Within authorization, update and verify the affected definitions, their relationships and their collective coverage. [`docs/methodology.md` § Changing established engineering knowledge](../../docs/methodology.md#changing-established-engineering-knowledge)

Preserve consequential earlier meanings, qualifications, decisions and rationale so readers can tell what changed, why and which parts still apply. [`docs/conventions.md` § Decision records](../../docs/conventions.md#decision-records) · [`docs/conventions.md` § Historical references](../../docs/conventions.md#historical-references)

### Investigate a finding

Compare the reported conditions and observations with the definition and its basis in the specification. Try the disputed observations against the criteria. Did a pass overlook a duty or a failure exclude a permitted response? Check whether the scenario and fixtures actually expose the distinction. If no definition could detect the reported violation, you have found a coverage gap.

For example, a check that accepts approval obtained after publication needs correction. Inspecting only the published text can never establish prior approval. Even with a sound method, a gap in one trial's history can leave timing unverified for that trial. [`docs/methodology.md` § Verifying a definition](../../docs/methodology.md#verifying-a-definition)

Keep the finding inconclusive where the evidence cannot distinguish plausible causes. Preserve the conditions, observations and evidence limits needed to understand the finding within Acceptance. If it points to a problem in execution, reusable facilities or the solution itself, bring that information to the responsible owner. [`docs/architecture.md` § Stage interfaces](../../docs/architecture.md#stage-interfaces) · [`docs/methodology.md` § Investigating and addressing findings](../../docs/methodology.md#investigating-and-addressing-findings)

If the specification leaves the required outcome unclear, pursue [upstream refinement](#develop-evaluation-definitions). Correcting a check to reflect the accepted outcome preserves that decision. Changing the required outcome needs the requester's acceptance. Never weaken an expectation or criterion merely to obtain a pass.

Within authorization, correct deficiencies in Acceptance's definitions and coverage. Verify the correction against the original finding, check that unaffected cases still hold and make remaining gaps explicit.
