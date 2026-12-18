# System-wide engineering decisions and rationale

These records explain the rationale and scope of choices that affect multiple stages.

## Finding relevant records

Consult the records relevant to the work rather than the whole collection. Current specifications remain at their respective owners; historical records explain their choices and successors.

| Concern | Records |
| --- | --- |
| Identifying and linking to engineering knowledge | [Stage identifiers and references to identified knowledge](#stage-identifiers-and-references-to-identified-knowledge) · [Identification of traceable knowledge](#identification-of-traceable-knowledge) · [Engineering relationships and transitional indexes](#engineering-relationships-and-transitional-indexes) |
| Stage interfaces, dependencies and the consumer boundary | [Complete solution specification](#complete-solution-specification-and-evaluation-independence) · [Seven-stage architecture](#seven-stage-pipeline-and-shared-evaluation-engine) · [Candidate staging](#conventional-candidate-stage-with-a-five-file-staging-boundary) |
| Evaluator requirements, case definitions and the shared engine | [Ownership of integrated evaluator requirements](#ownership-of-integrated-evaluator-requirements) · [Seven-stage architecture](#seven-stage-pipeline-and-shared-evaluation-engine) |
| Engineering methodology and independence from the product | [Reliance on established knowledge](#reliance-on-established-engineering-knowledge) · [Progressive refinement](#progressive-refinement-of-engineering-knowledge) · [Selection of complementary engineering practices](#selection-of-complementary-engineering-practices) · [Proportionate application of engineering practices](#proportionate-application-of-engineering-practices) · [Explanatory pattern for recurring engineering concerns](#explanatory-pattern-for-recurring-engineering-concerns) · [Consolidation as part of completing engineering increments](#consolidation-as-part-of-completing-engineering-increments) · [Individual and collaborative engineering work](#individual-and-collaborative-engineering-work) · [Person-led engineering and documentation readership](#person-led-engineering-and-documentation-readership) · [Engineering and product independence](#engineering-and-product-independence) · [Shared engineering principles](#shared-engineering-principles) · [Engineering relationships](#engineering-relationships-and-transitional-indexes) |
| Shared conventions, stage entry points and Authority removal | [Documentation roles within numbered stages](#documentation-roles-within-numbered-stages) · [Conceptual integration](#conceptual-integration-of-shared-engineering-documentation) · [Shared conventions and stage autonomy](#shared-conventions-and-stage-autonomy) · [Identification of traceable knowledge](#identification-of-traceable-knowledge) · [Redistribution of Authority](#redistribution-of-authority) |
| Current engineering decision authority and product acceptance | [Specification-level acceptance](#specification-level-acceptance) · [Requester-only engineering decision authority](#requester-only-engineering-decision-authority) · [Redistribution of Authority](#redistribution-of-authority) |
| Decision records, format and selective retrieval | [Decision records and historical retrieval](#decision-records-and-historical-retrieval) · [Nygard's ADR format for AGENTS-spec](#nygards-adr-format-for-agents-spec) |
| Documentation style, progression and organization | [Consistency across stage documentation](#consistency-across-stage-documentation) · [Person-led engineering and documentation readership](#person-led-engineering-and-documentation-readership) · [Technical writing and levels of detail](#technical-writing-and-levels-of-detail) · [Conceptual integration](#conceptual-integration-of-shared-engineering-documentation) · [Progressive shared documentation](#progressive-shared-documentation-and-organization) · [Methodology document name](#methodology-document-name) |
| Traceability and transitional contract indexes | [Engineering relationships and transitional indexes](#engineering-relationships-and-transitional-indexes) |
| Earlier shared documentation arrangements | [Integrated architecture and detailed owners](#integrated-engineering-architecture-with-focused-detailed-owners) · [Writing and maintenance guidance](#shared-guidance-for-writing-and-maintaining-documentation) · [Focused shared owners](#focused-owners-for-shared-engineering-documentation) · [Separate owners](#separate-owners-for-architecture-authority-and-decision-rationale) · [Conventions within existing owners](#documentation-conventions-within-existing-owners) |

## Architecture decisions

### Reliance on established engineering knowledge

**Accepted.** The Formulation review raised the question of whether every requirement needed a reference to its approval. The same question arises when using a selected solution, an evaluation criterion or a shared practice. The requester confirmed that contributors can ordinarily rely on what the canonical owner maintains as established within its scope. This applies to all seven stages, shared engineering knowledge and the shared engine. [`docs/methodology.md` § Canonical knowledge ownership](methodology.md#canonical-knowledge-ownership)

That reliance depends on owners distinguishing established knowledge from proposals, unresolved questions, provisional conclusions and superseded knowledge. Separate records solely to attest to each item's status would add maintenance work without clarifying what applies. Existing obligations to preserve significant decisions and their rationale, consequential historical knowledge and supporting evidence remain in force.

The requester retained [specification-level acceptance](#specification-level-acceptance) and removed the obligation to preserve every reviewed specification version. The current specification must communicate the scope of acceptance. Git history and the existing historical-reference convention suffice for consulting available earlier revisions, so Formulation needs no separate versioning mechanism. [`docs/methodology.md` § Formulation (02.0)](methodology.md#formulation-020) · [`docs/conventions.md` § Historical references](conventions.md#historical-references)

### Progressive refinement of engineering knowledge

**Accepted.** During the Formulation review, the requester accepted progressive refinement as a principle for all seven stages, shared engineering knowledge and the shared engine. The clarification connects iterative development and progressive specification with canonical knowledge ownership and change-impact analysis. [`docs/methodology.md` § Progressive refinement](methodology.md#progressive-refinement)

The guidance on findings and changes left contributors to infer how it applied while they were developing more specific knowledge. Checking whether the foundations are adequate during that work can reveal a gap before a downstream assumption conceals it. Following the relevant relationships upstream as far as necessary helps contributors address consequential deficiencies at their source.

Judging adequacy against the particular knowledge being established keeps development incremental and the work proportionate. Independent work can continue, and exploration can inform an upstream decision without settling it.

### Specification-level acceptance

**Accepted.** During the Formulation review, the requester chose to apply acceptance to the product specification within the scope of each decision. A concrete example can both illustrate a requirement and specify correct behavior in the circumstances it describes. When the decision covers the requirement and the example, it establishes both together. This supersedes the requirement that the requester expressly accept an example as defining correct behavior. [`docs/methodology.md` § Formulation (02.0)](methodology.md#formulation-020)

The earlier practice predates the inventory of 60 proposed examples. It preserved the scope of product decisions, gave evaluation expectations a basis independent of the solution and kept selected mechanisms from becoming product requirements through their use in examples. It later also preserved exploratory knowledge during refactoring. This decision grounded those guarantees in the scope and version of the accepted specification. The [subsequent clarification](#reliance-on-established-engineering-knowledge) removed only the obligation to preserve every reviewed version. Concrete examples continue to guide Formulation and Automation. [`docs/architecture.md` § Evaluation definitions](architecture.md#evaluation-definitions)

The decision concerns engineering practice. All 60 existing Discovery examples remain proposed, including those illustrating accepted requirements or recorded requester conclusions. The historical acceptance record gives the sources and limits of the earlier product decisions. [`02.0-formulation/docs/acceptance-record.md` § Limits of the decisions](../02.0-formulation/docs/acceptance-record.md#limits-of-the-decisions)

### Consistency across stage documentation

**Accepted, with the supporting-file recommendation later withdrawn.** The requester initially chose previously reviewed stages as a reference when developing or reviewing documentation of equivalent scope in subsequent numbered stages. A familiar progression and organization help contributors find guidance that serves the same purpose as they move between stages. In Discovery, the stage README introduces the work and its outputs, and the supporting documentation index directs readers by task to guidance on exploring behavior and maintaining the deliverables. [`01-discovery/README.md`](../01-discovery/README.md) · [`01-discovery/docs/README.md`](../01-discovery/docs/README.md)

The [required stage entry points and their roles](#documentation-roles-within-numbered-stages) give readers a common starting point. Beyond those requirements, each stage chooses how many documents it needs, how to name and organize them, and which headings help its readers. The practices it documents and the form of its deliverables depend on the work it owns. Existing documentation can keep its organization when consistency would be the only reason to change it.

The requester subsequently adopted an explicit recommended pattern based on Discovery. Inferring it from examples required contributors to find previously reviewed documentation and decide for themselves which features to copy. The pattern included Discovery's division of supporting guidance between `practices.md` and `deliverable-conventions.md`.

The requester later withdrew the recommended filenames and division of guidance. The arrangement suits Discovery, but reviewing one stage gave insufficient grounds to recommend it across stages. The shared recommendation retains the stage README's conceptual progression, task-oriented navigation and direct access to guidance and deliverables. Each stage organizes its supporting knowledge to suit its work and readers. [`docs/conventions.md` § Stage documentation pattern](conventions.md#stage-documentation-pattern)

### Stage identifiers and references to identified knowledge

**Accepted.** The requester extended the [identification of traceable knowledge](#identification-of-traceable-knowledge) with a shared prefix for each of the seven numbered stages. When a stage needs a dedicated identifier, the prefix makes its origin recognizable even after a move. Each stage chooses which items need identifiers and how to structure, allocate and maintain the local part. Paths, headings and qualified names remain appropriate when they identify the knowledge adequately. [`docs/conventions.md` § Identification of engineering knowledge](conventions.md#identification-of-engineering-knowledge)

The requester chose stable identity across moves, renames, reorganizations and revisions to the same item. Reusing a retired identifier could make an old reference point to different knowledge. Keeping location, acceptance status and revision outside the identifier lets those facts change independently. A consequential revision must still preserve the meaning and scope of what was decided or reviewed. Stages can meet these guarantees without a global registry or a prescribed versioning scheme.

The requester also specialized the [internal-reference convention](#shared-conventions-and-stage-autonomy) for readers seeking an identified item. A declaration belongs with the canonical definition. A descriptive heading is preferred where suitable because it also gives the item a link target. A documentation reference must link wherever technically possible, include the identifier in its label and reach the most precise available target. Adding the title helps readers recognize the content, while the identifier alone can keep a compact table readable. The identifier distinguishes the item even when the label omits the filename. Owners maintain the actual upstream relationships in the course of their work, without a separate traceability matrix. [`docs/conventions.md` § Internal references](conventions.md#internal-references) · [Engineering relationships and transitional indexes](#engineering-relationships-and-transitional-indexes)

This decision established shared engineering conventions only. It did not authorize migration of existing identifiers or references. Each stage review needs to consider how any migration would affect incoming links, reviewed definitions and their historical provenance. The operating contract and its consumer documentation remain independently specified. [Engineering and product independence](#engineering-and-product-independence)

At the time, Discovery planned to use forms such as `DIS-OBJ-001` for an objective and `DIS-RUL-001` for a proposed behavioral rule. Its subsequent review established those local conventions. Migration of the existing records awaits the deliverables review. [`01-discovery/docs/deliverable-conventions.md` § Identification and references](../01-discovery/docs/deliverable-conventions.md#identification-and-references) · [`01-discovery/docs/deliverable-conventions.md` § Current records and deferred migration](../01-discovery/docs/deliverable-conventions.md#current-records-and-deferred-migration)

### Selection of complementary engineering practices

**Accepted.** During the first-pass review of Design, the requester established criteria for choosing practices to complement BDD in developing and maintaining AGENTS-spec. The decision extends [proportionality](#proportionate-application-of-engineering-practices) to the choice of approach without requiring a reassessment of practices already in use. [`docs/methodology.md` § Selecting complementary engineering practices](methodology.md#selecting-complementary-engineering-practices)

The requester wanted AGENTS-spec to benefit from the engineering experience behind established approaches. Recreating a mechanism that already meets the need duplicates earlier work. Even when an approach is free to use, learning and applying it can divert disproportionate effort from developing the product.

According to the requester, NASA's systems engineering approach was considered before BDD was selected for AGENTS-spec. The requester judged its breadth, complexity and the effort needed to learn it disproportionate to the project's needs at the time.

### Proportionate application of engineering practices

**Accepted.** During the review of Discovery's supporting documentation, the requester established proportionality as a shared engineering principle. This lets the project draw on established engineering knowledge while avoiding unnecessary procedures, formalism and documentation. [`docs/methodology.md` § Applying engineering practices proportionately](methodology.md#applying-engineering-practices-proportionately)

The decision governs the development and maintenance of AGENTS-spec. Prescribing a similar principle for coding agents through `AGENTS.md` requires an independent product decision. [Engineering and product independence](#engineering-and-product-independence)

Discovery's practices and deliverable conventions were still under review when the requester established the shared principle. The requester subsequently accepted them for Discovery. [`01-discovery/docs/deliverable-conventions.md` § Local engineering decisions](../01-discovery/docs/deliverable-conventions.md#local-engineering-decisions)

### Explanatory pattern for recurring engineering concerns

**Context.** Independent investigations of the practices used throughout AGENTS-spec found the same concerns recurring in every scope: understanding the applicable foundations, developing or revising knowledge and realizations, consolidating affected knowledge, verifying and assessing results, and reconsidering work after findings or changed circumstances. Shared methodology covered each concern but did not explain how they relate during initial development, revision and reassessment. Stage guides consequently restated shared guidance on reliance, traceability, repository searches, change propagation and investigation, creating copies that could diverge. The investigations also considered PDCA (Plan–Do–Check–Act). They found it compatible with the existing methodology, but its additional explanatory value did not justify adopting another named cycle alongside reference BDD.

**Decision.** The requester agreed to explain the recurring concerns and their relationships in shared methodology as a lightweight, flexible pattern. It explains how existing practices work together. It establishes no pipeline, mandatory sequence, fixed set of activities, common stage structure or approval procedure. Reference BDD and the complementary engineering practices remain the methodology, and the [selection criteria](#selection-of-complementary-engineering-practices) still apply. The significance, complexity and lasting consequences of a problem inform how much formalism and methodological investment it warrants. Common engineering knowledge is maintained once at its shared owner. Stage guides keep their specialized techniques, examples, decision boundaries and verification methods and refer to shared guidance rather than restating it. [`docs/methodology.md` § How the practices work together](methodology.md#how-the-practices-work-together) · [`docs/methodology.md` § Selecting complementary engineering practices](methodology.md#selecting-complementary-engineering-practices)

**Status.** Accepted. The documentation realizing it awaits independent review and requester acceptance.

**Consequences.** Contributors can recognize equivalent guidance across stages and find the general explanation in one place. Stage guides are shorter where they had restated shared guidance. Some contextual repetition remains where it keeps a local decision boundary usable. Because the pattern is flexible, contributors judge what each increment needs. Subsequent stage reviews can draw on it without reorganizing their guidance around it. Not adopting PDCA for engineering work has no bearing on the methods the operating contract selects. [Engineering and product independence](#engineering-and-product-independence)

### Consolidation as part of completing engineering increments

**Context.** Discovery's accepted guidance made consolidation part of completing each bounded increment. [`01-discovery/docs/deliverable-conventions.md` § Local engineering decisions](../01-discovery/docs/deliverable-conventions.md#local-engineering-decisions) Other scopes maintained affected knowledge as they worked, but stated no general responsibility to reconcile overlapping or conflicting accounts or to make an increment's outcome understandable. Shared methodology already required keeping unfinished work and temporary inconsistencies explicit.

**Decision.** The requester established proportionate consolidation as part of completing every bounded engineering increment, in the numbered stages, shared documentation and the shared engine. Consolidation occurs as work progresses. Contributors integrate consequential knowledge with the existing knowledge it affects, reconcile overlapping or conflicting accounts, preserve meaningful distinctions, decisions, rationale and qualifications, and make outstanding uncertainties and their consequences understandable. An increment can legitimately conclude with unresolved questions, insufficient evidence, rejected alternatives or confirmation that existing work remains adequate, and these outcomes remain distinguishable. Unlike the explanatory pattern, this responsibility is a general obligation. It introduces no separate phase, mandatory report, intermediate artifact or checkpoint. [`docs/methodology.md` § Consolidating engineering knowledge](methodology.md#consolidating-engineering-knowledge)

**Status.** Accepted. It extends Discovery's local decision to all scopes without changing it. The documentation realizing it awaits independent review and requester acceptance.

**Consequences.** Each increment leaves affected knowledge understandable without reconstructing the work, and an inconclusive increment still preserves what it learned. Discovery's guidance now specializes the shared responsibility. Existing obligations for unfinished work and temporary inconsistencies remain unchanged. The obligation applies to increments as they occur. It does not require retroactive consolidation of existing artifacts, whose reconciliation remains with the planned reviews.

### Individual and collaborative engineering work

**Accepted.** On 2026-12-08, the requester clarified how the person-led engineering decision applies to individual and collaborative work. Tying Discovery to the project's contributor count made individual work appear to be an exception. The same practices apply whether people work individually or together, with or without AI assistance. In Discovery, discussion is one way to explore concrete examples and resolve ambiguities about desired behavior. [Person-led engineering and documentation readership](#person-led-engineering-and-documentation-readership) · [`docs/methodology.md` § Discovery (01)](methodology.md#discovery-01)

The requester retains sole engineering decision authority in both settings. Existing authorization can cover implementation choices. [Requester-only engineering decision authority](#requester-only-engineering-decision-authority)

### Person-led engineering and documentation readership

**Accepted.** On 2026-12-08, the requester clarified that a person can develop and maintain AGENTS-spec independently or with AI assistance. Describing the work as an agent-led process under supervision would make an assistant appear necessary to apply the engineering system. The methodology therefore explains optional assistance alongside the existing single-contributor application of reference BDD. The requester retains sole engineering decision authority. [`docs/methodology.md`](methodology.md) · [Requester-only engineering decision authority](#requester-only-engineering-decision-authority)

People doing the work are the primary readers of the engineering documentation. Writing from their perspective helps them distinguish what to do, where the resulting knowledge belongs and whose authorization is required. The shared writing conventions explain how to preserve those distinctions in prose that agents can also understand. This decision concerns development of AGENTS-spec. The consumer contract independently defines the behavior expected of agents using it. [`docs/conventions.md` § Reader-oriented documentation](conventions.md#reader-oriented-documentation) · [Engineering and product independence](#engineering-and-product-independence)

### Technical writing and levels of detail

**Accepted.** During the Discovery stage review, the requester clarified the shared preference for direct technical writing in plain English. A list of rules can leave readers to infer how the rules relate, while unnecessary narrative can obscure the guidance. Established terms can express a distinction precisely, and a fuller explanation can preserve conditions a shorter account would omit. [`docs/conventions.md` § Reader-oriented documentation](conventions.md#reader-oriented-documentation)

The requester also clarified the [documentation roles within numbered stages](#documentation-roles-within-numbered-stages). The project overview and shared engineering guidance explain where a stage fits in the system. Its README gives readers a fuller account of what the stage does. Contributors performing or maintaining the work can consult the stage's `docs/` for its detailed practices and conventions. This lets readers go directly to the explanation they need and leaves each stage free to organize its material around its work. [`docs/conventions.md` § Numbered-stage structure](conventions.md#numbered-stage-structure)

### Documentation roles within numbered stages

**Accepted.** During the Discovery stage review, the requester clarified how the entry points established in [Shared conventions and stage autonomy](#shared-conventions-and-stage-autonomy) apply the root documentation model within each numbered stage. The stage README introduces the stage. The stage's `docs/` maintains the engineering knowledge specific to its work, and the README in that directory orients readers and helps them find the guidance they need. [`docs/conventions.md` § Numbered-stage structure](conventions.md#numbered-stage-structure)

Keeping stage-specific detail with its owner lets the root documentation introduce the project and explain common engineering practice without having to cover the particulars of every stage. Repeating shared guidance in each stage would create copies that could diverge. Prescribing matching document structures would constrain how stages explain different kinds of work. The correspondence therefore establishes common purposes while leaving each stage free to organize its supporting material. The clarification belongs in shared conventions because it applies to all numbered stages, regardless of where the question arose.

### Conceptual integration of shared engineering documentation

**Accepted.** On 2026-12-07, the requester authorized a coordinated revision of the shared explanation and document responsibilities. The changes below were implemented together so readers could understand how the individual practices fit into a coherent engineering system.

The allocation and explanatory choices are distinct:

| Choice | Rationale and consequence |
| --- | --- |
| Integrate engineering-change guidance into methodology and remove its standalone document | Changes and findings arise from the work that establishes engineering knowledge. Explaining their consequences with ownership, traceability, validation and decision authority removes a round trip between guides. Preserve directly usable entries for changing established knowledge and investigating findings; do not scatter the task guidance or retain a forwarding document. |
| Consolidate convention selection, introduction, applicability and evolution with shared conventions | A reader choosing or reconsidering a convention needs both the convention and the conditions for using an alternative. The conventions document becomes their canonical owner; the selection policy, stage autonomy and requester decision required for replacement do not change. |
| Develop the explanations around the purposes and relationships of the engineering system | Methodology connects reference BDD, its project application, evidence and knowledge maintenance. Architecture explains the responsibilities and boundaries supporting that work. Conventions explain shared guarantees and suitable choices. This changes explanatory organization, not methodology, architectural responsibilities or obligation strength. |

Retaining the separate change guide would preserve a convenient task entry but separate that task from its methodological explanation. Merely moving unchanged prescriptive blocks, or scattering them among general principles, would not address the requester's concern. Integration retains meaningful task headings and direct navigation while developing the concepts together; it introduces no new documentation framework, process phases or mandatory checkpoints.

This decision partially supersedes [Progressive shared documentation and organization](#progressive-shared-documentation-and-organization): its long-term standalone engineering-change owner is removed, but the root introduction, recommended methodology–architecture–conventions progression, descriptive filenames and transitional index disposition remain. It supersedes only the allocation of convention selection and evolution to methodology under [Shared conventions and stage autonomy](#shared-conventions-and-stage-autonomy), not that decision's policies. It also replaces the remaining standalone change-guidance allocation inherited through [Focused owners](#focused-owners-for-shared-engineering-documentation) and [Redistribution of Authority](#redistribution-of-authority). Their unaffected ownership, authority distinctions and rationale remain.

The long-term shared set is the navigation index, methodology, architecture, conventions and decision records, with the root README providing the intuitive introduction. The former `docs/making-engineering-changes.md` is removed; its substantive guidance is maintained in [`docs/methodology.md` § Changing established engineering knowledge](methodology.md#changing-established-engineering-knowledge) and [`docs/methodology.md` § Investigating and addressing findings](methodology.md#investigating-and-addressing-findings). Convention policy is maintained in [`docs/conventions.md` § Selecting and evolving conventions](conventions.md#selecting-and-evolving-conventions). Incoming references follow those owners without compatibility links.

Reference BDD remains the foundation, with the established project application and complementary engineering practices. Explaining Discovery for a sole human contributor does not introduce a methodological departure or simulated collaboration requirements. The separately recorded [authority simplification](#requester-only-engineering-decision-authority) is an actual policy change, not an editorial consequence of this allocation. Product decisions, deliverables, executable definitions, dependency exceptions, evidence limitations and realization gaps are unchanged. The [transitional indexes](#engineering-relationships-and-transitional-indexes) remain intact pending their previously authorized reviews.

### Requester-only engineering decision authority

**Accepted.** On 2026-12-07, the requester explicitly removed delegation of engineering decision authority in the same instruction that authorized [conceptual integration](#conceptual-integration-of-shared-engineering-documentation). The change took effect with that revision. The project's sole human contributor was also its requester and decision-maker. The requester saw no need to retain a delegate for a hypothetical future organization.

Earlier engineering guidance allowed the requester or an explicitly authorized delegate to decide outcomes, priorities, product acceptance and release within the scope of that authority. That allowance appeared in the Development decisions provisions of the former shared Authority guide and remained in descriptions of requirement acceptance after [Authority redistribution](#redistribution-of-authority). The 2026-12-07 decision superseded that allowance and supplied no further rationale for the earlier policy.

The requester decides which requirements to accept; Formulation maintains the record. Knowledge ownership still does not confer decision authority. Requirement acceptance, mechanism selection, implementation authorization and release permission remain distinct, and existing authorization can still cover engineering work and appropriate realization discretion. Findings and passing checks confer no independent authority.

The decision introduced no replacement for delegation and preserved the source and validity of historical acceptance and authorization records. It left the product contract, consumer collaboration and delegation behavior, selected mechanisms and accepted product requirements unchanged. The historical [transfer of engineering authority](#engineering-authority-and-the-runtime-contract) and the [engineering/product independence decision](#engineering-and-product-independence) remain unaffected.

### Complete solution specification and evaluation independence

**Accepted; intended architecture clarified.** Design owns the complete specification of the selected solution and determines how it addresses applicable accepted requirements and constraints. It specifies mechanisms where needed, or may rely on a canonical Formulation requirement or constraint for direct realization. Precision and realization complexity are independent; constraints apply according to their scope. Ambiguity affecting required behavior returns to the responsible upstream owner.

Design is the principal realization interface for Candidate, which retains appropriate discretion but must not independently determine how otherwise-unaddressed requirements are satisfied. Candidate may consult Formulation directly; direct correspondences and requirement-based inspection remain valid. This closes the responsibility gap without duplicating requirements or inventing mechanisms. It does not require complete upfront specification, a single Design document, frozen handoffs, or a separate Design entry, disposition record or ADR for every requirement.

Acceptance independently derives expectations and pursues feasible requirements coverage, regardless of Conformance checks. Conformance derives complementary expectations from the selected Design and applicable requirements and decides whether actual Acceptance coverage makes additional mechanism-specific checks unnecessary. Design cannot redefine requirements or weaken Acceptance expectations. The distinction between evaluation owners is source and purpose, not granularity.

This decision clarifies and partially supersedes the mechanism-only Design description and separate principal Candidate realization inputs of the [seven-stage architecture](#seven-stage-pipeline-and-shared-evaluation-engine). It changes neither permitted upstream references nor dependency direction. Existing product decisions and mechanisms remain established; the legacy Design's incomplete independent requirements traceability and provisional evaluation provenance remain explicit, not remediated by this decision. [`docs/architecture.md` § Design and realization](architecture.md#design-and-realization) · [`docs/architecture.md` § Evaluation definitions](architecture.md#evaluation-definitions)

### Engineering relationships and transitional indexes

**Accepted; the contract indexes remain transitional.** Traceability is a property of maintained engineering knowledge, not a separate stage, practice or architectural component. Each owner maintains its actual relationships to applicable upstream knowledge. Those relationships can be many-to-many and navigated in both directions without creating forward-stage dependencies. Their source qualifications remain relevant, and correspondence is distinct from historical provenance, navigation and evidence of satisfaction. Missing traceability remains explicit without invalidating an established decision. No global schema, matrix or universal recording procedure is imposed. [`docs/methodology.md` § Canonical knowledge ownership](methodology.md#canonical-knowledge-ownership)

Optional integrated indexes are secondary representations justified by demonstrated practical engineering needs, not canonical owners. The existing [`docs/contract-traces.md`](contract-traces.md) may contain knowledge not maintained elsewhere:

- **Contract clause index:** preserve its mappings, qualifications and evidence limitations until responsible owners redistribute them during the individual stage reviews and the redistribution is verified. Do not infer missing historical derivations.
- **Sources for the proposed examples:** retain the historical sources until the Discovery deliverables review determines whether consequential engineering knowledge warrants retention. The requester prefers eventual removal unless that review identifies such knowledge. The sources are not operative dependencies and do not establish product acceptance.

The decision left redistribution of the clause mappings and the disposition of the historical example sources to the respective reviews. The file is expected to disappear once both sections have been appropriately addressed.

### Progressive shared documentation and organization

**Superseded in part; the remaining progression is retained.** The later [conceptual integration](#conceptual-integration-of-shared-engineering-documentation) replaces the standalone engineering-change allocation described below, not the learning route or the transitional index decision. The earlier allocation was implemented except for the transitional index's eventual removal. The following records that arrangement.

The root README introduces the conceptual model. The recommended, non-mandatory learning route then moves from methodology to architecture to conventions; task-oriented navigation leads to engineering changes, decisions and the transitional index. This progression introduces concepts before their detailed qualifications without replacing canonical owners or requiring a documentation framework. [`docs/README.md`](README.md)

Use descriptive, unnumbered shared filenames. The long-term shared set consists of the index, architecture, methodology, conventions, engineering-change guidance and decision records. Rename the former pipeline and contract-change guides to reflect their existing responsibilities, retaining their titles. Keep the contract index only during its recorded transition.

The progression supports understanding without flattening consequential detail or creating new document categories. This partially supersedes the earlier [focused shared owners](#focused-owners-for-shared-engineering-documentation) where they allocated standalone traceability guidance; their owner-based organization and historical rationale remain applicable. The earlier [methodology-name agreement](#methodology-document-name) is now implemented.

### Engineering and product independence

**Accepted.** The engineering practices used to develop AGENTS-spec and the practices prescribed by the operating contract are independently defined and maintained. Reading, modifying or evaluating the staged contract does not by itself make it govern engineering work. The same practice may be used in both without making either specification depend on the other. The shared architecture already expressed this distinction when the decision was recorded. [`docs/architecture.md` § Independence between engineering and product](architecture.md#independence-between-engineering-and-product)

Much of the engineering material originated in the contract. Treating product Design as the source of engineering practice would make changes in one scope implicitly govern the other. Independence allows each to evolve within its own decisions while preserving the self-contained consumer package.

The former shared Authority guidance retained three earlier Design citations for subsequent review. They are historical context, not definitions of engineering practices or operative dependencies:

- Knowledge ownership. [`03.0-design/deliverables/mechanisms/knowledge-and-documentation.md` § DRY: keeping knowledge consistent as work progresses](../03.0-design/deliverables/mechanisms/knowledge-and-documentation.md#dry-keeping-knowledge-consistent-as-work-progresses)
- Documentation choices. [`03.0-design/deliverables/mechanisms/knowledge-and-documentation.md` § Documentation choices](../03.0-design/deliverables/mechanisms/knowledge-and-documentation.md#documentation-choices)
- Decision records. [`03.0-design/deliverables/mechanisms/knowledge-and-documentation.md` § ADRs: preserving the reasons for lasting choices](../03.0-design/deliverables/mechanisms/knowledge-and-documentation.md#adrs-preserving-the-reasons-for-lasting-choices)

### Shared engineering principles

**Accepted.** Canonical engineering knowledge is owned according to responsibility and scope across artifact types. Appropriate documentation, recording significant decisions and preserving their rationale, and respecting established decisions are general methodology. An established significant decision requires a durable record even when implementation is deferred. [`docs/methodology.md` § Canonical knowledge ownership](methodology.md#canonical-knowledge-ownership) · [`docs/methodology.md` § Appropriate documentation](methodology.md#appropriate-documentation) · [`docs/methodology.md` § Recording and respecting decisions](methodology.md#recording-and-respecting-decisions)

Requirements, expectations, specifications and implementations can serve distinct responsibilities. Necessary copies and justified multiple representations are compatible with canonical ownership when maintenance relationships are clear. A universal artifact precedence, independently maintained duplication or Markdown created merely to repeat adequate existing knowledge would not preserve those distinctions.

### Shared conventions and stage autonomy

**Accepted; documentation allocation superseded in part.** Applicable mandatory shared conventions apply directly; recommended conventions are preferred where suitable. Stages may adopt recommendations by reference or choose more appropriate alternatives and establish specialized conventions. Generally applicable conventions and their known alternatives are discoverable in shared knowledge, independently of any later stage. Reconsideration depends on suitability for AGENTS-spec; replacing a shared recommendation requires a requester decision but does not automatically require migration. [`docs/conventions.md` § Selecting and evolving conventions](conventions.md#selecting-and-evolving-conventions)

Selection and evolution were initially maintained in methodology alongside a separate conventions reference. [Conceptual integration](#conceptual-integration-of-shared-engineering-documentation) supersedes only that division of document responsibilities; the policies recorded here remain accepted.

Every numbered stage has a stage `README.md`, a supporting-documentation `docs/README.md` and `deliverables/`, with distinct entry-point responsibilities. The shared engine is not subject to that layout, and Candidate retains its five-file staging boundary. Internal reference representation is a mandatory requester decision. Historical references in maintained engineering documentation may use revisions reachable from `master`, but not revisions exclusive to unmerged branches; temporary working records and reports are outside that restriction. [`docs/conventions.md` § Numbered-stage structure](conventions.md#numbered-stage-structure) · [`docs/conventions.md` § Internal references](conventions.md#internal-references) · [`docs/conventions.md` § Historical references](conventions.md#historical-references)

Shared documentation guidance is consolidated and broadened to cover engineering conventions generally. Its writing and maintenance practices primarily serve supporting documentation; each stage determines the specialized conventions for its deliverables. Uniformly imposing a supporting-documentation framework on substantive outputs would blur those responsibilities. A common discovery point improves reuse without a registry, mandatory harmonization or dependence on a later stage. The physical organization of that guidance was left to implementation judgment.

This decision partially supersedes the earlier [writing and maintenance split](#shared-guidance-for-writing-and-maintaining-documentation), [focused shared owners](#focused-owners-for-shared-engineering-documentation), [separate owners](#separate-owners-for-architecture-authority-and-decision-rationale), and [documentation conventions within existing owners](#documentation-conventions-within-existing-owners). It replaces their affected document allocation and naming defaults and the blanket historical-reference prohibition, while retaining the unaffected owner-based organization, useful reader-oriented practices and historical rationale. It extends the earlier [stage deliverables layout](#stage-deliverables-and-the-candidate-staging-exception) with a supporting-documentation entry point.

### Redistribution of Authority

**Accepted; later changes affect only the allocations and authority provision identified below.** Remove the standalone shared Authority document without replacing it with a centralized authority framework. General engineering principles belong to methodology, decision-record conventions to shared conventions, product acceptance knowledge to Formulation, and selected-mechanism knowledge to Design. Existing engineering change and findings guidance governs investigation and correction. Requirement acceptance, mechanism selection, implementation authorization and release permission remain distinct decisions. The change and findings guidance is now maintained in [`docs/methodology.md` § Changing established engineering knowledge](methodology.md#changing-established-engineering-knowledge) and [`docs/methodology.md` § Investigating and addressing findings](methodology.md#investigating-and-addressing-findings).

This redistribution retained the existing requester-or-authorized-delegate provision rather than deciding a new authority policy. [Requester-only engineering decision authority](#requester-only-engineering-decision-authority) later supersedes that allowance, not the knowledge-owner distinction or the separate decisions above. [Conceptual integration](#conceptual-integration-of-shared-engineering-documentation) supersedes the retained standalone change-guidance allocation, not the guidance's substantive obligations.

The separate product and engineering scopes already have responsible owners. Redistributing the remaining qualifications avoids a parallel authority hierarchy while preserving the decisions and evidence needed within each scope. Architecture continues to define engineering/product independence and the consumer boundary. This partially supersedes the earlier [separate shared owners](#separate-owners-for-architecture-authority-and-decision-rationale) and [focused shared owners](#focused-owners-for-shared-engineering-documentation); their architecture, decision-rationale and other unaffected ownership provisions remain applicable.

### Decision records and historical retrieval

**Accepted.** Significant decisions need durable, discoverable records of scope, rationale, material alternatives, consequences and status. ADRs are preferred, not required; an appropriate alternative durable representation may be kept with its responsible scope. Decision status is independent of implementation status. Consequential rejected and superseded decisions retain their rationale and successor relationships, including the provisions still applicable after a partial replacement. [`docs/conventions.md` § Decision records](conventions.md#decision-records) · [`docs/conventions.md` § Decision representation](conventions.md#decision-representation)

Historical reasoning must remain available without requiring contributors to process an entire collection or reconstruct it to understand current specifications. Collections may be reorganized as needed, without a prescribed archive, index, filename or formal lifecycle. This refines the earlier [historical retention](#focused-owners-for-shared-engineering-documentation) and [documentation conventions](#documentation-conventions-within-existing-owners), retaining consequential history while superseding their affected representation and placement defaults.

### Nygard's ADR format for AGENTS-spec

**Context.** The [earlier decision on record keeping](#decision-records-and-historical-retrieval) recommended architecture decision records (ADRs) for significant engineering decisions and left the format open. The requester considered [Markdown Architectural Decision Records (MADR)](https://adr.github.io/madr/). Its [minimal template](https://raw.githubusercontent.com/adr/madr/4.0.0/template/adr-template-minimal.md) gives the options their own section. Its [full template](https://raw.githubusercontent.com/adr/madr/4.0.0/template/adr-template.md) adds optional prompts for comparing their advantages and disadvantages.

**Decision.** The requester chose [Michael Nygard's format](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions) as the preferred ADR format for AGENTS-spec. The requester valued its recognition in engineering practice and preferred its simplicity to MADR's additional structure. The five elements were judged easy to learn and sufficient to explain the project's choices and trade-offs. Nygard's article is freely accessible and Cognitect's rights waiver supports commercial use at no charge. [Selection of complementary engineering practices](#selection-of-complementary-engineering-practices)

**Status.** Accepted.

**Consequences.** Contributors can use the same structure for a short entry or a detailed account. The format has no separate prompts for evidence or alternatives, so authors need to make both clear where they shaped the choice. Owners can still use other durable representations that meet the project's requirements. Earlier records need no conversion. The operating contract's practices remain [independent](#engineering-and-product-independence). [`docs/conventions.md` § Decision records](conventions.md#decision-records) · [`docs/conventions.md` § Decision representation](conventions.md#decision-representation)

### Identification of traceable knowledge

**Accepted; implemented.** The requester previously accepted the following general principle:

> Engineering knowledge that needs to be independently referenced or traced must be identifiable unambiguously. Identifiers must remain stable wherever reasonably possible. Each owner determines the identification scheme appropriate to its knowledge.

The principle supports reliable references without imposing one scheme on unrelated knowledge. At the time, its intended owner was shared traceability documentation and implementation was deferred to that review. The later [engineering relationships decision](#engineering-relationships-and-transitional-indexes) places the implemented principle in shared conventions instead. It does not backfill identifiers, change existing mappings or establish an immediate-predecessor restriction or the proposed local versus integrated traceability architecture. [`docs/conventions.md` § Identification of engineering knowledge](conventions.md#identification-of-engineering-knowledge)

### Methodology document name

**Accepted; implemented following an earlier agreement in principle.** The requester initially agreed in principle to the eventual rename of the shared pipeline document to a methodology document. The rename and final shared-document organization were outside that earlier increment. The later [shared-documentation decision](#progressive-shared-documentation-and-organization) authorizes and implements the rename.

At the time, the document already owned shared methodology as well as BDD practice. Retaining its existing path then avoided deciding the final organization prematurely.

### Conventional Candidate stage with a five-file staging boundary

**Accepted.** The requester approved and authorized the incremental Candidate migration. This decision supersedes the root-level placement in the [Candidate staging exception](#stage-deliverables-and-the-candidate-staging-exception). The other provisions of the seven-stage architecture still apply.

Give Candidate the same engineering layout as the other stages. Its README and supporting documentation sit beside `deliverables/`, which stages exactly the five consumer artifacts. The separation gives maintainers a single place to find package knowledge and keeps engineering material out of the consumer package. The former flat layout made the stage and the package share a boundary.

Move the staged files under their existing names and retain their installed destinations. The authorization preserves their bytes except for the adoption guide's relative link to the repository license, which is adjusted for the new staging depth. The installed-package defects retain their open status. The current stage interface and package boundary are defined in [`docs/architecture.md` § Candidate stage and consumer package](architecture.md#candidate-stage-and-consumer-package).

### Seven-stage pipeline and shared evaluation engine

**Superseded in part.** The requester approved the seven-stage architecture after independent review and accepted its implementation and documentation. Product acceptance, release and subsequent engineering work each require their own authorization.

**Context and choice.** The [five-stage decision](#five-stage-bdd-aligned-engineering-pipeline) separated intent, design and realization, but assigned definition of checks, execution and assessment to one Evaluations stage. A requirement can outlast its mechanism. To make it clear which source governs a check, the requester chose independent Acceptance and Conformance stages and a separate integrated Evaluation owner. Clear responsibilities take precedence over minimizing stage count. Consolidation and further engine generalization are deferred.

| Earlier provision | Disposition under the approved successor |
| --- | --- |
| Stage numbering and BDD grouping | Seven sibling stages preserve conceptual progression and iterative feedback. The decimal numbers express proximity. Discovery and Formulation retain separate owners. Automation spans Acceptance, Design, Conformance, Candidate and Evaluation. |
| Combined evaluation owner | Acceptance owns requirements-derived definitions and feasible coverage. Conformance owns complementary mechanism definitions and sole responsibility for redundancy decisions. Evaluation owns suite policy, Candidate binding, execution, evidence, assessments and conclusions. Existing clause-based cases retain provisional placement and original provenance. |
| Evaluator package and shared runtime | The former `deliverables` Python package is superseded. Source-checkout imports use `engine`, `conformance` and `evaluation`. A stage's `deliverables/` remains a location for artifacts. Reusable facilities and their verification live in the root engine. There are no compatibility entry points. |
| Direction of dependencies | Keep the earlier-stage and shared-foundation rule. Apply it to executable and indirect dependencies as well as documentation. The engine is independent of every numbered stage. Legacy behavioral definitions retain the exceptions identified in [`03.1-conformance/deliverables/coverage.md` § Remaining dependency exceptions](../03.1-conformance/deliverables/coverage.md#remaining-dependency-exceptions). |
| Product authority and delivery | Retain requester decisions, accepted intent, selected mechanisms and recorded trace gaps, historical rationale, and the self-contained five-file Candidate staging exception. Preserve evaluator obligations, case semantics, human-review requirements and historical evidence. |

The [conventional Candidate stage decision](#conventional-candidate-stage-with-a-five-file-staging-boundary) later superseded the staging exception's root placement. The [complete solution specification decision](#complete-solution-specification-and-evaluation-independence) later clarified the Design and Candidate responsibilities; the table records the earlier decision. The current interfaces and the limits of this project's BDD adaptation are maintained in [`docs/architecture.md` § Stage interfaces](architecture.md#stage-interfaces) and [`docs/methodology.md` § Applying the three practices](methodology.md#applying-the-three-practices).

### Ownership of integrated evaluator requirements

**Context.** An independent audit after the [seven-stage migration](#seven-stage-pipeline-and-shared-evaluation-engine) found that Conformance still held requirements governing the integrated suite. The suite selects the cases and determines how to run them, even when it uses the engine's reusable facilities for executing checks and retaining evidence.

**Decision.** The requester accepted the audit and authorized Evaluation to take ownership of eleven requirements and the operating procedures that could be separated from the case definitions.

- **Named cases.** The suite runs each selected case, captures the required observations and reports the defined assertions. [E13](../05-evaluation/deliverables/requirements/suite-execution-and-results.md#e13) · [E25](../05-evaluation/deliverables/requirements/suite-execution-and-results.md#e25) · [E32](../05-evaluation/deliverables/requirements/suite-execution-and-results.md#e32) · [E35](../05-evaluation/deliverables/requirements/suite-execution-and-results.md#e35) · [E36](../05-evaluation/deliverables/requirements/suite-execution-and-results.md#e36) · [E37](../05-evaluation/deliverables/requirements/suite-execution-and-results.md#e37) · [E38](../05-evaluation/deliverables/requirements/suite-execution-and-results.md#e38) · [E39](../05-evaluation/deliverables/requirements/suite-execution-and-results.md#e39) · [E40](../05-evaluation/deliverables/requirements/suite-execution-and-results.md#e40)
- **Functional checks.** The suite determines when to run checks for the selected cases ([E33](../05-evaluation/deliverables/requirements/suite-execution-and-results.md#e33)) and which evidence it must attempt to retain ([E34](../05-evaluation/deliverables/requirements/evidence-and-capture.md#e34)).

**Status.** Accepted. [E18](../03.1-conformance/deliverables/cases/scope-discipline.md#e18) remains an established evaluator requirement. Only its assignment to Conformance is provisional. It stays with the scope-discipline case because the comparison exempts only the first-line greeting value in the fixture's `message.txt`.

**Consequences.** Evaluation maintains the suite obligations. Each case's owner continues to specify what it grades. Assigning permanent ownership of the behavioral criteria or changing criteria, coverage or evaluator semantics requires a separate decision. [`05-evaluation/README.md` § Evaluator requirements](../05-evaluation/README.md#evaluator-requirements)

### Shared guidance for writing and maintaining documentation

**Superseded in part.** The requester accepted this guidance for shared documentation. The [shared conventions successor](#shared-conventions-and-stage-autonomy) replaces the separate reference, writing and maintenance allocation while retaining useful reader-oriented practices and owner-based maintenance. The following describes the earlier arrangement.

The [shared documentation ownership decision](#focused-owners-for-shared-engineering-documentation) established a conventions reference. It answered where a specification belongs, but gave a contributor little help deciding what was missing or whether a revision was sufficient.

The earlier arrangement kept placement, rationale, naming and retention in the conventions reference. A writing guide helped authors decide what a reader needs, and a maintenance guide helped contributors trace change impact and verify the result. One expanded reference would keep the guidance in a single file but make a local correction harder to look up. Organizing by methodology would scatter one task across several guides. The task split cost a link when a contributor moved from drafting to review; it allowed both guides to use the same conventions and stage owners.

For questions the project leaves open, direct contributors to the relevant primary practice. This preserves the distinction between selecting architectural concerns, shaping material for a reader, recording a choice, and defining behavior. The shared guidance first applied those practices within the then-established five stages. Its ownership and decision-scope principles continued under the [seven-stage successor](#seven-stage-pipeline-and-shared-evaluation-engine), subject to the later redistribution.

### Focused owners for shared engineering documentation

**Superseded in part.** The requester accepted this division of shared documentation. The later decisions on [shared conventions](#shared-conventions-and-stage-autonomy), [redistributing Authority](#redistribution-of-authority) and [progressive shared documentation](#progressive-shared-documentation-and-organization) replace the affected document allocation, while retaining focused owners and the shared index. [Conceptual integration](#conceptual-integration-of-shared-engineering-documentation) subsequently moves the remaining standalone engineering-change guidance into methodology while preserving direct task entry points. This decision refined the earlier [separation of architecture, authority, and decision rationale](#separate-owners-for-architecture-authority-and-decision-rationale). A contributor tracing the impact of a requirement and one checking who can accept it previously had to navigate the same combined document. Its single entry point saved links but obscured which parts each task needed.

At the time, the shared documentation index ([`docs/README.md`](README.md)) provided separate routes to structural interfaces, BDD execution, authority, traceability and evidence, documentation conventions, contributor guidance, and system-wide decisions. Changes to a shared rule have one owner. Readers crossing concerns follow direct links, and stage-specific detail stays with its deliverable or local guide. The index is navigation only.

The requester clarified historical retention. Keep ADRs and their supersession links so a contributor can recover the reasoning behind a choice. Obsolete development narratives can be retired once their lasting knowledge is documented at its current owner. The current retention convention preserves the current knowledge, decision scope and essential rationale those accounts may contain. [`docs/conventions.md` § Decision records](conventions.md#decision-records)

### Five-stage BDD-aligned engineering pipeline

**Superseded in part.** The [seven-stage successor](#seven-stage-pipeline-and-shared-evaluation-engine) supersedes this numbering, the combined Evaluations owner and the evaluator package placement. The following rationale and table record what the five-stage decision established at the time.

The requester approved the five-stage allocation and authorized the path changes needed to preserve behavior. Its scope was engineering organization. The current interfaces are maintained in [`docs/architecture.md` § Stage interfaces](architecture.md#stage-interfaces).

The requester chose five stages to make the relationship to [reference BDD](https://cucumber.io/docs/bdd/) explicit and give discovering intent and formulating accepted requirements distinct owners. Clear starting points and limited interfaces make outputs easier to find and reduce what contributors need to know for a local change. Keeping Design, Candidate, and Evaluations distinct preserves the separation of mechanism selection, realization in instructions, and assessment. Sibling directories avoid additional nesting and a new Automation owner or technical handoff. Accepted intent continues to lead development and supply independent evaluation expectations in [`docs/methodology.md` § Test-first iteration](methodology.md#test-first-iteration).

The earlier decisions retain their recorded authorization and acceptance status. The table describes their disposition at the five-stage transition.

| Earlier decision | Effect of this decision |
| --- | --- |
| [Responsibility-based BDD organization](#responsibility-based-bdd-organization) | Replaces shared stage ownership for Discovery and Formulation. Retains organization by durable responsibility, iterative BDD across owners, and the rejection of a dedicated `automation/` directory. That alternative would add no distinct responsibility and would disrupt evaluator relationships. |
| [Four numbered stages and their responsibilities](#four-numbered-stages-and-their-responsibilities) | Supersedes the four-stage target and numbering, including combined Behavior ownership. Retains conceptual progression, feedback across owners, and the Design, Candidate, and Evaluations responsibilities. |
| [Stage deliverables and the Candidate staging exception](#stage-deliverables-and-the-candidate-staging-exception) | Replaces the stage names and placement to which the layout applies. Retains the documentation roles, rationale needed to interpret a specification, the five-file Candidate exception, and `deliverables` as the evaluator's Python package. |
| [Requirements-led engineering and product/internal separation](#requirements-led-engineering-and-productinternal-separation) and [engineering authority and the runtime contract](#engineering-authority-and-the-runtime-contract) | Separates Discovery and Formulation ownership. Retains established intent as the basis of development, requirements and design as engineering authorities within their scopes, the self-contained runtime contract and consumer package, and all recorded acceptance and transfer history. |
| [Separate owners for architecture, authority, and decision rationale](#separate-owners-for-architecture-authority-and-decision-rationale) and [documentation conventions within existing owners](#documentation-conventions-within-existing-owners) | Retained the separation of architecture, authority, and rationale and applied the documentation conventions to all five stages. The [focused shared owners](#focused-owners-for-shared-engineering-documentation) refined that allocation; [Authority redistribution](#redistribution-of-authority) later replaced its standalone owner. |

### Engineering authority and the runtime contract

**Accepted.** The requester authorized the transfer of engineering authority from the frozen contract to `contract-design.md` after an independent migration-fidelity review. The requester-supplied review checked byte-for-byte preservation of the contract, preservation of its operating semantics in the specification, and consistency across documents, including evaluation relationships. The requester authorized the transfer on that basis. Its scope excluded product redesign, acceptance of provisional requirements, and selection of design alternatives. Live-agent compliance and token savings require evidence beyond either the review or the authorization.

The [five-stage decision](#five-stage-bdd-aligned-engineering-pipeline) and its [seven-stage successor](#seven-stage-pipeline-and-shared-evaluation-engine) retained the product engineering source relationships and the self-contained delivered `AGENTS.md`. The later [independence decision](#engineering-and-product-independence) separates product Design from engineering methodology; [Authority redistribution](#redistribution-of-authority) does not change this historical transfer. The current consumer boundary is defined in [`docs/architecture.md` § Candidate stage and consumer package](architecture.md#candidate-stage-and-consumer-package).

### Integrated engineering architecture with focused detailed owners

**Accepted.** The shared architecture explains relationships, boundaries, and dependencies across the project. The root README orients readers and links to that overview. Design, evaluation, and knowledge maintenance each need a focused owner for their detail. A directory listing alone cannot explain how changes in one domain affect another, and rearranging directories solely for navigation disrupts links.

The consumer guides once linked to detailed engineering documents and later to the engineering README. The [requirements-led decision](#requirements-led-engineering-and-productinternal-separation) superseded that navigation while retaining the integrated architecture and its focused owners.

The evaluator lifecycle belongs with the cases, requirements, and evidence needed to interpret a run. The original decision kept them in one guide. The later evaluation documentation decision ([`05-evaluation/docs/framework-design.md` § Evaluation documentation by maintenance responsibility](../05-evaluation/docs/framework-design.md#evaluation-documentation-by-maintenance-responsibility)) keeps those connections through direct links between the responsible owners.

### Requirements-led engineering and product/internal separation

**Context.** The project described `contract-design.md` as a record of design rationale. Evaluation cases and rubrics referred to implemented contract clauses. Inferring accepted product intent from that wording would have bypassed review of the individual requirements. Consumer guides also pointed readers into internal engineering documentation.

**Decision.** The requester established product requirements as the basis for development and intended evaluation expectations. To remain independently usable, consumer artifacts must neither refer to nor depend on engineering documentation, even for optional navigation. Internal requirements and rationale cannot impose additional runtime duties because that would leave the delivered contract incomplete.

**Status.** Accepted. The requester initially authorized only the documentation of this direction. Requirements and design rationale were to remain distinguishable within `contract-design.md`. Extracting requirements, splitting the document, establishing evaluation traceability and reorganizing directories remained outside that authorization. Later decisions replaced the single-document arrangement.

**Consequences.** Contributors can distinguish what the product should do from how an agent behaved in a run. Verifying that the evaluator works as specified is a separate task.

At the time, the project interpreted contract §3.6 as allowing separate entry points. The consumer README directed readers to product documentation and the engineering README to engineering knowledge. This interpretation required neither a common root entry point nor additional consumer duties. The later [independence decision](#engineering-and-product-independence) explains why the contract does not by itself govern the project's engineering practices.

**Later ownership decisions.** The requester first authorized a separate document for the established objectives, [PR1 — Self-contained operating contract](../02.0-formulation/deliverables/baseline.md#established-product-requirement) and product constraints. Provisional requirement candidates remained in `contract-design.md` until the requester separately authorized moving them and their open questions to another document. Both transfers preserved the items' meaning, provenance, qualifications and decision status. Moving the candidates did not establish their acceptance.

The [responsibility-based BDD organization](#responsibility-based-bdd-organization) separated Behavior from Design. Within Behavior, the owner subsequently authorized separate documents for objectives and their rationale, and for accepted requirements, constraints and acceptance provenance. The [five-stage decision](#five-stage-bdd-aligned-engineering-pipeline) assigned those responsibilities to Discovery and Formulation without changing the product decisions.

**Current ownership.** Discovery maintains objectives and their rationale and keeps proposals explicit. Formulation owns the accepted product specification. Design specifies the selected solution, including its mechanisms. [`docs/architecture.md` § Stage interfaces](architecture.md#stage-interfaces) · [`01-discovery/deliverables/example-coverage.md`](../01-discovery/deliverables/example-coverage.md) · [`02.0-formulation/README.md`](../02.0-formulation/README.md) · [`03.0-design/deliverables/contract-design.md`](../03.0-design/deliverables/contract-design.md)

### Responsibility-based BDD organization

**Superseded in part.** The owner accepted the responsibility-based organization. Product acceptance has its own owner-reported scope ([`02.0-formulation/docs/acceptance-record.md` § Behavioral acceptance and editorial provenance](../02.0-formulation/docs/acceptance-record.md#behavioral-acceptance-and-editorial-provenance)).

The [five-stage decision](#five-stage-bdd-aligned-engineering-pipeline) retained grouping by durable responsibility while giving Discovery and Formulation distinct owners. Discovery, Formulation, and Automation iterate across those owners. One directory per activity would scatter each subject across handoffs and invite competing definitions. A tree organized solely by subject would leave readers without a clear starting point for a behavioral question. The BDD entry path ([`docs/methodology.md` § Applying the three practices](methodology.md#applying-the-three-practices)) provides that starting point. Passing checks does not confer acceptance, and consumers have no obligation to adopt BDD.

The dedicated `automation/` stage was a rejected alternative. Moving the evaluator to mirror one BDD activity would disrupt its package, fixture, and evidence relationships without improving ownership.

### Separate owners for architecture, authority, and decision rationale

**Superseded in part.** The requester accepted separate documentation owners and authorized implementation. [Authority redistribution](#redistribution-of-authority) removes its standalone owner; architecture and decision rationale remain separately maintained. The corresponding Design decision concerns the organization of contract specifications and their rationale. [`03.0-design/docs/decisions.md` § Ownership of contract-design documentation](../03.0-design/docs/decisions.md#ownership-of-contract-design-documentation)

In the original allocation, architecture described the structure of the system. A combined guide identified who could decide a change and which owners it affected. This record explained the rationale for system-wide choices. The [focused shared owners](#focused-owners-for-shared-engineering-documentation) supersede the combined guide while retaining the separation of reader tasks. A single document would reduce cross-references but mix those reading tasks. The requester selected direct links to canonical owners through ordinary Markdown headings. When material moves, maintainers update incoming links without preserving obsolete paths or fragments through forwarding references.

### Four numbered stages and their responsibilities

**Superseded in part.** The requester approved the stage placement and documentation ownership and authorized local implementation.

The four-stage decision placed intent, discovery, and proposed examples in Behavior. The [five-stage decision](#five-stage-bdd-aligned-engineering-pipeline) superseded that placement and numbering. At that transition it retained Design ownership of mechanisms and rationale, Candidate staging of the five consumer files, and Evaluations ownership of observations, assessments, and evidence. Numbering expresses a progression that permits feedback to any stage.

Root and engineering stage READMEs orient readers. A flat structure would save navigation steps but obscure which artifacts are deliverables and which support their maintenance. This decision placed editing guidance that affects multiple stages with shared change authority. The guidance later had a standalone cross-stage guide; [conceptual integration](#conceptual-integration-of-shared-engineering-documentation) now places it in [`docs/methodology.md` § Changing established engineering knowledge](methodology.md#changing-established-engineering-knowledge).

### Stage deliverables and the Candidate staging exception

**Superseded in part.** The requester approved the layout and authorized the package rename. The seven-stage architecture retained the five-file Candidate exception until the [conventional Candidate stage decision](#conventional-candidate-stage-with-a-five-file-staging-boundary) superseded its root placement.

Under the original decision, Behavior, Design, and Evaluations each had a README for orientation, `docs/` for supporting explanations, and `deliverables/` for substantive artifacts. Prescriptions stay with the rationale needed to apply them. Candidate staged exactly five consumer files at its root. At the time, engineering navigation or an extra container there was considered likely to obscure the delivery boundary. The [five-stage decision](#five-stage-bdd-aligned-engineering-pipeline) extended these roles to Discovery and Formulation. The current entry-point convention is defined in [`docs/conventions.md` § Numbered-stage structure](conventions.md#numbered-stage-structure).

Under this earlier decision the evaluation package was named `deliverables`. At the time, wrapping a package named `evaluations` in a `deliverables/` directory would have added a level with no distinct responsibility. The requester explicitly authorized the import-interface change from `evaluations.*` to `deliverables.*` without compatibility packages, launchers, aliases, or symlinks. Callers then used the renamed package. Stable depth preserved relative contract lookups, subprocess working directories and evidence paths. The [seven-stage successor](#seven-stage-pipeline-and-shared-evaluation-engine) replaced that package and its lookup arrangement while retaining the five-file staging exception. The operations guide documents the invocation ([`05-evaluation/docs/running-and-reviewing.md` § Setup and running evaluations](../05-evaluation/docs/running-and-reviewing.md#setup-and-running-evaluations)) and retained evidence locations ([`05-evaluation/docs/running-and-reviewing.md` § Retained evidence](../05-evaluation/docs/running-and-reviewing.md#retained-evidence)).

### Documentation conventions within existing owners

**Superseded in part.** The requester authorized local implementation of the engineering documentation convention after the documentation audit and architectural review. At the time, AGENTS-spec adopted it for engineering documentation under the existing stage and authority decisions. The [shared conventions successor](#shared-conventions-and-stage-autonomy) replaces the affected naming, representation and placement defaults while retaining the responsible scopes and useful reader-oriented guidance. Current decision-record conventions are in [`docs/conventions.md` § Decision records](conventions.md#decision-records).

Predictable names and topic headings give each README a direct route to an architecture, decision, or guide. A central collection would separate stage-specific decisions from the artifacts they explain. A fixed set of architecture files or guide categories would split coherent tasks and could create competing specifications. Keeping canonical details with their owners requires maintaining incoming references when a document moves.
