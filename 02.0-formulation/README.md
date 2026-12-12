# 02.0 — Formulation

Formulation is the behavior-driven development (BDD) practice of expressing agreed behavior precisely, in a form that people can understand and that supports automation.

AGENTS-spec applies this practice to specifying the behavior its operating contract should promote, the required properties of the product and the constraints that apply. The purpose of Formulation is to establish a precise, verifiable specification of the intended product, independently of the solution selected to realize it.

The requester decides what to accept in the product specification. [`docs/methodology.md` § Formulation (02.0)](../docs/methodology.md#formulation-020)

## Formulating requirements

Discovery provides the basis for Formulation. Its objectives and rationale establish what the product is intended to achieve and why. Its proposed rules and examples, together with requester conclusions, inform the requirements through which those objectives are pursued. [`01-discovery/README.md`](../01-discovery/README.md)

Formulate requirements in the context of the objectives they are intended to serve, maintaining their relationships to the relevant Discovery knowledge. Consider existing requirements and applicable constraints.

Express the intended behavior and product properties precisely enough to distinguish satisfying outcomes from violations. Preserve the conditions, exceptions and normative strength of each provision, including obligations, permissions and qualified recommendations.

Use concrete examples and counterexamples to examine how requirements apply under different circumstances. Check that each requirement is consistent with existing requirements and constraints, and consider whether its satisfaction can be evaluated independently of the selected solution.

Where formulation exposes unresolved product intent, return to Discovery to clarify it. Confirm that the resulting specification faithfully expresses what the requester intends and obtain the requester's acceptance.

## Formulation outputs

Formulation maintains the accepted product specification, which records three kinds of knowledge within the scope of the requester's acceptance decisions.

- Requirements specifying the intended behavior and properties of the product.
- Applicable constraints, including their scope, strength and exceptions.
- Concrete examples specifying how requirements apply in particular circumstances.

Maintain the relationships to the Discovery knowledge and requester decisions from which the specification derives.

The specification provides the basis for Acceptance to establish how requirement satisfaction will be evaluated and for Design to specify how the product will satisfy its requirements and constraints. [`docs/architecture.md` § Stage interfaces](../docs/architecture.md#stage-interfaces)

Formulation is iterative. Feedback from subsequent engineering work may expose ambiguities, inconsistencies or reasons to reconsider established requirements.

## Documentation

The supporting documentation explains how to formulate requirements and examples, confirm the scope of product decisions and maintain the specification. [`02.0-formulation/docs/README.md`](docs/README.md)

Until the deliverables review, use the following records to find the existing knowledge.

| Deliverable | Content |
| --- | --- |
| [`02.0-formulation/deliverables/baseline.md`](deliverables/baseline.md) | Accepted product requirements and applicable constraints. |
| [`02.0-formulation/deliverables/example-coverage.md`](deliverables/example-coverage.md) | Relationships between existing Discovery proposals and accepted requirements, including historical example identifiers. |
