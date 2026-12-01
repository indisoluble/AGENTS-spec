# AGENTS-spec

AGENTS-spec develops a reusable operating contract (`AGENTS.md`) that governs how coding agents work with the people requesting changes.

The project uses behavior-driven development (BDD) to establish the desired behavior, develop instructions that promote it, and evaluate whether those instructions are effective.

## Development pipeline

The following diagram shows how AGENTS-spec organizes this engineering work.

```mermaid
---
title: How AGENTS-spec develops AGENTS.md for coding agents
config:
  layout: elk
  elk:
    nodePlacementAlignment: LEFTDOWN
    mergeEdges: true
  flowchart:
    curve: rounded
---
flowchart TB
  D["<b>01 Discovery</b><br/>Explore needs and questions"]
  F["<b>02.0 Formulation</b><br/>Record the requirements<br/>the requester accepts"]

  subgraph Automation
    M["<b>03.0 Design</b><br/>Select and specify<br/>mechanisms"]
    C["<b>03.1 Conformance</b><br/>What else must we check<br/>about the selected mechanism?"]
    A["<b>02.1 Acceptance</b><br/>How will we tell if a<br/>requirement is met?"]
    K["<b>04 Candidate</b><br/>Stage AGENTS.md<br/>and companion files"]
    E(["<b>05 Evaluation</b><br/>Run checks,<br/>assess evidence<br/>and draw conclusions"])
  end

  X(["<b>Shared engine</b><br/>Reusable evaluation<br/>infrastructure"])

  D -->|proposals| F
  F -->|requirements and constraints| M
  F -->|required outcomes| A
  M -->|mechanisms to realize| K
  M -->|mechanism prescriptions| C
  A -->|coverage to consider| C
  A -->|requirements checks| E
  K -->|artifact under evaluation| E
  C -->|mechanism checks| E
  E ~~~ X
  X -->|execution and evidence capture| E
```

The seven numbered stages represent the conceptual progression of engineering work. The arrows represent dependencies between their respective outputs and activities. The work can overlap or repeat.

Discovery, Formulation and Automation correspond to the three practices of behavior-driven development. AGENTS-spec divides Automation into five independent stages, separating the definition of checks, the design and realization of the contract, and its evaluation.

Acceptance defines checks to determine whether the required behavior is achieved, independently of the chosen mechanism. Conformance defines complementary checks specific to the mechanism selected in Design. Evaluation runs the integrated suite and assesses the evidence.

The shared engine provides reusable evaluation infrastructure independently of the seven stages.

## Documentation

### Understanding the project

The shared engineering documentation explains the architecture, methodology and engineering practices used to develop and maintain AGENTS-spec. [`docs/README.md`](docs/README.md)

### Using AGENTS-spec

The consumer documentation explains how to adopt and use AGENTS-spec in your own repository. [`04-candidate/deliverables/pre_README.md`](04-candidate/deliverables/pre_README.md)

### Engineering reference

For contributors already familiar with the project, the following table provides direct access to specific engineering topics.

| What are you looking for? | Where to start |
| --- | --- |
| Find the need, the accepted rule or the design choice | [`01-discovery/README.md`](01-discovery/README.md) · [`02.0-formulation/README.md`](02.0-formulation/README.md) · [`03.0-design/README.md`](03.0-design/README.md) |
| See what the checks cover and how results are assessed | [`02.1-acceptance/deliverables/coverage.md`](02.1-acceptance/deliverables/coverage.md) · [`03.1-conformance/deliverables/coverage.md`](03.1-conformance/deliverables/coverage.md) · [`05-evaluation/README.md`](05-evaluation/README.md) |
| Trace an instruction to a decision | [`04-candidate/deliverables/pre_AGENTS.md`](04-candidate/deliverables/pre_AGENTS.md) · [`docs/contract-traces.md` § Contract clause index](docs/contract-traces.md#contract-clause-index) |
| Look up where staged files are installed | [`04-candidate/docs/delivery.md` § Staged and installed files](04-candidate/docs/delivery.md#staged-and-installed-files) |
| Maintain the Candidate artifacts | [`04-candidate/README.md`](04-candidate/README.md) |
| Look up stage interfaces or how checks guide iteration | [`docs/architecture.md` § Stage interfaces](docs/architecture.md#stage-interfaces) · [`docs/pipeline.md` § Test-first iteration](docs/pipeline.md#test-first-iteration) |
