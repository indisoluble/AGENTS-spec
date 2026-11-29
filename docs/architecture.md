# AGENTS-spec engineering architecture

AGENTS-spec develops a reusable, self-contained operating contract ([`04-candidate/deliverables/pre_AGENTS.md`](../04-candidate/deliverables/pre_AGENTS.md)) for coding agents. Each engineering stage maintains its own deliverables. The shared documentation index ([`docs/README.md`](README.md)) locates knowledge used across stages.

## Purpose and scope

Engineering documentation supports understanding, changing, and verifying the product. The consumer package is designed for use without the engineering tree. Delivered `AGENTS.md` contains the complete runtime instructions, the bridges load or direct tools to it, and the two consumer guides explain adoption and use. Consumer artifacts have no references or dependencies back into engineering documentation.

## Stage interfaces

AGENTS-spec has seven sibling stages. The numbers express conceptual progression and proximity. Each stage owns its work independently, including Acceptance and Conformance. The project maps these responsibilities to the three BDD practices in [`docs/pipeline.md` § Applying the three practices](pipeline.md#applying-the-three-practices).

| Stage and entry point | Principal inputs | What the stage owns |
| --- | --- | --- |
| **01 Discovery** · [`01-discovery/README.md`](../01-discovery/README.md) | Requester needs, feedback, observations and established knowledge | Objectives and rationale, proposals, exploratory examples, open questions and requester conclusions |
| **02.0 Formulation** · [`02.0-formulation/README.md`](../02.0-formulation/README.md) | Discovery and decisions by the requester or authorized delegate | Accepted product requirements, applicable constraints and expressly accepted defining examples |
| **02.1 Acceptance** · [`02.1-acceptance/README.md`](../02.1-acceptance/README.md) | Formulation supplies accepted intent. The engine supplies reusable facilities where needed. | Mechanism-independent evaluation definitions, including fixtures, assertions, qualitative criteria, coverage and gaps |
| **03.0 Design** · [`03.0-design/README.md`](../03.0-design/README.md) | Formulation and authorized design decisions | Selected mechanisms, specifications, decisions and rationale, including qualified or missing requirement traces |
| **03.1 Conformance** · [`03.1-conformance/README.md`](../03.1-conformance/README.md) | Design, applicable requirements and Acceptance coverage, with engine facilities where needed | Complementary mechanism-specific definitions, fixtures, assertions, qualitative criteria, coverage and reasons for omissions |
| **04 Candidate** · [`04-candidate/README.md`](../04-candidate/README.md) | Selected Design and applicable Formulation requirements and constraints | Operational realization in the staged contract, tool bridges, and consumer guides. Candidate owns the delivery mapping, artifact maintenance procedures, and known realization defects and their remediation status. |
| **05 Evaluation** · [`05-evaluation/README.md`](../05-evaluation/README.md) | Definition owners supply criteria. Execution uses the selected Candidate and engine. Assessment uses identified definitions and evidence. | Integrated evaluator contract and suite, run evidence and provenance, automated and qualitative assessments, aggregate outcome and pending review, consolidated findings and engineering conclusions |

The shared engine sits outside the numbered stages. It provides workspace preparation, agent and process execution, observation, evidence capture, functional-check and reporting interfaces, and their verification. Evaluation selects the cases and execution order and binds the definitions from Acceptance and Conformance to one Candidate for execution and assessment. [`engine/README.md`](../engine/README.md) · [`05-evaluation/docs/framework-design.md` § Contract injection and fixture inputs](../05-evaluation/docs/framework-design.md#contract-injection-and-fixture-inputs)

### Direction of stage references

A numbered stage may depend on its own knowledge, shared foundational knowledge and earlier stages. This applies to Markdown links and displayed paths, executable imports, fixture and resource lookup, subprocess commands and working directories, test helpers and indirect dependencies. A required forward dependency remains a dependency if it is reached through a shared page, helper or launcher. The engine and its documentation and tests must work with all numbered stages absent.

Earlier owners can receive feedback by recording the relevant conditions and observation locally. The same dependency direction applies during test-first work. [`docs/maintaining-documentation.md` § Check stage references](maintaining-documentation.md#check-stage-references)

Open exceptions to this dependency direction remain for the legacy behavioral definitions. [`03.1-conformance/deliverables/coverage.md` § Remaining dependency exceptions](../03.1-conformance/deliverables/coverage.md#remaining-dependency-exceptions)

## Candidate stage and consumer package

The Candidate engineering stage is [`04-candidate/`](../04-candidate/). Its [`04-candidate/deliverables/`](../04-candidate/deliverables/) directory is the exclusive staging boundary for the five consumer files. The stage README and supporting documentation stay outside that boundary. Candidate maintains the mapping to installed paths ([`04-candidate/docs/delivery.md` § Staged and installed files](../04-candidate/docs/delivery.md#staged-and-installed-files)).

Candidate maintenance uses upstream engineering specifications and shared guidance. Evaluation consumes the staged contract, while the delivered package is used independently of the engineering tree. See the accepted layout decision ([`docs/decisions.md` § Conventional Candidate stage with a five-file staging boundary](decisions.md#conventional-candidate-stage-with-a-five-file-staging-boundary)).
