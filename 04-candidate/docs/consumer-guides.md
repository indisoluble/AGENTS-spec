# Reviewing the consumer guides

Use these checks when writing a guide or changing something it explains. Review the reader's whole task, including headings, examples and links. The guides and their review add no operating duties, accepted requirements, evaluation criteria or approval step. [`04-candidate/docs/maintaining-candidate.md` § Realize the selected solution](maintaining-candidate.md#realize-the-selected-solution)

## Reader paths

Assume familiarity with Git and coding agents. A junior developer should be able to adopt the contract without first studying its methods.

**Adoption guide.** Explain the offering, benefits and limitations concisely. Present the objectives in order, first token control, then requester awareness and control over consequential decisions. Avoid promises of savings or compliance. Can someone use this guide alone to protect existing project knowledge before replacing instructions, install the right files, check adoption and try a first task? [`04-candidate/deliverables/pre_README.md`](../deliverables/pre_README.md) · [`01-discovery/deliverables/objectives-and-rationale.md` § Established objectives](../../01-discovery/deliverables/objectives-and-rationale.md#established-objectives)

**Practical guide.** “Power users” want enough detail to evaluate and use the contract. They need no prior expertise in its methods. Start with an ordinary request for an outcome. Show what prompts a decision, which evidence guides the agent's action and how the result informs the next step. Use further examples to explain conditions, limits and exceptions from the requester's perspective. Introduce the workflow before individual activities, default behavior before optional controls and terms before using them. Explain a method where it helps the reader understand a choice. Keep detailed reference material easy to find after the first example. [`04-candidate/deliverables/pre_README-powerusers.md`](../deliverables/pre_README-powerusers.md)

Use plain Markdown, descriptive headings, direct links and tables for comparisons. Keep consequential qualifications near the claims they limit. Repeat enough for readers entering at an example or consulting either guide separately. Check that summaries of procedures, reference assignments and lifecycles remain usable with the contract and applicable bridges installed. Avoid empty categories and templates that add no explanation.

Neither guide has a numeric length target or limit. The standing-context constraint applies to `AGENTS.md`. [`02.0-formulation/deliverables/baseline.md` § Portability and standing-context qualifications](../../02.0-formulation/deliverables/baseline.md#portability-and-standing-context-qualifications)

## Meaning and evidence checks

Read an example without the editing conversation. Can a reader distinguish the assumed facts, an illustrative choice, permitted alternatives and what is required? Change one assumption and follow the outcome. For example, if the requester specifically required an unavailable check, would the reader recognize that alternative evidence cannot replace it?

Choose the transitional Design checks and illustrations that bear on the claim and the reader's task. Use the semantic checks for a revised permission or exception, the example checks for a walkthrough and a relevant illustration to explore an interaction. The illustrations establish no requirements, coverage or results. [`03.0-design/docs/design-review.md` § Meaning and evidence checks](../../03.0-design/docs/design-review.md#meaning-and-evidence-checks) · [`03.0-design/docs/design-illustrations.md`](../../03.0-design/docs/design-illustrations.md)

For adoption, follow the links and displayed paths in each intended context. Can readers identify the files to copy and their destinations, preserve local knowledge and install only the applicable instructions without replacing the project's README or consulting engineering documentation? [`04-candidate/docs/delivery.md` § Verify delivery by context](delivery.md#verify-delivery-by-context)

## Explanatory ownership and evidence

Check operating claims against [`04-candidate/deliverables/pre_AGENTS.md`](../deliverables/pre_AGENTS.md). Use Design for rationale and follow necessary repetition back to its owner. The transitional clause index can help locate known relationships to Design and accepted intent. [`docs/methodology.md` § Canonical knowledge ownership](../../docs/methodology.md#canonical-knowledge-ownership) · [`docs/contract-traces.md` § Contract clause index](../../docs/contract-traces.md#contract-clause-index)

Preserve the contract's method assignments and consultation limits. A guide can explain a method without importing an entire framework, strengthening a rule or suggesting research into clear rules. [`03.0-design/deliverables/methods-and-references.md` § Principles and reference boundaries](../../03.0-design/deliverables/methods-and-references.md#principles-and-reference-boundaries)

Check claims about precedence, permissions, approvals and compliance against the contract and the tool's actual controls. For discovery and loading, compare dated official documentation with observations in the target interface and configuration. Keep the date, applicability and limits of each check with the claim it supports. Rechecking one diagnostic does not refresh unrelated evidence. [`03.0-design/deliverables/delivery-and-portability.md` § Installed paths and provider discovery](../../03.0-design/deliverables/delivery-and-portability.md#installed-paths-and-provider-discovery)

### Relationships in the current guides

These comparisons and the [comprehension questions](#reader-comprehension-questions) reflect the current guides. Their placement remains provisional. When either account changes, recheck shared assumptions and update the comparisons as needed. Explain any different assumptions behind alternative paths.

- The practical CSV walkthrough ([`04-candidate/deliverables/pre_README-powerusers.md` § From a request to a result](../deliverables/pre_README-powerusers.md#from-a-request-to-a-result)) shows the requester's experience. The technical walkthrough ([`03.0-design/deliverables/mechanisms/work-cycle.md` § How the design works in a task](../../03.0-design/deliverables/mechanisms/work-cycle.md#how-the-design-works-in-a-task)) states the scenario assumptions and explains design choices.
- For review-only work, compare the practical record examples ([`04-candidate/deliverables/pre_README-powerusers.md` § Records during review and exploration](../deliverables/pre_README-powerusers.md#records-during-review-and-exploration)) with the assessment-write mechanism ([`03.0-design/deliverables/mechanisms/requester-decisions-and-reporting.md` § Assessment writes and durable findings](../../03.0-design/deliverables/mechanisms/requester-decisions-and-reporting.md#assessment-writes-and-durable-findings)).
- For validation, compare the guide's evidence examples ([`04-candidate/deliverables/pre_README-powerusers.md` § Assess the result](../deliverables/pre_README-powerusers.md#assess-the-result)) with the conditions for substituting a check ([`03.0-design/deliverables/mechanisms/engineering-and-validation.md` § Validation and test evidence](../../03.0-design/deliverables/mechanisms/engineering-and-validation.md#validation-and-test-evidence)).
- The guide's provider evidence dates ([`04-candidate/deliverables/pre_README-powerusers.md` § Evidence dates](../deliverables/pre_README-powerusers.md#evidence-dates)) distinguish the checks behind its compatibility guidance ([`04-candidate/deliverables/pre_README-powerusers.md` § Tool compatibility](../deliverables/pre_README-powerusers.md#tool-compatibility)).

## Reader comprehension questions

Use these questions to check whether readers can apply the distinctions each passage explains. Revise them as the guides change.

| After reading | The reader should explain |
| --- | --- |
| [`04-candidate/deliverables/pre_README.md`](../deliverables/pre_README.md) | Objectives, files to install, adoption checks, and token-control limits. |
| [`04-candidate/deliverables/pre_README-powerusers.md` § From a request to a result](../deliverables/pre_README-powerusers.md#from-a-request-to-a-result) | Initial framing, why that increment, completion evidence, and findings informing the next authorized step. |
| Pausing or continuing ([`04-candidate/deliverables/pre_README-powerusers.md` § When the agent pauses or continues](../deliverables/pre_README-powerusers.md#when-the-agent-pauses-or-continues)) | Informing, consulting and reporting, prior-direction triggers, binding limits, useful updates without per-increment reports, and handoff state. |
| Investigation ([`04-candidate/deliverables/pre_README-powerusers.md` § When an investigation is needed](../deliverables/pre_README-powerusers.md#when-an-investigation-is-needed)) | Inquiry versus context gathering and validation, already-communicated uncertainty, bounds without announced allowances, evidence sufficiency and reassessment, and notification versus consultation. |
| Requirements and documentation ([`04-candidate/deliverables/pre_README-powerusers.md` § Use requirements and documentation](../deliverables/pre_README-powerusers.md#use-requirements-and-documentation)) | Canonical knowledge, record triggers, and why recording cannot authorize decisions. |

For reader testing, ask members of the reference audience to perform and explain these tasks in their own words. Distinguish inability to find an answer from misunderstanding it, and observed comprehension from editorial prediction. Keep observations in working or review records. Editorial review alone does not establish usability.
