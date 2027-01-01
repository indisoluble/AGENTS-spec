# Shared engineering conventions

Shared conventions help contributors follow a requirement to its evaluation or a specification to the decision behind it. This document maintains the conventions and their known alternatives. The choice available to each stage depends on the convention.

- **Mandatory conventions** apply directly wherever relevant, without local adoption or restatement.
- **Recommended conventions** are preferred where suitable. Stages may adopt them by reference or choose more appropriate alternatives.

The documentation practices below primarily address supporting engineering documentation. They may also be useful for documentation-based deliverables. Each stage determines the specialized conventions its deliverables need, subject to mandatory shared conventions, engineering principles and architectural constraints. Consumer documentation remains independent of the engineering repository. [`docs/architecture.md` § Candidate stage and consumer package](architecture.md#candidate-stage-and-consumer-package)

## Selecting and evolving conventions

Use the following order of preference when choosing how to perform the work. For the general selection criteria, see [`docs/methodology.md` § Selecting complementary engineering practices](methodology.md#selecting-complementary-engineering-practices).

1. Follow applicable mandatory shared conventions.
2. Prefer suitable recommended shared conventions.
3. Where no suitable shared convention exists, prefer recognized external standards or established engineering practices.
4. Establish a project-specific convention where existing alternatives are unsuitable.

The order guides selection without requiring a separate investigation of every option. Stages may establish specialized conventions within their responsibilities. Specialization concerns scope and has no effect on the order of preference.

Maintain specialized conventions with their responsible scopes. Introduce a generally applicable convention as a shared recommendation even if only one stage initially uses it. When a stage adopts a generally applicable alternative to a shared recommendation, make that alternative discoverable alongside the recommendation. Contributors should be able to find these choices without consulting a numbered stage outside the upstream paths of their work. [`docs/architecture.md` § Direction of stage references](architecture.md#direction-of-stage-references)

Reconsider a shared recommendation when experience suggests an alternative would better suit AGENTS-spec. Technical superiority or the number of stages using it is insufficient on its own. A stage can choose an alternative locally. Replacing the shared recommendation requires a requester decision and does not automatically require migration of existing artifacts.

The separate provisions for authorizing methodological departures apply regardless of the convention chosen. [`docs/methodology.md` § Resolving methodological questions](methodology.md#resolving-methodological-questions)

## Mandatory conventions

### Numbered-stage structure

Each numbered stage has the following minimum structure.

```text
<stage>/
├── README.md
├── docs/
│   ├── README.md
│   └── ...
└── deliverables/
    └── ...
```

The root [`README.md`](../README.md) introduces the project. The shared documentation in [`docs/`](./) explains the engineering system, with [`docs/README.md`](README.md) guiding readers through it. Each stage develops that explanation in greater depth for its own work.

- The stage `README.md` builds on the shared overview with a fuller conceptual explanation of the stage's purpose, responsibilities, interfaces and outputs. It helps readers find the supporting documentation and deliverables.
- The supporting documentation in `docs/` goes beyond that introduction to explain how to perform, maintain and evolve the work. The stage's `docs/README.md` orients readers to the practices and deliverable conventions. It can do so primarily by directing them to the relevant guidance.
- The stage's `deliverables/` contains the knowledge or artifacts produced by the work.

Depth concerns what the reader can understand and do at each level, regardless of document length. Readers can start wherever their question is answered. Beyond the required entries, each stage chooses its organization, filenames, sections and level of detail. The [stage documentation pattern](#stage-documentation-pattern) is recommended.

Stage documentation specializes shared guidance and refers to it where it already covers the work. Generally applicable knowledge belongs in shared documentation even when first needed in one stage. A summary or another representation can serve a distinct purpose when the canonical owner and maintenance relationship are clear. [`docs/methodology.md` § Canonical knowledge ownership](methodology.md#canonical-knowledge-ownership)

The numbered-stage layout does not apply to the shared engine. It applies to Candidate, whose `deliverables/` is reserved for the consumer package. [`docs/architecture.md` § Candidate stage and consumer package](architecture.md#candidate-stage-and-consumer-package)

### Identification of engineering knowledge

Engineering knowledge that people need to reference or trace independently must be identifiable unambiguously. Each owner chooses a means of identification that stays stable wherever reasonably possible. For executable and non-executable knowledge alike, a stable path, heading or qualified name may suffice. Use a dedicated identifier only when these or other existing means are insufficient.

The [shared decision collection](#shared-decision-collection) needs identifiers that remain recognizable even when both the title and the location of a record change.

When a numbered stage assigns a dedicated identifier, it must use `<STAGE>-<LOCAL-ID>`. The prefix identifies the stage that first assigned the identifier, wherever the knowledge is maintained.

| Originating stage | Prefix |
| --- | --- |
| 01 — Discovery | `DIS` |
| 02.0 — Formulation | `FOR` |
| 02.1 — Acceptance | `ACC` |
| 03.0 — Design | `DSG` |
| 03.1 — Conformance | `CON` |
| 04 — Candidate | `CND` |
| 05 — Evaluation | `EVA` |

Each stage determines the structure of its local identifiers, including any knowledge types or sequence numbers it needs, and how to allocate and maintain them. Keep current document location, acceptance status and revision information outside the identifier.

A dedicated identifier must refer unambiguously to one item. Keep it when moving, renaming or reorganizing the item. Never reuse a retired identifier. The same item can retain its identifier through revisions. When making consequential revisions, preserve the meaning and scope of what was previously decided or reviewed. For example, if a revised rule covers more situations, readers must still be able to tell which situations the requester originally accepted. [`docs/methodology.md` § Changing established engineering knowledge](methodology.md#changing-established-engineering-knowledge)

In Markdown, place the identifier with the item's canonical definition. Where the item has its own heading, prefer the identifier followed by a descriptive title so readers can recognize and link to it. For example, suppose a hypothetical library service uses this convention for an objective in `objectives.md`.

```markdown
## DIS-OBJ-001 — Reduce checkout queues
```

A table row can declare an identifier alongside its definition. An executable definition can also declare its own identifier. Each stage chooses the representation that suits its knowledge. The declaration itself needs no self-link.

### Internal references

Markdown destinations are relative to the referring document. Choose the readable link label according to what the reader needs to find. Explain any purpose or qualification the label does not convey in the surrounding prose.

| What the reader needs to find | Readable link label |
| --- | --- |
| Directory | Repository-root-relative directory path in inline code, including its trailing `/` |
| Document | Repository-root-relative file path in inline code |
| Ordinary section of another document | Repository-root-relative file path in inline code, followed by ` § ` and the actual heading with its original capitalization, all in one label |
| Identified engineering knowledge | The identifier, preferably with the item's descriptive heading or title in the same label when available |

For example, a contributor writing in `docs/architecture.md` can point readers to the shared documentation directory, the methodology document or a particular methodology section.

```markdown
[`docs/`](./)
[`docs/methodology.md`](methodology.md)
[`docs/methodology.md` § Test-first iteration](methodology.md#test-first-iteration)
```

In maintained engineering documentation, link references to identified items wherever hyperlinks are supported, even within the same document. Use the most precise available destination. Link to the canonical definition, or to its containing section if the item has no target of its own. Use the file when neither is addressable. Include the identifier in the label in every case. The filename is optional.

A neighboring document could link to the hypothetical objective above in either form. The shorter label suits compact tables or items without descriptive titles.

```markdown
[DIS-OBJ-001 — Reduce checkout queues](objectives.md#dis-obj-001--reduce-checkout-queues)
[DIS-OBJ-001](objectives.md#dis-obj-001--reduce-checkout-queues)
```

A link can express an upstream relationship or simply help readers navigate. Readers can trace maintained relationships in either direction without reciprocal links. Stage dependency rules still apply. [`docs/methodology.md` § Canonical knowledge ownership](methodology.md#canonical-knowledge-ownership) · [`docs/architecture.md` § Direction of stage references](architecture.md#direction-of-stage-references)

Keep the existing treatment of other same-document references and of external and [historical references](#historical-references).

In consumer documentation, use the context of the reader's task for references and displayed paths. Display project paths relative to the adopting repository and resolve installed references from their intended locations. A link can display an installation path while locating the file to copy within the package. A reference to another guide identifies that guide in the package without assuming its installation. Keep consumer references usable without the engineering tree. [`docs/architecture.md` § Candidate stage and consumer package](architecture.md#candidate-stage-and-consumer-package)

### Historical references

Current engineering knowledge must remain understandable and usable without reconstructing repository history. Historical references may supplement maintained knowledge, but must not substitute for it or establish operative dependencies.

In maintained engineering documentation, reference historical commits, trees, blobs and file revisions only if reachable from `master`. Revisions exclusive to unmerged branches may disappear in a rebase or squash.

This restriction does not apply to temporary working records, implementation reports or review discussions.

### Decision records

Significant decisions must be discoverable with their scope, rationale, material alternatives, consequences and status. Record sources and qualifications where material. Identify gaps in the historical record without inventing missing details. Preserve events and dates where they establish decision provenance, compatibility or evidence validity.

System-wide decisions belong in the [shared decision collection](#shared-decision-collection). Local decisions belong with their responsible scope, including the shared engine. Each local owner chooses how to organize and name its records and whether they need dedicated identifiers under [Identification of engineering knowledge](#identification-of-engineering-knowledge). [`docs/methodology.md` § Recording and respecting decisions](methodology.md#recording-and-respecting-decisions)

Apply these AGENTS-spec statuses to the provisions each engineering decision covers.

- **Proposed** — a concrete choice awaiting decision.
- **Accepted** — a choice authorized within its recorded scope.
- **Rejected** — an explicitly declined proposal.
- **Superseded** — a previously accepted choice replaced in whole or in part by one or more identified successors.
- **Withdrawn** — a previously accepted choice the requester explicitly discontinued without replacement in the affected scope.

Preserve what the requester originally accepted and its scope. Identify each successor and the provisions it replaced. Explain which provisions the requester withdrew, which remain accepted and which still apply. Ordinary prose in one record can make these distinctions without a combined status.

If the surviving record establishes replacement but leaves a successor unidentified, make that gap in the supersession history explicit. A missing reference alone cannot establish withdrawal.

Status reflects what the requester decided. An undecided proposal is neither rejected nor withdrawn. Implementation alone cannot establish acceptance. An accepted choice can remain unimplemented, fail in practice or prove temporarily infeasible. As circumstances change, it may cease to apply. Evidence of effectiveness may be inconclusive or unavailable. None of these circumstances changes the decision by itself.

Record partial acceptance, agreement in principle, implementation progress and other material qualifications. These statuses require neither a formal lifecycle nor a general backlog.

Retain consequential rejected, superseded and withdrawn decisions, their rationale, material alternatives and any successor relationships. Correct editorial inaccuracies without attributing later thinking to earlier decisions. Preserve lasting knowledge at its current owner before retiring obsolete development narratives. [`docs/methodology.md` § Preserving historical relationships](methodology.md#preserving-historical-relationships)

Organize records so contributors can find and consult those relevant to the work without processing the whole collection. Consult the applicable records, keeping current specifications understandable without reconstructing past decisions. Collections can be reorganized to ease retrieval while retaining consequential history. No particular archive or index is required. See [Decision representation](#decision-representation) for the recommended format and alternatives.

#### Shared decision collection

**Organization.** Keep one Markdown file per independently meaningful record in the flat [`docs/decisions/`](decisions/) directory. Related provisions, clarifications and later events such as partial supersession or withdrawal can stay in the same record. [DEC-046 — Organizing, identifying and retrieving shared decision records](decisions/DEC-046-organizing-identifying-and-retrieving-shared-decision-records.md#dec-046--organizing-identifying-and-retrieving-shared-decision-records) explains the choice.

**Identifiers.** Give each record a dedicated identifier of the form `DEC-NNN`. The prefix `DEC` alone identifies the shared collection. Allocate identifiers sequentially from [DEC-001](decisions/DEC-001-integrated-engineering-architecture-with-focused-detailed-owners.md#dec-001--integrated-engineering-architecture-with-focused-detailed-owners), using at least three decimal digits with leading zeroes as needed. Determine the next number from the collection's current and historical identifiers. Never reuse a retired identifier. Resolve competing allocations before merging.

Keep the identifier when you rename, move, clarify or revise the same record. Give distinct decisions distinct identities. Preserve the [meaning and scope of earlier decisions through consequential revisions](#identification-of-engineering-knowledge).

Use the identifier to locate the record. You cannot infer acceptance, implementation, applicability or revision from it. The numbers prescribe no reading order and establish no chronology. The initial allocation approximates historical decision order, but future allocations require no historical reconstruction.

Temporary investigation and assessment labels do not automatically become decision identifiers. Preserve consequential relationships between findings, proposals and decisions without having to retain every label.

**Filenames and headings.** Start both with the uppercase identifier and follow it with a descriptive title that distinguishes the choice. For the filename, append a hyphen and a lowercase, hyphen-separated form of the initial title, then `.md`. For example, [DEC-045](decisions/DEC-045-python-interface-for-evaluation-definitions.md#dec-045--python-interface-for-evaluation-definitions) has the filename `DEC-045-python-interface-for-evaluation-definitions.md` and the heading `# DEC-045 — Python interface for evaluation definitions`.

Keep the filename through ordinary editorial changes while it remains recognizable. When a rename or move is warranted, update affected references and preserve consequential historical relationships. [`docs/methodology.md` § Preserving historical relationships](methodology.md#preserving-historical-relationships)

**Retrieval.** [`docs/decisions/README.md`](decisions/README.md) provides a short, practical guide to finding and interpreting records. Browse descriptive filenames, search the repository for an identifier or search the text for relevant terms. Link selectively from current specifications to the rationale behind them, following [Internal references](#internal-references). Make relationships between decisions explicit, including material later qualifications and successors. Add targeted navigation for important questions that terminology or history makes hard to discover.

Use difficulties encountered in ordinary work to guide improvements. No comprehensive manual inventory, keyword taxonomy, metadata registry, special tooling or universal reciprocal links are required.

## Recommended conventions

### Requirements notation

For textual requirements, prefer [EARS](https://alistairmavin.com/ears/) where its patterns suit the knowledge being expressed. Other precise representations, including ordinary prose, may be more appropriate. The responsible scope selects the notation for its deliverables.

### Decision representation

Prefer architecture decision records (ADRs) for significant engineering decisions. Michael Nygard's format is the shared recommendation for ADRs. Its five elements help future readers understand a choice and judge when to revisit it.

- **Title** — Name the choice in a short, descriptive phrase.
- **Context** — Describe the situation neutrally, including competing needs, constraints and the evidence that shaped the choice.
- **Decision** — State the proposal or the requester's decision, its scope and the reasons for it. Explain how material alternatives influenced the choice.
- **Status** — Use the [project's decision statuses](#decision-records) to show where the choice stands, including any differences between provisions.
- **Consequences** — Explain what follows from the choice, including benefits, costs, risks and neutral effects.

Adapt the presentation and level of detail to the decision. Related choices can share a record. The format itself requires neither a separate file nor a prescribed template. The [shared collection's file organization](#shared-decision-collection) applies independently of the representation. [DEC-038 — Nygard's ADR format for AGENTS-spec](decisions/DEC-038-nygards-adr-format-for-agents-spec.md#dec-038--nygards-adr-format-for-agents-spec) illustrates how a heading and short paragraphs can serve as an ADR.

The [decision-record requirements](#decision-records) apply to every representation. Alternatives to an ADR include a durable account alongside a specification or within a scope's architecture.

For clarification of the format, consult Nygard's [Documenting Architecture Decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions). AGENTS-spec conventions take precedence. The recommendation covers only the format and leaves existing practices for organizing, identifying and authorizing decisions unchanged.

### Reader-oriented documentation

Write primarily for someone developing and maintaining AGENTS-spec independently in this repository or a fork. Assume one person can carry out the whole process. Keep the guidance useful for both individual and collaborative work, with or without AI assistance. Use terms an assisting agent can also understand.

Ordinarily address the person doing the work directly in explanations, instructions and recommendations. Use “you” or a simple imperative where natural. Avoid “the requester”, “the contributor” and similar labels when they merely mean “you”.

Explain distinct responsibilities and their consequences without assuming different people perform them. Name roles or participants when that clarifies who acts or decides, preserves historical attribution or helps explain a concrete case. For example, “In Formulation, record what the requester accepted” identifies the stage responsible for the specification and makes clear who decided.

Direct address grants no authority. The requester alone makes engineering decisions. Even when you are the requester, accepting a requirement, selecting a mechanism and authorizing implementation are separate decisions. Existing authorization can leave implementation details to your judgment. Consequential choices beyond that authorization need the requester's direction. [`docs/methodology.md` § Recording and respecting decisions](methodology.md#recording-and-respecting-decisions)

Preserve who acts and what is required, recommended, permitted or prohibited. Make conditions, exceptions and qualifications clear where they affect what to do. An existing explanation or a reference may suffice. If someone could act before seeing a consequential limit, state it briefly with the instruction.

In engineering documentation, prefer “the user” for someone adopting or using the product when that is precise enough. In Candidate's adoption and practical guides, address users directly. The operating contract addresses coding agents directly, usually in the imperative. The bridges help tools load or locate it. AGENTS-spec's engineering methodology and the behavior the contract prescribes remain independent. [`docs/architecture.md` § Independence between engineering and product](architecture.md#independence-between-engineering-and-product)

Choose the presentation and level of detail according to what readers need to know or accomplish. Keep the rationale needed to interpret the guidance with the knowledge it explains. Link to the responsible owner for detailed decisions, risks or limitations.

Write directly in plain English, using established technical terms where they improve precision. Explain how ideas relate and why a practice applies. Keep the explanation concise without sacrificing correctness, completeness, precision or clarity. A fuller explanation or a denser technical passage can make complex material easier to understand. Where an illustration helps, prefer a self-contained example. Identify hypothetical cases when readers might mistake them for project decisions. [DEC-028 — Technical writing and levels of detail](decisions/DEC-028-technical-writing-and-levels-of-detail.md#dec-028--technical-writing-and-levels-of-detail)

Organize documentation according to knowledge ownership, reader needs and maintenance relationships. Keep related knowledge together where appropriate and separate it when it serves different purposes or evolves independently. Explain how to develop and maintain deliverables without relying on their current entries. Links can guide readers to deliverables, and documentation about a particular artifact can explain its contents and rationale.

Create documents, directories and indexes when they provide concrete navigation or maintenance benefits. Prefer descriptive filenames and headings. Lowercase hyphenated Markdown filenames are recommended, except where a particular filename is independently required.

Use [Diátaxis](https://diataxis.fr/) to organize reader-oriented documentation and guides according to their purposes, and [arc42](https://arc42.org/overview/) to identify relevant architectural documentation concerns. Apply the useful parts without creating empty sections or a parallel hierarchy.

#### Stage documentation pattern

A familiar route from a stage overview to task guidance helps readers find equivalent material across stages. Within the [required numbered-stage structure](#numbered-stage-structure), prefer the following progression for the stage `README.md`, with headings suited to the work.

1. Introduce the underlying engineering practice or responsibility and explain how it applies to AGENTS-spec.
2. Describe the stage's principal activities and responsibilities and the inputs they draw on.
3. Describe the resulting knowledge and deliverables. Explain what the stage owns, including the meaning, intended purpose, qualifications and limitations of its outputs.
4. Link to `docs/README.md` for supporting guidance and to the outputs in `deliverables/`.

In `docs/README.md`, describe the tasks readers come to perform and link directly to the relevant practices, conventions or both. Group topics according to how readers use the knowledge and how it evolves. Existing documentation can keep its organization when consistency would be the only reason to change it. [DEC-033 — Consistency across stage documentation](decisions/DEC-033-consistency-across-stage-documentation.md#dec-033--consistency-across-stage-documentation)

### Verifying documentation

Check whether intended readers can locate, understand and apply the knowledge correctly, including its conditions, qualifications and limitations.

For packaged documentation, check affected references and displayed paths where they are meant to work, whether in staging, in the intended distribution layout once established or in an adopting project. Check that the destination is the intended file and section and supports the reader's task. A path can resolve to an unrelated document with the same name. If a layout or content change affects a claim, reassess what the earlier checks establish for the changed artifact.

Whichever technique you use, verify meaning, consistency, reference integrity and architectural dependency constraints, including indirect dependencies through shared pages. Apply the same considerations to documentation changes as to other engineering work. [`docs/methodology.md` § Changing established engineering knowledge](methodology.md#changing-established-engineering-knowledge) · [`docs/methodology.md` § Adequate validation](methodology.md#adequate-validation) · [`docs/architecture.md` § Direction of stage references](architecture.md#direction-of-stage-references)

A temporary old-to-new content map can help during a substantial rewrite, but is not required.
