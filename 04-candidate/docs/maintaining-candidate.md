# Maintaining Candidate

## Realize the selected solution

Use this practice to develop, revise, verify or reconsider any part of the five-file package. Start with the question at hand and move among these concerns as needed. You can work alone or with others, with or without AI assistance. The requester retains sole engineering decision authority. [`docs/methodology.md` § Recording and respecting decisions](../../docs/methodology.md#recording-and-respecting-decisions)

### Establish what to realize

For a first increment, choose a part of the selected solution small enough to follow its effects. Include the provisions it interacts with. You can begin without a contract or clause mapping. [Observations without the contract](#investigate-agent-and-tool-capabilities) can help when feasible and informative. For maintenance, ordinarily start with the existing realization and the finding, changed foundation or possible simplification that prompted review.

In either case, identify what Design prescribes, how the parts fit together and which details it leaves to you. Check what your authorization covers. Selection alone grants no implementation permission. [`03.0-design/README.md` § Design outputs](../../03.0-design/README.md#design-outputs)

Check the solution against the applicable requirements, constraints and accepted examples. Where Design relies directly on a Formulation provision, use it. A reference covering a group of provisions can suffice. Silence alone cannot distinguish deliberate reliance from an omission. If a requirement is unaddressed, ask Design how to meet it.

Use the current specifications without reconstructing approval history. Read prescriptions with their rationale and apply each constraint within its scope. A restriction on method selection, for example, need not become an instruction to agents. [`docs/architecture.md` § Design and realization](../../docs/architecture.md#design-and-realization)

**Hypothetical reporting example.** Suppose Formulation requires each reported result to identify the revision checked, in full or by an unambiguous abbreviation. A second requirement makes reporting successes optional and requires reporting every failure, even if a retry succeeds.

Design relies directly on the second requirement. For the first, Design specifies a mechanism. The agent captures the revision when each check starts and keeps each result it reports linked to that revision until reporting. Grouping results under revision headings is only an illustration. [`03.0-design/docs/maintaining-design.md` § Specify the selected solution](../../03.0-design/docs/maintaining-design.md#specify-the-selected-solution)

Try stating who must, should or may do what, when and under which conditions and exceptions. If plausible readings lead to different actions, or two provisions require incompatible actions, show the distinguishing situation to the owner. Take solution questions to Design, required outcomes to Formulation and unsettled intent to Discovery and the requester. Resolve consequential doubts about status, scope or authority with the responsible owner before relying on a provision. Continue independent work while the question remains open. [`docs/methodology.md` § Progressive refinement](../../docs/methodology.md#progressive-refinement)

### Work with test-first evaluation

Coordinate timing for the part you are developing. Acceptance establishes expectations and applicable criteria before Design selects how to address the requirement or constraint. Before you realize the relevant part, Conformance identifies additional Design properties and establishes how to verify them wherever actual Acceptance coverage falls short. A colleague can tell you the criteria are in place, or you may have established them yourself. No readiness record or approval step is needed. [`docs/methodology.md` § Test-first iteration](../../docs/methodology.md#test-first-iteration)

Base the realization on Design and applicable upstream knowledge. You can use an accepted Formulation example even if it also serves as a test. Keep the work independent of Acceptance, Conformance and Evaluation artifacts, including definitions, fixtures, resources, helpers, grading procedures and evidence layouts. Even if you wrote a test, avoid tailoring instructions to its wording or fixtures. If feedback suggests a duty found only in a test, investigate the gap upstream.

Every example in the accepted specification becomes a test. Acceptance and Conformance automate wherever reasonably and technically feasible. Within that scope they implement each executable check as soon as technically feasible, even before it can run meaningfully. Evaluation exercises applicable checks as early as feasible and frequently during development. Where judgment is needed, a qualified person assesses the evidence against predefined qualitative criteria. [`docs/methodology.md` § Adequate validation](../../docs/methodology.md#adequate-validation)

For missing behavior, begin with the applicable executable test wherever technically feasible. For instance, coordinate a run against the existing realization before your edit. Evaluation must confirm that the initial failure is due to the missing behavior. An unavailable implementation, failed infrastructure or missing observation alone cannot show that the behavior is absent. If the expectation is already met, do not manufacture a failure or change the contract for that reason alone.

Work from the communicated observations, conditions and evidence limits. If a report omits a failure after a successful retry, how did the instructions handle results across attempts? Look for a correction that works for the whole class of situations. [Investigate the finding](#investigate-findings-and-reconsider) if the cause is uncertain.

### Decide how to express the solution

Write instructions the agent can apply when it must act. Keep conditions and exceptions close to the duties they qualify. Implement enough to realize the selected solution for the increment, including cases the available checks might miss.

Within implementation authorization, you may rephrase, simplify or reorganize instructions, including making them less explicit, if the result adequately preserves the selected solution, required behavior, readability, usability and applicable constraints. Such wording choices need no separate requester review or decision record.

That discretion ends where a change would alter a requirement, constraint, binding mechanism or consequential assumption, introduce a duty or restriction, or settle an open product question. Resolve such changes with the responsible owner and obtain the necessary requester decision and authorization first. [`03.0-design/docs/decisions.md` § Selected design and retained decisions](../../03.0-design/docs/decisions.md#selected-design-and-retained-decisions)

One way to express the [hypothetical reporting provisions](#establish-what-to-realize) is to put capture first.

> When each check starts, capture the revision being checked. Report every failure, even if a retry succeeds. You may report successes. Keep each result you report linked to its captured revision until you report it. Identify that revision for each reported result in full or by an unambiguous abbreviation.

Read the proposed wording and any existing text in a case where a duty applies and one where a permission or exception matters. “Include the revision in each reported result” alone allows capture too late. “Report each result with its revision” makes success reports compulsory.

Consider what you can simplify. You might add the capture duty and remove redundancy in one edit. A wider reorganization can be easier to verify separately.

Before dropping “until you report it”, find where the remaining text still requires retention for that long. If you leave the actor implicit, how easily can readers tell who must act? Repetition can help when it puts a condition where the agent needs it. [Check the combined effect](#trace-the-realization-in-both-directions) and [recheck the guarantees at risk](#verify-and-judge-the-evidence).

### Keep the contract self-contained and portable

Read the contract on its own. [PR1](../../02.0-formulation/deliverables/baseline.md#established-product-requirement) requires complete operative instructions independent of guides, bridge policy and engineering documents. Under [R5](../../02.0-formulation/deliverables/baseline.md#r5), every generic operating duty must be recoverable from the file alone.

Discovery records later requester conclusions about behavior that may need no instruction, accessibility for junior developers, exceptional clarification of recognized methods and the role of the guides. Pending reconciliation with the accepted specification, those conclusions alone do not authorize leaving a required instruction unstated. Design's existing method-reference and inquiry rules still apply. [`01-discovery/deliverables/open-questions.md` § December 2026 Candidate review](../../01-discovery/deliverables/open-questions.md#december-2026-candidate-review) · [`03.0-design/deliverables/methods-and-references.md` § Principles and reference boundaries](../../03.0-design/deliverables/methods-and-references.md#principles-and-reference-boundaries)

Measure the whole delivered `AGENTS.md` in UTF-8 bytes after normalizing CRLF and remaining CR to LF, with no other changes. Above the strongly preferred target of about 24,000 bytes, review compression first. Remove genuine redundancy and low-value explanation before compressing core controls. Preserve useful spacing, headings and every operative duty. Excess is exceptional and acceptable only where further reduction would materially compromise normative fidelity or human comprehensibility. [`02.0-formulation/deliverables/baseline.md` § Portability and standing-context qualifications](../../02.0-formulation/deliverables/baseline.md#portability-and-standing-context-qualifications)

In each applicable configuration, check the actual combined provider and project instruction-loading limits and leave meaningful headroom for directory instructions and other context. The byte count measures text size. Actual resource use, compatibility and token savings need separate evidence. Acceptance of the nine earlier wording compromises covers only those choices. It establishes neither losslessness nor behavioral equivalence for further reductions. [`03.0-design/deliverables/delivery-and-portability.md` § Keeping the contract portable](../../03.0-design/deliverables/delivery-and-portability.md#keeping-the-contract-portable) · [`03.0-design/deliverables/delivery-and-portability.md` § Current wording trade-offs](../../03.0-design/deliverables/delivery-and-portability.md#current-wording-trade-offs)

### Trace the realization in both directions

Old and new wording can share an omission. Compare the package with the complete applicable solution.

- **From the solution.** Locate the expression of each prescription, integration choice and directly realized provision. Check actors, duties, recommendations, permissions, timing, scope, conditions and exceptions. Does each provision retain its force wherever it applies?
- **From the files.** Find the basis for each consequential instruction, restriction, assumption, bridge behavior and explanation. Can you distinguish an authorized realization choice from an added rule? Does an explanation present an illustrative layout as compulsory?

Read the provisions together. In the [reporting example](#establish-what-to-realize), suppose a check fails on revision A and the retry succeeds on B before the failure is reported. The association with A must survive the retry. A summary grouped by check name could hide it. Vary the trigger, timing or permission and check the combined effect. If the failure was already reported, the retry imposes no further retention for that report. If the agent also reports the success, that result must identify B.

Maintain the actual relationships in engineering knowledge, outside the consumer files. One clause may serve several prescriptions and one prescription may rely on several clauses. Follow references and search for identifiers, headings and related terms. Look for implicit assumptions too, such as the summary relying on earlier results still being available. A temporary comparison can help with a large rewrite. No permanent matrix or universal clause identifiers are needed. [`docs/methodology.md` § Canonical knowledge ownership](../../docs/methodology.md#canonical-knowledge-ownership)

For existing clauses, the transitional index can help locate Design choices and accepted intent. Preserve its mappings, gaps, qualifications and evidence limits pending verified redistribution. An incomplete trace leaves an established prescription binding within its scope. A correspondence proves neither historical derivation nor satisfaction. Links to evaluation stages are navigation only. [`docs/contract-traces.md` § Contract clause index](../../docs/contract-traces.md#contract-clause-index) · [`docs/decisions.md` § Engineering relationships and transitional indexes](../../docs/decisions.md#engineering-relationships-and-transitional-indexes)

### Investigate agent and tool capabilities

In initial development, observe how agents act **without supplying `AGENTS.md`** where feasible and informative. Installing a literally empty file would create a different condition. These observations can reveal likely difficulties. They are optional and cannot determine required behavior. An agent that already identifies revisions may still lose an association when the full contract also calls for a summary.

Check what authoritative documentation says the provider or IDE supports, what the effective configuration enables and what agents actually do. Check dates, versions and applicability to the interface in use. AI-assisted Internet research can help locate sources.

A documented approval option may be disabled or unavailable in another environment. If a sandbox prevents a push, that establishes enforcement in those circumstances. Whether the agent recognized the authorization boundary is a separate question. For instruction discovery and inclusion, see [`04-candidate/docs/delivery.md` § Diagnose a delivery or loading issue](delivery.md#diagnose-a-delivery-or-loading-issue).

Ask what happens if the capability changes or disappears. One success cannot justify leaving a duty to the environment. If reliance would change a consequential assumption, take it to Design. Preserve [self-containment](#keep-the-contract-self-contained-and-portable). Match the investigation to the consequences of relying on the capability. Record consequential findings with the tool, version or date and conditions so a change can prompt reconsideration. No inventory, score or fixed number of runs is required.

### Verify and judge the evidence

Match verification to the claim. Compare meaning for fidelity. Use executable checks where feasible for links, headings, bridge targets and byte counts. Examine what readers can do with the guides. Choosing a phrase or heading order does not itself make it an evaluation objective. These checks on implementation quality create no Candidate-owned evaluation definitions. Acceptance and Conformance own the definitions. Evaluation integrates them and assesses the evidence. [`docs/architecture.md` § Evaluation definitions](../../docs/architecture.md#evaluation-definitions)

For behavioral claims, use observations under relevant conditions, including findings communicated by Evaluation. Compare behavior with and without the contract, or before and after an edit, to look for improvements or regressions. Attribute a difference to the instructions only when conditions are sufficiently comparable and the evidence distinguishes their effect from plausible alternatives. Behavior can vary even with similar inputs. Consider other instructions, configuration and execution circumstances. Leave unsupported causes open.

**What did the check establish?** Coverage describes what can be assessed. A run may never exercise a covered condition. Capturing a report leaves its meaning to be assessed. A pass for correct attribution alone cannot establish timely capture, completeness of the realization, satisfaction of all requirements or general effectiveness.

**What still applies?** For each claim, compare the artifact versions, criteria, configuration and observations behind the earlier judgment with the circumstances now. A wording change can leave earlier verification of an unchanged bridge path valid. Earlier observations of agent behavior alone cannot establish the effect of the new wording.

Tell the evaluation owners what changed so they can reassess coverage, execution and comparability. Selection of cases around particular clauses can bias conclusions about broader behavior. If a provisional criterion follows an edited clause, a pass can mask a change in what counts as correct.

Preserve the reported basis and limits of earlier findings when reusing evidence. For the legacy cases provisionally maintained by Conformance, the original criteria, provenance and evidence limits remain in force. Independent expectations must come from the accepted specification or selected Design, as applicable. The existing dependency exceptions give Candidate no additional inputs. [`docs/architecture.md` § Direction of stage references](../../docs/architecture.md#direction-of-stage-references)

Check for regressions as far as the effects of the change extend. If behavior appears to have regressed, investigate the change, the evidence and any differences in circumstances. Leave run selection, repetition and resource measurement to their owners. Limited resources can narrow the evidence available. All Automation and validation obligations stand. Report failed, unavailable or omitted checks and what remains unverified. [`docs/methodology.md` § Adequate validation](../../docs/methodology.md#adequate-validation)

### Investigate findings and reconsider

**Could a faithful realization produce the reported outcome?** Suppose a check failed on revision A, a retry succeeded on B and the report attributed the failure to B. What establishes which revision each run checked, when the agent captured it and which instructions applied? The report alone may leave all three questions open.

- If the contract omits the prescribed capture timing, correct that defect within authorization. Whether it caused the observed error may still be unclear.
- If agents overlook a faithful instruction, try another permitted placement, emphasis or phrasing. For example, put the capture instruction where agents start checks. Take missing or inadequate provisions to Design as soon as proportionate investigation calls the solution into question.
- If a check cannot distinguish timely capture from a later lookup, raise the limitation with the owner of the definition. If the necessary observation is missing from this run, raise the evidence gap with Evaluation. Keep the cause open when evidence is inconclusive and identify what could settle it.

**What does the environment prevent?** If a continuous integration service starts the check, clarify any doubt about the mechanism's scope with Design. A start notification might supply the revision in time. Suppose instead that the mechanism applies, the service chooses the revision at the start and the agent cannot obtain it through any available channel until the check ends. A later lookup could support accurate reporting, but timely capture is infeasible there.

Distinguish difficulty from a demonstrated limit. For example, exceeding the preferred size target calls for compression review. Even actual truncation of one draft need not rule out a shorter faithful realization. If a constraint prevents faithful realization, record how it does so and under which conditions. Take that finding to Design and the requester. A finding cannot change a decision, and temporary infeasibility does not withdraw it.

Communicate observations, conditions and evidence limits with [upstream questions](#establish-what-to-realize) so their owners can investigate without Candidate or evaluation artifacts. Verify any correction against the original finding and applicable criteria, and recheck affected guarantees. [`docs/methodology.md` § Investigating and addressing findings](../../docs/methodology.md#investigating-and-addressing-findings)

### Follow changes through the package

Follow the effects of an edit as far as they extend. A contract change can affect a guide's examples or what fits alongside other instructions. A bridge change can affect installation and loading advice. Check the affected files and reader paths, update them within authorization and track known realization defects and their remediation status. [`04-candidate/docs/consumer-guides.md`](consumer-guides.md) · [`04-candidate/docs/delivery.md` § Verify delivery by context](delivery.md#verify-delivery-by-context)

As part of completing each bounded increment, integrate what you learned with the affected knowledge at each owner. Update relationships and references as their foundations change. Keep the package consistent or record what remains inconsistent. Identify unresolved limitations and work outside the increment or authorization. If existing work stands, preserve the conditions of that conclusion where they matter. [`docs/methodology.md` § Consolidating engineering knowledge](../../docs/methodology.md#consolidating-engineering-knowledge)

Preserve consequential relationships, reasons and evidence even when a clause or mechanism is retired. Distinguish a replacement from explicit withdrawal by the requester without replacement. Retain the original scope, any successors and what still applies. [`docs/methodology.md` § Changing established engineering knowledge](../../docs/methodology.md#changing-established-engineering-knowledge) · [`docs/conventions.md` § Decision records](../../docs/conventions.md#decision-records)

## One practice with selected TDD techniques

**Context.** During the December 2026 Candidate review, independent examinations found too little guidance on initial realization, fidelity to the whole solution and test-first participation. A further investigation supported one integrated practice and found no demonstrated need for another evaluation-definition owner or dependency path. Checks exercise particular situations, agent behavior varies and compact wording can quietly weaken a rule.

**Decision.** The requester chose one principal practice, *Realize the selected solution*, for initial development, modification, correction, verification, deliberate simplification, reconsideration and maintenance of all five files. Separate practices for initial work and revision would repeat the same reasoning about foundations, discretion and evidence. Cucumber's reference behavior-driven development (BDD) remains the governing methodology.

Kent Beck describes a programming workflow for test-driven development (TDD) in [Canon TDD](https://newsletter.kentbeck.com/p/canon-tdd). Programmers take one scenario at a time from an evolving list, write a failing executable test and change the code so the new and previous tests pass. Refactoring is optional and follows that work.

Candidate works from the selected solution while other stages own the tests. The requester recommended applying selected techniques in proportion to the work. Work in coherent increments, implement enough to meet the applicable expectations, use feedback to improve the realization, consider simplification and check for regressions.

**Status.** Accepted. The practice incorporates the earlier [wording discretion decision](#decide-how-to-express-the-solution). Design retains its history. [`03.0-design/docs/decisions.md` § Selected design and retained decisions](../../03.0-design/docs/decisions.md#selected-design-and-retained-decisions)

**Consequences.** Judge sufficiency against the selected solution. Combine simplification with a behavior change or separate them when that helps verification. The adaptation imposes no test list, development cycle, checkpoint or intermediate artifact and prescribes nothing for agents using the contract. Reconsider the choice if one practice obscures materially different work. [`docs/methodology.md` § Selecting complementary engineering practices](../../docs/methodology.md#selecting-complementary-engineering-practices) · [`docs/architecture.md` § Independence between engineering and product](../../docs/architecture.md#independence-between-engineering-and-product)
