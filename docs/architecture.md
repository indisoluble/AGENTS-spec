# AGENTS-spec engineering architecture

AGENTS-spec develops and evaluates `AGENTS.md`, a reusable, self-contained operating contract for coding agents. Its architecture supports the iteration described in [`docs/methodology.md`](methodology.md) by separating what the product must achieve, how it achieves it and what the evidence shows. That separation lets an evaluation challenge a solution even as the solution evolves.

Seven stages maintain the knowledge and deliverables for this work. Shared documentation supplies their common engineering foundations. A shared engine provides reusable evaluation infrastructure independently of the stages.

## Stage interfaces

The seven stages are peers. Their numbering shows conceptual progression, with decimal pairs grouping Formulation with Acceptance and Design with Conformance. Work can overlap, repeat and reopen earlier questions. The division of responsibilities requires no separate teams, approval gates or whole-stage handoffs.

The stage producing an output establishes its meaning, intended uses, qualifications and limitations. Each consuming stage determines whether the output suffices for its work and explains how to use it. For instance, Acceptance establishes what its definitions can evaluate. Conformance uses that coverage to identify what else needs checking against the selected solution.

The table lists principal inputs. The [direction of stage references](#direction-of-stage-references) allows each stage to draw on shared foundations and any applicable earlier stage.

| Stage and entry point | Principal inputs | What the stage owns |
| --- | --- | --- |
| **01 Discovery** · [`01-discovery/README.md`](../01-discovery/README.md) | Requester needs, feedback, observations and established knowledge | Objectives, priorities and rationale, proposed rules and exploratory examples, open questions and requester conclusions |
| **02.0 Formulation** · [`02.0-formulation/README.md`](../02.0-formulation/README.md) | Discovery records and the requester's product acceptance decisions | The accepted product specification, including requirements, applicable constraints and examples within the scope of acceptance |
| **02.1 Acceptance** · [`02.1-acceptance/README.md`](../02.1-acceptance/README.md) | The accepted product specification and reusable engine facilities where needed | Requirements-derived evaluation definitions independent of the solution, their coverage and gaps |
| **03.0 Design** · [`03.0-design/README.md`](../03.0-design/README.md) | The accepted product specification and authorized design decisions | The complete specification of the selected solution, including mechanisms where needed, decisions and rationale |
| **03.1 Conformance** · [`03.1-conformance/README.md`](../03.1-conformance/README.md) | The selected Design, applicable requirements and constraints, Acceptance coverage and reusable engine facilities where needed | Complementary Design-derived evaluation definitions, their coverage, gaps and justified omissions |
| **04 Candidate** · [`04-candidate/README.md`](../04-candidate/README.md) | The selected solution specification, applicable requirements and constraints, and Acceptance and Conformance criteria | The staged consumer files, delivery mapping, maintenance procedures, known realization defects and remediation status |
| **05 Evaluation** · [`05-evaluation/README.md`](../05-evaluation/README.md) | Applicable definitions and criteria, an identified Candidate, the engine for execution and run evidence for assessment | Integrated evaluator requirements and suite, run evidence and provenance, assessments, reported outcomes, findings and engineering conclusions |

The numbered-stage entry points are defined by the shared structure convention. [`docs/conventions.md` § Numbered-stage structure](conventions.md#numbered-stage-structure)

## Design and realization

Formulation specifies what the product must achieve. Design owns the complete specification of how the selected solution addresses applicable accepted requirements and constraints. It develops that specification incrementally, without requiring a complete design up front, a frozen handoff or a single comprehensive document. Individual requirements need no separate Design entry, disposition record or architecture decision record as a matter of course.

Design specifies mechanisms where needed. Where a requirement or constraint suffices for direct realization, Design can rely on it by reference. Keep it canonical in Formulation without copying it or inventing a mechanism to represent that choice. Apply constraints within their scope. A constraint on design choices, for example, need not become an instruction for consumers.

A requirement's precision and the complexity of its realization are independent. Even a precise requirement can need a complex mechanism. Resolve ambiguity about required behavior with the responsible upstream owner before relying on an interpretation in Design or Candidate.

Candidate realizes the selected solution in operational instructions and supporting files, guided by the applicable Acceptance and Conformance criteria. Design is its principal interface for realization. Candidate can consult Formulation directly and has discretion over realization and implementation details within established decisions and authorization. If the solution leaves a requirement unaddressed, deciding how to address it belongs to Design.

A Candidate property can correspond directly to a requirement and be evaluated against it. That correspondence alone proves neither satisfaction nor complete realization. Likewise, Design's responsibility for the whole solution does not establish that existing artifacts already address every requirement. The existing Design remains established despite incomplete independent traceability to requirements. Keep qualified and missing relationships explicit.

## Evaluation definitions

Acceptance and Conformance own the evaluation definitions they derive, including any scenarios, fixtures, assertions, qualitative criteria and executable checks. A definition connects an expectation to its basis and explains what to observe under which conditions, how to assess the observations and what the assessment can establish.

Where needed, a scenario describes the situation to exercise and fixtures supply inputs or establish the initial state. The criteria for judging the observations are set independently of the results of a particular run.

An expectation's source and purpose determine its owner, regardless of granularity. Acceptance may inspect an exact artifact property and Conformance may assess broad behavior.

| Responsibility | Acceptance (02.1) | Conformance (03.1) |
| --- | --- | --- |
| **Source** | The accepted product specification, independently of selected mechanisms and Candidate wording | The selected Design and applicable requirements and constraints |
| **Purpose** | Determine whether a requirement or constraint is satisfied | Determine whether the contract realizes the selected Design correctly |
| **Coverage** | Pursue coverage of every accepted requirement and applicable constraint as far as reasonably and technically feasible, regardless of checks elsewhere | Complement actual Acceptance coverage wherever it is insufficient for the selected Design |

Acceptance derives its criteria from the behavior and properties specified by the requirements, applicable constraints and examples. Design cannot redefine accepted requirements or weaken requirements-derived expectations to accommodate a solution.

These responsibilities describe the intended system. Existing definitions may fall short of the required coverage, so each owner records what its definitions can assess and where coverage is partial or missing. Each consuming stage judges whether that coverage suffices for its work. Conformance alone determines whether actual Acceptance coverage makes an additional mechanism-specific check unnecessary. It must justify each omission against the property in question. A passing run alone cannot establish that coverage.

Evaluation integrates the definitions, selects cases and their order, binds them to an identified Candidate and runs them using the shared engine. It retains evidence and provenance and records automated and qualitative assessments against the criteria. It reports the aggregate outcome and any pending human review, consolidates findings and draws engineering conclusions within the limits of the evidence.

### Shared evaluation engine

The engine prepares workspaces, executes agents or processes, captures observations and preserves evidence. It provides reusable functional-check and reporting interfaces and owns verification of this infrastructure. Callers determine what to evaluate and how to interpret the results. [`engine/README.md`](../engine/README.md)

Capture and assessment remain distinct even within one run. An observation can be available while human review is pending or a conclusion remains unsupported. Execution infrastructure cannot decide accepted behavior, select product mechanisms or remove evidence limitations.

## Direction of stage references

A numbered stage may depend only on its own knowledge, earlier stages and shared foundations. Its work must remain maintainable without later stages. For example, Acceptance can establish an expectation before Design selects a solution, and Design can specify that solution independently of Candidate's wording.

Apply this rule to Markdown links and displayed paths, executable imports, fixture and resource lookups, subprocess commands and working directories, and test helpers. It also applies indirectly. A shared page, helper or launcher cannot make a later stage a prerequisite.

For each consuming stage, the applicable shared guidance must be understandable and usable without consulting artifacts from later stages. Links from shared documentation to stage entry points or outputs can provide navigation. The engine, its documentation and its tests must work with all numbered stages absent.

Feedback can travel upstream. If Evaluation exposes an ambiguity in a requirement, preserve the relevant conditions, observations and evidence limits with the upstream knowledge so Formulation can address it independently of Evaluation's artifacts.

**Existing exceptions.** Conformance provisionally maintains legacy behavioral definitions derived from Candidate clauses. Their original criteria, provenance and interpretation limits remain in force. Some verdicts still depend on those clauses, and some rubrics rely on Evaluation's evidence layout and review procedures. The exceptions extend only to the documented dependencies. A citation that records provenance alone creates no operative dependency. [`03.1-conformance/deliverables/coverage.md` § Remaining dependency exceptions](../03.1-conformance/deliverables/coverage.md#remaining-dependency-exceptions)

## Independence between engineering and product

The operating contract prescribes engineering practices for coding agents. AGENTS-spec defines and maintains its own engineering practices independently. Both can use the same practice without a change in one implying a change in the other.

The contract under development is an engineering artifact. Reading, modifying or supplying it for evaluation does not by itself make the contract govern the work. Follow the instructions and permissions actually applicable to that work.

## Candidate stage and consumer package

Consumers must be able to use the delivered package independently of the engineering repository. The delivered `AGENTS.md` contains the complete operating contract. Engineering documentation adds no operating duties. Consumer artifacts must have no references or dependencies back into engineering documentation, including optional navigation.

The engineering stage [`04-candidate/`](../04-candidate/) keeps its README and supporting engineering documentation outside [`04-candidate/deliverables/`](../04-candidate/deliverables/). That directory contains exactly five consumer files. The contract supplies the instructions, two tool bridges load it or direct tools to it, and two guides explain adoption and use. [`docs/decisions.md` § Conventional Candidate stage with a five-file staging boundary](decisions.md#conventional-candidate-stage-with-a-five-file-staging-boundary)

Candidate maintains the package using upstream specifications and shared guidance. It maps the staged files to their installed locations and tracks known realization defects and remediation status. The package boundary applies even while defects remain open. [`04-candidate/docs/delivery.md` § Staged and installed files](../04-candidate/docs/delivery.md#staged-and-installed-files)

Evaluation uses the staged contract. [`04-candidate/deliverables/pre_AGENTS.md`](../04-candidate/deliverables/pre_AGENTS.md)
