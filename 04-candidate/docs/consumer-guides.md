# Developing and reviewing the consumer guides

Start with a task the reader faces, such as adopting the contract in an existing project or deciding whether a reported result is sufficient. What does the reader already know? What must they be able to decide or do after reading?

The guides explain how to adopt and use the contract without adding operating duties. Reviewing them establishes no accepted requirements, evaluation criteria or approval step. [`04-candidate/docs/maintaining-candidate.md` § Realize the selected solution](maintaining-candidate.md#realize-the-selected-solution)

## Reader paths

Assume familiarity with Git and coding agents. A junior developer should be able to use either guide without first studying the methods in the contract.

**Adoption and first use.** Keep the guide concise. Explain the contract's benefits and limits. A reader using this guide alone should be able to choose and install the applicable files, check adoption and try a first task. Explain how to protect existing project knowledge before the first step that could overwrite it. Introduce the concepts needed to get started and to understand what to expect.

**Practical use.** “Power users” want enough detail to evaluate and use the contract. Start with an ordinary request for an outcome. Show the workflow from the requester's perspective before explaining individual activities. Introduce default behavior before optional controls, define terms before using them and explain methods where they clarify a choice. Use further examples to explore conditions, limits and exceptions. Make reference material easy to find after the first example.

Neither guide has a numeric length target or limit. Judge additional detail by what it helps readers understand or do. The standing-context constraint applies to `AGENTS.md`. [`02.0-formulation/deliverables/baseline.md` § Portability and standing-context qualifications](../../02.0-formulation/deliverables/baseline.md#portability-and-standing-context-qualifications)

## Develop an explanation

For a procedure, tell readers what they need, what to do and how to check the result. For a decision, explain what prompts it, whose choice it is and which facts would change the answer. Use plain Markdown, descriptive headings and direct links. A table can help readers compare alternatives. Avoid templates or categories that add no explanation. [`docs/conventions.md` § Reader-oriented documentation](../../docs/conventions.md#reader-oriented-documentation)

Build a walkthrough around the decision it should make clear. State the assumed circumstances, show how the evidence supports the action and explain how the result informs the next authorized step. Distinguish what the contract requires from one way to carry it out. Keep consequential qualifications close to the claim, including in headings and summaries that readers may consult separately.

**Hypothetical example.** Suppose agents must identify changed files in a report and may either list them or link to the changes. “Check that the report lists the files” makes a valid link look like an omission. Try “Check which files changed. In this example the agent lists them in the report. A link to the changes would also suffice.”

Repeat enough context for someone starting at an example or using just one guide. Link to the contract for the full rule. When the rule changes, check each restatement against it, including advice that relies on it implicitly. Keep engineering references out of both guides. [`docs/methodology.md` § Canonical knowledge ownership](../../docs/methodology.md#canonical-knowledge-ownership)

## Meaning and evidence checks

**Compare the accounts.** Check operating claims against [`04-candidate/deliverables/pre_AGENTS.md`](../deliverables/pre_AGENTS.md). Use Design to check the selected solution and its rationale. The transitional [`docs/contract-traces.md` § Contract clause index](../../docs/contract-traces.md#contract-clause-index) can help locate known relationships to Design and accepted intent.

When either the technical or consumer explanation changes, work through the same situation using each account. Do they agree on who acts, when and with what authority? Is the action required, recommended, permitted or prohibited? Vary a condition or exception and follow the consequences through the headings, examples, summaries and linked advice. Explain any different assumptions behind alternative paths. Investigate conflicts at their source.

When replacing an example, identify what readers should learn from it. Check that the new situation brings out the relevant distinctions and revisit passages in both guides that relied on the old facts.

Use Design's transitional checks for the claim at hand, such as the semantic checks for a permission or the example checks for a walkthrough. Try a relevant illustration to explore how rules interact. Preserve these uses when the review aids migrate. Illustrations establish no requirements, coverage or results. [`03.0-design/docs/design-review.md` § Meaning and evidence checks](../../03.0-design/docs/design-review.md#meaning-and-evidence-checks) · [`03.0-design/docs/design-illustrations.md`](../../03.0-design/docs/design-illustrations.md)

**Check adoption and compatibility.** Follow the setup instructions, links and displayed paths in each intended context. Can readers identify the files to copy and their destinations, preserve local knowledge and install only the applicable instructions without replacing the project's README or consulting engineering documentation? Check that summaries of procedures, reference assignments and lifecycles remain usable with just the contract and applicable bridges installed. [`04-candidate/docs/delivery.md` § Verify delivery by context](delivery.md#verify-delivery-by-context)

For discovery and loading claims, compare dated official guidance with observations in the target interface and configuration. Check claims about precedence, permissions, approvals and compliance against the contract and the tool's actual controls. When an integration changes, revisit both guides, including any diagnostic advice. Keep the date, applicability and limits of each check with the claim it supports. Rechecking one diagnostic does not refresh unrelated evidence. [`04-candidate/docs/delivery.md` § Diagnose a delivery or loading issue](delivery.md#diagnose-a-delivery-or-loading-issue)

**Check what readers can do.** Walk through the task without relying on the editing conversation. For reader testing, ask intended readers to find the guidance, explain it in their own words and perform the task. Distinguish difficulty finding an answer from misunderstanding it. Someone who can explain a rule may still overlook its exception in practice. Keep observations in working or review records. Editorial review alone cannot establish usability.

## Reviewing the current guides

Check that the adoption guide presents the two originally ranked objectives in order and that the practical guide preserves their priority. Token control comes first, then requester awareness and control over consequential decisions. Reliable project knowledge supports both. Avoid promises of savings or compliance. [`01-discovery/deliverables/objectives-and-rationale.md` § Original priorities](../../01-discovery/deliverables/objectives-and-rationale.md#original-priorities)

Preserve the contract's method assignments and the limits on consultation and inquiry. Explain the selected practice without importing a whole framework, strengthening a rule or suggesting research into clear rules. [`03.0-design/deliverables/methods-and-references.md` § Principles and reference boundaries](../../03.0-design/deliverables/methods-and-references.md#principles-and-reference-boundaries)

### Relationships in the current guides

These comparisons and the [reader questions](#reader-comprehension-questions) are provisional aids for maintaining [`04-candidate/deliverables/pre_README.md`](../deliverables/pre_README.md) and [`04-candidate/deliverables/pre_README-powerusers.md`](../deliverables/pre_README-powerusers.md). Recheck their assumptions and update them as the guides and technical accounts change. Preserve the relationships and distinctions until the second-pass review of the guides settles their disposition.

- **CSV import.** The practical walkthrough shows the requester's experience. Design states the scenario assumptions and explains the choices. Compare what is already agreed about invalid rows and what evidence justifies the first increment. [`04-candidate/deliverables/pre_README-powerusers.md` § From a request to a result](../deliverables/pre_README-powerusers.md#from-a-request-to-a-result) · [`03.0-design/deliverables/mechanisms/work-cycle.md` § How the design works in a task](../../03.0-design/deliverables/mechanisms/work-cycle.md#how-the-design-works-in-a-task)
- **Review-only work.** Compare the record examples with the rules for writes during assessment. Distinguish permission to write from a duty to record, including what happens when a required write is prohibited. [`04-candidate/deliverables/pre_README-powerusers.md` § Records during review and exploration](../deliverables/pre_README-powerusers.md#records-during-review-and-exploration) · [`03.0-design/deliverables/mechanisms/requester-decisions-and-reporting.md` § Assessment writes and durable findings](../../03.0-design/deliverables/mechanisms/requester-decisions-and-reporting.md#assessment-writes-and-durable-findings)
- **Validation.** Check the evidence examples against the conditions for substituting a check. Would a reader recognize that even sufficient alternative evidence can replace only an unavailable check that was not specifically required? [`04-candidate/deliverables/pre_README-powerusers.md` § Assess the result](../deliverables/pre_README-powerusers.md#assess-the-result) · [`03.0-design/deliverables/mechanisms/engineering-and-validation.md` § Validation and test evidence](../../03.0-design/deliverables/mechanisms/engineering-and-validation.md#validation-and-test-evidence)
- **Provider compatibility.** Match each claim to the date and scope of the documentation check supporting it. These checks cannot establish behavior across tools. [`04-candidate/deliverables/pre_README-powerusers.md` § Evidence dates](../deliverables/pre_README-powerusers.md#evidence-dates) · [`04-candidate/deliverables/pre_README-powerusers.md` § Tool compatibility](../deliverables/pre_README-powerusers.md#tool-compatibility)

### Reader comprehension questions

| After reading | The reader should explain |
| --- | --- |
| [`04-candidate/deliverables/pre_README.md`](../deliverables/pre_README.md) | Objectives, files to install, adoption checks, and token-control limits. |
| [`04-candidate/deliverables/pre_README-powerusers.md` § From a request to a result](../deliverables/pre_README-powerusers.md#from-a-request-to-a-result) | Initial framing, why that increment, completion evidence, and findings informing the next authorized step. |
| Pausing or continuing ([`04-candidate/deliverables/pre_README-powerusers.md` § When the agent pauses or continues](../deliverables/pre_README-powerusers.md#when-the-agent-pauses-or-continues)) | Informing, consulting and reporting, prior-direction triggers, binding limits, useful updates without per-increment reports, and handoff state. |
| Investigation ([`04-candidate/deliverables/pre_README-powerusers.md` § When an investigation is needed](../deliverables/pre_README-powerusers.md#when-an-investigation-is-needed)) | Inquiry versus context gathering and validation, already-communicated uncertainty, bounds without announced allowances, evidence sufficiency and reassessment, and notification versus consultation. |
| Requirements and documentation ([`04-candidate/deliverables/pre_README-powerusers.md` § Use requirements and documentation](../deliverables/pre_README-powerusers.md#use-requirements-and-documentation)) | Canonical knowledge, record triggers, and why recording cannot authorize decisions. |
