# 04 — Candidate

Candidate turns the solution specified by Design into an operating contract that coding agents can follow and people can understand. Contributors also develop the tool integrations and guides that make the contract usable in an existing project.

Suppose a check fails, the agent edits the code and a retry succeeds before the agent reports the failure. Which revision did the failed check examine? In this hypothetical example, Design requires the agent to capture the revision when each check starts and preserve the association until the result is reported. On its own, “Include the revision in the report” would allow the agent to look it up after the edit, when a different revision might be in view.

In a natural-language contract, even a precise instruction can be easy to miss. An agent needs the capture instruction when starting a check. A later instruction to summarize results by check name could obscure which revision failed. Contributors have to make these relationships clear while keeping the contract compact enough to load alongside project instructions.

## Realize the selected solution

Candidate's single principal practice covers initial development and maintenance of the whole package. Design specifies the mechanisms, how they fit together and where the solution relies directly on an accepted provision. Contributors can consult Formulation for the applicable requirements, constraints and examples. If the solution overlooks a requirement, Design must address the gap. If the required outcome is unclear, the question belongs with Formulation. [`docs/architecture.md` § Design and realization](../docs/architecture.md#design-and-realization)

People work individually or together, with or without AI assistance. The requester alone makes engineering decisions. When authorized to implement the solution, contributors can choose wording, placement and emphasis wherever the solution leaves them open. Even less explicit wording can work if it preserves the solution, required behavior, readability, usability and applicable constraints.

Candidate contributes to Automation in behavior-driven development (BDD). The project establishes what to check before contributors realize the relevant part of the solution. Contributors work incrementally from the selected solution, independently of the evaluation definitions. Feedback from Evaluation can reveal where an agent overlooked an instruction or where a simplification may have lost an important qualification.

Comparing the files with Design can establish whether they faithfully express the solution. A tool might still load only part of the contract. In the example, naming the right revision in the report tells us little about when the agent obtained it. Demonstrating effectiveness requires evidence that the instructions help elicit the intended behavior under relevant conditions.

Evaluation assesses that evidence. Contributors use the findings to correct or refine the realization and to recognize limits on what it can achieve. If the agent has no way to learn the revision until the check ends, no wording can enable capture at the start. Design needs to know about that limitation.

## The consumer package

Candidate stages five files in [`04-candidate/deliverables/`](deliverables/). The contract must supply the complete operating instructions. The two tool bridges import it or direct a tool to follow it. The adoption guide explains setup and first use. The practical guide shows how the contract works in particular situations. Neither the bridges nor the guides add operating duties. Consumers must be able to use the package without this engineering repository.

The plan is to distribute all five files from a separate repository once the product is stable, valid and complete. Distribution remains unimplemented. Adopters install `AGENTS.md` at the project root and add the bridges their tools need. They can consult the guides without installing them or replacing their project's README. Neither staging nor a passing evaluation establishes product acceptance or permission to release.

Candidate maintains the mapping from staged files to their roles in adoption, explains how to check delivery and tracks realization defects and their resolution. For practical guidance, see [`04-candidate/docs/README.md`](docs/README.md). The staged contract and adoption guide are [`04-candidate/deliverables/pre_AGENTS.md`](deliverables/pre_AGENTS.md) and [`04-candidate/deliverables/pre_README.md`](deliverables/pre_README.md).
