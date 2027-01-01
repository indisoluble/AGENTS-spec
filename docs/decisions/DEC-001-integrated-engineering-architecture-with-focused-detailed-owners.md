# DEC-001 — Integrated engineering architecture with focused detailed owners

**Accepted.** The shared architecture explains relationships, boundaries, and dependencies across the project. The root README orients readers and links to that overview. Design, evaluation, and knowledge maintenance each need a focused owner for their detail. A directory listing alone cannot explain how changes in one domain affect another, and rearranging directories solely for navigation disrupts links.

The consumer guides once linked to detailed engineering documents and later to the engineering README. The [requirements-led decision (DEC-002)](DEC-002-requirements-led-engineering-and-product-internal-separation.md#dec-002--requirements-led-engineering-and-productinternal-separation) superseded that navigation while retaining the integrated architecture and its focused owners.

The evaluator lifecycle belongs with the cases, requirements, and evidence needed to interpret a run. The original decision kept them in one guide. The later evaluation documentation decision ([`05-evaluation/docs/framework-design.md` § Evaluation documentation by maintenance responsibility](../../05-evaluation/docs/framework-design.md#evaluation-documentation-by-maintenance-responsibility)) keeps those connections through direct links between the responsible owners.
