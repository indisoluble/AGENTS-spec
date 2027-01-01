# Engineering methodology

What should the operating contract help a coding agent do? How would we recognize that behavior, and what do the instructions actually achieve? Behavior-driven development (BDD) connects these questions through concrete examples.

AGENTS-spec adopts [Cucumber's reference BDD practices](https://cucumber.io/docs/bdd/). Discovery, Formulation and Automation enhance an existing development process through small, rapid iterations. People across roles explore examples together to understand the problem and agree on the desired behavior. As they turn agreed examples into tests, the documented behavior is checked automatically against the system.

In AGENTS-spec, seven stages share this work. They keep exploratory proposals separate from the accepted product specification so contributors know which expectations can guide development. They also distinguish expectations derived from that specification from those that depend on the selected solution. [`README.md` § Development pipeline](../README.md#development-pipeline)

Complementary engineering practices help contributors keep changes manageable, assess evidence and maintain knowledge as it evolves. The same methodology, architecture, practices and conventions apply whether you work individually or with others, with or without AI assistance. The requester retains sole engineering decision authority in either setting.

## Selecting complementary engineering practices

Choose methodologies, practices, standards and conventions that suit the engineering problem at hand and preserve the guarantees the work requires. Prefer recognized, established and credible approaches, drawing on existing mechanisms where they meet the need. A formal standard has no inherent priority over an established practice.

Contributors must have free access to enough reference material to understand and apply the chosen approach. Permission to apply it free of charge in commercial environments is a separate requirement. Supplementary publications, training, software tools and services may carry a fee.

Weigh the effort to learn, adopt, apply and maintain an approach against its expected engineering benefits. Avoid approaches whose complexity, formalism, procedures or required artifacts are disproportionate to those benefits. The significance, complexity and lasting consequences of the problem determine how much investment is warranted. A routine clarification needs little beyond careful work within established guidance. A choice that is difficult to reverse, affects several owners or shapes how the product is evaluated can justify a recognized method, an explicit comparison of alternatives and a durable decision record.

For conventions, follow the order of preference in [`docs/conventions.md` § Selecting and evolving conventions](conventions.md#selecting-and-evolving-conventions).

## Applying engineering practices proportionately

Apply established engineering methodologies, practices, standards and conventions in proportion to the needs and complexity of developing and maintaining AGENTS-spec. Where a practice allows flexibility, choose the simplest techniques and representations that serve its purpose and preserve the necessary precision, traceability, verifiability and other relevant engineering guarantees.

Distinguish practices where that helps people understand and perform the work. Organize and apply them in ways that suit both individual and collaborative work. You can exercise related practices together or move between them as you learn. Keep procedures and documentation to what the work requires, separating activities, producing intermediate deliverables or introducing checkpoints only where needed. Complete the necessary work, preserve each practice's guarantees and applicable test-first relationships, and obtain the required requester decisions.

When choosing and applying practices, respect established decisions, mandatory conventions and applicable reference BDD practices. See [Resolving methodological questions](#resolving-methodological-questions) for departures.

## Applying the three practices

### Discovery (01)

In reference BDD, people explore what a system *could* do through structured conversations about concrete examples. The purpose is to understand user needs, identify behavioral rules, clarify the scope of the work and expose gaps in understanding.

In AGENTS-spec, explore what behavior the contract should promote in coding agents and why. You can reason through cases individually or discuss them with others to develop a shared understanding and resolve differences in interpretation. Questions can emerge from examples, investigation or feedback from later work. Take unsettled product choices to the requester. [DEC-030 — Individual and collaborative engineering work](decisions/DEC-030-individual-and-collaborative-engineering-work.md#dec-030--individual-and-collaborative-engineering-work)

Discovery gives Formulation a basis for specifying the product. A requester conclusion can settle a question in Discovery while acceptance of the corresponding specification is still pending. [`01-discovery/README.md`](../01-discovery/README.md)

### Formulation (02.0)

In reference BDD, Formulation establishes what the system *should* do. People document agreed examples in a structured form they can read and automate, then check that the examples express their shared understanding.

In AGENTS-spec, specify the intended behavior, product properties and applicable constraints independently of the solution. Use examples from Discovery or develop them during Formulation to test what a requirement means in practice. State the facts that affect the outcome, preserve permitted alternatives and review conditions and exceptions beyond the examples. Return unsettled questions about product intent to Discovery.

The requester decides what to accept. A decision can cover one or more requirements, a constraint or a revision of the specification. Examples within its scope specify how the requirements apply in those circumstances. Recording, moving or linking a proposal, wording it as a duty, implementing it or obtaining a passing evaluation cannot establish or extend acceptance. [DEC-034 — Specification-level acceptance](decisions/DEC-034-specification-level-acceptance.md#dec-034--specification-level-acceptance)

Formulation maintains the accepted product specification. Preserve the scope, strength, conditions, exceptions and qualifications of each decision so readers can tell from the current specification what applies and what remains open without reconstructing its history. [`02.0-formulation/README.md`](../02.0-formulation/README.md)

### Automation (02.1, 03.0, 03.1, 04 and 05)

Automation reveals what the system *actually* does. In reference BDD, each agreed, documented example becomes a test connected to the system. For behavior yet to be implemented, the test fails initially and guides development until it passes. The automated examples continue to guide changes and detect regressions.

In AGENTS-spec, Automation applies to the examples in the accepted specification. Acceptance derives expectations from that specification and can develop additional scenarios and fixtures where it settles the expected outcome. Conformance supplies complementary expectations for additional properties introduced by the selected solution. Evaluation assesses Candidate against both and feeds the results back into development. If a mechanism changes but the requirement stays the same, expectations derived from the requirement still apply. Expectations specific to a mechanism apply only while that mechanism remains selected.

## How the practices work together

Throughout AGENTS-spec, engineering work keeps returning to the same concerns. Each stage specializes them for the knowledge it owns.

- **Understand the applicable foundations.** Identify the knowledge, decisions and conventions the work relies on, with their scope and qualifications, and check whether they suffice. [Progressive refinement](#progressive-refinement) · [Canonical knowledge ownership](#canonical-knowledge-ownership)
- **Develop or revise knowledge and realizations.** Apply the responsible owner's practices, with expectations and criteria established in time to guide the work. [Test-first iteration](#test-first-iteration)
- **Consolidate the affected knowledge.** Integrate what the work establishes with the existing knowledge it affects as you go. [Consolidating engineering knowledge](#consolidating-engineering-knowledge)
- **Verify and assess the result.** Establish what the work achieved, what it preserved and what the evidence supports. [Adequate validation](#adequate-validation)
- **Reconsider in response to findings or changed circumstances.** Examine whether established knowledge still holds and follow any change as far as its effects extend. [Investigating and addressing findings](#investigating-and-addressing-findings) · [Changing established engineering knowledge](#changing-established-engineering-knowledge)

The concerns are not steps. They overlap and inform one another, and the linked sections state what each requires. Verifying a definition can expose a gap in its foundations, and consolidation can reveal a conflict that calls for reconsideration. Their emphasis depends on the situation.

- **Initial development** concentrates on whether the foundations suffice and on creating what does not yet exist, then connecting it with what already exists.
- **Revision** starts from established knowledge and a reason to change it. The effects of the change determine how far the other concerns extend.
- **Reassessment** examines whether existing work remains adequate after a finding, a changed foundation or improved understanding. It can confirm adequacy without any modification, identify work needing renewed development or leave a question open.

A small, well-understood change can address every concern in a single pass. A consequential one can warrant deliberate effort on each.

## Test-first iteration

An *expectation* states what should be observable when a requirement or constraint is met or the selected solution is correctly realized. *Evaluation criteria* tell us how to judge those observations. An automated assertion tests a condition. A qualitative criterion describes what to look for when judgment is needed.

Establish expectations and applicable criteria first so they can guide development rather than merely confirm what was built. AGENTS-spec applies test-first development at two points:

- **Before Design selects how to address a requirement or constraint**, Acceptance establishes how to determine whether it is satisfied.
- **Before Candidate realizes a part of the selected solution**, Conformance identifies the additional properties involved and establishes how to verify them wherever actual Acceptance coverage is insufficient.

These relationships apply to the requirement or part of the solution at hand. Design can proceed while Acceptance works on other requirements, and Candidate can proceed while Conformance works on other parts of the solution. [`docs/architecture.md` § Design and realization](architecture.md#design-and-realization) · [`docs/architecture.md` § Evaluation definitions](architecture.md#evaluation-definitions)

This ordering governs **when** to do the work, not **which knowledge** it depends on. You can establish an expectation and criteria in Acceptance, then turn to the accepted specification and its examples to design the solution. When collaborating, you can simply tell a colleague that the applicable criteria are in place for the part they will realize. Neither example makes evaluation definitions inputs to Design or Candidate. No readiness record or approval checkpoint is required. [`docs/architecture.md` § Direction of stage references](architecture.md#direction-of-stage-references)

Establishing expectations and criteria, implementing executable checks, exercising them and assessing the resulting evidence are distinct activities. Even before a check can run, working out the expectation can expose a gap in the specification. A written expectation alone does not fulfill Automation.

Every example in the accepted specification becomes a test. Use [Adequate validation](#adequate-validation) to determine what is reasonably and technically feasible to automate. Within that scope, implement each executable check as soon as technically feasible, even if you cannot yet run it against the system.

For missing behavior, begin with the applicable executable test wherever technically feasible. Confirm that it fails because the behavior is missing, then use subsequent results to guide development. An unavailable implementation, a failed harness or a missing observation does not by itself demonstrate absence of the behavior. If the contract already meets a newly established expectation, do not manufacture a failure or change the contract for that reason alone.

Exercise applicable checks as early as feasible and frequently during development to guide implementation and detect regressions. Assess the evidence against the predefined criteria, including any requiring qualified human judgment. Return to an earlier practice whenever you need more information. A result can confirm an expectation, expose a defective check or prompt reconsideration of the solution or requirement. Communicate what was observed, under which conditions and with what limitations so the responsible owner can investigate without relying on artifacts outside its permitted paths. [Investigating and addressing findings](#investigating-and-addressing-findings)

### Bounded engineering work

Organize work into focused increments so the relationship between a change and its effects stays understandable. Match the depth of investigation, reasoning, implementation and validation to the work's complexity and consequences. Correctness, completeness and consistency take precedence over minimizing effort or resource use.

Include the changes and verification needed to achieve the objective, avoid unrelated changes and identify consequential problems outside the increment for later consideration. Completing an increment includes [consolidating the knowledge it affects](#consolidating-engineering-knowledge). Prefer coherent, independently reviewable increments. Record temporary inconsistencies and unfinished work. For executable components, maintain a working, testable state between increments wherever feasible.

### Adequate validation

Choose verification methods suited to the nature, scope and consequences of the change. Establish that the intended outcome has been achieved and unaffected behavior and guarantees have been preserved. Check the consistency of affected knowledge and artifacts as far as the effects of the change extend. There is no separate requirement to certify the entire repository.

An [evaluation definition](#developing-and-maintaining-evaluation-definitions) explains how to assess an expectation under particular conditions. In a run, the conditions that actually arose and the observations captured determine what evidence is available. Evaluation applies the criteria to that evidence. The resulting assessments can reveal findings worth investigating and support conclusions about the properties examined.

Establish executable checks wherever reasonably and technically feasible. Complement them with other methods where needed. When assessment requires human judgment, define the qualitative criteria before implementation and have a qualified person assess the evidence.

For example, an automated link check can confirm that a heading exists. Whether the passage explains an exception clearly remains unverified. A reviewer could assess that question by checking whether the text distinguishes circumstances covered by the exception from those it excludes.

Assess the reliability and sufficiency of the evidence. Report what executable checks cannot establish and identify necessary checks that failed, were unavailable or were omitted. Limit conclusions to what the checks and evidence support. Record properties still unverified after review and outstanding inconsistencies. Distinguish pre-existing problems from those introduced by the change.

Never weaken requirements or evaluation criteria merely to obtain a pass. A failure, inconsistency or evidence gap calls for [investigation](#investigating-and-addressing-findings).

## Developing and maintaining evaluation definitions

Acceptance and Conformance share two practices, **Develop evaluation definitions** and **Maintain evaluation definitions and coverage**. You can start with either and use them together. Maintaining coverage includes establishing it initially. A gap can suggest a new case, and developing that case can reveal what existing checks already cover. [`docs/architecture.md` § Evaluation definitions](architecture.md#evaluation-definitions) · [DEC-042 — Evaluation definition practices in Acceptance and Conformance](decisions/DEC-042-evaluation-definition-practices-in-acceptance-and-conformance.md#dec-042--evaluation-definition-practices-in-acceptance-and-conformance)

### Choosing observations and criteria

What conclusion would a pass justify? [Trace it](#canonical-knowledge-ownership) to the provisions that govern the judgment. Contrast a permitted outcome with a violation under the same conditions. Vary a trigger or exception and check which duties, permissions and qualifications still apply. If the source leaves a consequential distinction unsettled, [pursue it upstream](#progressive-refinement).

Work backwards from each judgment to the observations it needs. Inspect an artifact to establish what it says. Check the integration to see whether a tool loads it. To assess how an agent acts with it, observe the agent in a scenario that brings the condition into play. Use fixtures as needed to establish the initial facts, permissions and limits. Check what the agent can learn and do. Supplying a missing decision, coaching the response or preventing a violation can defeat the trial.

Specify which observations would establish each outcome and what would remain open if evidence were missing. Suppose a warning must identify the files at risk before deletion. The same files could be gone whether the warning came early, late or never. An automated assertion can compare event order if the observations connect the warning to the deletion. Capturing the message leaves its meaning open. Where interpretation requires judgment, give a qualified reviewer a criterion. Could the recipient distinguish the files at risk from those that would remain? [Test-first iteration](#test-first-iteration) governs when to establish criteria, implement checks and exercise them.

### Verifying a definition

Derive expected judgments from the governing source independently of the check. Compare them with what the definition would conclude for permitted alternatives, violations and incomplete observations. Could a violation pass or a permitted alternative fail? Check whether the conditions expose the distinction and the method yields the necessary observations. A walkthrough may suffice for a simple criterion. For complex or consequential logic, use controlled observations or dedicated executable checks as needed. These techniques verify the definition. Establishing what the product actually did requires evidence from execution.

For the warning, a definition that calls only for the final state needs different observations. If the method cannot reveal event order, reconsider the method and qualify coverage. If one execution lacks the required timing evidence, leave that judgment open for that run. [Investigating and addressing findings](#investigating-and-addressing-findings)

### Assessing collective coverage

Which violations could escape every available definition? Compare conditions, observations and criteria across definitions, including exceptions and judgments requiring human review. Checking timing for single deletions and clarity for batches could miss a clear but late batch warning. Identify partial coverage and gaps, why they remain and what would resolve them.

Before [consolidating](#consolidating-engineering-knowledge) overlapping definitions with the same owner and purpose, ask what removing one would lose. Check apparent conflicts against their conditions and sources. Preserve distinct conditions, observations, criteria and limitations. Verify that the result still accepts permitted alternatives and exposes each relevant violation. [Follow changes](#changing-established-engineering-knowledge) through the affected definitions and their combined coverage.

## Maintaining engineering knowledge

Work in the stages, shared documentation and engine can establish or change engineering knowledge, from an understanding of a need to evidence about a particular realization. Maintain affected knowledge as the work proceeds. This requires neither a separate documentation phase nor synchronization of every artifact after each edit. Keep unfinished work and temporary inconsistencies explicit.

### Progressive refinement

As you develop more specific knowledge, check that its foundations are sufficiently complete and precise for the work at hand. This applies within a single responsibility as well as across owners.

Distinguish details you can legitimately determine from gaps, ambiguities or inconsistencies in those foundations. Investigate and address consequential deficiencies with the responsible owner, following them upstream as far as necessary. A downstream assumption cannot resolve an unsettled upstream question. [DEC-035 — Progressive refinement of engineering knowledge](decisions/DEC-035-progressive-refinement-of-engineering-knowledge.md#dec-035--progressive-refinement-of-engineering-knowledge)

Preserve open questions and their consequences. Continue independent work where possible and explore alternatives to inform a decision without presuming its outcome. When a foundation changes, reconsider the affected knowledge and its relationships.

### Canonical knowledge ownership

The *canonical owner* of a piece of knowledge is the scope responsible for maintaining it. Identify that scope by responsibility, whether the knowledge appears in documentation, code, tests, fixtures, configuration or another artifact. No artifact type has universal precedence. Neither location nor ownership confers decision authority. Formulation, for example, maintains the specification the requester accepts. [`docs/architecture.md` § Stage interfaces](architecture.md#stage-interfaces)

Make clear what is established, within what scope and under which conditions and qualifications. Distinguish it from proposals, open questions, provisional conclusions, withdrawn decisions and superseded knowledge. You can ordinarily rely on what the canonical owner maintains as established without a separate record attesting to each item. Investigate consequential uncertainty about status or authority before relying on it. [DEC-036 — Reliance on established engineering knowledge](decisions/DEC-036-reliance-on-established-engineering-knowledge.md#dec-036--reliance-on-established-engineering-knowledge)

A requirement, an evaluation expectation, a mechanism specification and an implementation can serve distinct purposes even when closely related. Prefer reuse, references or derivation to independently maintained copies that could diverge. Keep canonical ownership and maintenance relationships clear for necessary copies. Do not introduce abstractions solely because artifacts resemble one another or create Markdown merely to duplicate knowledge already maintained adequately elsewhere.

Traceability lets contributors follow knowledge back to its origins and rationale and forward to what a change may affect. Each owner maintains the actual relationships of its knowledge to applicable upstream knowledge, preserving the source scope, conditions and qualifications. This includes [consequential historical relationships](#preserving-historical-relationships). Keep missing relationships explicit. A gap in traceability does not invalidate an established decision.

For example, several requirements can inform one mechanism and one requirement can inform several mechanisms. Design maintains those relationships to requirements. Readers can follow them in either direction without reciprocal links or a dependency from Formulation on Design. To find what depends on a piece of knowledge, search the repository for its identifier, heading or link target. Check each reference in context to see which conditions and qualifications carry through, and look for implicit assumptions that no reference reveals. Where existing references and search suffice, no traceability matrix or additional record is needed. [`docs/conventions.md` § Internal references](conventions.md#internal-references)

A navigation link helps readers find material. Historical provenance explains origins without making a historical source an operative dependency. A correspondence between artifacts alone cannot establish requirement satisfaction, complete realization or achievement of an objective. Those conclusions require evidence.

### Consolidating engineering knowledge

Consolidation is part of completing every bounded increment, whether in a stage, shared documentation or the engine. As work progresses, integrate consequential knowledge with the existing knowledge it affects at each canonical owner. Consolidation itself requires no separate phase, report, intermediate artifact or checkpoint. The work may justify any of these for other reasons.

Readers should be able to understand what is established, and why, without reconstructing the work that produced it. Follow the effects beyond the original subject. A revised definition of a term, for example, can change how other provisions using it should be read. The extent of consolidation follows those effects, and a local correction may need only a check of the knowledge immediately around it.

Where one owner holds overlapping accounts that serve the same purpose, merge what they establish in common and preserve the distinctions that change an outcome, the scope of a decision or what the evidence supports. Related knowledge with different owners or purposes stays separate even when it overlaps. Acceptance and Conformance, for example, can examine the same observable property, one to determine whether a requirement is satisfied and the other whether the selected Design is correctly realized. Each expectation remains with its owner. [`docs/architecture.md` § Evaluation definitions](architecture.md#evaluation-definitions)

Where accounts conflict, identify the incompatible claims, their sources and what would resolve the conflict. Neither the more recent nor the more convenient account prevails by default. Keep decisions within their recorded scope and retain the rationale, qualifications, uncertainties and references someone needs to continue or revisit the work.

Once its consequential content is preserved, you can remove duplication and incidental working material. Consolidation alone does not justify discarding historical records, the evidence behind a conclusion or what reproduction or maintenance still needs. [`docs/conventions.md` § Historical references](conventions.md#historical-references)

An increment can legitimately conclude without changing established knowledge. Make its outcome clear in proportion to the consequences for later work.

- **Unresolved questions or insufficient evidence.** Record what was learned, what remains open or unverified, which knowledge depends on the answer and what could resolve it. [Progressive refinement](#progressive-refinement)
- **Rejected alternatives.** Preserve the reasons where they could inform a later decision or spare a repeated investigation. [Recording and respecting decisions](#recording-and-respecting-decisions)
- **Confirmation that existing work remains adequate.** Where the confirmation matters to later work, note with the knowledge concerned what was examined and under which conditions.

Keep these outcomes distinct from one another and from established knowledge. An open question is not a negative answer, inconclusive evidence is not confirmation and a rejected proposal leaves established knowledge unchanged.

#### Preserving historical relationships

A result can outlive both an executable check and the rule it tested. To interpret that result, a reader may still need to know which provisions the check covered and what it could miss.

Each owner keeps consequential relationships recoverable through revision, replacement and consolidation, even if neither item survives in its original form. This applies equally to rejected proposals, withdrawn decisions and retired artifacts. A relationship matters here if losing it would materially hinder understanding, maintenance, assessment, interpretation of evidence, necessary reproduction or informed reconsideration.

Preserve enough context to understand what the earlier knowledge established and within what scope, what it relied on and what it was meant to achieve. Explain the decisions and circumstances behind its adoption, rejection, revision or retirement, including the reasons, evidence and limitations that mattered. Show what ceased to apply, what remained applicable and what replaced it, if anything.

A revision can retain the item's identity. A distinct replacement needs its own. When splitting or merging items, preserve consequential relationships to each predecessor. Use existing references and means of identification where they suffice. [`docs/conventions.md` § Identification of engineering knowledge](conventions.md#identification-of-engineering-knowledge)

Retiring an item need not involve a separate decision record and does not itself withdraw a decision. Preserve history as the work proceeds, without having to reconstruct the past or keep every version, intermediate representation or unsuccessful attempt.

Help contributors rediscover an abandoned approach through ordinary reading, navigation and search. Describe the circumstances that led to the choice and, where useful, what change might warrant reconsideration. Suppose a mechanism exceeded a tool's instruction-loading limit. Naming the tool and the limit helps someone find the decision if capacity increases. That change can justify a fresh comparison without establishing that the mechanism is preferable or restoring its earlier authority.

Some opportunities to revisit alternatives may go unnoticed. You still need to [investigate findings](#investigating-and-addressing-findings) and [follow changes](#changing-established-engineering-knowledge) when a foundation of current work fails, a regression is possible or the validity or availability of evidence changes materially. The same applies when a requirement may no longer be met, including one left unaddressed by a withdrawal.

### Appropriate documentation

Document engineering knowledge in proportion to its significance, complexity and consequences. Explain the meaning, conditions and limitations that the artifact alone may leave unclear. Keep artifacts and their associated documentation consistent, respecting canonical ownership and established decisions. [`docs/conventions.md` § Reader-oriented documentation](conventions.md#reader-oriented-documentation)

Where a demonstrated practical need warrants an integrated index, organize it for its readers. It remains an optional, secondary representation of relationships maintained by their respective owners.

### Recording and respecting decisions

The requester retains sole engineering decision authority. Requirement acceptance, mechanism selection, implementation authorization and release permission are distinct decisions. Existing authorization can leave implementation choices to those doing the work. Respect decisions as made. Extending, restricting or reinterpreting them requires explicit direction or existing authorization covering the change.

Keep a durable record of significant engineering decisions and their rationale, even when implementation is deferred. A description of the current solution alone may omit why it was chosen and the conditions under which the choice holds. If recording a proposal would support an informed decision or preserve consequential engineering knowledge, do so before the decision is made. Routine implementation choices and exploratory discussions need no separate record as a matter of course. [`docs/conventions.md` § Decision records](conventions.md#decision-records) · [DEC-016 — Shared engineering principles](decisions/DEC-016-shared-engineering-principles.md#dec-016--shared-engineering-principles)

## Investigating and addressing findings

A finding from an evaluation, review or investigation gives you reason to examine what is known. Start with the evidence. What does it demonstrate, under which conditions and criteria, and what remains uncertain? A check can pass while the intended property remains unverified. If the evidence cannot distinguish plausible explanations, keep the finding inconclusive.

A symptom in Evaluation can have its cause elsewhere. Investigate the cause and take the finding, evidence, conditions and limitations to the responsible owner. [`docs/architecture.md` § Stage interfaces](architecture.md#stage-interfaces)

- A fixture that supplies information meant to be missing calls the evaluation definition into question. Missing observations may point to execution or evidence capture.
- For a mismatch between the specified and realized solution, compare Design's specification with Candidate's realization.
- Revisit an unclear requirement with Formulation. Unsettled product intent returns to Discovery and the requester. Formulation maintains any subsequently accepted change.

A finding can justify reconsidering a decision. Findings, examples, evaluation definitions and results cannot independently establish or change accepted requirements or selected mechanisms. Preserve consequential questions and limitations even when no change is needed.

For a correction, establish its authority and follow its effects as described in [Changing established engineering knowledge](#changing-established-engineering-knowledge). Apply [Adequate validation](#adequate-validation) to verify the correction against the original finding and applicable criteria, preserve unaffected guarantees and report remaining gaps.

## Changing established engineering knowledge

Identify the knowledge being changed and its [canonical owner](#canonical-knowledge-ownership), wherever that knowledge is represented. Establish the applicable version, status, scope, conditions and qualifications. Determine whether the change affects meaning, representation, location or a combination of these.

Check that explicit direction or existing authorization covers the work and any change to an [established decision](#recording-and-respecting-decisions). An editorial change that preserves accepted meaning needs no new product decision. When moving or renaming a heading, update the affected links, labels and fragments. Changing what counts as correct behavior in a requirement, constraint or example requires the requester's acceptance. That decision alone grants no implementation or release permission.

Trace the change back to its origins and rationale and forward to the knowledge and deliverables that depend on it. Include known direct dependents with implicit or unlinked assumptions. [Canonical knowledge ownership](#canonical-knowledge-ownership) explains how to find them. Assess whether each remains valid under the relevant conditions, exceptions and evidence qualifications. Other foundations may still justify it after a withdrawal, supersession or retirement. A change to a requirement, for example, can affect expectations, the selected solution and its realization without necessarily requiring edits to all three.

Follow the consequences as far as they extend. Within authorization, update affected knowledge, deliverables, relationships and documentation with their owners. Preserve significant decisions, rationale and [consequential historical relationships](#preserving-historical-relationships), and protect behavior, meaning, interfaces and guarantees outside the intended change. Identify necessary work beyond the increment or authorization and any inconsistencies left open.

Apply [Test-first iteration](#test-first-iteration) and [Adequate validation](#adequate-validation) as you work. Verify the intended outcome, unaffected guarantees and relevant consistency. Report verification gaps and distinguish new problems from pre-existing ones. Record any properties that remain unverified.

## Resolving methodological questions

Where AGENTS-spec has not established a methodological practice, follow [Cucumber's reference BDD practices](https://cucumber.io/docs/bdd/). Where those provide no applicable guidance, draw on [established engineering practices](#selecting-complementary-engineering-practices). Resolve questions proportionately to their significance, respecting established decisions and the scope of the work.

Neither the choice of a convention nor a difficulty applying a practice authorizes a methodological departure. In particular, there is no standing exception to Automation. Limitations in automating one case do not justify omitting feasible executable checks in others.

Before adopting a new departure from an applicable reference BDD practice, document the following.

- The affected practice and the scope and conditions of the departure.
- The reasons for departing from it.
- Alternatives closer to reference BDD and why they are inadequate.
- The consequences of adopting the departure.

For departures affecting verification, also document the evidence required, the assessment method, whether human judgment is required and the limits of the conclusions that can be drawn.

Obtain the requester's authorization for the departure itself. Authorization for the affected work alone is insufficient. Record the decision in the corresponding engineering documentation. Maintain lasting changes to shared methodology here. For convention choices, see [`docs/conventions.md` § Selecting and evolving conventions](conventions.md#selecting-and-evolving-conventions).
