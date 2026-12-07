# AGENTS-spec

AGENTS-spec develops a reusable operating contract (`AGENTS.md`) that governs how coding agents work with the people requesting changes.

The project uses behavior-driven development (BDD) to establish the desired behavior, develop instructions that promote it, and evaluate whether those instructions are effective.

## Development pipeline

In [reference BDD](https://cucumber.io/docs/bdd/), people build shared understanding through three iterative practices. *Discovery* explores desired behavior through concrete examples. *Formulation* documents agreed examples precisely enough to automate and checks that they express the intended behavior. *Automation* connects them to the system as tests and develops the implementation they describe, using the tests for feedback.

AGENTS-spec applies these practices to developing an operating contract, recording accepted requirements and distinguishing exploratory examples from those expressly accepted as defining correct behavior. The requester is currently its sole human contributor and decision-maker; discussion and AI assistance can support exploration without introducing additional decision-making roles. Seven stages maintain the knowledge needed for the work, each with its own responsibility:

| Stage | Fundamental question or task |
| --- | --- |
| 01 Discovery | What do we want to achieve, and what agent behavior would help? |
| 02.0 Formulation | What must the product do, and which constraints apply? |
| 02.1 Acceptance | How will we check whether the requirements are met? |
| 03.0 Design | How will we satisfy the requirements? |
| 03.1 Conformance | What else must we check to ensure that the contract realizes the design correctly? |
| 04 Candidate | Produce the contract and its supporting files according to the design. |
| 05 Evaluation | Run the checks, assess the evidence and draw conclusions. |

The requester accepts the requirements, and Formulation records them. Despite its name, the Acceptance stage does not accept requirements: it defines how to check whether they are met. In this overview, *requirements* also covers the constraints that apply.

Design defines the solution, and Candidate realizes it in the files delivered to consumers. Defining the solution does not mean adding something new for every requirement: some requirements can be realized directly as stated, while others need a mechanism, such as a procedure the agent follows.

Acceptance and Conformance both define checks, but answer different questions. A requirement can stay the same even when we change how to meet it. Acceptance asks whether the requirements are satisfied, independently of the chosen solution. Conformance asks whether that solution is correctly realized, adding checks where Acceptance coverage is insufficient.

The diagram shows how the stages principally relate. Each arrow shows what its source provides to the stage it points to. The *Automation* group contains the five stages among which AGENTS-spec divides BDD's Automation practice; Discovery and Formulation each have a single stage. The shared engine is not a stage: it provides reusable infrastructure for executing evaluations and capturing evidence, and it does not depend on any of the stages.

The numbering and arrows show conceptual progression and principal relationships, not a required order of handoffs or every dependency. Work can overlap, repeat and reopen earlier work, and a stage can also draw on any applicable earlier stage and shared foundation. For example, Candidate can consult requirements directly, and evaluations can inspect the Candidate against them.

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

## Documentation

### Understanding the project

The shared engineering documentation builds on this introductory model. It explains the methodology, architecture and engineering practices used to develop and maintain AGENTS-spec, including the exact responsibilities of each stage. [`docs/README.md`](docs/README.md)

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
| Change established knowledge or investigate a finding | [`docs/methodology.md` § Changing established engineering knowledge](docs/methodology.md#changing-established-engineering-knowledge) · [`docs/methodology.md` § Investigating and addressing findings](docs/methodology.md#investigating-and-addressing-findings) |
