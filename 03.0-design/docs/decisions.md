# Design decisions and alternatives

## Architecture decisions

Decisions about **what solution to realize** appear in the [index of accepted choices and superseded controls](#selected-design-and-retained-decisions). These records belong with the specification in Design's deliverables and remain here pending migration.

Decisions about **how to do Design work** belong here in supporting documentation. See [one practice for developing the solution](#one-practice-for-developing-the-solution), [Quick Design Session](#quick-design-session-for-solution-choices) and [documentation ownership](#ownership-of-contract-design-documentation).

For both kinds of decision, use the shared engineering decision statuses. [`docs/conventions.md` § Decision records](../../docs/conventions.md#decision-records)

### One practice for developing the solution

**Accepted.** The requester chose a single practice, *Develop and specify the solution*, for new work and reconsideration alike. A separate reassessment practice would repeat the same reasoning about requirements, alternatives and interactions, as well as the shared guidance on findings and change. Reconsideration can confirm a choice without a revision or leave a question open. [`03.0-design/docs/maintaining-design.md` § Develop and specify the solution](maintaining-design.md#develop-and-specify-the-solution)

The responsibility covers direct realization as well as mechanisms. Make reliance on Formulation discoverable without duplicating the specification or prescribing a record for every provision. The shared decision establishes the boundary between solution choices and realization discretion. [DEC-022 — Complete solution specification and evaluation independence](../../docs/decisions/DEC-022-complete-solution-specification-and-evaluation-independence.md#dec-022--complete-solution-specification-and-evaluation-independence)

### Quick Design Session for solution choices

**Context.** A small change to an instruction can affect decisions throughout a task. Settling for the first plausible mechanism can hide these effects. A full design exercise for every local clarification would add work even where the existing solution is adequate.

The [Agile Alliance account of Quick Design Session](https://agilealliance.org/glossary/quick-design-session/) describes developers coming together at a whiteboard for choices with far-reaching consequences. It favors several credible alternatives, ideally three or more, examined through a specific scenario such as the course of an acceptance test. Ron Jeffries places these sessions alongside planning and ongoing design through refactoring in [Essential XP: Emergent Design](https://ronjeffries.com/xprog/classics/expemergentdesign/).

**Decision.** The requester adopted a proportionate adaptation within Design. The freely available glossary account gives contributors enough guidance to challenge a proposed solution when the choice arises, without a separate design phase, paid publication or specialized tool. Keep the comparison of credible alternatives in concrete situations. Use the accepted specification and its examples rather than evaluation definitions. Include retaining a suitable solution when relevant.

Neither account specifies a fee or restriction on applying the method. Under [Article 2 of the WIPO Copyright Treaty](https://www.boe.es/buscar/doc.php?id=BOE-A-2010-9638), copyright protects expression and excludes procedures and methods of operation as such. This supports applying the adaptation free of charge in commercial work. The assessment covers comparing alternatives in the project's own scenarios and implies no permission to reproduce the authors' protected material.

**Status.** Accepted as a complementary engineering practice. It neither replaces reference BDD nor prescribes a method for agents using the contract. [`docs/methodology.md` § Selecting complementary engineering practices](../../docs/methodology.md#selecting-complementary-engineering-practices)

**Consequences.** Work individually or collaboratively, with or without AI assistance. A mental walkthrough, a discussion or a sketch can expose a trade-off. No meeting, whiteboard, time limit, particular representation or minimum number of alternatives is required. Do not invent competitors to fill a quota. Comparison can reveal assumptions but cannot demonstrate agent behavior or authorize a choice. Preserve consequential proposals, decisions and reasons under the shared methodology. [`03.0-design/docs/maintaining-design.md` § Investigate credible alternatives](maintaining-design.md#investigate-credible-alternatives)

### Ownership of contract-design documentation

**Context.** A single document would save links but mix the tasks of understanding the architecture, maintaining individual prescriptions and investigating earlier choices.

**Decision.** The requester approved separate owners for the contract architecture, detailed specifications, decisions and alternatives, and editorial review with non-normative illustrations. Keep prescriptions with the rationale needed to apply them. Use direct references to connect these accounts.

**Status.** Accepted. The requester authorized local implementation. The approval and independent review concerned documentation ownership, not acceptance of mechanisms or evidence of agent behavior. [DEC-005 — Separate owners for architecture, authority, and decision rationale](../../docs/decisions/DEC-005-separate-owners-for-architecture-authority-and-decision-rationale.md#dec-005--separate-owners-for-architecture-authority-and-decision-rationale)

**Consequences.** Readers can go directly to the owner of a question. Moving an owner requires maintaining those references. [`03.0-design/deliverables/contract-design.md`](../deliverables/contract-design.md) now leads to five mechanism specifications, delivery and portability, and methods and references. Two subsequent changes qualify the original arrangement:

- The owner authorized separate specifications for how an authorized increment progresses and when a blocking question warrants investigation, including the evidence for stopping or continuing. [`03.0-design/deliverables/mechanisms/work-cycle.md`](../deliverables/mechanisms/work-cycle.md) · [`03.0-design/deliverables/mechanisms/bounded-inquiry.md`](../deliverables/mechanisms/bounded-inquiry.md)
- The editorial checks and illustrations were separated. Checks evolve with the reader's task; illustrations evolve with the mechanisms they depict. [`03.0-design/docs/design-review.md`](design-review.md) · [`03.0-design/docs/design-illustrations.md`](design-illustrations.md)

Neither change altered the meaning or status of mechanisms or requirements. The stage interfaces distinguish the specification from product requirements, operating instructions and evaluation criteria. [`docs/architecture.md` § Stage interfaces](../../docs/architecture.md#stage-interfaces)

The requester subsequently distinguished engineering decisions from solution decisions and required material awaiting migration to remain identifiable until its placement is resolved. [`03.0-design/docs/README.md` § Transitional — pending migration](README.md#transitional--pending-migration)

## Product solution decisions

### Selected design and retained decisions

**Transitional — pending migration.** This qualification concerns only where Design keeps its solution decisions and their history. The requester confirmed that both “Selected current design” and “Selected integration design” mean **Accepted** within the scope of the selection. Each prescription retains its strength, conditions, exceptions and qualifications until an authorized decision changes or supersedes it.

Selection does not establish an enduring Formulation requirement, implementation, fidelity or measured effectiveness. Some inherited prescriptions still lack independent requirements traceability. Neither their current rationale nor the correspondence to a requirement establishes a missing historical derivation.

The qualified contract-size target is an upstream constraint, not a local wording decision. Formulation establishes its measurement, exception, compression review and loading headroom. [`02.0-formulation/deliverables/baseline.md` § Portability and standing-context qualifications](../../02.0-formulation/deliverables/baseline.md#portability-and-standing-context-qualifications)

| Choice | Status and rationale |
| --- | --- |
| Work cycle, progression guards, triggered rules | **Accepted.** Layer composition ([`03.0-design/deliverables/contract-design.md` § Three interacting layers](../deliverables/contract-design.md#three-interacting-layers)) explains cross-phase applicability and why phase placement must not confine duties. No permanent three-layer requirement or measured benefit is claimed. |
| Bounded commitments, PDSA, focused practices | **Accepted.** The combination was judged sufficient for the agreed design. Method selection ([`03.0-design/deliverables/methods-and-references.md` § Choosing or replacing methods](../deliverables/methods-and-references.md#choosing-or-replacing-methods)) explains complementary responsibilities without additional umbrella frameworks; replacement remains possible under selection constraints. |
| Role-specific knowledge ownership | **Accepted.** Role-specific ownership supersedes the default ranking of project sources. [`03.0-design/deliverables/mechanisms/knowledge-and-documentation.md` § Documentation choices](../deliverables/mechanisms/knowledge-and-documentation.md#documentation-choices) explains why different knowledge owners cannot share one precedence ladder and how unresolved conflicts are handled. |
| Provider-specific bridges | **Accepted** for integration. Bridge rationale ([`03.0-design/deliverables/delivery-and-portability.md` § Why the bridges differ](../deliverables/delivery-and-portability.md#why-the-bridges-differ)) distinguishes import from read/follow, preserves provenance, and explains provider limits and the absence of common bootstrap policy. |
| Compact wording | The nine identified compromises remain **Accepted** within their original scope ([`03.0-design/deliverables/delivery-and-portability.md` § Current wording trade-offs](../deliverables/delivery-and-portability.md#current-wording-trade-offs)). The original decision treated every new compromise as a Design decision, even without an intended rule change. For individual requester review, contributors had to record what became less explicit, where the operative meaning remained and the likely effects on interpretation and effort. Only that classification and review procedure are **Superseded**. The requester's later engineering decision on *wording discretion in Candidate* recognized that even less explicit wording can realize the same solution. It left such choices to contributors within existing implementation authorization where required behavior, readability, usability and applicable constraints are preserved. [`03.0-design/docs/maintaining-design.md` § Specify the selected solution](maintaining-design.md#specify-the-selected-solution) |
| [Effort-baseline checkpoints](#superseded-effort-baseline-checkpoint), [advance inquiry declarations](#superseded-inquiry-announcement-and-stopping-rule), [routine-report suppression and consultation strength](#superseded-report-suppression-and-consultation-strength), [method-reference inquiry exemption](#superseded-method-reference-inquiry-exemption) | **Superseded.** Each record explains the earlier choice and links to its successor in the current design. These reasons establish neither enduring product acceptance nor measured effects on agent adherence or token use. |

### Superseded effort-baseline checkpoint

The agent set task and increment effort baselines using requester direction where available and its own judgment otherwise. The baselines could be qualitative and served as fixed comparison points across attempts and handoffs. Material growth required disclosure and requester direction before added effort, even within agreed scope. Only the requester could revise a baseline or approve the disclosed growth. The checkpoint aimed to expose both unexpectedly heavy work within an increment and cumulative growth across increments. It depended on judgment about material growth and had no automatic enforcement. [Scope and status of solution decisions pending migration](#product-solution-decisions)

Under the current authorization and limit rules ([`03.0-design/deliverables/mechanisms/requester-decisions-and-reporting.md` § Authorization and requester decisions](../deliverables/mechanisms/requester-decisions-and-reporting.md#authorization-and-requester-decisions)), a higher agent estimate alone creates no checkpoint. The agent must respect requester-imposed limits and checkpoints, reassess cumulative progress before expanding work or starting another increment or attempt, and seek direction if the evidence does not justify the next increment. The separate duty to consult on consequential choices still applies.

### Superseded inquiry announcement and stopping rule

Inquiry beyond context gathering required an advance declaration of the question, scope, objective, effort limit, and evidence needed. Sufficient evidence or the declared limit ended the attempt and triggered a report, including when the answer remained inconclusive. Declaring an allowance made the commitment visible without enforcing a quota or reserving an approval decision. [Scope and status of solution decisions pending migration](#product-solution-decisions)

Current inquiry rules ([`03.0-design/deliverables/mechanisms/bounded-inquiry.md`](../deliverables/mechanisms/bounded-inquiry.md)) require prompt notice of material uncertainty blocking the next decision and its significance unless already communicated in the request or task framing. Context gathering is exempt from inquiry notification and remains subject to scope and limits. Inquiry ends when evidence is sufficient. At an increment's bounds, insufficient evidence requires reassessment before any further investigation. Each further attempt needs justification from preceding findings and must stay within authorization, limits, and checkpoints. Report relevant inquiry outcomes at completion, handoff, or when seeking requester input. Neither a declared allowance nor a report for each attempt is required. Removing the declaration does not establish equivalent behavior or token savings.

### Superseded report suppression and consultation strength

The prohibition on drafting or sending routine reports unless requested or required aimed to avoid spending effort on unused narration. It reduced opportunities for routine visibility without demonstrating savings. Current reporting ([`03.0-design/deliverables/mechanisms/requester-decisions-and-reporting.md` § Reporting and continued execution](../deliverables/mechanisms/requester-decisions-and-reporting.md#reporting-and-continued-execution)) recommends minimizing routine reports and keeping intermediate updates concise and useful. Consolidation remains mandatory at completion, handoff, or a request for input. Initial framing, inquiry notification, and disclosures affecting authorization or decisions retain their separate triggers and timing. [Scope and status of solution decisions pending migration](#product-solution-decisions)

The superseded consultation rule treated asking about unsettled consequential choices as a SHOULD alongside mandatory controls for unresolved intent, permission, and baseline growth. Where no mandatory trigger applied, the timing of consultation remained a matter of judgment. The current decision guard ([`03.0-design/deliverables/mechanisms/requester-decisions-and-reporting.md` § Authorization and requester decisions](../deliverables/mechanisms/requester-decisions-and-reporting.md#authorization-and-requester-decisions)) requires requester direction before adopting or implementing new consequential architectural or lasting design direction, or materially departing from established direction, unless the specific choice is already authorized. Asking first about other unsettled material choices remains a SHOULD. Retrospective reports and ADRs cannot supply prior authorization.

### Superseded method-reference inquiry exemption

Narrow consultation to clarify material method ambiguity was exempt from inquiry framing. The exemption kept explanatory links usable without opening a broader research assignment, but it also exempted consultation that investigated a blocking uncertainty. Disclosure of the ambiguity, source, and interpretation was still required. [Scope and status of solution decisions pending migration](#product-solution-decisions)

Current reference rules ([`03.0-design/deliverables/methods-and-references.md` § Principles and reference boundaries](../deliverables/methods-and-references.md#principles-and-reference-boundaries)) permit the same narrow reading and require disclosure without importing obligations. Its purpose determines whether inquiry notification and conduct rules apply, including the exception for uncertainty and significance already communicated in the request or task framing. Clear rules must not be researched. Before broader research, the agent must explain the unresolved uncertainty and ask the requester for direction.
