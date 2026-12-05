# Operating contract traceability

Traceability establishes the relationships between the operating contract and the engineering knowledge that justifies its contents.

AGENTS-spec maintains these relationships to understand why an instruction exists and identify which specifications and contract passages may be affected by a change.

## Product traceability

The development pipeline ([`README.md` § Development pipeline](../README.md#development-pipeline)) establishes the engineering stages and their responsibilities. The following diagram shows the traceability relationships between the knowledge produced by those stages and its realization in the operating contract.

```mermaid
flowchart TB
    D["<b>01 Discovery</b><br/>Objectives, rationale and proposals"]
    F["<b>02.0 Formulation</b><br/>Accepted requirements and constraints"]
    M["<b>03.0 Design</b><br/>Selected mechanisms and specifications"]
    K["<b>04 Candidate</b><br/>Operating contract"]

    D <-->|Derivation| F
    F <-->|Requirements addressed| M
    M <-->|Realization| K
    F <-->|Direct requirements and constraints| K
```

Traceability can be followed in either direction. Several requirements may justify a mechanism, and several mechanisms may address a requirement. Requirements and constraints may also apply directly to the contract without requiring an intermediary mechanism.

Each relationship retains the scope, conditions and qualifications of its sources. Missing traceability must remain explicit and does not invalidate an established engineering decision.

A trace establishes a correspondence, not evidence that a requirement has been satisfied or an objective achieved.
