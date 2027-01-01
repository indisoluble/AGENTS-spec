# Discovery deliverable conventions

These conventions explain how to organize, identify and maintain the knowledge produced in Discovery. The companion guide explains how to explore behavior, record requester decisions and consolidate what you learn. [`01-discovery/docs/practices.md`](practices.md)

## Organization around objectives and rules

Keep cases and decisions with the knowledge they qualify so a reader can understand a proposal without piecing it together from separate catalogs. Begin with two files in the Discovery deliverables directory. [`01-discovery/deliverables/`](../deliverables/)

| Intended file | What to keep together |
| --- | --- |
| `objectives-and-rationale.md` | For each objective, give the desired outcome, the reasons for pursuing it, its priority where established and any qualifications. Distinguish those reasons from evidence about whether the outcome has been achieved. |
| `proposed-rules.md` | For each proposed behavioral rule, state the behavior and explicitly link to **each** objective it is meant to serve. Include rule-specific rationale when the intended contribution needs explanation. Keep the relevant examples, counterexamples, questions and conclusions with the rule. |

An objective can motivate several rules. A rule's links explain its intended contribution to each objective. Readers can trace that relationship in either direction without maintaining a second link. Demonstrating achievement takes evidence. Refer to the objective for its general rationale. Include only the kinds of exploratory knowledge needed to understand the particular rule.

A question or conclusion about an objective can sit with that objective. If a case, question or conclusion concerns several rules, keep one account where it is best understood and link to it from the other rules as needed. The context of a case recorded within a rule usually explains their relationship. Add an explicit reference when the connection would otherwise be unclear or someone needs to trace the item independently.

Knowledge can precede both an objective and a rule. For example, a descriptive heading in the objectives document can hold a newly observed need while the desired outcome is still open. An example, question or conclusion can likewise stand on its own near the work it informs. Once the intended contribution is clear, a proposed rule can be recorded with its objective links.

Split or reorganize the two documents when it helps readers find, understand or maintain the knowledge. Keep objectives and individual rules recognizable as the organizing units. Add a subject grouping, separate catalog, question register or navigation aid only for a demonstrated engineering need.

## Identification and references

Give each objective and each proposed rule a dedicated identifier so it can be referenced throughout the engineering pipeline. Allocate identifiers sequentially within each type, starting at `001`. Use the identifiers in the records and their retained history to find the next number. Resolve concurrent allocations of the same number before merging.

| Knowledge | Format | Illustrative identifier |
| --- | --- | --- |
| Objective | `DIS-OBJ-NNN` | `DIS-OBJ-001` |
| Proposed behavioral rule | `DIS-RUL-NNN` | `DIS-RUL-001` |

Use the shared recommendation to put the identifier first in a descriptive Markdown heading at the canonical definition. For an example, question or conclusion, use a dedicated identifier only when context, a heading or another existing means is insufficient. Follow the shared convention for hyperlinked identifier references, using the most precise available destination and preferably including the descriptive title. [`docs/conventions.md` § Identification of engineering knowledge](../../docs/conventions.md#identification-of-engineering-knowledge) · [`docs/conventions.md` § Internal references](../../docs/conventions.md#internal-references)

## Revision, replacement and retirement

Keep an item's identifier through a move, rename or revision to the same objective or rule. If a proposal under review broadens a rule, distinguish the scope already reviewed from the proposed extension. Preserve the relevant earlier wording or an accurate account of it, the reason for the change and the status of each part. A single identifier can span revisions with different review histories.

Give a genuinely distinct objective or rule its own identifier. If it replaces earlier knowledge, link the earlier record to its successor and explain what the replacement covers and why. When merging or retiring items, preserve consequential earlier definitions, decisions and rationale, including any parts that still apply. Keep retired identifiers out of circulation. Check incoming references, including their labels and destinations, so a reference to a reviewed definition still conveys what was reviewed. Record any gap in the source or scope of earlier direction.

Apply the shared decision-record and historical-reference conventions. Historical sources can support the maintained account. Readers should be able to understand a decision and its qualifications from that account. [`docs/conventions.md` § Decision records](../../docs/conventions.md#decision-records) · [`docs/conventions.md` § Historical references](../../docs/conventions.md#historical-references) · [`docs/methodology.md` § Changing established engineering knowledge](../../docs/methodology.md#changing-established-engineering-knowledge)

## Local engineering decisions

**Accepted.** During the review of Discovery's supporting documentation, the requester chose objectives and proposed behavioral rules as the principal units of knowledge and made consolidation part of completing each bounded increment. The requester later extended that consolidation responsibility to all engineering work. [Organization around objectives and rules](#organization-around-objectives-and-rules) · [`01-discovery/docs/practices.md` § Consolidate a bounded increment](practices.md#consolidate-a-bounded-increment) · [DEC-040 — Consolidation as part of completing engineering increments](../../docs/decisions/DEC-040-consolidation-as-part-of-completing-engineering-increments.md#dec-040--consolidation-as-part-of-completing-engineering-increments)

Example Mapping and Given/When/Then are recommended ways to organize an exploration and communicate a recorded case. A short note can suffice when it captures the distinction that matters.

The existing deliverables await migration. [Current records and deferred migration](#current-records-and-deferred-migration)

## Current records and deferred migration

The deliverables still use an objective table and a rationale map, a separate question and conclusion record, and a catalog of examples grouped by subject. The proposed-rules file, its links to individual objectives and the new identifiers have yet to be established. That work belongs to the deliverables review.

- **Objectives and proposals.** Redistribute the existing objectives and rationale around individual outcomes. Articulate the proposed rules, establish which objectives each serves, and place the relevant proposals, cases, questions and conclusions with the rules or objectives they concern. Preserve established priorities even where the reason for their ordering is unknown, and state that gap. [`01-discovery/deliverables/objectives-and-rationale.md`](../deliverables/objectives-and-rationale.md) · [`01-discovery/deliverables/open-questions.md`](../deliverables/open-questions.md)
- **Examples and references.** The subject namespaces, required example identifiers, catalog counts and reciprocal case-to-question links served the earlier example inventory. Assess which cases add a distinction, merge redundant material and decide the disposition of the catalog and subject files. Migrate identifiers and incoming references so an old reference to a reviewed example still identifies that case and its qualifications, even if it helped articulate a new rule. Preserve the limits of the source record, including agreement in principle on unspecified proposals and choices made only for planning. [`01-discovery/deliverables/example-coverage.md` § Sources and decision scope](../deliverables/example-coverage.md#sources-and-decision-scope) · [`01-discovery/deliverables/example-coverage.md` § Proposed example suites](../deliverables/example-coverage.md#proposed-example-suites)
- **Historical example sources.** The transitional shared contract index identifies sources for groups of cases and details of individual examples, including mechanics outside the proposed outcomes. During the deliverables review, preserve and redistribute consequential source information and its limits with the knowledge it explains. Verify that someone can recover that provenance before retiring the source entries. Treat those origins as historical context, without making later-stage artifacts dependencies of Discovery or inferring product acceptance. [`docs/contract-traces.md` § Sources for the proposed examples](../../docs/contract-traces.md#sources-for-the-proposed-examples) · [DEC-023 — Engineering relationships and transitional indexes](../../docs/decisions/DEC-023-engineering-relationships-and-transitional-indexes.md#dec-023--engineering-relationships-and-transitional-indexes)
