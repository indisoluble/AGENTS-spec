# Engineering documentation

Use this reference to place engineering knowledge and preserve its rationale. For a new or unclear deliverable, start with writing engineering documentation ([`docs/writing-documentation.md`](writing-documentation.md)). For an existing change or a review, use maintaining and verifying documentation ([`docs/maintaining-documentation.md`](maintaining-documentation.md)).

## Choosing the owner

Give each fact, rule, interface, procedure, explanation, or decision one owner according to its responsibility and scope. Another document can link to it when the reader's task needs it. Keep a local summary when the reader needs the explanation there, preserving relevant qualifications and linking to the detail. A copy that readers could treat as authoritative or that needs independent maintenance creates a second owner. When navigation disagrees with its source, correct the navigation.

| Location | What belongs there |
| --- | --- |
| Repository `README.md` | Project purpose, consumer adoption entry point, the seven stages and shared engine, and a route to shared engineering knowledge. |
| Root `docs/` | Engineering knowledge shared across stages, including system structure, cross-stage traceability indexes and change procedures. The index ([`docs/README.md`](README.md)) points to the owner for each question. |
| Engineering stage `README.md` | The stage's purpose and interfaces, with routes to its deliverables, decisions, and procedures. The shared [`docs/architecture.md` § Stage interfaces](architecture.md#stage-interfaces) define the boundaries. |
| Stage `deliverables/` | Substantive stage outputs with their individual status and authority. Keep rationale essential to interpreting a specification with the specification. |
| Root `engine/` | Shared evaluation infrastructure, its requirements, architecture, maintenance guidance and verification. |
| Stage `docs/` | Supporting architecture, decisions, rationale, guidance on deriving deliverables, and stage-specific procedures and maintenance knowledge. |

Use [`docs/architecture.md` § Stage interfaces](architecture.md#stage-interfaces) to identify the stage that produces the deliverable. For example, place a case definition or executable check with its definition owner and the explanation of how to revise it in that owner's supporting documentation. The reusable infrastructure smoke definition belongs to the engine ([`engine/cases/smoke.md`](../engine/cases/smoke.md)).

When several stages use a definition, keep it with the stage responsible for changing it. Keep the cross-stage interface in shared architecture. Record the relationship at its dependent or in the shared index for cross-stage lookup. Use exact identifiers and references for the related rules or decisions, preserving applicable versions and qualifications. When two passages use the same term, check whether their content supports the relationship.

Candidate uses the same stage documentation layout. Keep engineering navigation and maintenance guidance at the stage and its five staged consumer files in `deliverables/`. The shared architecture defines the package boundary ([`docs/architecture.md` § Candidate stage and consumer package](architecture.md#candidate-stage-and-consumer-package)).

Keep essential consumer explanations self-contained or refer to product documentation, the contract, or external sources.

## Internal references

Keep Markdown link destinations relative to the referring document. In engineering documentation, label a link to another file with its repository-root-relative path in inline code. Label a directory the same way and include the trailing `/`. In delivered consumer documentation, display paths relative to the adopting repository root, using the intended installed locations. Consumer references must remain usable without the engineering tree.

For a section in another document, follow the inline-code path with ` § ` and the section's actual heading text, including its capitalization. Put the path and heading in one clickable label using CommonMark. Keep same-document and external references unchanged.

Keep any distinct purpose, qualification, or identifier that the standard label does not convey in the surrounding prose. The label format applies equally to authority, traceability, and navigation references. Read each link in context to verify what relationship it records.

## Where the rationale belongs

A maintainer should be able to tell why a significant deliverable has its present form. Start with the upstream intent, the premises and constraints on the choice, and how the author arrived at the result. For a choice with lasting consequences, make the reasons for selection, material alternatives considered, remaining trade-offs or limitations, and decision authority and status discoverable. Use the detail warranted by the consequences. Identify an unresolved premise as such.

- **Alongside the deliverable.** If removing a reason would change how someone interprets or applies a rule, keep it there. For example, Formulation keeps the standalone inspection boundary for PR1 ([`02.0-formulation/deliverables/baseline.md` § R5](../02.0-formulation/deliverables/baseline.md#r5)) with the requirement. A Design specification can likewise keep a constraint that explains when its mechanism applies.
- **With the upstream owner.** If the reader needs the reason for an accepted outcome, link to the relevant entry in Discovery's rationale map ([`01-discovery/deliverables/objectives-and-rationale.md` § Rationale map](../01-discovery/deliverables/objectives-and-rationale.md#rationale-map)). Explain locally what that outcome implies for this deliverable.
- **In supporting documentation.** If a reader can apply the specification but needs to understand its derivation, interactions, or maintenance, place that explanation with the responsible stage and link it from the deliverable. For the choice between consequential alternatives, link to the decision record. Existing prose and links can provide the whole justification.

## Architecture, decisions, and guides

- **Architecture.** Use recognizable headings for applicable [arc42 concerns](https://arc42.org/overview/). Prefer `architecture.md` when a scope needs a standalone overview. If a deliverable already owns the architecture, link to it from the scope README. Document relevant concerns within existing owners. Omit empty sections and avoid a parallel hierarchy or a file per arc42 topic. Link to evidenced risks and technical debt, retaining the responsible owner's classification and detail.
- **Decision records.** Use an architecture decision record (ADR) when a concrete choice would constrain future changes to structure, interfaces, dependencies, compatibility, quality, or another lasting engineering concern, and future maintainers need its reasoning. A proposal ready for decision can be recorded as proposed. Keep routine implementation details with their source, operational findings with their evidence, and explanations of settled behavior with the relevant specification. See [Documenting Architecture Decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions).
- **Decision placement and scope.** Keep a stage decision with the stage whose work it governs. Put a system-wide decision in the shared collection. Link significant decisions from the scope README. Use `docs/decisions.md` by default for a dedicated collection, or link directly to the `Architecture decisions` section of a canonical architecture document. Preserve context, choice, scope, reasons, material alternatives, consequences, status, and known successors to the extent documented. Attribute dates and acceptance only where the record supports them. Related choices can share a record.
- **Guides and names.** Choose descriptive headings and filenames for the reader's purpose. Use the [Diátaxis](https://diataxis.fr/) distinction between tutorials, how-to guides, reference, and explanation where it helps. Keep material together when it serves one reading or maintenance task. Create categories or directories only for an actual need. Use lowercase hyphenated Markdown filenames, preserving established special names and staged consumer filenames. Rename an existing file only for a concrete navigation or maintenance benefit.

### Pending Design documentation review

The former shared consumer documentation review stated, “Design documentation has no numeric length target or limit.” The scope and owner of that statement remain unresolved. It records an existing qualification for the Design review and supplies no newly accepted policy.

## Retaining decisions and current knowledge

For a substantial rewrite, use a temporary old-to-new content map with reasons for removals. Preserve unique current explanations, accepted requirements, constraints, interpretation-essential rationale, decision attribution and scope, and evidence limits. Retain ADRs, including superseded choices, their rationale, influential rejected alternatives, status, and successor links. Keep an event or date when it establishes authority, provenance, compatibility, or the validity of evidence.

Maintained engineering documentation must be understandable from the current repository. Explain substantive choices at their canonical owners and link directly to those documents. Do not link to specific repository commits, trees, blobs, or obsolete file revisions. Git history serves as a development record and can lose intermediate revisions when commits are squashed. Remove obsolete development narratives once their lasting knowledge is preserved at its owner.

Temporary maps, progress reports, validation logs, measurements, fingerprints, and authorization exchanges belong in working or delivery records. Commit identifiers can be useful in those records, diagnostic output, and review discussions. Preserve the resulting decision and its scope where they govern subsequent work.
