# AGENTS-spec

A coding request can specify what to change while leaving decisions about how to work unstated. The agent still needs guidance on when it can proceed on its own and when to ask the person requesting the work for direction.

AGENTS-spec is the engineering project that develops and evaluates a reusable `AGENTS.md`, a set of standing instructions for coding agents. Companion files help tools load the instructions and guide people through adopting and using them in their own repositories.

Suppose, as an illustration, an agent pauses to ask a question when the requester expected it to keep working. A contributor would first want to understand why the requester expected the agent to continue and when the requester would want a question instead. If the project agreed on a requirement for those situations, contributors could decide what actions or messages would show that the requirement was met. They could then draft instructions intended to produce that behavior and try them in a task to see what the agent actually did.

## Development pipeline

The project defines what the agent is expected to do separately from how the instructions are designed to bring that about. Acceptance defines how to check whether the behavior meets the requirement, regardless of the approach chosen. Design selects an approach, called a mechanism. Conformance defines additional checks specific to that mechanism.

The stage numbers show how the work builds from exploring needs to evaluating instructions. The arrows show what feeds into a stage. Activities can overlap or repeat as decisions and evidence change. The Automation group covers developing checks and instructions and evaluating the resulting behavior. The shared engine sits outside the numbered stages and provides reusable tools for running evaluations and capturing evidence.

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

The evaluation suite includes a smoke check for the infrastructure and behavioral cases based on the staged instructions. Most behavioral cases require human judgment. Acceptance has yet to define independent checks from the accepted requirements. Conformance owns the existing behavioral cases provisionally, pending review of their basis in Design and what coverage they add. [`02.1-acceptance/deliverables/coverage.md`](02.1-acceptance/deliverables/coverage.md) · [`03.1-conformance/deliverables/coverage.md`](03.1-conformance/deliverables/coverage.md) · [`05-evaluation/README.md` § Case specifications](05-evaluation/README.md#case-specifications)

## Where to start

- To **understand the engineering system**, continue with the shared documentation. [`docs/README.md`](docs/README.md)
- To **adopt and use the instructions** in your own repository, start with the consumer guide. [`04-candidate/deliverables/pre_README.md`](04-candidate/deliverables/pre_README.md)

### Find a specific engineering topic

| What are you looking for? | Where to start |
| --- | --- |
| Find the need, the accepted rule or the design choice | [`01-discovery/README.md`](01-discovery/README.md) · [`02.0-formulation/README.md`](02.0-formulation/README.md) · [`03.0-design/README.md`](03.0-design/README.md) |
| See what the checks cover and how results are assessed | [`02.1-acceptance/deliverables/coverage.md`](02.1-acceptance/deliverables/coverage.md) · [`03.1-conformance/deliverables/coverage.md`](03.1-conformance/deliverables/coverage.md) · [`05-evaluation/README.md`](05-evaluation/README.md) |
| Trace an instruction to a decision | [`04-candidate/deliverables/pre_AGENTS.md`](04-candidate/deliverables/pre_AGENTS.md) · [`docs/contract-traces.md` § Contract clause index](docs/contract-traces.md#contract-clause-index) |
| Look up where staged files are installed | [`04-candidate/docs/delivery.md` § Staged and installed files](04-candidate/docs/delivery.md#staged-and-installed-files) |
| Maintain the Candidate artifacts | [`04-candidate/README.md`](04-candidate/README.md) |
| Look up stage interfaces or how checks guide iteration | [`docs/architecture.md` § Stage interfaces](docs/architecture.md#stage-interfaces) · [`docs/pipeline.md` § Test-first iteration](docs/pipeline.md#test-first-iteration) |
