# DEC-015 — Engineering and product independence

**Accepted.** The engineering practices used to develop AGENTS-spec and the practices prescribed by the operating contract are independently defined and maintained. Reading, modifying or evaluating the staged contract does not by itself make it govern engineering work. The same practice may be used in both without making either specification depend on the other. The shared architecture already expressed this distinction when the decision was recorded. [`docs/architecture.md` § Independence between engineering and product](../architecture.md#independence-between-engineering-and-product)

Much of the engineering material originated in the contract. Treating product Design as the source of engineering practice would make changes in one scope implicitly govern the other. Independence allows each to evolve within its own decisions while preserving the self-contained consumer package.

The former shared Authority guidance retained three earlier Design citations for subsequent review. They are historical context, not definitions of engineering practices or operative dependencies:

- Knowledge ownership. [`03.0-design/deliverables/mechanisms/knowledge-and-documentation.md` § DRY: keeping knowledge consistent as work progresses](../../03.0-design/deliverables/mechanisms/knowledge-and-documentation.md#dry-keeping-knowledge-consistent-as-work-progresses)
- Documentation choices. [`03.0-design/deliverables/mechanisms/knowledge-and-documentation.md` § Documentation choices](../../03.0-design/deliverables/mechanisms/knowledge-and-documentation.md#documentation-choices)
- Decision records. [`03.0-design/deliverables/mechanisms/knowledge-and-documentation.md` § ADRs: preserving the reasons for lasting choices](../../03.0-design/deliverables/mechanisms/knowledge-and-documentation.md#adrs-preserving-the-reasons-for-lasting-choices)
