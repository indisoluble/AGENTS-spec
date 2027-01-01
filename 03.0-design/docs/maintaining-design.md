# Maintaining Design

## Develop and specify the solution

You can start with a new requirement, a change to an existing one or a finding about the solution. The same practice applies. Working out how two instructions interact may change which mechanism you prefer or reveal a question about the requirement itself. Move among the concerns below as needed. They require neither separate intermediate deliverables nor approval steps. [`docs/methodology.md` § How the practices work together](../../docs/methodology.md#how-the-practices-work-together)

### Start from the outcome

What must the product achieve, and what limits the ways it can do so? Read the applicable requirements, constraints and examples in the accepted specification together. Compare them with established Design decisions. If you replaced a mechanism, which outcomes would still be required and which details bind only because of the current choice? [`02.0-formulation/README.md` § Formulation outputs](../../02.0-formulation/README.md#formulation-outputs)

Ordinarily rely on the canonical account without reconstructing acceptance history. Investigate consequential uncertainty about status, scope, applicability or authority with the responsible owner. Discovery's objectives, priorities and rationale can inform trade-offs but cannot override Formulation. A proposed example can suggest a useful case without establishing the required outcome.

If two readings would permit different outcomes, show Formulation the situation that distinguishes them. Take unsettled product intent to Discovery and the requester. You can explore the implications and continue independent work without assuming an answer. When the outcome is settled but how to achieve it is unclear, investigate the solution in Design. [`docs/methodology.md` § Progressive refinement](../../docs/methodology.md#progressive-refinement)

Before Design selects how to address a requirement or constraint, including by direct realization, Acceptance establishes expectations and applicable criteria for that provision. Coordinate timing without waiting for the whole stage or introducing a sign-off. Work from Formulation, not Acceptance's scenarios, fixtures or criteria, even when the same person does both jobs. An accepted Formulation example remains available to both. [`docs/methodology.md` § Test-first iteration](../../docs/methodology.md#test-first-iteration)

### Decide whether a mechanism is needed

For a behavioral requirement, ask: **Can a coding agent reasonably be expected to satisfy the requirement accurately and consistently when expressed directly in the operating contract?**

Consider what the agent can know when it must act, what it must remember and what else it must do at the same time. Use relevant experience and available evidence. Even a precise requirement can be difficult to realize. This judgment predicts behavior; it does not demonstrate it.

Suppose a hypothetical contract requires an agent to identify the revision checked for each result it reports. If all checks concern one immutable revision visible throughout the task, a direct instruction may suffice. If the agent can edit and rerun checks before reporting, the revision visible at reporting time may be the wrong one.

For a product property, consider what must hold in the artifact itself. Apply each constraint to what it governs, at its stated strength. A restriction on how designers select methods need not become an instruction to the agent.

Where the canonical provision suffices, rely on it directly. If that would displace an accepted mechanism, it is a proposed change, not permission to drop the mechanism. Where a mechanism is needed, check what the existing solution already supplies. If its adequacy is established for these conditions, keep it without manufacturing alternatives. Neither judgment requires a score or a separate assessment record.

### Investigate credible alternatives

Name the problem the mechanism must solve. In the reporting example, the difficulty is preserving the association between a result and the revision checked, not choosing a report layout.

Use the Design adaptation of Quick Design Session to investigate consequential alternatives. Consider retaining the current mechanism, perhaps with a clearer explanation. Work through the same concrete situation under each alternative. Use relevant accepted Formulation examples and vary the circumstances that could change the choice. What information is available, which duties apply, and where could the approach fail? [`03.0-design/docs/decisions.md` § Quick Design Session for solution choices](decisions.md#quick-design-session-for-solution-choices)

For example, the agent could recover the revision from a run history when preparing the report, or keep each result with its revision as it works. The former avoids tracking the same information twice if the history reliably identifies each run. Try two runs of the same check separated by an edit. If the history keeps only the latest run, the earlier association is lost. Keeping it during the work costs effort but can preserve information that cannot be reconstructed later.

Compare benefits, limitations and interactions against the accepted product specification, its applicable selection constraints and established decisions. Keep predictions and their assumptions distinct from what was observed and under which conditions. The project's criteria for choosing engineering practices do not determine which mechanisms belong in the contract. [`docs/architecture.md` § Independence between engineering and product](../../docs/architecture.md#independence-between-engineering-and-product)

Identify what a proposal would replace and what would remain. Record it before the decision where that would inform the choice or preserve consequential knowledge. The requester alone decides. Obtain direction before adopting or implementing a consequential choice unless existing authorization covers that choice. Selection does not itself authorize implementation or release. [`docs/methodology.md` § Recording and respecting decisions](../../docs/methodology.md#recording-and-respecting-decisions)

### Specify the selected solution

Prefer a reference to an authoritative account where it suffices. For direct realization, point to the canonical Formulation provision rather than copying it or inventing a mechanism. For example, a report specification could identify a group of duties realized directly and describe a mechanism only for the exception. Silence alone cannot distinguish deliberate reliance from an omission. No separate Design entry, disposition record or architecture decision record (ADR) is required for every requirement.

For an established mechanism, identify the specific account and part adopted, including the version or edition where the difference matters. If adopting it unchanged, establish that choice and its purpose without reproducing the definition. If the account allows options or competing interpretations, settle the consequential ones. For an adaptation, explain what still applies, what changes, what is excluded and what is added.

For an original mechanism, explain how it works in Design itself. In the hypothetical reporting case, the choice might be: when starting a check, the agent must capture the revision being checked and keep it with the result until reporting. This prevents a later edit from changing the attribution. Grouping results under revision headings could be one illustration, not a required layout.

Even an unchanged mechanism may need integration decisions. Establish who does what, with what strength, when and under which conditions, exceptions and limits. Explain how it works with other provisions. Keep the reasons needed to apply a rule with it. Distinguish binding choices from illustrations and leave Candidate discretion over expression and realization within the decisions and authorization. If the solution leaves a requirement unaddressed, the choice belongs to Design.

Specification by reference serves engineering work. It cannot move operating duties out of the delivered `AGENTS.md`. Check that the solution can be expressed as a complete reusable contract without requiring consumers to recover rules from engineering records, guides or external sources. [`docs/architecture.md` § Candidate stage and consumer package](../../docs/architecture.md#candidate-stage-and-consumer-package)

### Connect choices to their reasons

Connect each mechanism to the requirements and constraints it addresses, the decisions and rationale that establish it, and any other direct foundations. One mechanism can contribute to several requirements, each of which may need other mechanisms too. A reference can define a method without explaining why AGENTS-spec selected it or which requirements it serves. Preserve those connections in Design.

A routine clarification can stay with the specification. Record significant solution decisions with their scope, rationale, material alternatives, constraints, evidence, consequences and status, even when implementation is deferred. Keep proposals distinguishable from accepted choices. [`docs/conventions.md` § Decision records](../../docs/conventions.md#decision-records)

Trace in both directions. Starting from a mechanism, can you explain each contribution and its limits? Starting from a requirement, can you find all the mechanisms that work together to satisfy it and any parts realized directly? Follow references and search for identifiers, headings or link targets. Look also for implicit dependencies, such as a reporting rule that assumes a result is still available. Where this suffices, reciprocal links, matrices and additional records add no value. [`docs/methodology.md` § Canonical knowledge ownership](../../docs/methodology.md#canonical-knowledge-ownership)

Keep missing or qualified relationships explicit. An inherited prescription remains binding within its established scope even where its derivation from independently accepted requirements is unsubstantiated. Explain its present contribution without inventing historical reasons. Distinguish substantiating a link from the requester explicitly accepting the limits of the record. The latter leaves the historical derivation unproven.

### Examine the solution as a whole

As you integrate a choice, follow its effects through the rest of the solution. Compare the combined prescription with the applicable requirements and constraints. Check for omitted cases, incompatible instructions and unintended interference with directly realized provisions. Consider shared limits too: mechanisms that fit individually can together leave insufficient room for other instructions. [`docs/methodology.md` § Consolidating engineering knowledge](../../docs/methodology.md#consolidating-engineering-knowledge)

Try a situation in which several provisions apply. In the reporting example, a summary rule that merges results by check name could hide which revision failed even if the agent kept every association correctly. Revisit the grouping rule or the reporting mechanism. Vary a trigger, permission or exception and check whether the combined response is still likely to achieve the intended outcome.

Could someone realize the specification faithfully without deciding an unresolved consequential question? Compare revised explanations with the decisions, the previous meaning and any affected illustrations. Verify that references still support the assigned roles and consultation limits. Identify discrepancies, the practical difference they make and what would resolve them. Reasoning through an example can expose a conflict; establishing actual agent behavior requires observations. [`docs/methodology.md` § Adequate validation](../../docs/methodology.md#adequate-validation)

### Reconsider an existing choice

When a foundation changes, try the affected situations again. A mechanism adequate for a single revision may need reconsideration when results can span revisions. A change to a cited source calls for comparing the relevant accounts, not silently adopting the new one.

For a reported deficiency, ask: **Could faithful realization of the selected solution still produce this result under the reported conditions?** Preserve the communicated observations, circumstances and evidence limits with the affected knowledge. Make the finding understandable without consulting downstream artifacts or evaluation definitions, even indirectly through shared guidance. [`docs/architecture.md` § Direction of stage references](../../docs/architecture.md#direction-of-stage-references)

If the selected rule allows the loss of a required association, reconsider the solution. If the rule requires preserving it but the realized instructions omit it, take the mismatch to the realization owner. If it is unclear which results must be reported, resolve the upstream question first. A report alone may not reveal which revision was checked or whether the instructions were followed. Leave the cause open where the evidence cannot distinguish explanations. [`docs/methodology.md` § Investigating and addressing findings](../../docs/methodology.md#investigating-and-addressing-findings)

Retain what still works. Where confirmation matters, explain what remains adequate and under which conditions. For an authorized replacement, preserve the decision, reasons, successor and any unaffected provisions. Follow the effects and verify the correction against the original problem. If the question remains open, identify the affected choices and what could settle it. [`docs/methodology.md` § Changing established engineering knowledge](../../docs/methodology.md#changing-established-engineering-knowledge)

## Product examples

**Transitional — pending migration.** These examples concern the current product. They illustrate the practice without establishing additional requirements or selecting replacements.

### Objectives and trade-offs

The original first priority, [DIS-OBJ-001 — Control token consumption](../../01-discovery/deliverables/objectives-and-rationale.md#dis-obj-001--control-token-consumption), favors a bounded next commitment while preserving enough reasoning and validation. The original second priority, [DIS-OBJ-002 — Requester awareness and control](../../01-discovery/deliverables/objectives-and-rationale.md#dis-obj-002--requester-awareness-and-control), calls for requester control over consequential direction while permitting routine autonomy.

### Compare mechanisms in use

This [product example](#product-examples) awaits migration. It explores a possible replacement for PDSA without adding requirements or selecting a new method.

For a method addition or replacement, check the selection constraints and assigned sources ([`03.0-design/deliverables/methods-and-references.md` § Choosing or replacing methods](../deliverables/methods-and-references.md#choosing-or-replacing-methods)). Describe the specific job the method would do, where a contributor can learn enough to apply it, and any overlap with existing practices or expansion of obligations. A change to a selection constraint is a decision in its own right. [`02.0-formulation/deliverables/baseline.md` § Method-selection qualifications](../../02.0-formulation/deliverables/baseline.md#method-selection-qualifications)

Consider replacing PDSA under [BR6 — Learning from observed results](../../02.0-formulation/deliverables/baseline.md#br6--learning-from-observed-results). In the quoted-comma investigation ([`03.0-design/deliverables/mechanisms/work-cycle.md` § Requirements, acceptance conditions, and predictions](../deliverables/mechanisms/work-cycle.md#requirements-acceptance-conditions-and-predictions)), a sample disproves the prediction that the reader handles the input. It can answer the investigation while the importer still needs a fix. Try the proposed approach on that result. How would it preserve the distinction between learning and completion, use the finding to choose a next step, and respect the limits on further work? A pass/fail check on the importer alone leaves the learning decision unexplained.

In the same increment, check how the proposed change would interact with bounded commitments ([BR1](../../02.0-formulation/deliverables/baseline.md#br1--focused-proportionate-authorized-work)), evidence-based planning ([BR2](../../02.0-formulation/deliverables/baseline.md#br2--evidence-based-planning-and-knowledge-ownership)) and completion conditions ([BR5](../../02.0-formulation/deliverables/baseline.md#br5--completion-supported-by-validation)). The recorded selection explains why the existing combination was judged sufficient. A comparison made today informs a new proposal; it does not establish which alternatives were considered originally.

### Inquiry and delivery

Check a proposed inquiry trigger against ordinary context gathering, a settled validation check and an investigation that exposes a consequential decision. Who acts, when is notice due, and when does proceeding need requester direction?

For a delivery change, test the explanation against the intended file locations and loading rules, [PR1 — Self-contained operating contract](../../02.0-formulation/deliverables/baseline.md#established-product-requirement) and the qualified portability target. [`03.0-design/deliverables/delivery-and-portability.md` § Why the bridges differ](../deliverables/delivery-and-portability.md#why-the-bridges-differ) · [`03.0-design/deliverables/delivery-and-portability.md` § Keeping the contract portable](../deliverables/delivery-and-portability.md#keeping-the-contract-portable)
