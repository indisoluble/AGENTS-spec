# Working in Evaluation

For the purpose of Evaluation, its responsibilities and the limits of its conclusions, start with [`05-evaluation/README.md`](../README.md).

## Run and assess evaluations

| Task | Where to start |
| --- | --- |
| Find a case, its criteria and any required human review | [`05-evaluation/docs/running-and-reviewing.md` § Registered evaluations](running-and-reviewing.md#registered-evaluations) |
| Prepare the environment and check the evaluator without a model | [`05-evaluation/docs/running-and-reviewing.md` § Setup and running evaluations](running-and-reviewing.md#setup-and-running-evaluations) · [`05-evaluation/docs/running-and-reviewing.md` § Run offline checks](running-and-reviewing.md#run-offline-checks) |
| Run a live case or the suite | [`05-evaluation/docs/running-and-reviewing.md` § Authentication and credential lifetime](running-and-reviewing.md#authentication-and-credential-lifetime) · [`05-evaluation/docs/running-and-reviewing.md` § Run a case or the suite](running-and-reviewing.md#run-a-case-or-the-suite) |
| Interpret a result or investigate missing judgments | [`05-evaluation/docs/running-and-reviewing.md` § Outcomes and exit codes](running-and-reviewing.md#outcomes-and-exit-codes) · [`05-evaluation/docs/running-and-reviewing.md` § Investigate a failure or incomplete result](running-and-reviewing.md#investigate-a-failure-or-incomplete-result) |
| Locate evidence and apply a rubric | [`05-evaluation/docs/running-and-reviewing.md` § Retained evidence](running-and-reviewing.md#retained-evidence) · [`05-evaluation/docs/running-and-reviewing.md` § Response presence and human review](running-and-reviewing.md#response-presence-and-human-review) |
| Revisit a result or preserve a conclusion | [`05-evaluation/docs/running-and-reviewing.md` § Identify the Candidate and evaluator used](running-and-reviewing.md#identify-the-candidate-and-evaluator-used) · [`05-evaluation/docs/running-and-reviewing.md` § Preserve evidence and conclusions](running-and-reviewing.md#preserve-evidence-and-conclusions) |

## Understand and maintain the evaluator

| Task | Where to start |
| --- | --- |
| Follow a case through the evaluator | [`05-evaluation/docs/framework-design.md`](framework-design.md) · [`05-evaluation/docs/framework-design.md` § Scope-discipline walkthrough](framework-design.md#scope-discipline-walkthrough) |
| Distinguish live evaluation, offline tests and sandbox checks | [`05-evaluation/docs/framework-design.md` § What each verification path establishes](framework-design.md#what-each-verification-path-establishes) |
| Find a requirement and check how the evaluator meets it | [`05-evaluation/README.md` § Evaluator requirements](../README.md#evaluator-requirements) · [`05-evaluation/docs/maintaining-evaluator.md` § Verify the current evaluator](maintaining-evaluator.md#verify-the-current-evaluator) |
| Verify the selected contract, workspace copies and retained evidence | [`05-evaluation/docs/maintaining-evaluator.md` § Check Candidate selection and binding](maintaining-evaluator.md#check-candidate-selection-and-binding) |
| Develop or revise a definition | [`02.1-acceptance/docs/maintaining-acceptance.md`](../../02.1-acceptance/docs/maintaining-acceptance.md) · [`03.1-conformance/docs/maintaining-conformance.md`](../../03.1-conformance/docs/maintaining-conformance.md) · [`03.1-conformance/docs/README.md` § Working with the provisional cases](../../03.1-conformance/docs/README.md#working-with-the-provisional-cases) |
| Integrate a definition or revise the suite | [`05-evaluation/docs/maintaining-evaluator.md` § Develop and maintain an integration](maintaining-evaluator.md#develop-and-maintain-an-integration) · [`05-evaluation/docs/maintaining-evaluator.md` § Add a registration](maintaining-evaluator.md#add-a-registration) · [`05-evaluation/docs/maintaining-evaluator.md` § Change a registration](maintaining-evaluator.md#change-a-registration) |
| Check an engine interface or follow a change into the suite | [`engine/docs/framework-design.md` § Interfaces used by scenarios and substitutes](../../engine/docs/framework-design.md#interfaces-used-by-scenarios-and-substitutes) · [`engine/docs/maintaining-engine.md`](../../engine/docs/maintaining-engine.md) · [`05-evaluation/docs/maintaining-evaluator.md` § Check the effects of engine changes](maintaining-evaluator.md#check-the-effects-of-engine-changes) |

## Decisions and proposals

- For the package hierarchy, test responsibilities and documentation ownership, see [`05-evaluation/docs/framework-design.md` § Architecture decisions](framework-design.md#architecture-decisions).
- For the agent command policy and its verification limits, see [`engine/docs/framework-design.md` § Restrictive evaluation-agent command permissions](../../engine/docs/framework-design.md#restrictive-evaluation-agent-command-permissions) · [`engine/docs/framework-design.md` § Agent execution](../../engine/docs/framework-design.md#agent-execution).
- For the scope of the deferred proposals, see [`05-evaluation/docs/framework-design.md` § Deferred proposals for containers and continuous integration](framework-design.md#deferred-proposals-for-containers-and-continuous-integration).
