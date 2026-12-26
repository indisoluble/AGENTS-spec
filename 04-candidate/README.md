# 04 — Candidate

Once we know how we want coding agents to behave and have chosen a solution, how do we turn it into something people can install and agents can use?

In AGENTS-spec, Candidate develops the reusable operating contract (`AGENTS.md`), the tool integrations that make it available to agents and the guides that help people adopt it in their projects.

The contract expresses the solution in natural language. Wording and placement influence how people and agents interpret an instruction. For instance, placing a duty only in a section on planning can suggest that it ends when planning does, even if it applies throughout the task.

## Realize the selected solution

Design specifies the complete solution, including how its mechanisms work together and where it relies directly on an accepted requirement or constraint. You can consult Formulation for the applicable requirements, constraints and examples. If the solution leaves a requirement unaddressed, take the question back to Design. [`03.0-design/README.md` § Design outputs](../03.0-design/README.md#design-outputs) · [`02.0-formulation/README.md` § Formulation outputs](../02.0-formulation/README.md#formulation-outputs)

Candidate uses one principal practice to develop and maintain the whole package. Within the work the requester authorizes, choose how to express each instruction so the agent can apply it when needed. Check that the instructions together preserve the selected solution, including its exceptions, and that the supporting files make the contract usable.

Candidate contributes to Automation in behavior-driven development (BDD). Acceptance defines how to check the requirements and constraints. Conformance determines what else to check for the selected solution. For each part, contributors establish the applicable expectations and criteria before realization. Candidate works incrementally from Design, independently of the evaluation definitions. [`docs/methodology.md` § Test-first iteration](../docs/methodology.md#test-first-iteration)

Comparing the instructions with Design can establish whether they faithfully express the solution. A tool might still load only part of the contract, or an agent might overlook a qualification. Assessing effectiveness requires evidence of how agents act under the relevant conditions.

Evaluation runs checks against a particular version of the contract and assesses the evidence. Use its findings to correct or simplify the realization or to reconsider the solution with Design. A passing check alone cannot establish general effectiveness.

## Candidate outputs

Candidate stages five files in [`04-candidate/deliverables/`](deliverables/). The contract itself must supply the complete operating instructions. The two tool bridges and two guides add no operating duties. Consumers must be able to adopt and use the package independently of AGENTS-spec.

The plan is to distribute all five files from a separate repository once the product is stable, valid and complete. Distribution remains unimplemented. Adopters install `AGENTS.md` at the project root and add the bridges their tools need. They can consult both guides without installing them or replacing their project's README.

Candidate records each file's role in adoption, explains how to verify delivery and tracks known defects and their resolution. Product acceptance and permission to release remain separate requester decisions, regardless of staging or evaluation results.

## Documentation

The supporting documentation explains how to develop, verify and revise the package and investigate findings. [`04-candidate/docs/README.md`](docs/README.md)

| Staged file | Purpose |
| --- | --- |
| [`04-candidate/deliverables/pre_AGENTS.md`](deliverables/pre_AGENTS.md) | Defines how coding agents work with the people requesting changes. |
| [`04-candidate/deliverables/pre_CLAUDE.md`](deliverables/pre_CLAUDE.md) | Imports the contract for Claude Code. |
| [`04-candidate/deliverables/pre_copilot-instructions.md`](deliverables/pre_copilot-instructions.md) | Directs GitHub Copilot to read and follow the contract. |
| [`04-candidate/deliverables/pre_README.md`](deliverables/pre_README.md) | Explains setup, precautions and first use. |
| [`04-candidate/deliverables/pre_README-powerusers.md`](deliverables/pre_README-powerusers.md) | Illustrates the contract in use and explains how to check adoption. |
