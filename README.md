# AGENTS-spec

AGENTS-spec develops a reusable operating contract (`AGENTS.md`) that governs how coding agents work with the people requesting changes.

The project uses behavior-driven development (BDD) to establish the desired behavior, develop instructions that promote it, and evaluate whether those instructions are effective.

## Development pipeline

AGENTS-spec separates the engineering work into seven stages with distinct responsibilities:

| Stage | Fundamental responsibility |
| --- | --- |
| 01 Discovery | Establish objectives and explore desired behavior. |
| 02.0 Formulation | Derive and establish accepted requirements and constraints. |
| 02.1 Acceptance | Define how to evaluate whether accepted requirements and constraints are satisfied. |
| 03.0 Design | Determine how applicable accepted requirements and constraints are addressed by the selected solution. |
| 03.1 Conformance | Define complementary evaluations of the selected Design. |
| 04 Candidate | Realize the solution specified by Design. |
| 05 Evaluation | Execute integrated evaluations, assess evidence and draw conclusions. |

These are introductory descriptions, not exhaustive stage definitions. Requirements are accepted by the requester or an authorized delegate; the Acceptance stage defines how to evaluate them.

The diagram shows principal relationships between the stages, not every permissible dependency or reference.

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
  D["<b>01 Discovery</b>"]
  F["<b>02.0 Formulation</b>"]

  subgraph Automation
    A["<b>02.1 Acceptance</b>"]
    M["<b>03.0 Design</b>"]
    C["<b>03.1 Conformance</b>"]
    K["<b>04 Candidate</b>"]
    E(["<b>05 Evaluation</b>"])
  end

  X(["<b>Shared engine</b>"])

  D -->|proposals| F
  F -->|accepted requirements and constraints| A
  F -->|accepted requirements and constraints| M
  M -->|selected solution specification| K
  M -->|selected Design| C
  A -->|coverage to consider| C
  A -->|requirements-derived criteria| E
  C -->|Design-derived criteria| E
  K -->|Candidate under evaluation| E
  E ~~~ X
  X -->|execution and evidence capture| E
```

The numbering expresses a conceptual progression, not a required sequence of handoffs: engineering work can overlap, repeat and reopen. Stages have distinct knowledge owners but can depend on applicable earlier stages and shared foundations. Candidate can consult requirements directly, and evaluations can inspect the Candidate against them.

Discovery, Formulation and Automation correspond to the three practices of behavior-driven development. AGENTS-spec divides Automation among five stages, separating requirements-derived evaluation expectations, the solution's design and realization, complementary Design-derived expectations, and integrated evaluation. The shared engine provides reusable evaluation infrastructure independently of the stages.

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
| Look up stage interfaces or how checks guide iteration | [`docs/architecture.md` § Stage interfaces](docs/architecture.md#stage-interfaces) · [`docs/methodology.md` § Test-first iteration](docs/methodology.md#test-first-iteration) |
