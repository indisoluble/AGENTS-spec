# Making engineering changes

Engineering changes may affect knowledge and deliverables across several stages. This guide explains how to identify where a change belongs, assess and address its consequences, and investigate engineering findings.

## Identify the affected knowledge

Determine what needs to change, distinguishing the knowledge itself from the artifacts in which it is represented or realized.

Identify its canonical owner according to the engineering responsibilities established in the architecture and the knowledge ownership principle. [`docs/architecture.md` § Stage interfaces](architecture.md#stage-interfaces) · [`docs/methodology.md` § Canonical knowledge ownership](methodology.md#canonical-knowledge-ownership)

Where the change concerns an established decision or specification, consider its applicable version, status, scope and qualifications. [`docs/methodology.md` § Recording and respecting decisions](methodology.md#recording-and-respecting-decisions)

## Assess and address the consequences of a change

Follow engineering relationships back to origins and rationale and forward to affected knowledge and deliverables. Consider known direct dependents whose assumptions are implicit or unlinked; an absent correspondence does not imply an absent dependency.

Assess whether each dependent remains valid, including relevant conditions, exceptions and evidence qualifications. Distinguish changes to meaning or behavior from changes to representation or location. A dependency does not necessarily imply a required modification.

Update affected knowledge and deliverables, preserving behavior, meaning, interfaces and guarantees outside the intended scope of the change. Continue examining dependents wherever a change has further consequences.

Distinguish requirement acceptance, mechanism selection, implementation authorization and release permission. Identifying a necessary change does not establish authorization to perform it.

Identify and exercise the applicable verification according to the engineering methodology. Record consequential inconsistencies and verification gaps that remain unresolved. [`docs/methodology.md` § Test-first iteration](methodology.md#test-first-iteration) · [`docs/methodology.md` § Adequate validation](methodology.md#adequate-validation)

## Investigate and address findings

Examine the available evidence to establish what the finding demonstrates and what remains uncertain.

Distinguish where the problem manifests from where its cause originates. Use the engineering architecture to identify the canonical owner of the affected knowledge or deliverable.

A finding may reveal a defect, an inconsistency, an unresolved question or insufficient evidence. It does not necessarily require a change.

When a necessary change has been identified, assess and address its consequences as described above.
