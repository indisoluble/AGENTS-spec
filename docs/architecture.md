# AGENTS-spec engineering architecture

AGENTS-spec develops and evaluates `AGENTS.md`, a reusable, self-contained operating contract for coding agents.

Its engineering system comprises seven independent stages, shared engineering documentation ([`docs/README.md`](README.md)) and a reusable evaluation engine.

## Stage interfaces

The seven stages are peers. Their numbering expresses conceptual progression, with decimal pairs grouping closely related responsibilities (Formulation and Acceptance, and Design and Conformance). Engineering work can overlap, repeat and reopen.

Each stage owns and maintains the knowledge and deliverables associated with its responsibilities. It may depend on its own knowledge, earlier stages and shared foundational knowledge, as specified under [*Direction of stage references*](#direction-of-stage-references).

Being responsible for a requirement or design specification does not, by itself, grant authority to change it. Decision authority is defined in [`docs/authority.md`](authority.md).

| Stage and entry point | Principal inputs | What the stage owns |
| --- | --- | --- |
| **01 Discovery** · [`01-discovery/README.md`](../01-discovery/README.md) | Requester needs, feedback, observations and established knowledge | Objectives and rationale, proposals, exploratory examples, open questions and requester conclusions |
| **02.0 Formulation** · [`02.0-formulation/README.md`](../02.0-formulation/README.md) | Discovery records and decisions by the requester or authorized delegate | Accepted product requirements, applicable constraints and any examples expressly accepted as defining what satisfies a requirement in a particular case |
| **02.1 Acceptance** · [`02.1-acceptance/README.md`](../02.1-acceptance/README.md) | Accepted requirements, applicable constraints and any expressly accepted defining examples from Formulation. Reusable engine facilities where needed. | Mechanism-independent evaluation definitions, including fixtures, assertions and qualitative criteria. Acceptance records their coverage and gaps. |
| **03.0 Design** · [`03.0-design/README.md`](../03.0-design/README.md) | Accepted requirements and applicable constraints from Formulation, and authorized design decisions | Selected mechanisms, their specifications, decisions and rationale, including where the link to an accepted requirement is qualified or missing |
| **03.1 Conformance** · [`03.1-conformance/README.md`](../03.1-conformance/README.md) | Authorized Design prescriptions, applicable Formulation requirements and constraints, and Acceptance coverage. Reusable engine facilities where needed. | Complementary mechanism-specific evaluation definitions, including fixtures, assertions and qualitative criteria. Conformance records coverage and justifies omissions, including where Acceptance already provides sufficient verification. |
| **04 Candidate** · [`04-candidate/README.md`](../04-candidate/README.md) | Selected Design specifications and applicable requirements and constraints from Formulation | Operational realization in the staged contract, tool bridges, and consumer guides. Candidate owns the delivery mapping, artifact maintenance procedures, and known realization defects and their remediation status. |
| **05 Evaluation** · [`05-evaluation/README.md`](../05-evaluation/README.md) | Definition owners supply criteria. Execution uses the selected Candidate contract and the engine. Assessment uses the identified definitions and run evidence. | The integrated evaluator's requirements and suite. Evaluation retains run evidence and its provenance, records automated and qualitative assessments, reports the aggregate outcome and pending human-review status, and consolidates findings and engineering conclusions. |

## Shared evaluation engine

The shared engine provides reusable evaluation infrastructure independently of the numbered stages. Its callers determine what to evaluate and how to interpret the results.

The engine provides workspace preparation, agent and process execution, observation, evidence capture, functional-check and reporting interfaces, and their verification. [`engine/README.md`](../engine/README.md)

Evaluation selects the cases, sets their execution order and binds the applicable definitions, including those from Acceptance and Conformance, to a particular Candidate. It uses the engine to execute the cases and assesses the resulting evidence. [`05-evaluation/docs/framework-design.md` § Contract injection and fixture inputs](../05-evaluation/docs/framework-design.md#contract-injection-and-fixture-inputs)

The project maps the stage responsibilities to the three BDD practices in [`docs/pipeline.md` § Applying the three practices](pipeline.md#applying-the-three-practices).

## Direction of stage references

A numbered stage may depend on its own knowledge, shared foundational knowledge and earlier stages. It must be possible to maintain its work without relying on later stages.

This constraint applies to Markdown links and displayed paths, executable imports, fixture and resource lookup, subprocess commands and working directories, test helpers and indirect dependencies. A dependency on a later stage remains prohibited if reached through a shared page, helper or launcher.

The engine and its documentation and tests must work with all numbered stages absent.

The dependency direction does not prevent feedback from later stages. For example, if Evaluation exposes an ambiguity in a requirement, the relevant conditions and observations can be recorded in Formulation so that the requirement can be reconsidered without depending on Evaluation's artifacts. The same dependency direction applies during test-first work. [`docs/maintaining-documentation.md` § Check stage references](maintaining-documentation.md#check-stage-references)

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
