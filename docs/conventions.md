# Shared engineering conventions

Engineering work crosses knowledge owners: a contributor may move from a requirement to its evaluation, or from a specification to the decision that explains it. Shared conventions make such work recognizable and navigable without requiring every stage to solve the same recurring choices independently. This document maintains those conventions, their known alternatives, and how they are selected, applied and evolved.

Some conventions need to hold across the system for its knowledge to remain usable; others offer a useful default whose suitability depends on the work. The distinction preserves common guarantees without forcing every kind of artifact into the same representation:

- **Mandatory conventions** apply directly wherever relevant; stages do not need to adopt or restate them.
- **Recommended conventions** are preferred where suitable. Stages may adopt them by reference or choose more appropriate alternatives.

The documentation practices below primarily address supporting engineering documentation. They may also be useful for documentation-based deliverables. Each stage determines the specialized conventions its deliverables need, subject to mandatory shared conventions, engineering principles and architectural constraints. Consumer documentation remains independent of the engineering repository. [`docs/architecture.md` § Candidate stage and consumer package](architecture.md#candidate-stage-and-consumer-package)

## Selecting and evolving conventions

The purpose of selection is to find a suitable way to perform the work while preserving the guarantees shared knowledge relies on. Use this order of preference:

1. Follow applicable mandatory shared conventions.
2. Prefer suitable recommended shared conventions.
3. Where no suitable shared convention exists, prefer recognized external standards or established engineering practices.
4. Establish a project-specific convention where existing alternatives are unsuitable.

This is a preference order, not a mandatory investigation procedure. A specialized convention concerns a particular scope or kind of knowledge; specialization does not place it below generally applicable conventions in this order. Stages may establish specialized conventions within their responsibilities.

Selection also determines where a convention should be maintained. Specialized conventions remain with their responsible scopes. Establish a generally applicable convention as a shared recommendation when it is introduced, even if only one stage initially uses it. When a stage adopts a generally applicable alternative to a shared recommendation, make the alternative discoverable alongside that recommendation. A contributor should not have to consult a later stage to learn which generally applicable choices are available.

Experience may reveal that an alternative would better suit AGENTS-spec than an established recommendation. Reconsider shared recommendations on that basis, rather than judging by technical superiority or the number of stages using an alternative alone. A stage's freedom to choose a suitable alternative does not itself replace the shared recommendation: replacement requires a requester decision. Nor does replacement automatically require migrating existing artifacts.

These choices concern conventions, not the adoption of a different development methodology. The provisions for resolving methodological questions and authorizing departures remain in [`docs/methodology.md` § Resolving methodological questions](methodology.md#resolving-methodological-questions).

## Mandatory conventions

The following conventions keep ownership boundaries, references and decision history usable across stages. Their obligations apply even when a stage chooses different recommended practices.

### Numbered-stage structure

Each numbered engineering stage has at least:

```text
<stage>/
├── README.md
├── docs/
│   ├── README.md
│   └── ...
└── deliverables/
    └── ...
```

The root [`README.md`](../README.md) introduces the project, and the shared documentation in [`docs/`](./) explains its engineering system. Each stage's `README.md` gives readers a more detailed conceptual introduction to that stage than the shared documentation provides. It explains the stage's purpose, responsibilities, interfaces and outputs, and helps readers find its documentation and deliverables.

The supporting documentation in each stage's `docs/` goes beyond the stage README to explain the engineering knowledge needed to understand, perform, maintain and evolve the stage's work. The stage's `docs/README.md` introduces this supporting documentation and helps readers navigate it, just as [`docs/README.md`](README.md) does at the root. It explains how work is performed in the stage, including its particular practices and deliverable conventions, and may do so primarily by directing readers to existing guidance.

The progression concerns the depth of explanation within each scope, regardless of document length. Readers can start at whichever level answers their question. The root and stage documents have corresponding responsibilities. Beyond the required entries above, each stage chooses the organization, filenames, sections and level of detail that suit its work. The [recommended stage documentation pattern](#stage-documentation-pattern) gives stages a starting point for those choices.

Stage documentation specializes shared guidance and refers to it where it already covers the work. Generally applicable knowledge belongs in shared documentation even when its need first emerges in a stage review. A stage can summarize that knowledge or present it in another form when this serves a distinct purpose and both its canonical owner and the maintenance relationship are clear. [`docs/methodology.md` § Canonical knowledge ownership](methodology.md#canonical-knowledge-ownership)

This structure does not apply to the shared engine. The architecture defines stage interfaces, dependency direction and the Candidate package boundary. [`docs/architecture.md`](architecture.md)

### Identification of engineering knowledge

Engineering knowledge that people need to reference or trace independently must be identifiable unambiguously. Each owner chooses a means of identification that stays stable wherever reasonably possible. For executable and non-executable knowledge alike, a stable path, heading or qualified name may suffice. Use a dedicated identifier only when these or other existing means are insufficient.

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

In Markdown, place the identifier with the item's canonical definition. If the item has its own heading, prefer placing the identifier first, followed by a descriptive title. This gives readers a recognizable name and a section they can link to. An illustrative Discovery objective would read as follows.

```markdown
## DIS-OBJ-001 — Control token consumption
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

In maintained engineering documentation, link references to identified items wherever the representation supports hyperlinks, including within the same document. Use the most precise available destination. Link directly to the item's canonical definition when possible. For an item without its own target, such as a table row without an anchor, link to its containing section. Use the containing file when neither the item nor its section is addressable. At every level the label must include the identifier. The filename is optional.

For the illustrative objective above, a reference from a neighboring document would look like this. The shorter label is appropriate in a compact traceability table or when an item has no descriptive title.

```markdown
[DIS-OBJ-001 — Control token consumption](objectives-and-rationale.md#dis-obj-001--control-token-consumption)
[DIS-OBJ-001](objectives-and-rationale.md#dis-obj-001--control-token-consumption)
```

These links help readers navigate. Traceability comes from each owner maintaining actual relationships to applicable upstream knowledge during engineering work. Readers can follow those relationships in either direction without requiring a reciprocal link. Historical sources explain origins, evidence supports claims of satisfaction, and the architecture determines which stage dependencies are permitted. [`docs/methodology.md` § Canonical knowledge ownership](methodology.md#canonical-knowledge-ownership) · [`docs/architecture.md` § Direction of stage references](architecture.md#direction-of-stage-references)

Keep the existing treatment of other same-document references and of external and [historical references](#historical-references). Consumer documentation displays paths relative to the intended adopting repository and installed locations, and its references remain usable without the engineering tree.

### Historical references

Current engineering knowledge must remain understandable and usable without reconstructing repository history. Historical references may supplement maintained knowledge, but must not substitute for it or establish operative dependencies.

Maintained engineering documentation may reference historical commits reachable from `master`. It must not reference commits exclusive to unmerged branches, which may disappear when branches are rebased or squashed. Apply the same durability rule to trees, blobs and historical file revisions: use ones reachable from `master`, not ones exclusive to unmerged branches.

This restriction does not apply to temporary working records, implementation reports or review discussions.

### Decision records

The obligation to record significant decisions belongs to the methodology. These conventions govern their representation, organization and discovery. [`docs/methodology.md` § Recording and respecting decisions](methodology.md#recording-and-respecting-decisions)

Significant decisions must be discoverable and preserve their scope, rationale, material alternatives, consequences and status. Record source and qualifications where material; identify unknown history rather than inventing it. Preserve events and dates where they establish decision provenance, compatibility or evidence validity.

System-wide decisions belong in shared documentation; their current collection is [`docs/decisions.md`](decisions.md). Local decisions belong with their responsible scope, including the shared engine. Each scope may organize its own records as appropriate; no shared filename is prescribed.

Use the following conventional statuses:

- **Proposed:** a concrete choice awaiting decision.
- **Accepted:** a choice authorized within its recorded scope.
- **Rejected:** an explicitly declined proposal.
- **Superseded:** an earlier accepted choice replaced wholly or partially.

Decision status and implementation status are independent: an accepted decision may remain unimplemented, and existing implementation does not itself establish acceptance. Record partial acceptance, agreement in principle, implementation progress and other material qualifications. These statuses do not require a formal decision lifecycle or a general backlog.

Retain consequential rejected and superseded decisions, their rationale, material alternatives and successor relationships. Identify which provisions were superseded and which remain applicable. Correct editorial inaccuracies without rewriting historical decisions as though subsequent thinking existed originally. Current specifications must be understandable without reconstructing those decisions. Obsolete development narratives may be retired once their lasting knowledge is preserved at its current owner.

Make relevant records discoverable without processing an entire historical collection, and consult the records relevant to the work. Collections may be reorganized as they grow; no particular archive or index is required. The aim is to minimize the knowledge processed for a task, not the knowledge retained by the project.

## Recommended conventions

Within those shared guarantees, the following recommendations offer established ways to express requirements, preserve decisions and communicate engineering knowledge. Their suitability, rather than uniformity for its own sake, determines their use.

### Requirements notation

For textual requirements, prefer [EARS](https://alistairmavin.com/ears/) where its patterns suit the knowledge being expressed. Other precise representations, including ordinary prose, may be more appropriate. The responsible scope selects the notation for its deliverables.

### Decision representation

Prefer [architecture decision records (ADRs)](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions) for significant engineering decisions. A durable record alongside a specification or within a scope's architecture is an alternative when it meets the decision-record requirements above. Related choices may share a record; a separate file or template is not required.

### Reader-oriented documentation

Write engineering documentation primarily for the people developing and maintaining AGENTS-spec. Explain the work from their perspective, in terms an assisting agent can also understand. Choose the presentation and level of detail according to what those readers need to know or accomplish. Keep the rationale needed to interpret the guidance with the knowledge it explains. Link to the responsible owner for detailed decisions, risks or limitations.

Use ordinary engineering terms for the work and name roles where it matters who acts, decides or authorizes a change. Stage names are useful shorthand for responsibilities and knowledge ownership. For example, “Formulation owns the record of accepted requirements” explains where that knowledge belongs. “Record the requirement the requester accepted” tells the reader what to do and identifies who made the decision.

Write directly in plain English, using established technical terms where they improve precision. Explain how ideas relate so readers can see why a practice applies. Unnecessary narrative, abstractions and rhetorical flourishes obscure those connections. Keep the explanation concise while preserving correctness, completeness, precision and clarity. A fuller explanation or a denser technical passage can make complex material easier to understand.

Organize documentation according to knowledge ownership, reader needs and maintenance relationships. Keep related knowledge together where appropriate and separate it when it serves distinct purposes or evolves independently. Create documents, directories and indexes when they provide concrete navigation or maintenance benefits.

Prefer descriptive filenames and headings. Lowercase hyphenated Markdown filenames are recommended, except where a particular filename is independently required.

Use [Diátaxis](https://diataxis.fr/) to organize reader-oriented documentation and guides according to their purposes, and [arc42](https://arc42.org/overview/) to identify relevant architectural documentation concerns. Apply the useful parts rather than creating empty sections or a parallel hierarchy.

#### Stage documentation pattern

Use this pattern as the starting point when developing or maintaining numbered-stage documentation. A familiar route from a stage overview to task guidance helps readers find equivalent material across stages. The [numbered-stage structure](#numbered-stage-structure) defines the required entries and their roles. Within `docs/`, the names `practices.md` and `deliverable-conventions.md` and the division of guidance between them are recommended defaults.

```text
<stage>/
├── README.md
├── docs/
│   ├── README.md
│   ├── practices.md
│   └── deliverable-conventions.md
└── deliverables/
    └── ...
```

In the stage `README.md`, prefer the following progression, with headings suited to the stage.

1. Introduce the underlying engineering practice or responsibility and explain how it applies to AGENTS-spec.
2. Describe the stage's principal activities and responsibilities and the inputs they draw on.
3. Describe the resulting knowledge and deliverables. Explain what the stage owns and how others use its outputs.
4. Link to `docs/README.md` for supporting guidance and to the outputs in `deliverables/`.

Use `docs/README.md` to introduce the supporting guides and link to them by task. Direct readers to `docs/practices.md` for guidance on doing the stage's engineering work and to `docs/deliverable-conventions.md` for guidance on organizing, identifying, maintaining and evolving the knowledge and deliverables the stage owns. Readers can go directly to the guide or deliverable they need.

Adapt the pattern when the stage's responsibilities, the nature of its knowledge or its readers' practical needs warrant it. A stage can combine, split, rename or add guides as its work evolves. Its engineering practices and the form of its deliverables depend on that work. Existing documentation can keep its organization when consistency would be the only reason to change it.

### Verifying documentation

Verify documentation from the intended reader's perspective: establish whether readers can locate, understand and apply the knowledge correctly, including its conditions, qualifications and limitations. For packaged documentation, check references from both staged and intended installed locations where appropriate.

Semantic verification, consistency, reference integrity and architectural dependency constraints apply independently of this recommended technique. When checking dependencies, consider resources reached indirectly through shared pages as well as direct references. Documentation maintenance is ordinary engineering work: use the methodology to assess affected knowledge and verification. [`docs/methodology.md` § Changing established engineering knowledge](methodology.md#changing-established-engineering-knowledge) · [`docs/methodology.md` § Adequate validation](methodology.md#adequate-validation) · [`docs/architecture.md` § Direction of stage references](architecture.md#direction-of-stage-references)

A temporary old-to-new content map can help during a substantial rewrite, but is not required.
