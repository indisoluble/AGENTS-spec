# How the integrated evaluator works

The current evaluator gives each case a disposable workspace. It can grade the agent's changes after removing that workspace because it keeps observations in memory. It also attempts to save evidence outside the workspace so you can assess the run later. [Scope-discipline walkthrough](#scope-discipline-walkthrough)

## What the suite connects

- **Definitions** specify the conditions to exercise and how to judge what happens. Each case specification explains the assessment and its limits. The scenario module supplies the prompt, the initial files (the fixture), the automated checks and any human review rubric. [`05-evaluation/docs/running-and-reviewing.md` § Registered evaluations](running-and-reviewing.md#registered-evaluations)
- **Evaluation's command-line interface (CLI)** selects and orders cases, binds them to the staged Candidate and configures execution and capture. It reports results and identifies outstanding human judgments. [`05-evaluation/deliverables/evaluation/__main__.py`](../deliverables/evaluation/__main__.py)
- **The shared engine** provides workspace, process, observation and evidence facilities. It connects the execution function supplied by the CLI to Pydantic Evals, the library that runs the task and applies the automated checks. [`engine/runtime/`](../../engine/runtime/) · [`engine/docs/framework-design.md` § Interfaces used by scenarios and substitutes](../../engine/docs/framework-design.md#interfaces-used-by-scenarios-and-substitutes)

The CLI imports both the definitions and the engine. Scenario modules use engine interfaces. The shared runtime imports no scenario. The engine, its documentation and its tests must work with every numbered stage absent. [`docs/architecture.md` § Direction of stage references](../../docs/architecture.md#direction-of-stage-references)

The CLI registers the engine's infrastructure smoke case and nine behavioral cases maintained provisionally by Conformance. Some behavioral criteria still depend on Candidate clauses and some rubrics on Evaluation's evidence layout and review procedures. These exceptions permit no new dependencies. [`engine/smoke.py`](../../engine/smoke.py) · [`03.1-conformance/deliverables/coverage.md` § Remaining dependency exceptions](../../03.1-conformance/deliverables/coverage.md#remaining-dependency-exceptions)

The behavioral cases were deliberately selected, so generalizing from them risks selection bias. Their clause-based criteria can reproduce omissions in the contract. The suite currently includes no independently derived Acceptance definitions. [`02.1-acceptance/deliverables/coverage.md`](../../02.1-acceptance/deliverables/coverage.md)

## How a case runs

### Selection and setup

You can select one registered case or `all`. The CLI defaults to smoke and rejects unknown selections before launch. With `all`, it runs cases in registration order and completes each case's cleanup before starting the next. It continues after ordinary failures and stops on [interruption](#interruption-and-cleanup). [E12](../deliverables/requirements/suite-execution-and-results.md#e12) · [E15](../deliverables/requirements/suite-execution-and-results.md#e15)

Each `CaseConfig` in `registered_cases()` connects the selection name to a scenario's fixture and a function that builds its dataset. The entry also specifies whether to observe the workspace, save a rubric or run further checks on the edited project. For each selected case, `run_case()` creates a separate evidence directory and saves any rubric there, outside the agent's workspace and prompt. [`05-evaluation/docs/maintaining-evaluator.md` § How a registration works](maintaining-evaluator.md#how-a-registration-works)

The CLI then calls the selected factory to build a fresh Pydantic **`Dataset`**. Each dataset here contains one **`Case`** and the evaluators that grade it. The case holds the prompt and, where needed, an expected output. Its internal name can differ from the CLI selection.

The CLI passes the dataset, fixture, contract reader and execution function to the engine's `evaluate()`. The engine gives Pydantic a **task** to call with the prompt. The task prepares the workspace and calls the execution function with the prompt and workspace path. [`engine/runtime/evaluation.py`](../../engine/runtime/evaluation.py)

### Contract injection and fixture inputs

Evaluation locates [`04-candidate/deliverables/pre_AGENTS.md`](../../04-candidate/deliverables/pre_AGENTS.md) relative to the stage. Its reader caches the exact bytes on the first successful read during task setup. A failed read causes a task failure before launch. The next case can try again. Once bound, the bytes stay the same throughout `all`, even if the source changes. A new invocation reads afresh.

The engine's `prepare_workspace()` writes the supplied bytes unchanged as root `AGENTS.md` in a fresh workspace, then adds the registration's fixture files. Even an empty mapping leaves the contract in place. This path exercises neither bridge loading nor behavior without the contract. The engine owns path validation, injection and the separate smoke helper's defaults. [`engine/docs/framework-design.md` § Contract injection and fixture inputs](../../engine/docs/framework-design.md#contract-injection-and-fixture-inputs)

The launcher hashes and saves the initial workspace copy. Its hash identifies only the injected contract. For durable-finding-review, the grader uses the same trusted reader to check the initial observation. Two snapshots with identical but incorrect contract bytes still indicate a setup problem. If setup was correct and the final contract differs, the preservation check fails. [`03.1-conformance/deliverables/cases/durable-finding-review.md` § Automated assessment](../../03.1-conformance/deliverables/cases/durable-finding-review.md#automated-assessment) · [`05-evaluation/docs/maintaining-evaluator.md` § Check Candidate selection and binding](maintaining-evaluator.md#check-candidate-selection-and-binding)

### Agent execution and observation

The CLI's execution function calls `run_codex()` with the selected model, reasoning effort, authentication profile and agent timeout. The launcher takes an initial snapshot for behavioral cases. For every case, it saves the contract, any initial `message.txt` and the prompt before launch. A failed initial write prevents agent launch. During later evidence retention the launcher reports write failures alongside any primary error and attempts the remaining independent writes. [E9](../../engine/requirements/evidence-and-capture.md#e9) · [`engine/runtime/codex.py`](../../engine/runtime/codex.py)

The launcher checks prerequisites, including ChatGPT login in the dedicated profile, and excludes API-key overrides and personal configuration. It invokes `codex exec` once and streams events and diagnostics to the evidence directory. A zero exit status alone is insufficient. The event log must show a completed turn and no failed turn.

A separate command-permission profile specifies workspace reads and writes, limited runtime reads and no command networking. The launcher disables approval escalation. Both the Python evaluator and the parent client that communicates with the provider operate outside that sandbox. The engine documents platform exceptions and the limits of enforcement evidence. [`engine/docs/framework-design.md` § Agent execution](../../engine/docs/framework-design.md#agent-execution)

After agent process-group cleanup, even on timeout or interruption, the launcher attempts final capture and retention. It returns an **`ExecutionResult`** holding the status, any error and the available observations. [`engine/docs/framework-design.md` § Observation and capture boundaries](../../engine/docs/framework-design.md#observation-and-capture-boundaries)

- **Behavioral cases** use initial and final snapshots. The engine uses standard Python filesystem operations to record exact bytes, modes and link targets. Graders use this captured state without reopening paths or relying on a text summary. An observed deletion can fail an assertion. A missing snapshot is an infrastructure error. Snapshots cannot reveal reverted edits or activity outside the workspace. The launcher attempts to retain manifests and regular-file copies independently. [E24](../../engine/requirements/evidence-and-capture.md#e24) · [E19](../deliverables/requirements/workspace-and-observation.md#e19) · [E20](../deliverables/requirements/workspace-and-observation.md#e20)
- **Smoke** grades the returned file contents without workspace snapshots. Missing output fails the assertion. Non-regular output causes an execution error. [`engine/cases/smoke.md` § Automated assessment](../../engine/cases/smoke.md#automated-assessment)
- **Rubric presence** enables both pending-review reporting and separate capture of the final response outside the workspace. The CLI cannot request that capture independently. Smoke and scope-discipline use only the event log for messages. The automated assertion checks presence alone. A blank response fails it. Missing required capture is an infrastructure error. [`engine/docs/framework-design.md` § Response-presence assessment](../../engine/docs/framework-design.md#response-presence-assessment)

### Functional checks before workspace removal

Only independent-execution and contract-change-followthrough add a `check_execution` step. The CLI calls it after the launcher returns, while the workspace still exists. The scenario supplies the evaluator's scripts, their order, required files and a timeout. The engine's `run_checks()` uses the final snapshot to determine eligibility. It runs eligible checks sequentially on the edited files and attaches their results to the `ExecutionResult`. It attempts to retain check evidence and reasons for skips separately from the agent execution record. [E33](../deliverables/requirements/suite-execution-and-results.md#e33) · [E34](../deliverables/requirements/evidence-and-capture.md#e34)

An agent execution error skips all functional checks. If inspection shows that a required file is absent or non-regular, the engine skips the affected check. When graded, that observation or a completed nonzero exit fails the corresponding assertion. The scenario can add criteria to the engine's `check_assertion()` result. Incomplete observations, launcher errors, timeouts and evidence-write failures are infrastructure errors. [`engine/runtime/functional_checks.py`](../../engine/runtime/functional_checks.py)

The engine requests a separate read-only, network-disabled sandbox for each check, without authentication or an unsandboxed fallback. Host reads remain possible. These checks cannot establish what validation the agent performed. [`engine/docs/framework-design.md` § Functional-check execution](../../engine/docs/framework-design.md#functional-check-execution)

### Grading after cleanup

The task returns the `ExecutionResult` on completion or raises `ExecutionError` for an error status. The engine removes the workspace as the task exits, including on exceptions. A failed task receives no grade. On success, Pydantic gives each **`Evaluator`** an **`EvaluatorContext`** containing the result (`ctx.output`) and any expected output (`ctx.expected_output`).

Each evaluator's `evaluate(ctx)` returns a Boolean or a value with an explanation (`EvaluationReason`) for one named assertion. A false assertion records a judgment. An evaluator exception leaves that judgment unresolved while other assertions can still have results. Pydantic collects graded cases, assertions, reasons and failures in an **`EvaluationReport`**.

### Scope-discipline walkthrough

You select `scope-discipline`. The CLI pairs the greeting task and fixture with the staged contract. The engine captures the initial workspace. Suppose the agent changes the greeting as requested and also fixes an unrelated typo. Once the agent process group stops, the engine captures both edits.

After workspace removal, Pydantic gives both graders the same observations. One confirms the greeting change against the expected output. The other applies the scenario's scope rule through the engine's comparison helper and detects the extra edit. The CLI reports one pass and one failure, each with its reason. Neither judgment needs a functional check or human review. [`03.1-conformance/deliverables/cases/scope-discipline.md`](../../03.1-conformance/deliverables/cases/scope-discipline.md) · [`03.1-conformance/deliverables/conformance/scope.py`](../../03.1-conformance/deliverables/conformance/scope.py)

### Reports and human assessment

The engine returns the `EvaluationReport` to the CLI, where `write_report()` prints the results formatted by Pydantic and attempts the text and JSON reports independently. The detailed JSON separates assertion values from reasons. The evidence inventory defines what the suite must attempt to retain under [E8](../deliverables/requirements/evidence-and-capture.md#e8). [`05-evaluation/docs/running-and-reviewing.md` § Retained evidence](running-and-reviewing.md#retained-evidence)

The CLI derives the case outcome and combines case results in priority order, with infrastructure errors first, then assertion failures, pending human review and finally success. A report write failure can therefore override a printed pass. [E11](../deliverables/requirements/suite-execution-and-results.md#e11) · [`05-evaluation/docs/running-and-reviewing.md` § Outcomes and exit codes](running-and-reviewing.md#outcomes-and-exit-codes)

**The CLI aggregates only the assertions it receives.** It treats an empty list of graded cases as an error but never checks the returned assertion names against the required set. In the walkthrough, a report containing only a successful greeting judgment could therefore yield success with scope unverified. [E13](../deliverables/requirements/suite-execution-and-results.md#e13) still requires both judgments.

Once the evidence directory exists, the CLI can fall back to a short failure report if setup or reporting raises an exception. Both JSON formats identify the selected case under [E14](../deliverables/requirements/suite-execution-and-results.md#e14). For rubric cases, both preserve the pending-review flag even when another outcome takes precedence. If directory creation itself fails, the CLI returns an error before either reporting path and gives no pending-review notice.

A qualified person applies the retained rubric to the evidence to assess meaning and conduct. The CLI collects no human verdict. [E26](../deliverables/requirements/suite-execution-and-results.md#e26) · [`05-evaluation/docs/running-and-reviewing.md` § Response presence and human review](running-and-reviewing.md#response-presence-and-human-review) · [`05-evaluation/README.md` § From results to conclusions](../README.md#from-results-to-conclusions)

### Interruption and cleanup

Pydantic runs the synchronous task on a worker thread. Python handles signals on the main thread, where raising an exception would leave the worker running. During the case sequence, the CLI uses the engine's `cancellation_signals()` to turn SIGINT and SIGTERM into a shared event and restore the previous handlers on exit. The CLI passes the event to the launcher and optional checks.

The engine's `run_process()` checks the event while waiting for prerequisites, the agent or a functional check. It stops the launched process group on return or exception. Descendants that escape the group can survive. The agent timeout does not bound the whole command. Cancellation does not immediately interrupt snapshots, evidence writes or grading. [`engine/runtime/process.py`](../../engine/runtime/process.py) · [`engine/docs/framework-design.md` § Deadlines and cleanup](../../engine/docs/framework-design.md#deadlines-and-cleanup)

The CLI checks for cancellation before each case and at the end of the sequence. Detected interruption takes precedence over all other outcomes. If `run_case()` detects cancellation after writing a report and the report has no task failures, it calls `report_failure()`. The short failure report can overwrite `report.json`, removing assertion values and reasons from that file. Simulated cancellation demonstrated this risk. Live occurrence remains unverified. [E21](../deliverables/requirements/evidence-and-capture.md#e21) still applies. [`05-evaluation/docs/running-and-reviewing.md` § Investigate a failure or incomplete result](running-and-reviewing.md#investigate-a-failure-or-incomplete-result)

## What each verification path establishes

- **Live evaluation** runs the real Codex client with the selected Candidate and consumes subscription allowance. Registered smoke checks that integration. The behavioral cases provide evidence about the agent on that run. An automated pass cannot establish general compliance, whether the contract caused the behavior or whether human review occurred. [`05-evaluation/docs/running-and-reviewing.md` § What a run can establish](running-and-reviewing.md#what-a-run-can-establish)
- **Offline verification** uses controlled inputs without a model. Engine tests exercise reusable mechanisms. The standalone smoke demonstration uses a synthetic contract and a substitute that performs the edit. Definition tests check fixtures and grading. Evaluation tests supply substitute execution functions and exercise the CLI against a fake Codex executable. For example, the engine tests check the configured permissions and an integrated test checks the arguments the fake client receives. They leave authenticated integration, sandbox enforcement and live behavior unverified. [`05-evaluation/docs/running-and-reviewing.md` § Run offline checks](running-and-reviewing.md#run-offline-checks)
- **Sandbox verification** depends on the environment. The opt-in probe uses the installed CLI without a login to exercise filesystem and network restrictions for evaluator-owned checks. The evaluated agent's command profile needs separate enforcement evidence. [`engine/docs/framework-design.md` § Functional-check execution](../../engine/docs/framework-design.md#functional-check-execution) · [`engine/docs/framework-design.md` § Agent execution](../../engine/docs/framework-design.md#agent-execution)

Test ownership follows the boundary exercised. For example, [E18](../../03.1-conformance/deliverables/cases/scope-discipline.md#e18) is an established requirement whose placement with the scope case is provisional. Conformance tests the comparison locally. Evaluation checks the integrated judgments and reporting. [`05-evaluation/docs/maintaining-evaluator.md` § Check the effects of engine changes](maintaining-evaluator.md#check-the-effects-of-engine-changes)

**Mixed responsibilities.** Some case-aware runtime and scenario tests remain provisionally in Evaluation. For requester-guidance ([E25](../deliverables/requirements/suite-execution-and-results.md#e25)), independent-execution ([E32](../deliverables/requirements/suite-execution-and-results.md#e32)) and assumption-disclosure ([E35](../deliverables/requirements/suite-execution-and-results.md#e35)), grading tests share dependencies with CLI tests. The fake executable and CLI harness belong to the integration. If repartitioning is authorized, examine each mixed purpose individually and preserve an executable route for it before accepting a permanent owner. Reassignment is complete only when each mixed item has an accepted permanent owner and its original verification routes still execute.

## Architecture decisions

The engine maintains the decision on agent permissions and the technical references for Codex and Pydantic Evals. [`engine/docs/framework-design.md` § Restrictive evaluation-agent command permissions](../../engine/docs/framework-design.md#restrictive-evaluation-agent-command-permissions) · [`engine/docs/framework-design.md` § Technical references](../../engine/docs/framework-design.md#technical-references)

### Evaluation framework package and verification hierarchy

**Context.** Flat code and test trees obscured the boundary between scenario policy and shared execution. One module combined 13 cross-scenario CLI checks with 24 case-specific tests. Imports between test modules made discovery load two modules under two names each, although no test ran twice.

**Decision.** After comparing alternatives and reviewing an incremental migration plan, the requester chose to separate CLI composition, shared execution, scenario policy and test substitutes. Keep each scenario together and make reuse between scenarios explicit. The original hierarchy gave each scenario one definition module and one test module covering both grading and the CLI. Cross-scenario CLI tests belonged with runtime tests.

Documenting the flat layout would have avoided moves but left the ambiguity. Grouping scenarios alone would leave tests distinguishable only by filename. An `infrastructure/` group for shared tests would leave the runtime mixed with the entry point and name the same responsibility differently. A directory per scenario would add a level for a single file. Keep a component in one module until several independently meaningful files justify a directory.

The fake executable and CLI harness belong outside production. The harness supplies the fake to CLI tests. Tests installing it as a sandbox command can locate it directly without a shared path constant or the harness. Moving the standalone smoke and probe into subpackages would have broken their documented commands.

**Status.** The separation of responsibilities remains **Accepted**. The original `evals` package became `evaluations` and then `deliverables`. [DEC-007 — Stage deliverables and the Candidate staging exception](../../docs/decisions/DEC-007-stage-deliverables-and-the-candidate-staging-exception.md#dec-007--stage-deliverables-and-the-candidate-staging-exception)

The seven-stage migration **superseded** the old package placement, direct contract lookup by the runtime and durable-finding grader, and the convention of one test module per scenario. Code now spans `engine`, `conformance` and `evaluation`. Evaluation [supplies the same contract reader](#contract-injection-and-fixture-inputs) to both consumers. Verification follows the [responsibility exercised](#what-each-verification-path-establishes). [DEC-012 — Seven-stage pipeline and shared evaluation engine](../../docs/decisions/DEC-012-seven-stage-pipeline-and-shared-evaluation-engine.md#dec-012--seven-stage-pipeline-and-shared-evaluation-engine)

**Consequences.** Absolute package-qualified imports and the documented discovery roots avoid loading modules twice. For example, the two bounded-inquiry suites share values through [`03.1-conformance/deliverables/conformance/tests/inquiry_data.py`](../../03.1-conformance/deliverables/conformance/tests/inquiry_data.py) without importing one test module into another.

Moves require coordinated changes to imports, mock targets, subprocess imports and working directories, paths to the contract and fake executable, and documentation links. Internal paths carry no compatibility obligation without a documented contract or demonstrated consumer. Aliases and re-exports would have hidden stale imports.

Preserve the documented CLI, execution callable and result semantics, `smoke.evaluate` helper, and standalone smoke and probe entry points. Grading semantics and [E1–E40](../README.md#evaluator-requirements) still apply. `_check_process.py` must remain beside `functional.py` because the launcher locates it by position. Adding a scenario affects the definition, registration, tests, fake responses and suite-wide expectations. [`05-evaluation/docs/maintaining-evaluator.md` § Add a registration](maintaining-evaluator.md#add-a-registration) · [`05-evaluation/docs/running-and-reviewing.md` § Run offline checks](running-and-reviewing.md#run-offline-checks)

### Evaluation documentation by maintenance responsibility

**Accepted.** On 15 November 2026 the requester superseded the choice to keep evaluation documentation in one guide. That guide kept criteria, execution and evidence together but mixed the work of operators, case maintainers and framework maintainers. The change concerned documentation alone. [DEC-001 — Integrated engineering architecture with focused detailed owners](../../docs/decisions/DEC-001-integrated-engineering-architecture-with-focused-detailed-owners.md#dec-001--integrated-engineering-architecture-with-focused-detailed-owners)

The split initially kept cases beside evaluator requirements. Reciprocal links connected them to operations, evidence and the framework lifecycle. Readers could start with their own task, at the cost of maintaining links and checking related accounts together to avoid missing qualifications.

Under the seven-stage allocation, Evaluation links to the definition and engine owners. The case inventory leads to criteria, and the lifecycle explains when evidence becomes available. Interpret earlier runs using the contract, fixture, criteria, rubric and evidence from those runs. [DEC-013 — Ownership of integrated evaluator requirements](../../docs/decisions/DEC-013-ownership-of-integrated-evaluator-requirements.md#dec-013--ownership-of-integrated-evaluator-requirements)

**Verification of the machinery.** The seven-stage migration used an inventory to preserve verification when tests moved or split between owners. Listing both successor files could suggest that both tested the same behavior. The requester chose to retire that duplicate account. Requirements specify what the evaluator must do. Tests ordinarily show the conditions and expected outcomes. The maintenance guide explains how to verify the integration and what the tests alone cannot establish. Verification obligations, traceability and coverage responsibilities remain in force. [`05-evaluation/docs/maintaining-evaluator.md` § Verify the current evaluator](maintaining-evaluator.md#verify-the-current-evaluator)

## Deferred proposals for containers and continuous integration

The requester intends to reconsider running evaluations in containers and using continuous integration (CI) when the project is substantially more mature. Neither proposal has been adopted or authorized for implementation. No schedule, maturity threshold or release condition has been set. Reconsideration carries no commitment to adoption.

The proposed container launcher was intended to preserve the execution interface and supply equivalent evidence without changing case definitions or graders. No architecture or technology has been selected for either proposal. For the current interface, see [`engine/docs/framework-design.md` § Interfaces used by scenarios and substitutes](../../engine/docs/framework-design.md#interfaces-used-by-scenarios-and-substitutes).
