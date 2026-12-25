# AGENTS-spec

`AGENTS.md` is a reusable operating contract that governs how coding agents work with the people requesting changes. AGENTS-spec is the engineering repository for developing, evaluating and maintaining that contract and its supporting files.

The project uses behavior-driven development (BDD) to establish the desired behavior, develop instructions that promote it, and evaluate whether those instructions are effective.

## Development pipeline

In [reference BDD](https://cucumber.io/docs/bdd/), people build shared understanding through three iterative practices. *Discovery* explores desired behavior through concrete examples. *Formulation* documents agreed examples precisely enough to automate and checks that they express the intended behavior. *Automation* connects them to the system as tests that guide implementation and provide feedback.

AGENTS-spec divides this work among seven stages. Discovery and Formulation each have a stage of their own. The other five share Automation.

| Stage | Fundamental question or task |
| --- | --- |
| 01 Discovery | What do we want to achieve, and what agent behavior would help? |
| 02.0 Formulation | What must the product do, and which constraints apply? |
| 02.1 Acceptance | How will we check whether the requirements and applicable constraints are met? |
| 03.0 Design | How will we satisfy the requirements within the applicable constraints? |
| 03.1 Conformance | What else must we check to ensure that the contract realizes the design correctly? |
| 04 Candidate | Produce the contract and its supporting files according to the design. |
| 05 Evaluation | Run the checks, assess the evidence and draw conclusions. |

The requester alone decides what to accept in the product specification. Formulation records the requirements, constraints and examples each decision covers. An example within that scope specifies how a requirement applies in particular circumstances.

A requirement can stay the same even when the solution changes. Acceptance uses the specification to establish how to check whether a requirement is met, independently of the solution. Design determines how to meet the requirement, either directly as stated or through a mechanism such as a procedure the agent follows.

For example, a procedure might specify which step comes first when the requirement leaves the order open. Conformance defines checks for such additional properties wherever Acceptance coverage is insufficient. Candidate realizes the selected design in five staged consumer files. Evaluation runs both sets of checks and assesses the evidence, using a shared engine for execution and evidence capture. The engine is independent of all seven stages.

Each arrow points from the source of an input to the stage that uses it. To see which numbered stages your work can rely on, follow the arrows upstream. These paths alone determine the permitted dependencies between stages. Numbering shows conceptual progression. Work can overlap, repeat and reopen earlier questions without waiting for whole stages to finish. Shared Architecture explains how to use the graph and shared foundations. [`docs/architecture.md` § Direction of stage references](docs/architecture.md#direction-of-stage-references)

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
  F -->|accepted product specification| A
  F -->|accepted product specification| M
  M -->|complete selected solution specification| K
  M -->|complete selected solution specification| C
  A -->|applicable definitions and actual coverage| C
  A -->|requirements-derived evaluation definitions| E
  C -->|Design-derived evaluation definitions| E
  K -->|Candidate under evaluation| E
  %% Layout only
  E ~~~ X
  X -->|execution and evidence capture| E
```

## Documentation

### Understanding the project

The shared engineering documentation builds on this introductory model. It explains the methodology, architecture and engineering practices used to develop and maintain AGENTS-spec, including the exact responsibilities of each stage. [`docs/README.md`](docs/README.md)

### Adopting AGENTS.md

Once the product is stable, valid and complete, the plan is to make all five files available from a separate distribution repository. That repository has yet to be chosen.

You can examine the staged guides here. They explain how to install the root `AGENTS.md` and any applicable tool bridges, then use the contract in your project. Adoption requires neither installing the guides nor replacing your project's `README.md`. [`04-candidate/deliverables/pre_README.md`](04-candidate/deliverables/pre_README.md) · [`04-candidate/deliverables/pre_README-powerusers.md`](04-candidate/deliverables/pre_README-powerusers.md)

### Engineering reference

For contributors already familiar with the project, the following table provides direct access to specific engineering topics.

| What are you looking for? | Where to start |
| --- | --- |
| Find the need, the accepted rule or the design choice | [`01-discovery/README.md`](01-discovery/README.md) · [`02.0-formulation/README.md`](02.0-formulation/README.md) · [`03.0-design/README.md`](03.0-design/README.md) |
| See what the checks cover and how results are assessed | [`02.1-acceptance/deliverables/coverage.md`](02.1-acceptance/deliverables/coverage.md) · [`03.1-conformance/deliverables/coverage.md`](03.1-conformance/deliverables/coverage.md) · [`05-evaluation/README.md`](05-evaluation/README.md) |
| Trace an instruction to a decision | [`04-candidate/deliverables/pre_AGENTS.md`](04-candidate/deliverables/pre_AGENTS.md) · [`docs/contract-traces.md` § Contract clause index](docs/contract-traces.md#contract-clause-index) |
| Locate the five staged files and check which ones adopters install | [`04-candidate/docs/delivery.md` § Staged files and their roles in adoption](04-candidate/docs/delivery.md#staged-files-and-their-roles-in-adoption) |
| Maintain the Candidate artifacts | [`04-candidate/README.md`](04-candidate/README.md) |
| Look up stage interfaces or how checks guide iteration | [`docs/architecture.md` § Stage interfaces](docs/architecture.md#stage-interfaces) · [`docs/methodology.md` § Test-first iteration](docs/methodology.md#test-first-iteration) |
| Change established knowledge or investigate a finding | [`docs/methodology.md` § Changing established engineering knowledge](docs/methodology.md#changing-established-engineering-knowledge) · [`docs/methodology.md` § Investigating and addressing findings](docs/methodology.md#investigating-and-addressing-findings) |
