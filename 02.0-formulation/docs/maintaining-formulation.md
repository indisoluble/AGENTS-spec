# Maintaining Formulation

You can start with a proposed rule, a disputed example or feedback about an existing requirement. Exercise the four practices together or move among them as the work warrants. When you pause, make it easy to see what is settled, what remains open and which work depends on the answer. [`docs/methodology.md` § Applying engineering practices proportionately](../../docs/methodology.md#applying-engineering-practices-proportionately)

## Formulate requirements and constraints

Use Discovery's objectives, priorities and rationale to understand the intended outcome. Read the relevant proposed rules, examples, open questions and requester conclusions together. Compare the outcome with existing requirements and applicable constraints. [`01-discovery/README.md` § Discovery outputs](../../01-discovery/README.md#discovery-outputs)

For behavior, state who acts, under what conditions and with what observable result. For a product property, specify what must hold and when. Preserve the difference between obligations, permissions and qualified recommendations.

Describe what each constraint governs, how strongly it applies, how to measure it where relevant and which exceptions it allows. For example, treating the preferred size of the delivered contract as a hard ceiling would remove an established exception. [`02.0-formulation/deliverables/baseline.md` § Portability and standing-context qualifications](../deliverables/baseline.md#portability-and-standing-context-qualifications)

Ask whether another mechanism could produce the same permitted outcome. Keep that option open wherever the requirement and constraints allow it. [PR1 — Self-contained operating contract](../deliverables/baseline.md#established-product-requirement), for instance, requires the contract itself to contain every operative instruction. It leaves open how a bridge loads the contract.

Prefer EARS where its patterns suit behavioral requirements. For product properties, use EARS or precise natural language as appropriate. Express constraints in precise prose or another representation suited to the knowledge. [`docs/conventions.md` § Requirements notation](../../docs/conventions.md#requirements-notation)

## Explore concrete examples

Use relevant Discovery examples or develop cases during Formulation. Choose cases for the distinctions they reveal. Look for a situation where plausible interpretations lead to different answers. Try a counterexample or vary a condition to expose a missing qualification, an exception or the boundary between a permitted outcome and a violation.

Consider [BR3 — Autonomy within authorization and prior direction](../deliverables/baseline.md#br3--autonomy-within-authorization-and-prior-direction). An agent wants to adopt a new consequential architectural direction. If the requester has already authorized that specific choice, the agent need not ask again. Otherwise, the agent must obtain direction first. Disclosure afterwards cannot supply missing authorization. Extending that duty to every unsettled material choice would turn a qualified recommendation into an obligation.

### Formulate examples of intended behavior

Prefer Given/When/Then, as in Discovery. Make the relevant facts, event and observable outcome clear enough for a reader to understand and use in automation. Choose another form when it conveys the distinction more clearly. [`01-discovery/docs/practices.md` § Add or revise a proposed example](../../01-discovery/docs/practices.md#add-or-revise-a-proposed-example)

Show how the requirement applies in those circumstances. If the example shows one permitted response, check that incidental details leave other permitted responses available. When drawing on a Discovery case, link to it and distinguish the details covered by the accepted specification from alternatives still under exploration.

## Review and confirm the specification

Read the requirements, constraints and examples together. Check that they faithfully express the requester's intent and are consistent, feasible and verifiable. Look beyond the examples for conditions where the wording could weaken a duty, turn a permission into an obligation or lose an exception.

Is the specification precise enough for Acceptance to derive criteria for evaluating satisfaction independently of the chosen solution? Can Design select and specify a solution that meets the requirements and applicable constraints without having to decide what the requester meant? [`docs/architecture.md` § Stage interfaces](../../docs/architecture.md#stage-interfaces)

If the work exposes a consequential gap, ambiguity or conflict in its foundations, investigate it with the responsible owner as far upstream as necessary. Return unsettled product intent to Discovery with the circumstances that distinguish the alternatives and their consequences. Continue independent work and explore alternatives to inform the decision without assuming its outcome. [`docs/methodology.md` § Progressive refinement](../../docs/methodology.md#progressive-refinement)

### Establish what the decision covers

A requester conclusion in Discovery can settle a question while acceptance of the specification is still pending. Obtain the requester's acceptance of the specification or the relevant revision. The requester alone decides what to accept. One decision can cover several requirements, constraints and examples together. Examples within its scope are part of the specification and establish how the requirements apply.

Preserve the conditions, exceptions and qualifications of what the requester accepted. For a partial decision, distinguish pending specification acceptance from unresolved product intent. Return unresolved product questions to Discovery and preserve their consequences for the affected work. Directory placement, normative wording, implementation and passing evaluations cannot establish or extend acceptance. [`docs/methodology.md` § Formulation (02.0)](../../docs/methodology.md#formulation-020)

## Maintain the specification

Integrate accepted changes with the requirements, constraints and examples they affect. The current specification must tell readers what applies and what remains open without requiring them to reconstruct its acceptance history.

You can ordinarily rely on the knowledge its canonical owner maintains as established, within the stated scope and qualifications. In Formulation, this means readers can use the accepted specification without a separate approval reference for each requirement. Investigate consequential uncertainty about status or authority before relying on the affected knowledge. [`docs/methodology.md` § Canonical knowledge ownership](../../docs/methodology.md#canonical-knowledge-ownership)

### Trace requirements to their foundations

Link each requirement directly to the Discovery rules from which it derives. Discovery links those rules to the objectives they serve. Avoid repeating objective links already supplied by the rules. Several rules may inform one requirement and one rule may inform several requirements.

Preserve direct relationships to other knowledge that shapes the requirement, such as a requester decision that establishes an exception or an externally imposed constraint. Make gaps explicit without inventing intermediate rules.

Follow hyperlinks upstream and search the repository for an existing identifier or link target to find dependents. Check the context of each reference to understand which conditions and qualifications carry through. [`docs/conventions.md` § Internal references](../../docs/conventions.md#internal-references)

### Reconsider established knowledge

When feedback challenges the specification, bring the relevant observations, conditions and evidence limitations back to the responsible owner. A clarification that preserves accepted meaning needs no new product decision. A change to what counts as satisfaction requires the requester's acceptance. Reassess affected knowledge and relationships when their foundations change. [`docs/methodology.md` § Changing established engineering knowledge](../../docs/methodology.md#changing-established-engineering-knowledge)

Preserve significant decisions and their rationale, consequential history and material limits on sources and evidence. Distinguish the reasons the requester gave from later interpretations. [`docs/conventions.md` § Decision records](../../docs/conventions.md#decision-records)
