# Engineering and runtime authority

## Development decisions

The requester or an explicitly authorized delegate decides outcomes, priorities, product acceptance, and release within the scope of that authority. Requirement acceptance, design selection, implementation authorization, and release permission are distinct decisions. Record the authorized scope, version, and decision authority.

Established objectives guide outcomes and priorities. The accepted Formulation baseline governs product requirements and constraints. The selected Design governs mechanisms within its approved scope. These sources, accepted engineering decisions, and requester direction govern contract evolution and intended evaluation expectations. [`02.0-formulation/deliverables/baseline.md`](../02.0-formulation/deliverables/baseline.md)

Acceptance criteria are governed by accepted Formulation sources. Conformance criteria are governed by the selected Design and applicable requirements. BDD agreement, documentation edits, and evaluation requirements, definitions, or results confer no independent decision authority over the contract. An ambiguity or finding can reopen work with the owner of the underlying decision.

### Status of engineering records

A record’s source and the scope of the decision determine its authority. Knowledge ownership determines who maintains the record. Directory placement and normative wording alone confer no product acceptance. Establish acceptance from the applicable decision by the requester or an explicitly authorized delegate.

An established constraint applies at its original strength and with its stated exceptions, measurement, and revision conditions. A preferred target and a hard ceiling carry different force.

Binding design prescriptions retain their modality, actor, trigger, timing, scope, conditions, and exceptions until an authorized change. A selected mechanism becomes an enduring product requirement only through separate product acceptance. Historical records preserve the reasons for earlier choices. For a superseded decision, use its source context and successor links to identify the decision that applies.

Acceptance covers the recorded outcomes and qualifications. Intent inferred from rationale, examples, or contract clauses remains provisional pending independent evidence of acceptance. Agreement in principle and selection for planning are limited to their recorded scope. A proposed example remains proposed until an explicit decision accepts it as defining, even when it illustrates an accepted requirement.

The behavioral baseline's historical editorial provenance is recorded in [`02.0-formulation/docs/acceptance-record.md` § Behavioral acceptance and editorial provenance](../02.0-formulation/docs/acceptance-record.md#behavioral-acceptance-and-editorial-provenance).

## Runtime authority

The consumer package boundary is defined in [`docs/architecture.md` § Candidate stage and consumer package](architecture.md#candidate-stage-and-consumer-package). Use of the delivered contract remains subject to the tool's actual instruction hierarchy and permissions. A mismatch between the engineering records and the delivered contract requires human review and authorized correction.

## Repository development and instruction loading

The independence of engineering and product and the applicability of instructions are defined in [`docs/architecture.md` § Independence between engineering and product](architecture.md#independence-between-engineering-and-product).

Bounded engineering work and adequate validation are maintained in [`docs/pipeline.md` § Bounded engineering work](pipeline.md#bounded-engineering-work) and [`docs/pipeline.md` § Adequate validation](pipeline.md#adequate-validation). Behavior preservation when changing knowledge or deliverables is addressed in [`docs/changing-the-contract.md` § Assess and address the consequences of a change](changing-the-contract.md#assess-and-address-the-consequences-of-a-change).

Canonical knowledge ownership and conventions for documentation and decision records are maintained in [`docs/documentation.md` § Choosing the owner](documentation.md#choosing-the-owner) and [`docs/documentation.md` § Architecture, decisions, and guides](documentation.md#architecture-decisions-and-guides).

The following Design descriptions were previously cited for those practices and are retained for subsequent review. They do not prescribe how those practices apply to engineering work:

- Canonical knowledge ownership. [`03.0-design/deliverables/mechanisms/knowledge-and-documentation.md` § DRY: keeping knowledge consistent as work progresses](../03.0-design/deliverables/mechanisms/knowledge-and-documentation.md#dry-keeping-knowledge-consistent-as-work-progresses)
- Appropriate documentation. [`03.0-design/deliverables/mechanisms/knowledge-and-documentation.md` § Documentation choices](../03.0-design/deliverables/mechanisms/knowledge-and-documentation.md#documentation-choices)
- Decision records. [`03.0-design/deliverables/mechanisms/knowledge-and-documentation.md` § ADRs: preserving the reasons for lasting choices](../03.0-design/deliverables/mechanisms/knowledge-and-documentation.md#adrs-preserving-the-reasons-for-lasting-choices)

Authorized redesign can reconsider selected mechanisms. A necessary engineering-process change must be explicitly authorized and technically effective.
