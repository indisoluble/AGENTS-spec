# Writing engineering documentation

## Start with the reader's missing knowledge

Name a task and the point where the reader would have to guess. A designer might know which outcome to support but lack the constraint that ruled out a mechanism. A reviewer might know which check passed but lack the observation needed to interpret it. Start at the responsible stage entry point listed in [`docs/architecture.md` § Stage interfaces](architecture.md#stage-interfaces) and try to find that answer.

If the existing material still lets that reader complete the task correctly, it needs no edit for this purpose. If the answer exists but readers miss it, improve the route or the wording. If knowledge is missing, write the smallest addition that lets the reader proceed correctly. A new rule, interface, assumption, risk, or operating procedure can justify an update. Keep task-specific notes in working records. Preserve a finding in engineering documentation when it changes what a future reader needs to know.

## Choose a form that fits the task

Ask whether the reader needs to **do** something or **understand** something, then whether they are learning a skill or putting it to use. Apply the same questions to an existing passage that feels hard to follow. This is the [Diátaxis compass](https://diataxis.fr/compass/).

| Reader's need | Form | What to write |
| --- | --- | --- |
| Act while learning a skill | Tutorial | Guide a newcomer through a manageable first task. Give them a result they can recognize at each important step. |
| Act using an existing skill | How-to guide | Start from the maintainer's situation. Give the steps and choices needed to reach the intended result. |
| Look up facts to apply a skill | Reference | Give precise definitions, inputs, outputs, conditions, or exceptions where the reader can find them individually. |
| Build understanding while learning | Explanation | Connect the parts a reader already recognizes. Explain why they interact as they do and which trade-offs follow. |

A reader changing a scenario may need a short explanation at a decision point in a how-to. Keep it there if the reasoning is essential to the next step. Link to a separate explanation when its depth would interrupt the task. Improve the passage at hand before considering a broader reorganization. [Diátaxis workflow](https://diataxis.fr/how-to-use-diataxis/)

## Select the architectural concerns that matter

For an architectural question, identify the component or system in scope. Use the [arc42 overview](https://arc42.org/overview/) to look for a concern whose omission could lead to a wrong design, use, or assessment.

| What could the reader misunderstand? | Concerns to examine |
| --- | --- |
| Whom the system serves, what it must achieve, or which option is feasible | Goals, quality requirements and scenarios, constraints, solution strategy, and consequential decisions |
| Who is responsible for a result or where information crosses a boundary | Context and scope, building blocks and their interfaces, shared concepts, and terminology |
| What happens during use or failure, or where the software runs | Runtime interactions and deployment conditions |
| What could fail or become costly to maintain | Evidenced risks, technical debt, and the limits of accepted trade-offs |

For example, a maintainer changing an evaluator component may need its responsibility and dependencies ([`05-evaluation/docs/framework-design.md` § Responsibilities and dependency direction](../05-evaluation/docs/framework-design.md#responsibilities-and-dependency-direction)) plus the order of interactions during a run. If the framework already describes the interaction, point there. If a component-specific exception changes the order, document it at its owner. A component with no distinct deployment conditions needs no deployment section of its own. If a relevant condition is unknown, keep the uncertainty visible. The arc42 guidance distinguishes [component structure](https://docs.arc42.org/section-5/) from [runtime interactions](https://docs.arc42.org/section-6/).

## Choose the document boundary

Use the ownership and rationale conventions ([`docs/documentation.md` § Choosing the owner](documentation.md#choosing-the-owner)) before choosing a filename.

- Extend the existing owner when the reader, task, and reasons to update the material coincide. Create a focused document when a distinct task has no suitable owner. Split a document when parts serve independent tasks or change for different reasons.
- If accurate material is hard to locate, add or improve a question or task link in the nearest README. An index can route different audiences to the same owner.
- When a passage serves several readers, check which readers need the full definition and which need context for a particular task. Apply [`docs/documentation.md` § Choosing the owner](documentation.md#choosing-the-owner) before deciding whether to keep, shorten, or remove the passage.

Use verification appropriate to the document ([`docs/maintaining-documentation.md` § Verify the reader task](maintaining-documentation.md#verify-the-reader-task)) to judge whether the change resolves the original difficulty.

Use the ADR convention when deciding whether a lasting choice needs its own record. If arc42, Diátaxis or the ADR convention leaves a writing question open, use applicable engineering practice and resolve the choice with the responsible owner. [`docs/documentation.md` § Architecture, decisions, and guides](documentation.md#architecture-decisions-and-guides)
