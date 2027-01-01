# Maintaining Candidate

## Realize the selected solution

Use this practice for any part of the five-file package. Start with the question at hand and move among the concerns below as needed. You can work individually or with others, with or without AI assistance.

### Establish what to realize

For a first increment, choose a small part of the solution, such as one decision an agent faces. Include the provisions that interact in that situation. You can begin without a contract or clause mapping. [Observing agents without the contract](#investigate-agent-and-tool-capabilities) can reveal where they need help. For maintenance, ordinarily start with the existing realization and the reason to reconsider it.

Read Design's prescriptions with their rationale. Who must, should or may do what, when and with what information? Distinguish binding choices from illustrations and details left to you. Check what the requester has authorized. The requester alone makes engineering decisions, and selecting a solution does not authorize its implementation. [`03.0-design/docs/maintaining-design.md` § Specify the selected solution](../../03.0-design/docs/maintaining-design.md#specify-the-selected-solution) · [`docs/methodology.md` § Recording and respecting decisions](../../docs/methodology.md#recording-and-respecting-decisions)

Compare the solution with the applicable requirements, constraints and accepted examples in Formulation. Where Design relies directly on a provision, use it at its stated strength and within its scope. A reference covering several provisions can suffice. Silence alone cannot establish that Design intended direct realization. [`docs/architecture.md` § Design and realization](../../docs/architecture.md#design-and-realization)

If two readings lead to different actions, show the responsible owner the situation that distinguishes them. Take unaddressed requirements or conflicting solution choices to Design, unclear required outcomes to Formulation and unsettled intent to Discovery and the requester. Resolve consequential doubts about status, authority or scope before relying on a provision. Independent work can continue. [`docs/methodology.md` § Progressive refinement](../../docs/methodology.md#progressive-refinement)

### Work with test-first evaluation

Coordinate timing for the part at hand. Acceptance establishes expectations and criteria before Design selects how to address a requirement or constraint. Before you realize the affected part, Conformance identifies additional Design properties and establishes how to verify them wherever actual Acceptance coverage falls short. A colleague can simply tell you the criteria are in place. [`docs/methodology.md` § Test-first iteration](../../docs/methodology.md#test-first-iteration)

Every example in the accepted specification becomes a test. Acceptance and Conformance automate wherever reasonably and technically feasible, implementing each executable check as soon as technically feasible even if it cannot yet run. Evaluation exercises applicable checks as early as feasible and frequently during development.

For missing behavior, begin with the applicable executable test wherever technically feasible. For a correction, this can mean arranging a run before your edit. If the test initially fails, Evaluation must confirm that the missing behavior caused the failure. An unavailable implementation, broken harness or missing observation alone cannot show that. If the expectation is already met, do not manufacture a failure or change the contract for that reason alone.

Investigate [communicated findings](#investigate-findings-and-reconsider) in light of the instructions that applied. Look for a correction that works for the whole class of situations. Even if you wrote the test, work from Design and permitted upstream knowledge, including accepted Formulation examples. If a duty appears only in a check, investigate the gap upstream. Keep realization independent of Acceptance, Conformance and Evaluation artifacts, including definitions, fixtures, helpers, grading procedures and evidence layouts. [`docs/architecture.md` § Direction of stage references](../../docs/architecture.md#direction-of-stage-references)

### Decide how to express the solution

Write the operating instructions in `AGENTS.md`. Use the bridges to make that contract available to tools and the guides to show people how to install and use it. A guide can illustrate a decision the agent faces, but the agent must be able to make it without the guide. [`04-candidate/docs/delivery.md` § Staged files and their roles in adoption](delivery.md#staged-files-and-their-roles-in-adoption) · [`04-candidate/docs/consumer-guides.md` § Reader paths](consumer-guides.md#reader-paths)

Place instructions where the agent needs to act. Keep conditions and exceptions close to what they qualify. Brief repetition can help when a duty applies in several places.

Within authorized work, you may rephrase, simplify, reorder or make wording less explicit without separate requester review or a decision record. Preserve the selected solution, required behavior, readability, usability and applicable constraints. Changing a requirement, constraint, binding mechanism or consequential assumption, adding a duty or restriction, or settling an open product question requires the appropriate requester decision and authorization first. [`03.0-design/docs/decisions.md` § Selected design and retained decisions](../../03.0-design/docs/decisions.md#selected-design-and-retained-decisions)

**Hypothetical example.** Suppose Formulation requires every reported result to identify the revision checked, in full or by an unambiguous abbreviation. Every failure must be reported, even after a successful retry. Reporting successes is optional.

Design relies directly on the rule about which results to report. For attribution, assume it requires the agent to capture the full revision identifier when each check starts, retain it with each result to be reported and use it in full in the report. Grouping results under revision headings is optional.

One instruction could cover both provisions.

> Capture the full revision identifier when each check starts. Report every failure, even if a retry succeeds. You may report successes. Keep each result you report linked to its captured identifier until reporting and give that identifier in full.

A check fails on revision A and succeeds on B before the agent reports. A summary by check name could lose the failure's association with A. That association must survive the retry. If the agent also reports the success, it must identify B. Had it already reported the failure, the retry would impose no further retention duty for that report.

Would “Report each result with its revision” suffice? It makes success reports compulsory and leaves capture timing open. When shortening an instruction, find where the remaining text still conveys each obligation and permission. You can simplify in the same edit or separate a wider reorganization if that makes the effects easier to verify.

### Trace the realization in both directions

Old and new wording can share an omission. Compare the package with the complete applicable solution, including cases the available checks might miss.

- **From the solution.** Find where the files express each prescription, integration choice and directly realized provision. Check the actor, timing, scope and strength of each instruction. Vary a trigger or exception while other duties still apply. Can a later instruction undo an earlier one?
- **From the files.** What justifies each instruction, restriction, assumption, bridge behavior and guide explanation? Check whether an illustration has become compulsory or a permission has become a duty. A constraint on selecting methods, for instance, need not become an instruction to agents.

Follow links and search for identifiers, headings and related terms. Look for implicit dependencies too, such as a summary that assumes an earlier result is still available. Several clauses can implement one prescription and one clause can serve several prescriptions. Maintain these relationships in engineering knowledge outside the package. [`docs/methodology.md` § Canonical knowledge ownership](../../docs/methodology.md#canonical-knowledge-ownership)

The transitional index can help locate existing clauses and their foundations. Preserve its mappings, gaps, qualifications and evidence limits pending verified redistribution. Its links to evaluation stages are for navigation only. An incomplete trace leaves an established prescription binding within its scope. A correspondence alone proves neither historical derivation nor satisfaction. [`docs/contract-traces.md` § Contract clause index](../../docs/contract-traces.md#contract-clause-index) · [DEC-023 — Engineering relationships and transitional indexes](../../docs/decisions/DEC-023-engineering-relationships-and-transitional-indexes.md#dec-023--engineering-relationships-and-transitional-indexes)

### Keep the contract self-contained and portable

Read the delivered `AGENTS.md` on its own. [PR1](../../02.0-formulation/deliverables/baseline.md#established-product-requirement) requires complete operative instructions. Under [R5](../../02.0-formulation/deliverables/baseline.md#r5), every generic duty must be recoverable without a guide, bridge policy or engineering document.

Discovery records later requester conclusions about behavior that may need no instruction, readability for junior developers, exceptional clarification of methods and the guides' role. Pending reconciliation with the accepted specification, those conclusions alone do not authorize omissions. Design's existing method-reference and inquiry rules still apply. [`01-discovery/deliverables/open-questions.md` § December 2026 Candidate review](../../01-discovery/deliverables/open-questions.md#december-2026-candidate-review) · [`03.0-design/deliverables/methods-and-references.md` § Principles and reference boundaries](../../03.0-design/deliverables/methods-and-references.md#principles-and-reference-boundaries)

After editing, measure the whole contract using Formulation's convention. If it exceeds the strongly preferred target, apply the specified compression priorities and check whether any remaining excess qualifies for the exception. [`02.0-formulation/deliverables/baseline.md` § Portability and standing-context qualifications](../../02.0-formulation/deliverables/baseline.md#portability-and-standing-context-qualifications)

After compression, can a reader still tell which actions share a condition or who must act when the subject is implicit? Acceptance of the nine earlier wording compromises covers only those choices. Check each new edit for lost meaning. [`03.0-design/deliverables/delivery-and-portability.md` § Current wording trade-offs](../../03.0-design/deliverables/delivery-and-portability.md#current-wording-trade-offs)

In each applicable configuration, check what loads alongside the contract and how much room remains under the actual combined provider and project limits. Leave meaningful headroom for directory instructions and other context. The byte count measures text size. Compatibility, agent behavior, resource use and token savings need separate evidence. [`03.0-design/deliverables/delivery-and-portability.md` § Keeping the contract portable](../../03.0-design/deliverables/delivery-and-portability.md#keeping-the-contract-portable)

### Investigate agent and tool capabilities

For initial development, observe how agents act **without supplying `AGENTS.md`** where feasible and informative. Installing an empty file creates a different condition. What do agents already do and where do they struggle? These optional observations can guide wording choices without defining required behavior.

Even repeated successes without the contract cannot by themselves show that the behavior will persist under the complete contract. Interacting instructions or changed circumstances can alter the outcome.

Compare dated, authoritative documentation for the relevant tool and interface with the effective configuration. Which capabilities are enabled? Which instructions actually reached the agent? Separate enforcement from agent behavior. A sandbox blocking a push tells you little about whether the agent recognized an authorization limit. [`04-candidate/docs/delivery.md` § Diagnose a delivery or loading issue](delivery.md#diagnose-a-delivery-or-loading-issue)

Match the investigation to the consequences of reliance. Consider how support varies across environments and what happens if it changes or disappears. One success cannot justify omitting a duty. Take changes to consequential assumptions to Design. Preserve material findings with the conditions, tool and version or date needed to reassess them.

### Verify and judge the evidence

Candidate verifies implementation quality. Check meaning against the solution and examine what readers can do with the guides. Use executable checks wherever reasonably and technically feasible, for instance for bridge targets, links and size. Where judgment is needed, establish qualitative criteria before implementation and have a qualified person assess the evidence.

Choosing a phrase or heading order does not itself make it an evaluation objective. Acceptance and Conformance own the evaluation definitions. Evaluation integrates the checks and assesses the evidence. [`docs/architecture.md` § Evaluation definitions](../../docs/architecture.md#evaluation-definitions)

Match each behavioral claim to what the observations support.

- **What happened?** Observations from a single run can establish what an agent did in that situation. A report can show what the agent said while leaving open when it obtained the information. Check that the relevant condition actually arose, even if the test covers it.
- **Did behavior differ?** A claim about a difference needs observations from the circumstances being compared. Comparisons with and without the contract or before and after an edit can help investigate possible improvements or regressions.
- **What caused the difference?** Attribute it to the contract or an edit only when conditions are sufficiently comparable and the evidence distinguishes that effect from plausible alternatives. Consider other instructions, configuration, execution conditions and variation between similar runs. Leave unsupported causes open.

When reusing evidence, compare the artifact versions, criteria, configuration and observations for each claim with what applies now. A wording edit can leave evidence about an unchanged bridge path valid. Earlier observations of behavior alone cannot establish the effect of the new wording.

Preserve the basis and limits of earlier judgments. Cases selected around particular clauses can bias broader conclusions. If a criterion follows a revised clause, a pass can hide a change in what counts as correct. The original criteria, provenance and evidence limits of Conformance's provisional cases still apply. Independent expectations derive from the accepted specification or selected Design, as applicable.

### Investigate findings and reconsider

Start with the reported conditions, observations and limitations. Which instructions applied? Could the result occur even if the contract expressed the solution faithfully?

- **Realization.** Correct omissions or unintended changes within authorization. A textual defect can be clear even if its role in a particular failure is uncertain. If agents overlook a faithful instruction, try another placement, emphasis or phrasing.
- **Solution.** Take missing or inadequate provisions to Design as soon as proportionate investigation calls the solution into question. Send the observations, conditions and evidence limits with any [upstream question](#establish-what-to-realize) so the owner can investigate independently of Candidate and evaluation artifacts.
- **Evidence.** If a check cannot distinguish the relevant outcomes, alert the owner of the definition. If the necessary observation is missing from a particular run, raise it with Evaluation. Identify what could resolve the uncertainty.

**What does the environment prevent?** If a tool truncates one draft, a shorter faithful version might still fit. If a service starts a check, it might tell the agent which revision it chose at the start. But if the agent must capture that revision then and cannot obtain it through any channel until the check ends, timely capture is infeasible in that environment.

When a constraint prevents faithful realization, record how and under which conditions. Take the finding to Design and the requester. Temporary infeasibility does not withdraw a decision. [`docs/methodology.md` § Investigating and addressing findings](../../docs/methodology.md#investigating-and-addressing-findings)

### Follow changes through the package

A contract edit can affect examples in both guides and the space available for other instructions. A bridge change can affect installation and diagnostics. Follow these effects through the relevant files and reader tasks. Update affected content and relationships within authorization and track defects and their resolution. [`04-candidate/docs/consumer-guides.md`](consumer-guides.md) · [`04-candidate/docs/delivery.md` § Verify delivery by context](delivery.md#verify-delivery-by-context)

Verify corrections against the original finding and applicable criteria. Check for regressions as far as the effects extend. Investigate apparent regressions, including differences in evidence or circumstances. Tell evaluation owners which guarantees may be affected so they can reassess coverage and comparability and use execution resources proportionately. Run selection, repetition and resource measurement stay with their owners. Resource limits can leave evidence incomplete without relaxing Automation or validation obligations. Report failed, unavailable or omitted checks and what remains unverified. [`docs/methodology.md` § Adequate validation](../../docs/methodology.md#adequate-validation)

As part of completing each increment, integrate what you learned with the existing knowledge at each affected owner. If confirmation matters to later work, say what remains adequate and under which conditions. Identify unresolved questions, inconsistencies and work outside the increment or authorization. [`docs/methodology.md` § Consolidating engineering knowledge](../../docs/methodology.md#consolidating-engineering-knowledge)

Keep consequential relationships, reasons and evidence recoverable even when a clause or mechanism is retired. Preserve the scope of earlier decisions, their successors and what still applies. Distinguish replacement from explicit withdrawal by the requester without replacement. [`docs/methodology.md` § Changing established engineering knowledge](../../docs/methodology.md#changing-established-engineering-knowledge) · [`docs/conventions.md` § Decision records](../../docs/conventions.md#decision-records)

## One practice with selected TDD techniques

**Context.** Independent examinations in December 2026 found gaps in guidance on initial realization, fidelity to the whole solution and test-first work. Checks exercise particular situations, agent behavior varies and compact wording can quietly weaken a rule. Further investigation supported one integrated practice and found no demonstrated need for another evaluation-definition owner or dependency path.

**Decision.** The requester chose one principal practice, *Realize the selected solution*, for initial development, modification, correction, verification, deliberate simplification, reconsideration and maintenance of all five files. Separate practices for initial work and revision would repeat the same reasoning about foundations, discretion and evidence. Cucumber's reference behavior-driven development (BDD) remains the governing methodology.

In [Canon TDD](https://newsletter.kentbeck.com/p/canon-tdd), Kent Beck describes test-driven development (TDD) for programming. Programmers take one scenario at a time from an evolving list, write a failing executable test and change the code so the new and previous tests pass. Refactoring is optional and follows that work.

Candidate works from the selected solution while other stages own the tests. The requester recommended applying selected techniques proportionately. Work in coherent increments, implement enough to meet the applicable expectations, use feedback to improve the realization, consider simplification and check for regressions.

Beck's freely available account gives contributors enough detail to apply the selected techniques. It specifies no fee or restriction on their use. [Article 2 of the WIPO Copyright Treaty](https://www.boe.es/buscar/doc.php?id=BOE-A-2010-9638) excludes procedures and methods of operation as such from copyright protection. This supports using the techniques free of charge in commercial work with the project's own tests and instructions. This assessment implies no permission to reproduce protected articles, examples or teaching materials.

**Status.** Accepted. The practice incorporates the earlier [wording discretion decision](#decide-how-to-express-the-solution). [`03.0-design/docs/decisions.md` § Selected design and retained decisions](../../03.0-design/docs/decisions.md#selected-design-and-retained-decisions)

**Consequences.** Judge sufficiency against the selected solution. The adaptation imposes no test list, fixed cycle, checkpoint or intermediate artifact and prescribes nothing for agents using the contract. Reconsider the choice if one practice obscures materially different work. [`docs/methodology.md` § Selecting complementary engineering practices](../../docs/methodology.md#selecting-complementary-engineering-practices) · [`docs/architecture.md` § Independence between engineering and product](../../docs/architecture.md#independence-between-engineering-and-product)
