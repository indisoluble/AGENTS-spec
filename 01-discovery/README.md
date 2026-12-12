# 01 — Discovery

Discovery is the behavior-driven development (BDD) practice of exploring what a system could do. It uses concrete examples to understand user needs, identify behavioral rules and clarify the scope of the work.

AGENTS-spec applies this practice to developing an operating contract (`AGENTS.md`) that steers the behavior of coding agents. The purpose of Discovery is to understand the needs of people requesting changes from coding agents and determine which behaviors the contract should promote. The requester decides product outcomes and priorities.

As established in the shared methodology, you can explore desired behavior individually or collaboratively. When working collaboratively, establish a shared understanding of the desired behavior and resolve consequential differences in interpretation. Choose a working format appropriate to the circumstances. [`docs/methodology.md` § Discovery (01)](../docs/methodology.md#discovery-01)

## Exploring desired behavior

User needs, established objectives, observations and feedback from engineering work provide the basis for Discovery.

Use concrete examples and counterexamples to explore which behaviors are desirable, under what conditions they apply and which exceptions are necessary. Exploring these situations helps identify the following.

- Behavioral rules and their scope.
- Assumptions and conflicting expectations.
- Alternative behaviors and their consequences.
- Questions requiring further investigation or a product decision.

Consider the feasibility of the proposed behavior and how it could be evaluated. These considerations help clarify what is wanted without prematurely selecting how the operating contract will achieve it.

## Discovery outputs

Discovery records preserve the following product knowledge.

- Product objectives, priorities and rationale.
- Proposed behavior and exploratory examples.
- Unresolved product questions.
- Requester conclusions and their applicable conditions and qualifications.

A requester conclusion can settle a product question while acceptance of the requirement is still pending. An example retained in Discovery can illustrate that conclusion and still be a proposal. Formulation draws on this knowledge to specify intended behavior. The requester's decision determines which requirements, constraints and examples the accepted specification covers.

Discovery is iterative. Feedback from subsequent engineering work may reveal new needs, expose ambiguities or provide grounds for reconsidering previous conclusions. Preserve the relevant observations, conditions and evidence limitations when incorporating such feedback.

## Documentation

The supporting documentation explains how to explore behavior, consolidate what was learned and maintain objectives, proposed rules and their related knowledge. [`01-discovery/docs/README.md`](docs/README.md)

The intended organization groups knowledge by objective and by proposed rule. Until the deliverables review, use the following records to find the existing knowledge.

| Deliverable | Content |
| --- | --- |
| [`01-discovery/deliverables/objectives-and-rationale.md`](deliverables/objectives-and-rationale.md) | Product objectives, priorities and rationale. |
| [`01-discovery/deliverables/open-questions.md`](deliverables/open-questions.md) | Unresolved product questions and recorded requester conclusions. |
| [`01-discovery/deliverables/example-coverage.md`](deliverables/example-coverage.md) | Catalog of proposed behavioral examples by subject and stable identifier. |
