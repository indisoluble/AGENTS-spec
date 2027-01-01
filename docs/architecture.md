# AGENTS-spec engineering architecture

AGENTS-spec develops and evaluates `AGENTS.md`, a reusable, self-contained operating contract for coding agents. Its architecture supports the iteration described in [`docs/methodology.md`](methodology.md) by separating what the product must achieve, how it achieves it and what the evidence shows. That separation lets an evaluation challenge a solution even as the solution evolves.

Seven stages maintain the knowledge and deliverables for this work. Shared documentation supplies their common engineering foundations. A shared engine provides reusable evaluation infrastructure independently of the stages.

## Stage interfaces

The seven stages are peers. Their numbering shows conceptual progression, with decimal pairs grouping Formulation with Acceptance and Design with Conformance. Work can overlap, repeat and reopen earlier questions. The division of responsibilities requires no separate teams, approval gates or whole-stage handoffs.

The stage producing an output establishes its meaning, intended uses, qualifications and limitations. Each consuming stage determines whether the output suffices for its work and explains how to use it. For instance, Acceptance establishes what its definitions can evaluate. Conformance uses that coverage to identify what else needs checking against the selected solution.

The table describes each stage's responsibilities and principal inputs. The [direction of stage references](#direction-of-stage-references) explains which other sources a stage may use.

| Stage and entry point | Principal inputs | What the stage owns |
| --- | --- | --- |
| **01 Discovery** · [`01-discovery/README.md`](../01-discovery/README.md) | Requester needs, feedback, observations and established knowledge | Objectives, priorities and rationale, proposed rules and exploratory examples, open questions and requester conclusions |
| **02.0 Formulation** · [`02.0-formulation/README.md`](../02.0-formulation/README.md) | Discovery records and the requester's product acceptance decisions | The accepted product specification, including requirements, applicable constraints and examples within the scope of acceptance |
| **02.1 Acceptance** · [`02.1-acceptance/README.md`](../02.1-acceptance/README.md) | The accepted product specification and reusable engine facilities where needed | Requirements-derived evaluation definitions independent of the solution, their coverage and gaps |
| **03.0 Design** · [`03.0-design/README.md`](../03.0-design/README.md) | The accepted product specification and authorized design decisions | The complete specification of the selected solution, including mechanisms where needed, decisions and rationale |
| **03.1 Conformance** · [`03.1-conformance/README.md`](../03.1-conformance/README.md) | The selected Design, applicable requirements and constraints, applicable Acceptance definitions and their actual coverage, and reusable engine facilities where needed | Complementary Design-derived evaluation definitions, their coverage, gaps and justified omissions |
| **04 Candidate** · [`04-candidate/README.md`](../04-candidate/README.md) | The complete selected solution specification and applicable requirements and constraints | The five staged consumer files, their delivery mapping and verification guidance, maintenance procedures, known realization defects and remediation status |
| **05 Evaluation** · [`05-evaluation/README.md`](../05-evaluation/README.md) | Applicable definitions and criteria, an identified Candidate, the engine for execution and run evidence for assessment | Integrated evaluator requirements and suite, run evidence and provenance, assessments, reported outcomes, findings and engineering conclusions |

The numbered-stage entry points are defined by the shared structure convention. [`docs/conventions.md` § Numbered-stage structure](conventions.md#numbered-stage-structure)

## Design and realization

Formulation specifies what the product must achieve. Design owns the complete specification of how the selected solution addresses applicable accepted requirements and constraints. It develops that specification incrementally, without requiring a complete design up front, a frozen handoff or a single comprehensive document. Individual requirements need no separate Design entry, disposition record or architecture decision record as a matter of course.

Design specifies mechanisms where needed. Where a requirement or constraint suffices for direct realization, Design can rely on it by reference. Keep it canonical in Formulation without copying it or inventing a mechanism to represent that choice. Apply constraints within their scope. A constraint on design choices, for example, need not become an instruction for consumers.

A requirement's precision and the complexity of its realization are independent. Even a precise requirement can need a complex mechanism. Resolve ambiguity about required behavior with the responsible upstream owner before relying on an interpretation in Design or Candidate.

Candidate realizes the complete selected solution in operational instructions and supporting files. Design is its principal interface for realization. Candidate can consult Formulation directly and has discretion over realization and implementation details within established decisions and authorization. If the solution leaves a requirement unaddressed, deciding how to address it belongs to Design.

Design determines how to satisfy the accepted specification independently of Acceptance's evaluation definitions. Candidate realizes the solution independently of both Acceptance and Conformance definitions. Both Design and Candidate can use an accepted example from Formulation even when Acceptance also uses it in a test.

If knowledge needed to establish required behavior or the selected solution exists only in an evaluation definition, investigate the gap with the responsible upstream owner. Definitions and findings can prompt reconsideration but cannot themselves establish requirements, select mechanisms or prescribe an otherwise unspecified solution. Contributors can still collaborate, build shared understanding and perform several responsibilities themselves. [`docs/methodology.md` § Test-first iteration](methodology.md#test-first-iteration)

A Candidate property can correspond directly to a requirement and be evaluated against it. That correspondence alone proves neither satisfaction nor complete realization. Likewise, Design's responsibility for the whole solution does not establish that existing artifacts already address every requirement. The existing Design remains established despite incomplete independent traceability to requirements. Keep qualified and missing relationships explicit.

## Evaluation definitions

Acceptance and Conformance own the evaluation definitions they derive, including any scenarios, fixtures, assertions, qualitative criteria and executable checks. A definition connects an expectation to its basis and explains what to observe under which conditions, how to assess the observations and what the assessment can establish.

Where needed, a scenario describes the situation to exercise and fixtures supply inputs or establish the initial state. The criteria for judging the observations are set independently of the results of a particular run.

An expectation's source and purpose determine its owner, regardless of granularity or evaluation method. Acceptance may inspect an exact artifact property and Conformance may assess broad behavior.

| Responsibility | Acceptance (02.1) | Conformance (03.1) |
| --- | --- | --- |
| **Source** | The accepted product specification, independently of selected mechanisms and Candidate wording | The selected Design and applicable requirements and constraints |
| **Purpose** | Determine whether a requirement or constraint is satisfied | Determine whether the contract realizes the selected Design correctly |
| **Coverage** | Pursue coverage of every accepted requirement and applicable constraint as far as reasonably and technically feasible, regardless of checks elsewhere | Cover additional properties introduced by the selected solution wherever actual Acceptance coverage is insufficient |

Acceptance derives its criteria from the behavior and properties specified by the requirements, applicable constraints and examples. Design cannot redefine accepted requirements or weaken requirements-derived expectations to accommodate a solution.

Conformance considers the complete selected solution. A mechanism can introduce additional properties through its own prescriptions, its integration or its interactions with other mechanisms or directly realized provisions.

Direct realization of a requirement or constraint introduces no additional property in itself. Verification of that provision ordinarily belongs to Acceptance. Gaps in requirements-derived coverage call for investigation and correction there. Where Design adds no property, there is no complementary check to omit and no need for a separate disposition.

Actual coverage can fall short of these responsibilities. Each owner records what its definitions can assess and where coverage is partial or missing. Each consuming stage judges whether that coverage suffices for its work. For an additional property introduced by Design, Conformance alone decides whether actual Acceptance coverage makes a complementary check unnecessary. It must justify each such omission against the property in question. A passing run alone cannot establish that coverage.

Evaluation integrates the definitions, selects cases and their order, binds them to an identified Candidate and runs them using the shared engine. It retains evidence and provenance and records automated and qualitative assessments against the criteria. It reports the aggregate outcome and any pending human review, consolidates findings and draws engineering conclusions within the limits of the evidence.

### Shared evaluation engine

The engine prepares workspaces, executes agents or processes, captures observations and preserves evidence. It provides reusable functional-check and reporting interfaces and owns verification of this infrastructure. Callers determine what to evaluate and how to interpret the results. [`engine/README.md`](../engine/README.md)

Capture and assessment remain distinct even within one run. An observation can be available while human review is pending or a conclusion remains unsupported. Execution infrastructure cannot decide accepted behavior, select product mechanisms or remove evidence limitations.

## Direction of stage references

The development pipeline graph alone defines the permissible input–output paths between numbered stages. [`README.md` § Development pipeline](../README.md#development-pipeline)

A numbered stage may depend only on its own knowledge, applicable shared foundations and knowledge from upstream stages. A stage is upstream if one or more consecutive input arrows lead from it to the consuming stage. The labels describe the principal inputs. Numbering alone grants no permission.

Ordinarily, begin with the principal inputs of the work at hand. Follow relevant upstream relationships as needed, not every available path. You can consult a canonical source directly without reading or reproducing intermediate documents. For example, the path through Design lets Candidate consult Formulation directly. No path leads from Acceptance to Candidate.

Except as qualified below, each stage's work must remain understandable and maintainable without other numbered stages outside its upstream paths. Apply this test to direct and indirect dependencies alike: documentation, links and displayed paths, executable imports, fixtures, resources, helpers, launchers, subprocess commands and working directories. A shared helper that loads another stage's fixture makes its caller depend on that stage. Likewise, shared guidance must be understandable and usable by each consuming stage without consulting sources that stage cannot depend on.

The shared engine is a reusable foundation outside the graph's numbered-stage paths. The engine, its documentation and its tests must work with all numbered stages absent. Acceptance, Conformance and Evaluation can use its facilities where needed.

Navigation and historical provenance alone create no operative dependency. For example, the links to stage entry points in the [interface table](#stage-interfaces) help readers find those stages without requiring them to consult each one. You can also trace the impact of a change forward without making downstream artifacts necessary to maintain the source. The stricter [consumer package boundary](#candidate-stage-and-consumer-package) excludes even optional links back to engineering documentation. [`docs/methodology.md` § Canonical knowledge ownership](methodology.md#canonical-knowledge-ownership)

Feedback can travel upstream throughout development. If Evaluation exposes an ambiguity in a requirement, preserve the relevant conditions, observations and evidence limits with the upstream knowledge so Formulation can investigate independently of Evaluation's artifacts. Neither feedback nor test-first ordering adds a dependency path. [`docs/methodology.md` § Test-first iteration](methodology.md#test-first-iteration) · [DEC-041 — Upstream dependency paths between numbered stages](decisions/DEC-041-upstream-dependency-paths-between-numbered-stages.md#dec-041--upstream-dependency-paths-between-numbered-stages)

**Existing exceptions.** Conformance provisionally maintains legacy behavioral definitions derived from Candidate clauses. Their original criteria, provenance and interpretation limits remain in force. Some verdicts still depend on those clauses, and some rubrics rely on Evaluation's evidence layout and review procedures. The exceptions extend only to the documented dependencies. They add no path to the graph, extend no stage's upstream reach and authorize no further dependency. A citation that records provenance alone creates no operative dependency. [`03.1-conformance/deliverables/coverage.md` § Remaining dependency exceptions](../03.1-conformance/deliverables/coverage.md#remaining-dependency-exceptions)

## Independence between engineering and product

The operating contract prescribes engineering practices for coding agents. AGENTS-spec defines and maintains its own engineering practices independently. Both can use the same practice without a change in one implying a change in the other.

The contract under development is an engineering artifact. Reading, modifying or supplying it for evaluation does not by itself make the contract govern the work. Follow the instructions and permissions actually applicable to that work.

## Candidate stage and consumer package

**Engineering.** In AGENTS-spec, Candidate stages exactly five consumer files in [`04-candidate/deliverables/`](../04-candidate/deliverables/). The contract supplies the instructions, two tool bridges load it or direct tools to it, and two guides explain adoption and practical use. The stage README, supporting documentation and all other engineering knowledge stay outside that directory. Evaluation uses the staged contract. [`04-candidate/deliverables/pre_AGENTS.md`](../04-candidate/deliverables/pre_AGENTS.md) · [DEC-014 — Conventional Candidate stage with a five-file staging boundary](decisions/DEC-014-conventional-candidate-stage-with-a-five-file-staging-boundary.md#dec-014--conventional-candidate-stage-with-a-five-file-staging-boundary)

**Intended distribution.** Once the product is stable, valid and complete, the requester intends to transfer all five files to a separate repository from which consumers will obtain the package. Distribution is not yet implemented. The repository's identity, location and layout, publication and release procedures and automation remain undecided. Whether the files can be transferred unchanged or will need limited adaptation remains open. No transformation or release is authorized by this plan. It adds no stage or dependency to the development pipeline.

**Adoption.** The guides explain how to install `AGENTS.md` at the project root and add the bridges applicable to the tools in use. Including the guides in the package requires neither installing them nor replacing the adopting project's `README.md`. The requester has set no general policy on optional local copies.

Candidate maintains the package using upstream specifications and shared guidance. It maps staged files to their consumer roles and applicable installation paths, explains how to verify delivery and tracks known realization defects and remediation status. The package boundary applies even while defects remain open. [`04-candidate/docs/delivery.md` § Staged files and their roles in adoption](../04-candidate/docs/delivery.md#staged-files-and-their-roles-in-adoption)

**Consumer independence.** Consumers must be able to understand, adopt and use the package even if AGENTS-spec is unavailable. The delivered `AGENTS.md` contains the complete operating contract. Engineering documentation adds no operating duties. Consumer artifacts must have no references or dependencies back into engineering documentation, including optional navigation.

The upstream repository URL identifies the contract's origin for attribution, provenance and project visibility, including publicity. This origin metadata supplies no operating knowledge, adds no agent duties and calls for no consultation of AGENTS-spec. It gives no permission to link into engineering documentation. [DEC-044 — Distribution, adoption and repository attribution](decisions/DEC-044-distribution-adoption-and-repository-attribution.md#dec-044--distribution-adoption-and-repository-attribution)
