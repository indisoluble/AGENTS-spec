# Making engineering changes

Engineering changes may affect knowledge and deliverables across several stages. This guide explains how to identify where a change belongs, assess and address its consequences, and investigate engineering findings.

## Identify the affected knowledge

Determine what needs to change. Distinguish the knowledge itself—what is required, decided or specified—from the artifacts in which it is represented or realized, such as documents, code, tests and fixtures.

Identify the knowledge's canonical owner: the scope responsible for maintaining it, according to the engineering responsibilities established in the architecture and the knowledge ownership principle. [`docs/architecture.md` § Stage interfaces](architecture.md#stage-interfaces) · [`docs/methodology.md` § Canonical knowledge ownership](methodology.md#canonical-knowledge-ownership)

Where the change concerns an established decision or specification, consider its applicable version, status, scope and qualifications. [`docs/methodology.md` § Recording and respecting decisions](methodology.md#recording-and-respecting-decisions)

## Assess and address the consequences of a change

A change can affect its *dependents*: knowledge and deliverables that rely on what is changing, such as evaluation definitions derived from a requirement or contract text realizing a mechanism. Follow engineering relationships back to the origins and rationale of the changing knowledge, and forward to its dependents. Not every dependency is recorded as a link or trace, so also consider known direct dependents whose assumptions are implicit or unlinked; an absent correspondence does not imply an absent dependency.

Assess whether each dependent remains valid, including relevant conditions, exceptions and evidence qualifications. A dependency does not necessarily imply a required modification. Distinguish changes to meaning or behavior from changes to representation or location. For example, renaming a heading changes representation: links and labels that cite the heading need updating, but what the section specifies does not change. Changing an accepted requirement changes meaning: the expectations derived from it, the parts of the solution that address it and the contract that realizes them may all need reassessment.

Update affected knowledge and deliverables, preserving behavior, meaning, interfaces and guarantees outside the intended scope of the change. Continue examining dependents wherever a change has further consequences.

Identifying a necessary change does not establish authorization to perform it. Requirement acceptance, mechanism selection, implementation authorization and release permission are distinct decisions. For example, an engineering finding may show that a requirement should change, but the change still needs acceptance by the requester or an authorized delegate.

Identify and exercise the applicable verification according to the engineering methodology. Record consequential inconsistencies and verification gaps that remain unresolved. [`docs/methodology.md` § Test-first iteration](methodology.md#test-first-iteration) · [`docs/methodology.md` § Adequate validation](methodology.md#adequate-validation)

## Investigate and address findings

Examine the available evidence to establish what the finding demonstrates and what remains uncertain.

Distinguish where the problem manifests from where its cause originates. For example, a failing evaluation appears in Evaluation's results, but its cause may lie in the contract, the selected mechanism, the requirement or the evaluation definition itself. Use the engineering architecture to identify the canonical owner of the affected knowledge or deliverable.

A finding may reveal a defect, an inconsistency, an unresolved question or insufficient evidence. It does not necessarily require a change.

When a necessary change has been identified, assess and address its consequences as described above.
