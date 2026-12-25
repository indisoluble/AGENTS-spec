# Maintaining Candidate

## Realize the selected solution

The same practice applies whether you are realizing part of the solution for the first time, correcting or simplifying an existing realization, or reassessing it after a finding or a changed foundation. It covers all five consumer files: the contract, the two bridges and the two guides. The concerns below are not steps. Move among them as the work requires, without intermediate deliverables or approval steps. [`docs/methodology.md` § How the practices work together](../../docs/methodology.md#how-the-practices-work-together)

You work within your authorization, alone or with others, with or without AI assistance. The requester alone makes engineering decisions. Selecting a solution, authorizing its implementation, accepting a specification, verifying a realization, assessing evidence and authorizing release remain distinct. [`docs/methodology.md` § Recording and respecting decisions](../../docs/methodology.md#recording-and-respecting-decisions)

The examples use a **hypothetical reporting requirement**. Each reported result must identify the revision checked, by its full identifier or an unambiguous abbreviation. A second requirement, which Design relies on for direct realization, makes reporting successes optional but requires reporting every failure, even if a retry succeeds. For the first requirement, Design selects a mechanism: when starting a check, the agent captures the revision and keeps it with the result until reporting. Grouping results under revision headings is only an illustration. [`03.0-design/docs/maintaining-design.md` § Specify the selected solution](../../03.0-design/docs/maintaining-design.md#specify-the-selected-solution)

### Establish what to realize

Start from the selected solution, Candidate's principal realization interface. For the part at hand, identify the applicable prescriptions, mechanisms and integration choices. Who must do what, with what strength, when, under which conditions and exceptions, and alongside which other provisions? Where Design relies on a Formulation provision for direct realization, consult it directly. Use the rationale to understand a prescription, and treat illustrations as illustrations. What Design leaves open, such as wording and placement, is yours to decide. In the example, the capture timing binds and the grouping does not. The identifier form and the failure-reporting duty come from Formulation. [`03.0-design/README.md` § Design outputs](../../03.0-design/README.md#design-outputs) · [`docs/architecture.md` § Design and realization](../../docs/architecture.md#design-and-realization)

Apply each constraint within its scope. The size target governs `AGENTS.md`, while a restriction on how designers choose methods need not become an instruction. Selection alone does not authorize implementation. Rely on the current canonical accounts without reconstructing their history or reading every intermediate document. Investigate consequential uncertainty about status, scope or authority with the responsible owner. [`02.0-formulation/deliverables/baseline.md` § Established constraints](../../02.0-formulation/deliverables/baseline.md#established-constraints)

Design shows a deliberate direct realization by relying on a specific provision. Silence alone cannot distinguish that reliance from an omission. If the selected solution leaves a requirement unaddressed, deciding how to address it belongs to Design. Continue with independent parts rather than inventing a mechanism.

Trying to write the instruction exposes insufficient foundations. Can you say who acts, when and with what exceptions? Would two reasonable readings lead an agent to behave differently? Do two provisions demand incompatible actions in the same situation? Show the distinguishing situation to Design for a solution question or to Formulation for a requirement question. Take unsettled product intent to Discovery and the requester. Knowledge found only in an evaluation definition calls for the same upstream investigation. [`docs/methodology.md` § Investigating and addressing findings](../../docs/methodology.md#investigating-and-addressing-findings)

Initial development needs no existing contract, clause mapping or earlier realization. For existing clauses, the transitional clause index can help you find known relationships to Design and accepted intent. Retain its qualifications and gaps. Its links to the evaluation stages serve navigation only. [`docs/contract-traces.md` § Contract clause index](../../docs/contract-traces.md#contract-clause-index)

### Choose a starting point

For initial development, observe agents without supplying `AGENTS.md` where feasible and informative. What do they already do, where do they fall short and under what conditions? A literally empty file is unnecessary. Such observations can inform realization choices and expectations of difficulty. They are not a prerequisite and cannot establish what the contract must require.

Maintenance ordinarily begins with the existing realization and the reason to reconsider it, such as a finding, a changed foundation or a possible simplification. Comparing observations with and without the contract can reveal behavior common to both settings or observed in only one. Comparing behavior under the existing and proposed realizations can flag possible improvements or regressions. With a shorter capture instruction, for example, do agents still identify the revision that failed even when a retry succeeds?

An observed difference alone cannot establish its cause. Agent behavior can vary even under similar conditions. Other instructions, configuration and execution conditions can also affect the outcome. Attribute a difference to the contract or an edit only when conditions are sufficiently comparable and the evidence distinguishes that effect from plausible alternatives. Otherwise leave the cause open. Limit conclusions to the circumstances the evidence supports.

Instructions interact. An agent that already reports revisions without the contract may still need the capture instruction once an edit separates a run from its report or a summary rule merges results. An observation without the complete contract cannot by itself establish that an instruction is unnecessary within the whole set.

### Decide how to express the solution

Each file realizes the solution in its own way: operating instructions in the contract, the selected integration behavior in each bridge and explanations in the guides. Write instructions an agent can apply at the moment it must act. Keep conditions and exceptions with the duties they qualify. [`docs/architecture.md` § Candidate stage and consumer package](../../docs/architecture.md#candidate-stage-and-consumer-package)

Within your implementation authorization, you may rephrase, simplify or reorganize instructions, including making them less explicit, when the result adequately preserves the selected solution, required behavior, readability, usability and applicable constraints. Such wording choices need no separate requester review or decision record. The discretion does not extend to changing accepted requirements or constraints, replacing or weakening a binding mechanism, changing a consequential assumption behind the solution, adding operating duties or restrictions, or settling an unresolved product question. For those, involve the responsible owner and obtain the requester's decision and any necessary authorization first. [`03.0-design/docs/decisions.md` § Selected design and retained decisions](../../03.0-design/docs/decisions.md#selected-design-and-retained-decisions)

Intending to keep the meaning does not show that the wording keeps it. Read your proposal, and any existing text, against a case where the duty applies and one where an exception or permission matters. Compare who acts, what they must, should or may do, and when. “Capture the revision when each check starts and keep it with that result until you report it” rephrases the mechanism. “Include the revision in each reported result” lets the agent capture it at reporting time, after an edit may have changed it. “Report each result with its revision” turns optional success reports into a duty.

Less explicit wording can still meet these conditions. What must readers infer, where does the contract convey that meaning and how much effort does a correct interpretation take? Can readers still tell who must act if you leave the actor implicit? Earlier wording compromises keep their original acceptance within its scope, which establishes neither losslessness nor equivalence for later edits. [`03.0-design/deliverables/delivery-and-portability.md` § Current wording trade-offs](../../03.0-design/deliverables/delivery-and-portability.md#current-wording-trade-offs)

### Keep the contract self-contained and portable

PR1 requires the delivered `AGENTS.md` to contain its complete operative instructions without depending on guides, bridge-specific policy or engineering documents. R5 explains that every generic operating duty must be recoverable from the file alone. Read the file on its own to check this. Loading and behavior need separate evidence. [`02.0-formulation/deliverables/baseline.md` § Established product requirement](../../02.0-formulation/deliverables/baseline.md#established-product-requirement) · [`02.0-formulation/deliverables/baseline.md` § R5](../../02.0-formulation/deliverables/baseline.md#r5)

Discovery records later requester conclusions on self-containment and on clarifying recognized methods. Both await reconciliation with the accepted specification. Until then, neither authorizes omitting an instruction or departing from the existing prescriptions, including Design's reference and inquiry rules. [`01-discovery/deliverables/open-questions.md` § December 2026 Candidate review](../../01-discovery/deliverables/open-questions.md#december-2026-candidate-review) · [`03.0-design/deliverables/methods-and-references.md` § Principles and reference boundaries](../../03.0-design/deliverables/methods-and-references.md#principles-and-reference-boundaries)

Check the contract against the strongly preferred size target. Measure as Formulation specifies, normalizing line endings to LF and counting UTF-8 bytes without other changes. Above the target, review the wording for compression first. Remove genuine redundancy and low-value explanation before compressing core controls, and keep every operative duty in the contract. Excess remains exceptional, acceptable only where further reduction would materially compromise normative fidelity or human comprehensibility. Even then, keep meaningful headroom under the combined instruction-loading limits of the applicable tools and the project's other instructions. The byte count is not actual resource consumption, and meeting the target establishes neither compatibility nor token savings. [`02.0-formulation/deliverables/baseline.md` § Portability and standing-context qualifications](../../02.0-formulation/deliverables/baseline.md#portability-and-standing-context-qualifications) · [`03.0-design/deliverables/delivery-and-portability.md` § Keeping the contract portable](../../03.0-design/deliverables/delivery-and-portability.md#keeping-the-contract-portable)

### Develop in increments and simplify deliberately

Work in coherent increments: a part of the solution with the provisions it interacts with, small enough to follow how a change affects them. Keep the package consistent between increments or record what remains inconsistent. [`docs/methodology.md` § Bounded engineering work](../../docs/methodology.md#bounded-engineering-work)

Implement enough to realize the selected solution for that part, including conditions and exceptions that current checks may not exercise. Judge sufficiency against the solution. A check exercises particular situations under particular conditions, so passing checks alone cannot show that a realization is sufficient, complete or effective. Let applicable feedback guide improvement. A weakness seen in one case often concerns a class of situations. Improve the realization for the class, not the case.

Consider whether you can simplify the realization while preserving its operative meaning. You might add the capture duty to an existing instruction and remove redundant wording in the same edit. Separating a broader reorganization from a change in behavior can make each easier to verify and a regression easier to diagnose.

Check what a shorter instruction still conveys. Dropping “until you report it” saves words but removes the retention the mechanism requires. Repetition can be useful, for instance when it puts a condition where the agent needs it.

Identify the guarantees each change could affect and recheck them as far as its effects extend. If an established behavior regresses, investigate whether the change, the evidence or the circumstances explain it before deciding what to adjust. [`docs/methodology.md` § Adequate validation](../../docs/methodology.md#adequate-validation)

These techniques adapt parts of Canon TDD to natural-language realization. [One practice with selected TDD techniques](#one-practice-with-selected-tdd-techniques) explains what was adopted and why.

### Work with test-first evaluation

Acceptance establishes expectations and applicable criteria for a requirement or constraint before Design selects how to address it. Before you realize a part of the solution, Conformance identifies the additional properties it introduces and establishes how to verify them wherever actual Acceptance coverage is insufficient. Coordinate timing for the part at hand. A colleague can tell you the applicable expectations and criteria are in place, or you may know because you established them yourself. No readiness record or gate is required. [`docs/methodology.md` § Test-first iteration](../../docs/methodology.md#test-first-iteration)

The ordering governs when work happens, not what you rely on. Justify the realization from Design, Formulation and other permitted upstream knowledge. Ordinary Candidate work needs no access to Acceptance, Conformance or Evaluation definitions, fixtures, expected answers, grading logic, resources or evidence layouts. If you know a test because you wrote it, do not tailor the contract to its wording, fixtures or scenario. [`docs/architecture.md` § Design and realization](../../docs/architecture.md#design-and-realization)

Every example in the accepted specification becomes a test. Acceptance and Conformance automate wherever reasonably and technically feasible. Within that scope they implement each executable check as soon as technically feasible, even before it can run meaningfully. Evaluation runs applicable checks as early as feasible and frequently during development to guide implementation and detect regressions. [`docs/methodology.md` § Adequate validation](../../docs/methodology.md#adequate-validation)

For missing behavior, coordinate timing so work begins with the applicable executable test wherever technically feasible. For example, Evaluation can run it against the existing realization before your edit. If the test initially fails, Evaluation must confirm that the missing behavior caused the failure. An unavailable implementation, failed infrastructure or insufficient observation alone cannot show that the behavior is missing. If the contract already meets a newly established expectation, do not manufacture a failure or change the contract for that reason alone.

Communicated observations, circumstances, findings and evidence limits can guide your investigation. What did the agent do, under which conditions and with which provisions applying? Could a faithful realization of the selected solution produce that result? Improve the realization from its foundations. Feedback cannot supply missing policy. If the expected behavior seems to rest on something the specification does not say, investigate with Design or Formulation.

### Trace the realization in both directions

Comparing old and new wording cannot reveal an omission they share. Compare the realization with the complete applicable selected solution.

- **From the solution.** For each applicable prescription, integration choice and directly realized provision, find the instructions that realize it. Check actors, obligations, permissions, recommendations, conditions, exceptions, timing and scope. Has a duty been weakened or a condition lost?
- **From the realization.** For each consequential instruction, restriction, assumption or interpretation, and each explanation in the guides, find its authority. An instruction without one is an unintended addition, however sensible. Requiring every success to be reported is stricter than its foundation. An explanation can mislead even when the contract is right.

Then read the provisions together. Individually accurate provisions can interfere. A rule to summarize results by check name could hide which revision failed. Vary a trigger, permission or exception and check that the combined instructions still lead to the intended behavior.

Maintain actual relationships, including implicit and many-to-many ones, with existing references, headings and search. A provision can rely on another without citing it, as the reporting rule assumes the result is still available. No traceability matrix, universal clause identifiers, exhaustive scenarios or permanent comparison artifact is needed. A temporary comparison can help during a large rewrite. Keep trace knowledge in engineering documentation, outside the consumer files. [`docs/decisions.md` § Engineering relationships and transitional indexes](../../docs/decisions.md#engineering-relationships-and-transitional-indexes)

Textual fidelity, artifact quality, actual loading, observed behavior, effectiveness, evaluation coverage and product acceptance each need their own evidence. Reading the text supports fidelity. It cannot show that a tool loaded the file, that an agent followed it or that the outcome met the objective.

### Investigate agent and tool capabilities

Some realization choices depend on what agents, providers and IDEs do: how they discover and load instructions, which permissions and approvals they enforce and how they behave by default. Investigate in proportion to the consequences of relying on a capability. Authoritative documentation, the effective configuration, available observations and optional AI-assisted Internet research can all help. Check each source's date and its applicability to the interface, version and configuration concerned. [`04-candidate/docs/delivery.md` § Diagnose a delivery or loading issue](delivery.md#diagnose-a-delivery-or-loading-issue)

Documentation describes supported capabilities and any guarantees. Configuration shows what is enabled in one environment. Enforcement prevents actions. An observation shows what an agent did in particular circumstances, possibly under incidental influences such as the project's files or the tool's own prompts. Supported environments differ, and all of them change. If a sandbox blocks an unauthorized push, the run shows no push, not that the agent recognized the authorization boundary. An optional approval setting in one IDE says nothing about environments where it is unavailable or disabled.

Consider what would happen if the capability were absent, changed or configured differently. Leaving an operating duty to behavior an agent or IDE appears to provide would change a consequential assumption of the solution, and [self-containment](#keep-the-contract-self-contained-and-portable) still applies. One successful observation cannot establish that an instruction is unnecessary.

Record consequential findings about capabilities with the tool, version or date and the conditions observed, so they can be found again when those circumstances change. No capability inventory, fixed number of runs or scoring is needed. [`docs/methodology.md` § Preserving historical relationships](../../docs/methodology.md#preserving-historical-relationships)

### Follow changes through the package

Follow an edited instruction into the guides that explain it and the bridges that load it. The bridges implement their selected integration behavior without adding operating policy. The guides explain adoption and practical use without adding operating duties. If a bridge or delivery change alters what adopters need to understand, such as which file to install or how to check loading, revise the guides and recheck the reader's path. Check delivery in staging, in the intended distribution or in an adopting project as the claim requires. [`04-candidate/docs/consumer-guides.md`](consumer-guides.md) · [`04-candidate/docs/delivery.md` § Verify delivery by context](delivery.md#verify-delivery-by-context) · [`03.0-design/deliverables/delivery-and-portability.md` § Why the bridges differ](../../03.0-design/deliverables/delivery-and-portability.md#why-the-bridges-differ)

### Verify and judge the evidence

Verify your own work with methods suited to the property and the claim. Inspection and semantic comparison suit fidelity. Structural and executable checks suit links, headings, bridge targets and the byte count. Reader-oriented review suits the guides. Behavioral claims need observations, usually communicated as evidence from Evaluation. These checks are part of Candidate work and create no Candidate-owned evaluation definitions. A discretionary choice, such as a heading order or a particular phrase, does not become a product evaluation objective merely because it exists. Independently established constraints, such as self-containment, the size target and the package boundary, still apply. [`docs/architecture.md` § Evaluation definitions](../../docs/architecture.md#evaluation-definitions) · [`docs/conventions.md` § Verifying documentation](../../docs/conventions.md#verifying-documentation)

For each change, identify the guarantees it affects, the relevant evidence and what remains uncertain. Changing the instructions can change how existing assessments apply. A criterion based on the contract's earlier wording may now judge the new wording rather than the original expectation. Tell the evaluation owners what changed so they can examine criteria, coverage, execution and comparability. A previous pass cannot by itself establish that a revised realization is adequate. Whether earlier evidence still supports a claim depends on the claim, the artifacts it concerned and the relevant circumstances. [`docs/architecture.md` § Direction of stage references](../../docs/architecture.md#direction-of-stage-references)

Execution resources are limited. Say which guarantees a change affects so runs can focus on them, and leave selection, repetition, telemetry and consumption measurement to their owners. Limited execution restricts what the evidence supports. It never turns insufficient evidence into a successful assessment, so report what remains unverified. All Automation and validation obligations stand. [`docs/methodology.md` § Adequate validation](../../docs/methodology.md#adequate-validation)

### Investigate findings and reconsider

Start with what the evidence establishes and what remains open.

| What the evidence shows | Response |
| --- | --- |
| The realization departs from the selected solution or omits part of it | Correct the realization. |
| A faithful realization is ineffective under identified conditions | Try other faithful realizations within your authorization, such as different placement, emphasis or phrasing. If proportionate investigation calls the solution itself into question, take the finding to Design. |
| The selected solution is missing or inadequate for the situation | Take it to Design. |
| The requirement is unclear, or the product intent unsettled | Take it to Formulation, or to Discovery and the requester. |
| The verification seems unsuitable or insufficient | Take it to the owner of the check. |
| The evidence is missing or cannot distinguish explanations | Leave the cause open and identify what could settle it. |
| Realization is merely difficult | Keep working. Difficulty alone is not infeasibility. |
| A demonstrated constraint, such as an instruction-loading limit, prevents faithful realization under identified conditions | Record what makes realization infeasible in those conditions and take the finding to Design and the requester. |

**Could a faithful realization of the selected solution still produce this result under the reported conditions?** Suppose a check fails on revision A and a retry succeeds on revision B. The report attributes the failure to B. If the contract omits the capture timing, correct it. If agents overlook a faithful instruction, try placing it where they start checks.

For a check started by a CI service, resolve any doubt about the mechanism's scope with Design. If it applies, a notification at the start might let the agent capture the revision then and keep it with the result until reporting. Suppose instead that the service chooses the revision at the start and the agent has no access to it through any available channel until the check ends. A later lookup could support an accurate report, but the agent cannot capture the revision at the required time in that environment.

Communicate observations, circumstances and evidence limits so each upstream owner can investigate without Candidate's artifacts or evaluation definitions. A finding alone changes no accepted decision, and temporary infeasibility does not withdraw one. Preserve consequential learning, including the tools, versions and limits involved, with the knowledge it affects. [`docs/methodology.md` § Investigating and addressing findings](../../docs/methodology.md#investigating-and-addressing-findings) · [`docs/methodology.md` § Changing established engineering knowledge](../../docs/methodology.md#changing-established-engineering-knowledge) · [`docs/conventions.md` § Decision records](../../docs/conventions.md#decision-records)

## Engineering decisions

### One practice with selected TDD techniques

**Context.** During the December 2026 Candidate review, independent examinations found that Candidate's guidance concentrated on revising contract wording, with too little help on initial realization, fidelity to the whole solution and test-first participation. A further investigation of practical realization, TDD, native capabilities, verification ownership and material limits supported one integrated practice. It found no demonstrated need for another owner of evaluation definitions or another dependency path. Realizing a natural-language contract differs from programming: checks exercise particular situations, agent behavior varies with circumstances, and shorter wording can preserve or quietly weaken meaning.

**Decision.** The requester chose one principal practice, *Realize the selected solution*, for initial development, modification and correction, verification, deliberate simplification, reconsideration and maintenance of all five consumer files. Separate practices for initial work and revision would repeat the same reasoning about foundations, discretion and evidence. Cucumber's reference BDD remains the governing methodology.

In Kent Beck's [Canon TDD](https://newsletter.kentbeck.com/p/canon-tdd), programmers select one scenario at a time from a list, write a failing test and change the code so the new and previous tests pass. Refactoring is optional and follows that work.

Candidate realizes the selected solution from its specification while other stages own the tests. The requester agreed to recommend selected techniques proportionately without adopting Beck's full workflow. These include coherent increments, improvement guided by feedback, sufficient implementation, deliberate consideration of simplification and preservation of established guarantees.

**Status.** Accepted as Candidate's engineering practice. It complements reference BDD without establishing a separate methodology and prescribes nothing for agents using the contract. The practice incorporates the requester's earlier decision on wording discretion, whose history remains with Design's record of compact wording. [`docs/methodology.md` § Selecting complementary engineering practices](../../docs/methodology.md#selecting-complementary-engineering-practices) · [`03.0-design/docs/decisions.md` § Selected design and retained decisions](../../03.0-design/docs/decisions.md#selected-design-and-retained-decisions)

**Consequences.** One body of guidance serves initial and later work on all five files. Contributors judge sufficiency against the selected solution. They can combine simplification with a behavior change or separate the two when that helps them understand or verify the effects. No test list, checkpoint or intermediate artifact follows. Reconsider the choice if a single practice comes to obscure materially different work. [`docs/architecture.md` § Independence between engineering and product](../../docs/architecture.md#independence-between-engineering-and-product)
