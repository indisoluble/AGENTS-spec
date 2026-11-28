# AGENTS-spec

AGENTS-spec develops a reusable `AGENTS.md` file that tells coding agents how to work with the people requesting changes.

Suppose an agent pauses to ask a question when the requester expected it to keep working. Before rewriting the instruction, a contributor can use the pipeline to compare what people wanted, what the instruction said, and what the agent actually did.

## Development pipeline

The numbered stages show the conceptual order of work. The arrows show what each owner uses. A requirement can survive a change of mechanism, so checking the required outcome and checking the selected mechanism answer different questions.

```mermaid
---
title: How AGENTS-spec develops AGENTS.md for coding agents
config:
  themeVariables:
    fontSize: 14px
  themeCSS: |
    .edgeLabel .label {
      transform-box: fill-box;
    }
    .edgeLabel .label[data-id$="-F-D"],
    .edgeLabel .label[data-id$="-M-F"],
    .edgeLabel .label[data-id$="-K-M"],
    .edgeLabel .label[data-id$="-E-K"] {
      translate: calc(50% + 8px) 0;
    }
    .edgeLabel .label[data-id$="-A-C"],
    .edgeLabel .label[data-id$="-M-C"] {
      font-size: 12.5px;
    }
    .edgeLabel .label[data-id$="-A-C"] {
      translate: calc(50% + 34px) 0;
    }
    .edgeLabel .label[data-id$="-M-C"] {
      translate: calc(-50% - 33px) 0;
    }
    .edgeLabel .label[data-id$="-E-X"] {
      translate: calc(-50% - 8px) 0;
    }
  flowchart:
    curve: stepBefore
    subGraphTitleMargin: { top: 0, bottom: 0 }
  block:
    padding: 24
---
block-beta
  columns 3
  block:Lead:3
    columns 3
    space:2 D["<b>01 Discovery</b><br/>Explore needs and questions"]
    space:2 F["<b>02.0 Formulation</b><br/>Record the requirements<br/>the requester accepts"]
  end
  block:Automation:3
    columns 3
    A["<b>02.1 Acceptance</b><br/>How will we tell if a<br/>requirement is met?"] Heading["Automation"] M["<b>03.0 Design</b><br/>Select and specify<br/>mechanisms"]
    space C["<b>03.1 Conformance</b><br/>What else must we check<br/>about the selected mechanism?"] K["<b>04 Candidate</b><br/>Stage AGENTS.md<br/>and companion files"]
    space:3
    space:2 E(["<b>05 Evaluation</b><br/>Run checks,<br/>assess evidence<br/>and draw conclusions"])
  end
  block:EngineLane:3
    columns 3
    space:2 X(["<b>Shared engine</b><br/>Reusable evaluation<br/>infrastructure"])
  end

  style Lead fill:transparent,stroke:transparent
  style Heading fill:transparent,stroke:transparent,font-weight:bold
  style Automation stroke:#8793a3
  style C rx:12px,ry:12px
  style EngineLane fill:transparent,stroke:transparent

  F -- "proposals" <--- D
  F -- "required outcomes" --> A
  M -- "requirements and constraints" <--- F
  M -- "mechanism prescriptions" --> C
  K -- "mechanisms to realize" <--- M
  A -- "coverage to consider" --> C
  A -- "requirements checks" --> E
  E -- "artifact under evaluation" <--- K
  C -- "mechanism checks" --> E
  E -- "execution and evidence capture" <--- X
```

**Current coverage.** One registered smoke case checks the infrastructure. Nine behavioral cases exercise existing Candidate clauses, and eight require human judgment. There are zero independently derived requirements-Acceptance cases. The nine cases have provisional Conformance ownership pending review of their basis in Design and their complementary coverage.

## Where to start

| What are you looking for? | Where to start |
| --- | --- |
| Find the need, the accepted rule or the design choice | [`01-discovery/README.md`](01-discovery/README.md) · [`02.0-formulation/README.md`](02.0-formulation/README.md) · [`03.0-design/README.md`](03.0-design/README.md) |
| See what the checks cover and how results are assessed | [`02.1-acceptance/deliverables/coverage.md`](02.1-acceptance/deliverables/coverage.md) · [`03.1-conformance/deliverables/coverage.md`](03.1-conformance/deliverables/coverage.md) · [`05-evaluation/README.md`](05-evaluation/README.md) |
| Trace an instruction to a decision | [`04-candidate/pre_AGENTS.md`](04-candidate/pre_AGENTS.md) · [`docs/contract-traces.md` § Contract clause index](docs/contract-traces.md#contract-clause-index) |
| Use the instructions and install the companion files | [`04-candidate/pre_README.md`](04-candidate/pre_README.md) · [`docs/architecture.md` § Staged sources and release-relative references](docs/architecture.md#staged-sources-and-release-relative-references) |
| Understand how the stages fit together or change the contract | [`docs/architecture.md` § Stage interfaces](docs/architecture.md#stage-interfaces) · [`docs/pipeline.md` § Test-first iteration](docs/pipeline.md#test-first-iteration) · [`docs/README.md`](docs/README.md) |
