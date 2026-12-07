# AGENTS-spec engineering architecture

AGENTS-spec develops and evaluates `AGENTS.md`, a reusable, self-contained operating contract for coding agents. Its engineering structure supports the iterative work described in [`docs/methodology.md`](methodology.md): understanding desired behavior, selecting and realizing a solution, and learning from evidence without confusing one kind of conclusion with another.

Seven stages maintain the knowledge needed for that work. Shared engineering documentation supplies their common foundations, and a reusable engine supports evaluation execution. Separating these responsibilities lets a requirement remain meaningful when its implementation changes, and lets an evaluation challenge a solution rather than merely restate it.

## Stage interfaces

The seven stages are peers, not departments or sequential approval gates. Their numbering expresses conceptual progression, with decimal pairs grouping closely related responsibilities (Formulation and Acceptance, and Design and Conformance). Work can overlap, repeat and reopen: these are durable knowledge owners supporting iteration, not a waterfall.

Discovery preserves the needs, examples and unanswered questions from which desired behavior is understood. Formulation records the product requirements the requester accepts, together with their constraints and any expressly accepted defining examples. Recording those decisions makes them available to other work; it neither makes every Discovery proposal binding nor gives Formulation authority to accept requirements.

Once a requirement is established, two different questions become possible: how to determine whether it is satisfied, and how the product should satisfy it. Acceptance owns the first question, independently of the solution selected by Design for the second. Candidate realizes that solution in the consumer files. A solution specification tells Candidate what to realize, but cannot demonstrate that the realization is correct.

Conformance supplies checks of the selected Design where Acceptance coverage is insufficient. Evaluation brings both sources of criteria together, executes the checks against an identified Candidate and assesses the evidence. Neither a recorded correspondence to a requirement nor a successful execution alone establishes satisfaction; the evidence must support the relevant assessment.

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

The requirements establish what must be achieved, but do not necessarily select how to achieve it. Design owns the complete specification of the selected solution: it determines how that solution addresses applicable accepted requirements and constraints. It exercises this responsibility incrementally rather than requiring complete upfront specification. There need not be a single comprehensive Design document, frozen handoffs, or a separate entry, disposition record or ADR for every requirement.

Complete responsibility does not mean inventing an additional mechanism for every requirement. Design specifies mechanisms where needed and may decide that a canonical requirement or constraint is sufficient for direct realization. In that case the selected solution relies on the Formulation knowledge by reference; it remains canonical there. Do not duplicate it in Design or invent an artificial mechanism merely to represent direct realization.

A requirement's precision and the complexity of its realization are independent. A precisely stated requirement may still need an elaborate mechanism, and needing a mechanism does not make a requirement imprecise. Ambiguity affecting required behavior must be resolved through the responsible upstream knowledge owner, not implicitly by Design or Candidate.

Constraints apply according to their scope: constraints on engineering or design choices do not necessarily become consumer instructions. For example, a constraint on how methods may be added to the contract governs the contract's evolution rather than the behavior of agents that adopt it.

Candidate turns the selected solution into operational instructions and supporting consumer files, guided by the applicable Acceptance and Conformance criteria. Design is its principal realization interface, but Candidate may consult applicable Formulation knowledge directly. It retains realization and implementation discretion within established decisions and authorization; routine realization details need not all be specified in advance. If the selected solution does not yet address a requirement, deciding how to address it is Design work: Candidate must not make that decision independently.

These interfaces are not a chain of one-to-one translations. Several requirements may inform one mechanism, and a requirement may be addressed in several ways. A Candidate property can correspond directly to a requirement, and an evaluation can inspect it against that requirement, even when Design is the principal realization interface. Such correspondences explain relationships; they are not evidence of satisfaction or complete realization. Design's links to requirements may be qualified or missing.

Design's complete responsibility describes the intended architecture, not proof that existing artifacts already address every applicable requirement. The existing Design remains established despite incomplete independent requirements traceability. Missing relationships remain explicit.

## Evaluation definitions

To find out whether the realization works, Evaluation needs criteria established independently of the observations it is about to assess. An evaluation definition specifies how to evaluate an expectation: the assertions or qualitative criteria to apply, and any scenario or fixtures needed to apply them. Acceptance and Conformance own these definitions; Evaluation selects and binds applicable definitions to a Candidate, executes them and assesses the evidence.

Two definition owners are needed because a requirement can outlast the mechanism selected to satisfy it. Expectations derived from a requirement remain valid when Design changes; expectations about a selected mechanism apply only while that mechanism is selected.

| Responsibility | Acceptance (02.1) | Conformance (03.1) |
| --- | --- | --- |
| **Source** | Accepted requirements and constraints, independently of selected mechanisms and Candidate wording | The selected Design and applicable requirements |
| **Purpose** | Determine whether a requirement or constraint is satisfied | Determine whether the contract conforms to the selected Design |
| **Coverage** | Independently pursues coverage of all accepted product requirements and applicable constraints as far as reasonably and technically feasible, regardless of checks supplied elsewhere; respects any expressly accepted defining examples | Complements Acceptance where its coverage is insufficient for the selected Design; alone determines whether additional mechanism-specific checks are unnecessary given the actual applicable Acceptance coverage, and justifies omissions |

Design cannot redefine accepted requirements or weaken Acceptance expectations to accommodate the selected solution.

The distinction between Acceptance and Conformance is the source and purpose of their expectations, not their granularity or level of abstraction: Acceptance may inspect an exact artifact property, and Conformance may assess broad behavior.

These are the intended responsibilities, not a claim that the current definitions already provide all the required coverage. Each definition owner records its current coverage and gaps. Knowing which definitions exist tells Evaluation what can be assessed, not that every required property has already been covered.

### Shared evaluation engine

Applying definitions requires work that is reusable across cases: preparing a workspace, executing an agent or process, observing what happened and preserving the evidence. The shared engine provides that infrastructure independently of the numbered stages, including functional-check and reporting interfaces and their verification. Its callers determine what to evaluate and how to interpret the results. [`engine/README.md`](../engine/README.md)

Evaluation remains the integrated owner. It selects the cases and their execution order, binds definitions from Acceptance and Conformance to a particular Candidate, and uses the engine to execute them. It retains evidence and provenance, records automated and qualitative assessments, reports the aggregate outcome and pending human review, and consolidates findings and engineering conclusions. [`05-evaluation/docs/framework-design.md` § Contract injection and fixture inputs](../05-evaluation/docs/framework-design.md#contract-injection-and-fixture-inputs)

Evidence capture and assessment therefore remain distinct even when both participate in one run. An observation can be available while human review is still pending or a conclusion remains unsupported. Execution infrastructure does not decide accepted behavior, select the product's mechanisms or remove the limits of the evidence.

## Direction of stage references

The stages consume engineering knowledge in the direction of conceptual progression. Acceptance can use an accepted requirement without knowing which solution Design will select; Design can specify that solution without relying on a particular Candidate realization. Preserving that independence requires a numbered stage to depend only on its own knowledge, shared foundational knowledge and earlier stages. It must be possible to maintain its work without relying on later stages.

This constraint applies to Markdown links and displayed paths, executable imports, fixture and resource lookup, subprocess commands and working directories, test helpers and indirect dependencies. A dependency on a later stage remains prohibited if reached through a shared page, helper or launcher.

Shared foundations cannot introduce the same dependency indirectly: their applicable guidance must be understandable and usable without consulting later-stage artifacts. The engine and its documentation and tests must work with all numbered stages absent.

This direction does not prevent learning from later work. If Evaluation exposes an ambiguity in a requirement, the relevant conditions and observations can be recorded with the upstream knowledge so Formulation can support reconsideration without depending on Evaluation's artifacts. The finding informs an upstream decision; it does not make the later artifact an operative prerequisite for maintaining the requirement. Feedback and test-first iteration preserve the same dependency direction.

Some existing behavioral evaluation definitions provisionally owned by Conformance still depend on Candidate or Evaluation. These dependencies remain documented exceptions to the architectural constraint. [`03.1-conformance/deliverables/coverage.md` § Remaining dependency exceptions](../03.1-conformance/deliverables/coverage.md#remaining-dependency-exceptions)

## Independence between engineering and product

The product of this system is itself a set of instructions about engineering work. That resemblance makes the boundary between developing the contract and using it particularly important. The engineering practices used to develop AGENTS-spec and the practices prescribed by its operating contract are defined and maintained independently.

Both may adopt the same engineering practices without establishing a dependency between their respective specifications. Changing a practice in one does not imply changing it in the other.

The operating contract under development is an engineering artifact. Reading, modifying or supplying it for evaluation does not, by itself, establish it as instructions governing the engineering work.

Engineering work remains subject to the instructions and permissions actually applicable to it.

## Candidate stage and consumer package

The same distinction determines what is delivered. Candidate maintains both the realization for consumers and engineering knowledge about that realization: its delivery mapping, maintenance procedures, known defects and remediation status. Consumers need the former, not the engineering repository in which it was developed.

The delivered `AGENTS.md` contains the complete operating contract for consumers. The documentation governing the development of AGENTS-spec establishes no additional operating obligations for agents adopting the delivered contract.

The Candidate engineering stage is [`04-candidate/`](../04-candidate/). Its [`04-candidate/deliverables/`](../04-candidate/deliverables/) directory contains only the five staged consumer files: the contract, two tool bridges and two consumer guides. Tool bridges load the contract or direct tools to it; consumer guides explain its adoption and use. The stage README and supporting engineering documentation remain outside that directory. See the accepted layout decision ([`docs/decisions.md` § Conventional Candidate stage with a five-file staging boundary](decisions.md#conventional-candidate-stage-with-a-five-file-staging-boundary)).

Candidate maintains the mapping between the staged files and their installed locations in the adopting repository ([`04-candidate/docs/delivery.md` § Staged and installed files](../04-candidate/docs/delivery.md#staged-and-installed-files)).

Candidate maintenance uses upstream engineering specifications and shared guidance. Evaluation uses the staged contract ([`04-candidate/deliverables/pre_AGENTS.md`](../04-candidate/deliverables/pre_AGENTS.md)). Consumers must be able to use the delivered package independently of the engineering repository.

Consumer artifacts must have no references or dependencies back into engineering documentation, including optional navigation. This boundary is an architectural obligation, not a claim that all existing realization defects have been resolved; Candidate maintains their status.
