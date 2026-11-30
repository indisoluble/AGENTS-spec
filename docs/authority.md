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

For the behavioral baseline, editors used design accounts and contract wording to recover qualifications and exceptions. The owner’s account establishes the scope of acceptance. [`02.0-formulation/docs/acceptance-record.md` § Behavioral acceptance and editorial provenance](../02.0-formulation/docs/acceptance-record.md#behavioral-acceptance-and-editorial-provenance)

## Runtime authority

Engineering records govern development of AGENTS-spec. Delivered `AGENTS.md` is the complete normative operating contract for consumers within the tool’s actual instruction hierarchy and permissions. Engineering requirements and rationale add no consumer operating duties. A mismatch between the engineering records and the delivered contract requires human review and authorized correction.

## Repository development and instruction loading

Established engineering direction adopts the following practices for AGENTS-spec development. The linked Design sections specify what each practice prescribes.

- Bounded work with sufficient depth. [`03.0-design/deliverables/mechanisms/work-cycle.md` § Small commitments with sufficient depth](../03.0-design/deliverables/mechanisms/work-cycle.md#small-commitments-with-sufficient-depth)
- Adequate validation. [`03.0-design/deliverables/mechanisms/engineering-and-validation.md` § Validation and test evidence](../03.0-design/deliverables/mechanisms/engineering-and-validation.md#validation-and-test-evidence)
- Behavior preservation. [`03.0-design/deliverables/mechanisms/engineering-and-validation.md` § Component boundaries, refactoring, and validation](../03.0-design/deliverables/mechanisms/engineering-and-validation.md#component-boundaries-refactoring-and-validation)
- Canonical knowledge ownership. [`03.0-design/deliverables/mechanisms/knowledge-and-documentation.md` § DRY: keeping knowledge consistent as work progresses](../03.0-design/deliverables/mechanisms/knowledge-and-documentation.md#dry-keeping-knowledge-consistent-as-work-progresses)
- Appropriate documentation. [`03.0-design/deliverables/mechanisms/knowledge-and-documentation.md` § Documentation choices](../03.0-design/deliverables/mechanisms/knowledge-and-documentation.md#documentation-choices)
- Decision records. [`03.0-design/deliverables/mechanisms/knowledge-and-documentation.md` § ADRs: preserving the reasons for lasting choices](../03.0-design/deliverables/mechanisms/knowledge-and-documentation.md#adrs-preserving-the-reasons-for-lasting-choices)

Local adoption is limited to these practices and is subject to developer direction, higher-priority instructions, and actual permissions. Consumer-specific loading and protected-file rules have no automatic application here.

Development instructions take effect through an actual supported instruction or task mechanism. Reading the staged consumer contract for reference or supplying it to an evaluation session does not activate it for repository development. Documentation alone neither activates nor deactivates instructions.

Authorized redesign can reconsider selected mechanisms. Loaded instructions still apply. A necessary engineering-process change must be explicitly authorized and technically effective.
