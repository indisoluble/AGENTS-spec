# Maintaining Formulation

You can start with a proposed rule, a disputed example or feedback about an existing requirement. Exercise the four practices together or move among them as the work warrants. When you complete an increment or pause, make it easy to see what is settled, what remains open and which work depends on the answer. [`docs/methodology.md` § Applying engineering practices proportionately](../../docs/methodology.md#applying-engineering-practices-proportionately) · [`docs/methodology.md` § Consolidating engineering knowledge](../../docs/methodology.md#consolidating-engineering-knowledge)

## Formulate requirements and constraints

Use Discovery's objectives, priorities and rationale to understand the intended outcome. Read the relevant proposed rules, examples, open questions and requester conclusions together. Compare the outcome with existing requirements and applicable constraints. [`01-discovery/README.md` § Discovery outputs](../../01-discovery/README.md#discovery-outputs)

For behavior, state who acts, under what conditions and with what observable result. For a product property, specify what must hold and when. Preserve the difference between obligations, permissions and qualified recommendations.

Describe what each constraint governs, how strongly it applies, how to measure it where relevant and which exceptions it allows. A measurement can show that an outcome exceeds a target. The constraint's strength and any applicable exception determine whether that excess is permitted. Treating a qualified target as a hard ceiling can rule out outcomes the specification permits.

A requirement can specify an exact product property while leaving the mechanism open. Ask whether another mechanism could satisfy that property or produce the same permitted outcome. Keep that option open wherever the requirement and constraints allow it.

Prefer EARS where its patterns suit behavioral requirements. For product properties, use EARS or precise natural language as appropriate. Express constraints in precise prose or another representation suited to the knowledge. [`docs/conventions.md` § Requirements notation](../../docs/conventions.md#requirements-notation)

## Explore concrete examples

Use relevant Discovery examples or develop cases during Formulation. Choose cases for the distinctions they reveal. Look for a situation where plausible interpretations lead to different answers. Try a counterexample or vary a condition to expose a missing qualification, an exception or the boundary between a permitted outcome and a violation.

In a hypothetical library, staff must get approval before lending an item from a special collection unless the loan is already authorized. For ordinary loans with unusual terms, staff should normally ask first. A special-collection loan with existing authorization can proceed without another request. If staff lend the same item without approval, reporting the loan afterwards leaves the prior approval requirement unmet. Making prior approval mandatory for ordinary loans with unusual terms would turn the recommendation into a duty.

### Formulate examples of intended behavior

Prefer Given/When/Then, as in Discovery. Make the relevant facts, event and observable outcome clear enough for a reader to understand and use in automation. Choose another form when it conveys the distinction more clearly. [`01-discovery/docs/practices.md` § Add or revise a proposed example](../../01-discovery/docs/practices.md#add-or-revise-a-proposed-example)

Show how the requirement applies in those circumstances. If the example shows one permitted response, check that incidental details leave other permitted responses available. When drawing on a Discovery case, link to it and distinguish the details covered by the accepted specification from alternatives still under exploration.

## Review and confirm the specification

Read the requirements, constraints and examples together. Check that they faithfully express the requester's intent and are consistent, feasible and verifiable. Look beyond the examples for conditions where the wording could weaken a duty, turn a permission into an obligation or lose an exception.

Check that the specification is precise enough to distinguish satisfying outcomes from violations independently of the selected solution. State the intended behavior and applicable constraints clearly enough that realizing a solution requires no assumptions about unsettled product intent. [`docs/architecture.md` § Stage interfaces](../../docs/architecture.md#stage-interfaces)

If the work exposes a consequential gap, ambiguity or conflict in its foundations, investigate it with the responsible owner as far upstream as necessary. Return unsettled product intent to Discovery with the circumstances that distinguish the alternatives and their consequences. Continue independent work and explore alternatives to inform the decision without assuming its outcome. [`docs/methodology.md` § Progressive refinement](../../docs/methodology.md#progressive-refinement)

### Establish what the decision covers

A requester conclusion in Discovery can settle a question while acceptance of the specification is still pending. Obtain the requester's acceptance of the specification or the relevant revision. The requester alone decides what to accept. One decision can cover several requirements, constraints and examples together. Examples within its scope are part of the specification and establish how the requirements apply.

Preserve the conditions, exceptions and qualifications of what the requester accepted. For a partial decision, distinguish pending specification acceptance from unresolved product intent. Return unresolved product questions to Discovery and preserve their consequences for the affected work. Directory placement, normative wording, implementation and passing evaluations cannot establish or extend acceptance. [`docs/methodology.md` § Formulation (02.0)](../../docs/methodology.md#formulation-020)

## Maintain the specification

Integrate accepted changes with the requirements, constraints and examples they affect. The current specification must tell readers what applies and what remains open without requiring them to reconstruct its acceptance history.

Readers can ordinarily rely on the accepted specification as established, within its stated scope and qualifications, without a separate approval reference for each requirement. [`docs/methodology.md` § Canonical knowledge ownership](../../docs/methodology.md#canonical-knowledge-ownership)

### Trace requirements to their foundations

Link each requirement directly to the Discovery rules from which it derives. Discovery links those rules to the objectives they serve. Avoid repeating objective links already supplied by the rules. Several rules may inform one requirement and one rule may inform several requirements.

Preserve direct relationships to other knowledge that shapes the requirement, such as a requester decision that establishes an exception or an externally imposed constraint. Make gaps explicit without inventing intermediate rules.

A requirement needs no links to the knowledge that depends on it. Searching for its identifier or link target finds explicit references, but dependents that rely on it without a reference need further investigation. [`docs/methodology.md` § Canonical knowledge ownership](../../docs/methodology.md#canonical-knowledge-ownership)

### Reconsider established knowledge

Feedback can challenge the specification. Bring its observations, their conditions and the limits of the evidence to the owner responsible for the knowledge concerned. Questions about what the specification says or requires stay with Formulation. Unsettled product intent returns to Discovery. A clarification that preserves accepted meaning needs no new product decision, but a change to what counts as satisfaction requires the requester's acceptance. When foundations change, reassess the affected requirements, constraints and examples and their relationships. [`docs/methodology.md` § Changing established engineering knowledge](../../docs/methodology.md#changing-established-engineering-knowledge)

Preserve significant decisions and their rationale, consequential history and material limits on sources and evidence. Distinguish the reasons the requester gave from later interpretations. [`docs/conventions.md` § Decision records](../../docs/conventions.md#decision-records)
