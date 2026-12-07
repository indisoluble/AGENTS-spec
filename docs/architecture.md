# AGENTS-spec engineering architecture

AGENTS-spec develops and evaluates `AGENTS.md`, a reusable, self-contained operating contract for coding agents.

Its engineering system comprises seven stages with distinct knowledge owners, shared engineering documentation ([`docs/README.md`](README.md)) and a reusable evaluation engine. The stages are not isolated: each can use applicable earlier-stage and shared knowledge.

## Stage interfaces

The seven stages are peers. Their numbering expresses conceptual progression, with decimal pairs grouping closely related responsibilities (Formulation and Acceptance, and Design and Conformance). Engineering work can overlap, repeat and reopen.

Three distinctions shape the stage responsibilities:

- **Accepting requirements differs from defining how to evaluate them.** Formulation owns the record of accepted product requirements; the requester or an authorized delegate accepts them. Acceptance is the separate stage defining how to evaluate accepted requirements and constraints.
- **Defining the solution differs from realizing it.** Design specifies how the selected solution addresses accepted requirements and constraints, and Candidate realizes that specification.
- **Expectations have two sources.** Acceptance derives expectations from requirements; Conformance derives complementary expectations from Design and applicable requirements.

Evaluation integrates the checks from both sources and assesses the evidence.

Each stage owns and maintains the knowledge and deliverables associated with its responsibilities. The table identifies principal inputs, not every permissible reference. A stage may depend on its own knowledge, earlier stages and shared foundational knowledge, as specified under [*Direction of stage references*](#direction-of-stage-references).

| Stage and entry point | Principal inputs | What the stage owns |
| --- | --- | --- |
| **01 Discovery** · [`01-discovery/README.md`](../01-discovery/README.md) | Requester needs, feedback, observations and established knowledge | Objectives and rationale, proposals, exploratory examples, open questions and requester conclusions |
| **02.0 Formulation** · [`02.0-formulation/README.md`](../02.0-formulation/README.md) | Discovery records and product acceptance decisions | Accepted product requirements, applicable constraints and any examples expressly accepted as defining what satisfies a requirement in a particular case |
| **02.1 Acceptance** · [`02.1-acceptance/README.md`](../02.1-acceptance/README.md) | Accepted requirements, applicable constraints and any expressly accepted defining examples from Formulation; reusable engine facilities where needed | Mechanism-independent evaluation definitions, including fixtures, assertions and qualitative criteria; records of their coverage and gaps |
| **03.0 Design** · [`03.0-design/README.md`](../03.0-design/README.md) | Accepted requirements and applicable constraints from Formulation; authorized design decisions | The complete selected solution specification: how the solution addresses applicable requirements and constraints, including any mechanisms, decisions and rationale |
| **03.1 Conformance** · [`03.1-conformance/README.md`](../03.1-conformance/README.md) | Authorized Design specifications; applicable Formulation requirements and constraints; Acceptance coverage; reusable engine facilities where needed | Complementary Design-derived evaluation definitions, including fixtures, assertions and qualitative criteria; records of their coverage and justified omissions |
| **04 Candidate** · [`04-candidate/README.md`](../04-candidate/README.md) | Selected Design solution specification; applicable Formulation requirements and constraints, which may also be consulted directly | Operational realization in the staged contract, tool bridges and consumer guides; the delivery mapping, artifact maintenance procedures, and known realization defects and their remediation status |
| **05 Evaluation** · [`05-evaluation/README.md`](../05-evaluation/README.md) | Criteria from the definition owners; the selected Candidate contract and the engine for execution; the identified definitions and run evidence for assessment | The integrated evaluator's requirements and suite; retained run evidence and its provenance; recorded automated and qualitative assessments; reported aggregate outcome and pending human-review status; consolidated findings and engineering conclusions |

The numbered-stage entry points are defined by the shared structure convention. [`docs/conventions.md` § Numbered-stage structure](conventions.md#numbered-stage-structure)

## Design and realization

Design owns the complete specification of the selected solution: it determines how the solution addresses applicable accepted requirements and constraints. It exercises this responsibility incrementally rather than requiring complete upfront specification.

Not every requirement needs a mechanism. Design specifies mechanisms where needed and may decide that a canonical requirement or constraint is sufficient for direct realization. Such knowledge remains canonical in Formulation; do not duplicate it in Design or invent an artificial mechanism merely to represent direct realization.

A requirement's precision and the complexity of its realization are independent. A precisely stated requirement may still need an elaborate mechanism, and needing a mechanism does not make a requirement imprecise. Ambiguity affecting required behavior must be resolved through the responsible upstream knowledge owner, not implicitly by Design or Candidate.

Constraints apply according to their scope: constraints on engineering or design choices do not necessarily become consumer instructions. For example, a constraint on how methods may be added to the contract governs the contract's evolution rather than the behavior of agents that adopt it.

Design is the principal realization interface for Candidate, which must not independently determine how otherwise-unaddressed requirements are satisfied. Candidate may consult applicable Formulation knowledge directly and retains realization and implementation discretion within established decisions and authorization.

Engineering relationships can be many-to-many: several requirements may inform one mechanism, and a requirement may be addressed in several ways. A Candidate property can correspond directly to a requirement, and an evaluation can inspect it against that requirement, even when Design is the principal realization interface. Design's links to requirements may be qualified or missing.

Design's complete responsibility describes the intended architecture, not proof that existing artifacts already address every applicable requirement. The existing Design remains established despite incomplete independent requirements traceability. Missing relationships remain explicit.

## Evaluation definitions

An evaluation definition specifies how to evaluate an expectation: the assertions or qualitative criteria to apply, and any scenario or fixtures needed to apply them. Acceptance and Conformance own their definitions. Evaluation selects and binds applicable definitions to a Candidate, executes them and assesses the evidence.

Two definition owners are needed because a requirement can outlast the mechanism selected to satisfy it. Expectations derived from a requirement remain valid when Design changes; expectations about a selected mechanism apply only while that mechanism is selected.

| Responsibility | Acceptance (02.1) | Conformance (03.1) |
| --- | --- | --- |
| **Source** | Accepted requirements and constraints, independently of selected mechanisms and Candidate wording | The selected Design and applicable requirements |
| **Purpose** | Determine whether a requirement or constraint is satisfied | Determine whether the contract conforms to the selected Design |
| **Coverage** | Independently pursues feasible coverage of applicable requirements and constraints, even when Conformance supplies checks; respects any expressly accepted defining examples | Complements Acceptance where its coverage is insufficient for the selected Design; alone determines whether additional mechanism-specific checks are unnecessary given the actual applicable Acceptance coverage, and justifies omissions |

Design cannot redefine accepted requirements or weaken Acceptance expectations to accommodate the selected solution.

The distinction between Acceptance and Conformance is the source and purpose of their expectations, not their granularity or level of abstraction: Acceptance may inspect an exact artifact property, and Conformance may assess broad behavior.

These are the intended responsibilities, not a claim that the current definitions already provide all the required coverage. Each definition owner records its current coverage and gaps.

## Shared evaluation engine

The shared engine provides reusable evaluation infrastructure independently of the numbered stages. Its callers determine what to evaluate and how to interpret the results.

The engine provides workspace preparation, agent and process execution, observation, evidence capture, functional-check and reporting interfaces, and their verification. [`engine/README.md`](../engine/README.md)

Evaluation selects the cases, sets their execution order and binds the applicable definitions, including those from Acceptance and Conformance, to a particular Candidate. It uses the engine to execute the cases and assesses the resulting evidence against the definitions' criteria. [`05-evaluation/docs/framework-design.md` § Contract injection and fixture inputs](../05-evaluation/docs/framework-design.md#contract-injection-and-fixture-inputs)

The project maps the stage responsibilities to the three BDD practices in [`docs/methodology.md` § Applying the three practices](methodology.md#applying-the-three-practices).

## Direction of stage references

A numbered stage may depend on its own knowledge, shared foundational knowledge and earlier stages. It must be possible to maintain its work without relying on later stages.

This constraint applies to Markdown links and displayed paths, executable imports, fixture and resource lookup, subprocess commands and working directories, test helpers and indirect dependencies. A dependency on a later stage remains prohibited if reached through a shared page, helper or launcher.

The engine and its documentation and tests must work with all numbered stages absent.

The dependency direction does not prevent feedback from later stages. For example, if Evaluation exposes an ambiguity in a requirement, the relevant conditions and observations can be recorded in Formulation so that the requirement can be reconsidered without depending on Evaluation's artifacts. The same dependency direction applies during test-first work.

Some existing behavioral evaluation definitions provisionally owned by Conformance still depend on Candidate or Evaluation. These dependencies remain documented exceptions to the architectural constraint. [`03.1-conformance/deliverables/coverage.md` § Remaining dependency exceptions](../03.1-conformance/deliverables/coverage.md#remaining-dependency-exceptions)

## Independence between engineering and product

The engineering practices used to develop AGENTS-spec and the practices prescribed by its operating contract are defined and maintained independently.

Both may adopt the same engineering practices without establishing a dependency between their respective specifications. Changing a practice in one does not imply changing it in the other.

The operating contract under development is an engineering artifact. Reading, modifying or supplying it for evaluation does not, by itself, establish it as instructions governing the engineering work.

Engineering work remains subject to the instructions and permissions actually applicable to it.

## Candidate stage and consumer package

The Candidate engineering stage is [`04-candidate/`](../04-candidate/). Its [`04-candidate/deliverables/`](../04-candidate/deliverables/) directory contains only the five staged consumer files. The stage README and supporting engineering documentation remain outside that directory. See the accepted layout decision ([`docs/decisions.md` § Conventional Candidate stage with a five-file staging boundary](decisions.md#conventional-candidate-stage-with-a-five-file-staging-boundary)).

The delivered `AGENTS.md` contains the complete operating contract for consumers. The documentation governing the development of AGENTS-spec establishes no additional operating obligations for agents adopting the delivered contract.

Tool bridges load the contract or direct tools to it, while consumer guides explain its adoption and use.

Candidate maintains the mapping between the staged files and their installed locations in the adopting repository ([`04-candidate/docs/delivery.md` § Staged and installed files](../04-candidate/docs/delivery.md#staged-and-installed-files)).

Candidate maintenance uses upstream engineering specifications and shared guidance. Evaluation uses the staged contract ([`04-candidate/deliverables/pre_AGENTS.md`](../04-candidate/deliverables/pre_AGENTS.md)). Consumers must be able to use the delivered package independently of the engineering repository.

Consumer artifacts must have no references or dependencies back into engineering documentation, including optional navigation.
