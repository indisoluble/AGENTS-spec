# Maintaining the Candidate artifacts

## Clarify Candidate wording

Editing delivered wording requires authority for the Candidate change. [`docs/methodology.md` § Changing established engineering knowledge](../../docs/methodology.md#changing-established-engineering-knowledge)

Find the instruction in the staged contract ([`04-candidate/deliverables/pre_AGENTS.md`](../deliverables/pre_AGENTS.md)). Use the transitional clause index ([`docs/contract-traces.md` § Contract clause index](../../docs/contract-traces.md#contract-clause-index)) to investigate its known relationships to the selected Design and accepted intent, retaining their qualifications and gaps. Read the old and proposed text on a case where the duty applies and one where an exception or permission matters. Compare who acts, what they must, should or may do, and when. For example, under §2.4 an agent must promptly explain a material uncertainty and its significance when it remains after relevant context gathering and blocks the next decision. If the request or task framing already communicated both, a second notice is unnecessary. Wording that requires a message in both cases changes the trigger.

Within your implementation authorization, you may rephrase, simplify or reorganize instructions without separate requester review when the result adequately preserves the selected solution, required behavior, readability, usability and applicable constraints. This discretion excludes changes to requirements, constraints, binding mechanisms or consequential assumptions behind the solution. Routine wording choices need no separate decision record. [`docs/methodology.md` § Recording and respecting decisions](../../docs/methodology.md#recording-and-respecting-decisions)

Less explicit wording can meet these conditions. Consider what readers must infer, where the contract conveys that meaning and how much effort they need to interpret it correctly. For example, can they still tell who must act if you leave the actor implicit? [`03.0-design/deliverables/delivery-and-portability.md` § Current wording trade-offs](../../03.0-design/deliverables/delivery-and-portability.md#current-wording-trade-offs)

Read the contract on its own for PR1 ([`02.0-formulation/deliverables/baseline.md` § R5](../../02.0-formulation/deliverables/baseline.md#r5)) and check its normalized byte count and loading headroom ([`02.0-formulation/deliverables/baseline.md` § Portability and standing-context qualifications](../../02.0-formulation/deliverables/baseline.md#portability-and-standing-context-qualifications)). Follow the edited clause into the consumer guides that rely on it. Review their meaning before updating explanations or references. Text review supports a wording claim. Behavior under the revised instructions needs observed evidence.

Neither unchanged intent nor a set of passing evaluations suffices on its own to show that the wording preserves these guarantees. If you cannot preserve them or material uncertainty remains, investigate with the responsible owner. Obtain any necessary requester decision and authorization before proceeding with the affected change. [`docs/methodology.md` § Investigating and addressing findings](../../docs/methodology.md#investigating-and-addressing-findings)

## Reviewing consumer documentation

Use these checks to review what the two guides explain and what a reader can do with them. Editorial review adds no runtime duties, accepted requirements, evaluator criteria, or approval step.

### Reader paths

The reference reader knows Git and coding agents. A junior developer should be able to adopt the contract without studying its methods first; “power users” seek practical depth rather than possessing method expertise.

| Document | Reader task |
| --- | --- |
| [`04-candidate/deliverables/pre_README.md`](../deliverables/pre_README.md) | Understand the offering, its ordered objectives (token control, then requester awareness and control), benefits and limits. Install with replacement precautions, check adoption, and try a first task. The guide should enable adoption on its own, be concise and accessible, and avoid overstating benefits. [`01-discovery/deliverables/objectives-and-rationale.md` § Established objectives](../../01-discovery/deliverables/objectives-and-rationale.md#established-objectives) |
| [`04-candidate/deliverables/pre_README-powerusers.md`](../deliverables/pre_README-powerusers.md) | Evaluate/use the contract through formal, detailed practical guidance. Start with an ordinary outcome-oriented request and show agent handling, then situations, conditions, limitations, exceptions, and examples. Reference detail must be findable without preceding the first example; this remains user documentation. |

Use plain Markdown, descriptive headings, direct links, and comparison tables. Introduce terms before use and methods where they explain action or choice. Present default behavior before optional requester controls, and the workflow before its activities. Connect request, decision trigger, context/evidence, action, result, and next step; phase names and definition links alone do not explain that path. Read examples without relying on the editing conversation.

The consumer guides have no numeric length target or limit. Detail and useful repetition serve understanding; assess navigation and the combined impression of headings/examples, keeping consequential qualifications near claims. Avoid empty categories, obligatory templates, and formalism without explanatory value. The contract's standing-context constraint ([`02.0-formulation/deliverables/baseline.md` § Portability and standing-context qualifications](../../02.0-formulation/deliverables/baseline.md#portability-and-standing-context-qualifications)) applies separately to `AGENTS.md`.

### Explanatory ownership and evidence

Use the mechanism documents to check rationale and keep the practical guide focused on the requester's experience. Check whether readers can use summaries of procedures, reference assignments and lifecycles with the contract and applicable bridges installed, even when they consult the guides separately. Use [`docs/methodology.md` § Canonical knowledge ownership](../../docs/methodology.md#canonical-knowledge-ownership) to review the ownership of any necessary repetition.

The practical CSV walkthrough ([`04-candidate/deliverables/pre_README-powerusers.md` § From a request to a result](../deliverables/pre_README-powerusers.md#from-a-request-to-a-result)) shows the requester experience. The technical walkthrough ([`03.0-design/deliverables/mechanisms/work-cycle.md` § How the design works in a task](../../03.0-design/deliverables/mechanisms/work-cycle.md#how-the-design-works-in-a-task)) states the scenario assumptions and explains design choices. Check their shared assumptions when either walkthrough changes. Alternative paths state their assumptions. Illustrative choices and editorial checks cannot become policy.

For review-only work, compare the practical record examples ([`04-candidate/deliverables/pre_README-powerusers.md` § Records during review and exploration](../deliverables/pre_README-powerusers.md#records-during-review-and-exploration)) with the assessment-write mechanism ([`03.0-design/deliverables/mechanisms/requester-decisions-and-reporting.md` § Assessment writes and durable findings](../../03.0-design/deliverables/mechanisms/requester-decisions-and-reporting.md#assessment-writes-and-durable-findings)). For validation, compare the guide’s evidence examples ([`04-candidate/deliverables/pre_README-powerusers.md` § Assess the result](../deliverables/pre_README-powerusers.md#assess-the-result)) with the conditions for substituting a check ([`03.0-design/deliverables/mechanisms/engineering-and-validation.md` § Validation and test evidence](../../03.0-design/deliverables/mechanisms/engineering-and-validation.md#validation-and-test-evidence)). The guide’s provider evidence dates ([`04-candidate/deliverables/pre_README-powerusers.md` § Evidence dates](../deliverables/pre_README-powerusers.md#evidence-dates)) distinguish the checks behind its compatibility guidance ([`04-candidate/deliverables/pre_README-powerusers.md` § Tool compatibility](../deliverables/pre_README-powerusers.md#tool-compatibility)).

Check claims about operating rules against [`04-candidate/deliverables/pre_AGENTS.md`](../deliverables/pre_AGENTS.md). Use [`docs/contract-traces.md` § Contract clause index](../../docs/contract-traces.md#contract-clause-index) when checking how a rule relates to design rationale or accepted intent. Check that method explanations retain the contract's operational meaning without importing whole frameworks or stronger source rhetoric. Clear rules need no routine method research. [`03.0-design/deliverables/methods-and-references.md` § Principles and reference boundaries](../../03.0-design/deliverables/methods-and-references.md#principles-and-reference-boundaries)

Check that the guides describe instruction precedence, permissions, approvals and compliance consistently with the delivered contract and the adopting tool's actual instruction hierarchy and permissions. For claims about how a provider discovers or loads instruction files, compare the applicable official documentation and observed behavior in the target environment. [`03.0-design/deliverables/delivery-and-portability.md` § Installed paths and provider discovery](../../03.0-design/deliverables/delivery-and-portability.md#installed-paths-and-provider-discovery)

### Meaning and evidence checks

Review the complete reader task, including headings and walkthroughs. Use the situations in [`03.0-design/docs/design-illustrations.md`](../../03.0-design/docs/design-illustrations.md) to check how the guides explain the contract's conditions and exceptions.

Apply [`03.0-design/docs/design-review.md` § Meaning and evidence checks](../../03.0-design/docs/design-review.md#meaning-and-evidence-checks) to explanations and examples. Follow the reader from the guide to the file to copy and its destination. Can someone preserve existing project knowledge and install only the applicable instructions without replacing the project's README? Check each guide's links and displayed paths in their intended contexts and confirm that the reader can complete the task without engineering navigation. [`04-candidate/docs/delivery.md` § Verify delivery by context](delivery.md#verify-delivery-by-context)

### Reader comprehension questions

| After reading | The reader should explain |
| --- | --- |
| [`04-candidate/deliverables/pre_README.md`](../deliverables/pre_README.md) | Objectives, files to install, adoption checks, and token-control limits. |
| [`04-candidate/deliverables/pre_README-powerusers.md` § From a request to a result](../deliverables/pre_README-powerusers.md#from-a-request-to-a-result) | Initial framing, why that increment, completion evidence, and findings informing the next authorized step. |
| Pausing or continuing ([`04-candidate/deliverables/pre_README-powerusers.md` § When the agent pauses or continues](../deliverables/pre_README-powerusers.md#when-the-agent-pauses-or-continues)) | Informing/consulting/reporting, prior-direction triggers, binding limits, useful updates without per-increment reports, and handoff state. |
| Investigation ([`04-candidate/deliverables/pre_README-powerusers.md` § When an investigation is needed](../deliverables/pre_README-powerusers.md#when-an-investigation-is-needed)) | Inquiry versus context/validation, already-communicated uncertainty, bounds without announced allowances, evidence sufficiency/reassessment, and notification versus consultation. |
| Requirements and documentation ([`04-candidate/deliverables/pre_README-powerusers.md` § Use requirements and documentation](../deliverables/pre_README-powerusers.md#use-requirements-and-documentation)) | Canonical knowledge, record triggers, and why recording cannot authorize decisions. |

For reader testing, ask members of the reference audience to perform/explain these tasks in their own words. Distinguish inability to find an answer from misunderstanding it, and observed comprehension from editorial prediction. Keep observations in working/review records; editorial review alone does not establish usability.
