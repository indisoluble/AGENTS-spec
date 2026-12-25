# Reviewing the consumer guides

Use these checks when you write or revise the adoption guide or the practical guide, or when a change elsewhere in the package affects what they explain. They help you review what the guides explain and what a reader can do with them. The guides explain adoption and practical use. Neither they nor their review add runtime duties, accepted requirements, evaluator criteria or an approval step. [`04-candidate/docs/maintaining-candidate.md` § Realize the selected solution](maintaining-candidate.md#realize-the-selected-solution)

## Reader paths

The reference reader knows Git and coding agents. A junior developer should be able to adopt the contract without studying its methods first. “Power users” seek practical depth rather than possessing method expertise.

| Document | Reader task |
| --- | --- |
| [`04-candidate/deliverables/pre_README.md`](../deliverables/pre_README.md) | Understand the offering, its ordered objectives (token control, then requester awareness and control), benefits and limits. Install with replacement precautions, check adoption, and try a first task. The guide should enable adoption on its own, be concise and accessible, and avoid overstating benefits. [`01-discovery/deliverables/objectives-and-rationale.md` § Established objectives](../../01-discovery/deliverables/objectives-and-rationale.md#established-objectives) |
| [`04-candidate/deliverables/pre_README-powerusers.md`](../deliverables/pre_README-powerusers.md) | Evaluate and use the contract through formal, detailed practical guidance. Start with an ordinary outcome-oriented request and show how the agent handles it, then situations, conditions, limitations, exceptions and examples. Reference detail must be findable without preceding the first example. This remains user documentation. |

Use plain Markdown, descriptive headings, direct links and comparison tables. Introduce terms before use, and methods where they explain an action or choice. Present default behavior before optional requester controls, and the workflow before its activities. Connect request, decision trigger, context and evidence, action, result and next step. Phase names and definition links alone do not explain that path. Read examples without relying on the editing conversation.

The consumer guides have no numeric length target or limit. Detail and useful repetition serve understanding. Assess navigation and the combined impression of headings and examples, keeping consequential qualifications near their claims. Avoid empty categories, obligatory templates and formalism without explanatory value. The contract's standing-context constraint applies separately to `AGENTS.md`. [`02.0-formulation/deliverables/baseline.md` § Portability and standing-context qualifications](../../02.0-formulation/deliverables/baseline.md#portability-and-standing-context-qualifications)

## Explanatory ownership and evidence

Use the mechanism documents to check rationale, and keep the practical guide focused on the requester's experience. Check whether readers can use summaries of procedures, reference assignments and lifecycles with the contract and applicable bridges installed, even when they consult the guides separately. Use [`docs/methodology.md` § Canonical knowledge ownership](../../docs/methodology.md#canonical-knowledge-ownership) to review the ownership of any necessary repetition.

Check claims about operating rules against [`04-candidate/deliverables/pre_AGENTS.md`](../deliverables/pre_AGENTS.md). The transitional clause index can help when checking how a rule relates to design rationale or accepted intent. [`docs/contract-traces.md` § Contract clause index](../../docs/contract-traces.md#contract-clause-index)

Check that method explanations retain the contract's operational meaning without importing whole frameworks or stronger source rhetoric. Clear rules need no routine method research. [`03.0-design/deliverables/methods-and-references.md` § Principles and reference boundaries](../../03.0-design/deliverables/methods-and-references.md#principles-and-reference-boundaries)

Check that the guides describe instruction precedence, permissions, approvals and compliance consistently with the delivered contract and the adopting tool's actual instruction hierarchy and permissions. For claims about how a provider discovers or loads instruction files, compare the applicable official documentation and observed behavior in the target environment. Keep the date and applicability of provider evidence with the guidance it supports. [`03.0-design/deliverables/delivery-and-portability.md` § Installed paths and provider discovery](../../03.0-design/deliverables/delivery-and-portability.md#installed-paths-and-provider-discovery)

When a practical example and a technical account describe the same situation, check their shared assumptions whenever either changes. Alternative paths state their assumptions. Illustrative choices and editorial checks cannot become policy.

**In the current guides.** These pairs reflect the guides and mechanisms as currently written. Revise them as either side changes.

- The practical CSV walkthrough ([`04-candidate/deliverables/pre_README-powerusers.md` § From a request to a result](../deliverables/pre_README-powerusers.md#from-a-request-to-a-result)) shows the requester's experience. The technical walkthrough ([`03.0-design/deliverables/mechanisms/work-cycle.md` § How the design works in a task](../../03.0-design/deliverables/mechanisms/work-cycle.md#how-the-design-works-in-a-task)) states the scenario assumptions and explains design choices.
- For review-only work, compare the practical record examples ([`04-candidate/deliverables/pre_README-powerusers.md` § Records during review and exploration](../deliverables/pre_README-powerusers.md#records-during-review-and-exploration)) with the assessment-write mechanism ([`03.0-design/deliverables/mechanisms/requester-decisions-and-reporting.md` § Assessment writes and durable findings](../../03.0-design/deliverables/mechanisms/requester-decisions-and-reporting.md#assessment-writes-and-durable-findings)).
- For validation, compare the guide's evidence examples ([`04-candidate/deliverables/pre_README-powerusers.md` § Assess the result](../deliverables/pre_README-powerusers.md#assess-the-result)) with the conditions for substituting a check ([`03.0-design/deliverables/mechanisms/engineering-and-validation.md` § Validation and test evidence](../../03.0-design/deliverables/mechanisms/engineering-and-validation.md#validation-and-test-evidence)).
- The guide's provider evidence dates ([`04-candidate/deliverables/pre_README-powerusers.md` § Evidence dates](../deliverables/pre_README-powerusers.md#evidence-dates)) distinguish the checks behind its compatibility guidance ([`04-candidate/deliverables/pre_README-powerusers.md` § Tool compatibility](../deliverables/pre_README-powerusers.md#tool-compatibility)).

## Meaning and evidence checks

Review the complete reader task, including headings and walkthroughs. Design's transitional review checks and illustrations help here. Choose those that bear on the claim and the reader's task. For example, the semantic checks suit a revised explanation of a condition or exception, the example checks suit a walkthrough, and the illustrations show how the contract's conditions and exceptions apply in particular situations. Not every check or illustration applies to every change. [`03.0-design/docs/design-review.md` § Meaning and evidence checks](../../03.0-design/docs/design-review.md#meaning-and-evidence-checks) · [`03.0-design/docs/design-illustrations.md`](../../03.0-design/docs/design-illustrations.md)

Follow the reader from the guide to the file to copy and its destination. Can someone preserve existing project knowledge and install only the applicable instructions without replacing the project's README? Check each guide's links and displayed paths in their intended contexts and confirm that the reader can complete the task without engineering navigation. [`04-candidate/docs/delivery.md` § Verify delivery by context](delivery.md#verify-delivery-by-context)

## Reader comprehension questions

The questions follow the current guides' organization. Revise them as the guides change.

| After reading | The reader should explain |
| --- | --- |
| [`04-candidate/deliverables/pre_README.md`](../deliverables/pre_README.md) | Objectives, files to install, adoption checks, and token-control limits. |
| [`04-candidate/deliverables/pre_README-powerusers.md` § From a request to a result](../deliverables/pre_README-powerusers.md#from-a-request-to-a-result) | Initial framing, why that increment, completion evidence, and findings informing the next authorized step. |
| Pausing or continuing ([`04-candidate/deliverables/pre_README-powerusers.md` § When the agent pauses or continues](../deliverables/pre_README-powerusers.md#when-the-agent-pauses-or-continues)) | Informing, consulting and reporting, prior-direction triggers, binding limits, useful updates without per-increment reports, and handoff state. |
| Investigation ([`04-candidate/deliverables/pre_README-powerusers.md` § When an investigation is needed](../deliverables/pre_README-powerusers.md#when-an-investigation-is-needed)) | Inquiry versus context gathering and validation, already-communicated uncertainty, bounds without announced allowances, evidence sufficiency and reassessment, and notification versus consultation. |
| Requirements and documentation ([`04-candidate/deliverables/pre_README-powerusers.md` § Use requirements and documentation](../deliverables/pre_README-powerusers.md#use-requirements-and-documentation)) | Canonical knowledge, record triggers, and why recording cannot authorize decisions. |

For reader testing, ask members of the reference audience to perform and explain these tasks in their own words. Distinguish inability to find an answer from misunderstanding it, and observed comprehension from editorial prediction. Keep observations in working or review records. Editorial review alone does not establish usability.
