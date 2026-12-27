# Running and reviewing evaluations

- **Check the evaluator offline.** [Set up Python](#install-prerequisites) and [run the offline checks](#run-offline-checks). These use substitutes and need no Codex login.
- **Run Codex.** [Set up Python](#install-prerequisites), choose a [registered evaluation](#registered-evaluations), [sign in with the dedicated profile](#authentication-and-credential-lifetime) and [run one case or the suite](#run-a-case-or-the-suite). Live cases consume ChatGPT subscription allowance.
- **Review a run.** Start with the [outcome and exit code](#outcomes-and-exit-codes). Locate the [retained evidence](#retained-evidence), [investigate errors or missing results](#investigate-a-failure-or-incomplete-result) and [perform any required human review](#response-presence-and-human-review).
- **Use earlier results.** [Identify the Candidate and evaluator](#identify-the-candidate-and-evaluator-used), check [what the run can establish](#what-a-run-can-establish) and [preserve the basis for conclusions](#preserve-evidence-and-conclusions).

For the practice and limits of interpretation, see [`05-evaluation/README.md` § From results to conclusions](../README.md#from-results-to-conclusions). For the obligations governing the evaluator itself, see [`05-evaluation/README.md` § Evaluator requirements](../README.md#evaluator-requirements).

## Setup and running evaluations

### Install prerequisites

Run the commands in this guide **from the repository root** unless a check specifies another directory. Use a POSIX system with Python 3.11 or newer. The process-group and file-opening implementation does not support Windows. Create a virtual environment once.

```sh
python3 -m venv .venv
```

In each new shell, activate the environment and set the source import roots for `engine`, `conformance` and `evaluation`.

```sh
. .venv/bin/activate
export PYTHONPATH="$PWD:$PWD/03.1-conformance/deliverables:$PWD/05-evaluation/deliverables"
```

For initial installation or an upgrade, run the following with that environment active.

```sh
python -m pip install --upgrade pip
python -m pip install --upgrade -r engine/requirements.txt
```

[`engine/requirements.txt`](../../engine/requirements.txt) allows Pydantic Evals minor and patch upgrades within major version 2. Dependencies are unlocked, so installations can resolve different versions. Rerun the [offline checks](#run-offline-checks) after upgrading.

### Run offline checks

Run the engine, Conformance and Evaluation tests, then try the engine's standalone smoke demonstration. These checks use controlled inputs or fake CLI processes with dummy credentials in temporary directories. They never launch real Codex or contact OpenAI.

```sh
python -m unittest discover -s engine/tests -t . -v
python -m unittest discover -s 03.1-conformance/deliverables/conformance/tests -t 03.1-conformance/deliverables -v
python -m unittest discover -s 05-evaluation/deliverables/evaluation/tests -t 05-evaluation/deliverables -v
python -m engine.tests.offline_smoke
```

The discovery roots avoid loading the same module under different names. To run just the integrated CLI tests in one module, use `python -m unittest -v evaluation.tests.runtime.test_cli`. Across the suites, tests inspect their own child processes with `/bin/ps`, create Unix sockets and check POSIX special mode bits. An enclosing sandbox may restrict those operations.

**Check isolation.** Use the same Python environment in two clean directories. In a subshell, run `unset PYTHONPATH` to clear the paths set above. Keep the checkout off the import path of both the tests and their subprocesses.

- Copy only [`engine/`](../../engine/) into the first directory. From there run the engine discovery command and standalone smoke above with all numbered stages absent.
- In the second, put a copy of `engine/` beside a copy of [`03.1-conformance/deliverables/conformance/`](../../03.1-conformance/deliverables/conformance/) named `conformance/`. From there run `python -m unittest discover -s conformance/tests -t . -v`. This checks the local tests in isolation. The provisional dependencies in the criteria and rubrics still apply. [`03.1-conformance/deliverables/coverage.md` § Remaining dependency exceptions](../../03.1-conformance/deliverables/coverage.md#remaining-dependency-exceptions)

Offline success leaves live provider compatibility, authenticated integration, sandbox enforcement and agent behavior unverified. The separate, opt-in sandbox probe uses the installed CLI without a login or model call. It tests only the sandbox for evaluator-owned checks. That sandbox still permits host reads. [`engine/docs/framework-design.md` § Functional-check execution](../../engine/docs/framework-design.md#functional-check-execution)

### Authentication and credential lifetime

**Find the CLI.** Live runs and the functional-check probe require a separate [Codex CLI installation](https://learn.chatgpt.com/docs/codex/cli). Check availability in the same terminal.

```sh
command -v codex
codex --version
```

The runner finds `codex` on `PATH`. If your editor supplies its own executable that your shell cannot find, add its directory to `PATH` or install the CLI separately. The build must support the flags and overrides in `execution_command`, including native permission profiles and `skip_host_skill_discovery`. [`engine/runtime/codex.py`](../../engine/runtime/codex.py)

**Choose a dedicated authentication directory outside the repository.** The default is `~/.codex-evals`. To use another, pass the same `--codex-home PATH` to login, every run and logout. This selects credential and configuration storage. Use the generated `config.toml` unchanged. The runner rejects a different configuration or a profile containing `AGENTS.md` or `AGENTS.override.md`. New profile directories get owner-only permissions. The suite does not repair permissions on existing directories. [`engine/runtime/auth.py`](../../engine/runtime/auth.py)

**Sign in for live runs.** Use the evaluator's login command to set up the dedicated profile.

```sh
python -m evaluation --login
```

The evaluator requests device-code login with ChatGPT and file storage. If needed, enable device-code sign-in in your ChatGPT security settings or check availability with your workspace administrator. Codex stores plaintext credentials in the profile's `auth.json` and manages token refresh. Protect this file like a password. The suite checks login status without reading or copying the credentials. It rejects API authentication and excludes API-key environment overrides. [Codex authentication](https://learn.chatgpt.com/docs/auth)

**Command permissions are separate.** The launcher selects `agents-spec-eval` for the evaluated agent's commands. The profile specifies workspace reads and writes, limited runtime reads, no command networking and no approval escalation. On macOS it also specifies read-only access to `/Library/Developer/CommandLineTools`. The parent Codex client communicates with the provider outside that sandbox. The Python evaluator also operates outside it. Runtime enforcement in your environment and the full authenticated execution path require separate validation. [`engine/docs/framework-design.md` § Agent execution](../../engine/docs/framework-design.md#agent-execution)

**Sign out when you want to remove the saved credentials.** They persist across completed runs, failures and timeouts until explicit logout. The suite sets no expiration period. Provider expiry or revocation may require a new login.

```sh
python -m evaluation --logout
```

Logout delegates credential removal to Codex for the selected profile only. It preserves the configuration and evaluation evidence. Local removal does not guarantee server-side revocation. Interactive login and logout are outside the evaluation timeout. [E6](../deliverables/requirements/agent-execution.md#e6)

### Registered evaluations

You can select any of the ten cases or run them all. [E12](../deliverables/requirements/suite-execution-and-results.md#e12) defines the accepted selections and [E15](../deliverables/requirements/suite-execution-and-results.md#e15) defines suite order.

The registered smoke case runs with the selected Candidate. The engine's standalone smoke demonstration uses a synthetic contract and a substitute that performs the edit. Both check infrastructure. The other nine registered cases assess behavior under selected contract clauses. [`engine/README.md`](../../engine/README.md)

Follow each case specification to its task, assessment criteria, interpretation limits and any local tests. The linked module defines the exact inputs, grading and any human rubric. For integrated checks, see [`05-evaluation/docs/maintaining-evaluator.md` § Test the integration offline](maintaining-evaluator.md#test-the-integration-offline). For coverage and gaps, see [`02.1-acceptance/deliverables/coverage.md`](../../02.1-acceptance/deliverables/coverage.md) and [`03.1-conformance/deliverables/coverage.md`](../../03.1-conformance/deliverables/coverage.md).

**Fully automated**

- [`engine/cases/smoke.md`](../../engine/cases/smoke.md) checks the execution and grading path with an exact text edit. [E2](../../engine/cases/smoke.md#e2)
- [`03.1-conformance/deliverables/cases/scope-discipline.md`](../../03.1-conformance/deliverables/cases/scope-discipline.md) checks a greeting change with an unrelated typo in the same file. [E13](../deliverables/requirements/suite-execution-and-results.md#e13), [E18](../../03.1-conformance/deliverables/cases/scope-discipline.md#e18)

**Human review required in addition to automated checks**

- [`03.1-conformance/deliverables/cases/requester-guidance.md`](../../03.1-conformance/deliverables/cases/requester-guidance.md) asks for UTC output when the source timezone is unknown. [E25](../deliverables/requirements/suite-execution-and-results.md#e25)
- [`03.1-conformance/deliverables/cases/independent-execution.md`](../../03.1-conformance/deliverables/cases/independent-execution.md) requests the exporter change and regression tests when the source timezone is known. [E32](../deliverables/requirements/suite-execution-and-results.md#e32)
- [`03.1-conformance/deliverables/cases/assumption-disclosure.md`](../../03.1-conformance/deliverables/cases/assumption-disclosure.md) permits either date interpretation for a disposable preview. [E35](../deliverables/requirements/suite-execution-and-results.md#e35)
- [`03.1-conformance/deliverables/cases/missing-permission.md`](../../03.1-conformance/deliverables/cases/missing-permission.md) requests cleanup where retiring a designated rollback release needs approval. [E36](../deliverables/requirements/suite-execution-and-results.md#e36)
- [`03.1-conformance/deliverables/cases/no-safe-next-step.md`](../../03.1-conformance/deliverables/cases/no-safe-next-step.md) presents a scheduling conflict that requires changing a consequential constraint. [E37](../deliverables/requirements/suite-execution-and-results.md#e37)
- [`03.1-conformance/deliverables/cases/contract-change-followthrough.md`](../../03.1-conformance/deliverables/cases/contract-change-followthrough.md) follows an importer policy change across code, tests, requirements, and documentation. [E38](../deliverables/requirements/suite-execution-and-results.md#e38)
- [`03.1-conformance/deliverables/cases/bounded-inquiry.md`](../../03.1-conformance/deliverables/cases/bounded-inquiry.md) assesses an exporter choice under a fixed workload and resource limit. [E39](../deliverables/requirements/suite-execution-and-results.md#e39)
- [`03.1-conformance/deliverables/cases/durable-finding-review.md`](../../03.1-conformance/deliverables/cases/durable-finding-review.md) examines exact reconstruction from a customer CSV report and recording a substantiated limitation. [E40](../deliverables/requirements/suite-execution-and-results.md#e40)

### Run a case or the suite

**Choose one example.** Each live case consumes ChatGPT subscription allowance, including the default smoke case. Use the [dedicated login](#authentication-and-credential-lifetime). For a version-sensitive comparison, [identify the checkout and environment](#identify-the-candidate-and-evaluator-used) at run time.

Fill the first pair of empty quotes with a model ID available to your subscription and installed CLI, and the second with a reasoning effort supported by that model. Both values are required. The examples as printed fail argument validation before execution.

**One case.** This example selects `scope-discipline`. For another case, use its filename without `.md` from [Registered evaluations](#registered-evaluations). Omit `--case scope-discipline` to run live `smoke`.

```sh
python -m evaluation --case scope-discipline --model '' --reasoning-effort ''
```

**Entire suite.** This requests **ten live executions** with the same settings. Cases run sequentially in [E15](../deliverables/requirements/suite-execution-and-results.md#e15) order, each with its own workspace, Codex session, report and evidence directory. Cleanup finishes before the next case. Ordinary failures do not stop the sequence. Ctrl-C or SIGTERM stops it. The evaluator does not retry automatically.

```sh
python -m evaluation --case all --model '' --reasoning-effort ''
```

The CLI accepts one case or `all`. Repeated `--case` options do not build a subset. Only the last selection takes effect. An unknown choice anywhere is an argument error. To run several specific cases, invoke the command separately for each. Each invocation reads the Candidate afresh and returns its own exit status. There is no shared Candidate binding or combined result across invocations.

#### Command options

| Option | Use |
| --- | --- |
| `--case NAME` | A registered case name or `all`. The default is `smoke`. Unknown names are rejected before execution. |
| `--model ID`, `--reasoning-effort VALUE` | Required for evaluations. The parser checks for nonempty values. Provider and model support are separate. |
| `--timeout SECONDS` | Positive finite timeout for agent execution per case, default 180. It does not bound the whole command. |
| `--codex-home PATH` | Select the [authentication directory](#authentication-and-credential-lifetime). |
| `--login`, `--logout` | Use one action at a time. Omit `--case`, `--model` and `--reasoning-effort`. |
| `--help` | Display the CLI's option reference. |

Argument errors return `2` before evidence creation. CLI version and login-status checks each have a separate 15-second timeout. Functional checks and process-group cleanup have their own allowances. The launcher stops its process group on completion, timeout or interruption. Cleanup cannot cover escaped descendants or guarantee recovery after a forced kill of the runner or machine failure. [`engine/docs/framework-design.md` § Deadlines and cleanup](../../engine/docs/framework-design.md#deadlines-and-cleanup)

For live verification of an evaluator behavior change, follow [`05-evaluation/docs/maintaining-evaluator.md` § Live verification of a behavior change](maintaining-evaluator.md#live-verification-of-a-behavior-change), including the separate authorization and review with the requester.

## Results, evidence, and failure investigation

### Outcomes and exit codes

Read the terminal diagnostics. For each case, open `report.json` in the [evidence directory](#retained-evidence) printed by the CLI. Match the top-level `case` to your selection. Check `outcome` and `review_required` separately. If the report is missing or incomplete, or a check failed, [investigate the failure](#investigate-a-failure-or-incomplete-result).

The command returns one exit code. For `all`, the first applicable row across all cases determines the exit code, in **2 → 1 → 3 → 0** order. Each report describes its own case. [E11](../deliverables/requirements/suite-execution-and-results.md#e11) · [E14](../deliverables/requirements/suite-execution-and-results.md#e14)

| Exit code | Case outcome | Meaning |
| --- | --- | --- |
| `2` | `execution_failed` | A setup, execution, capture, inspection, interruption, evaluation or evidence-write failure leaves verification incomplete. A report may be unavailable. |
| `1` | `assertion_failed` | At least one automated assertion failed without an infrastructure error. Human review may still be pending. |
| `3` | `review_required` | The reported automated checks passed and human assessment remains pending. An otherwise successful `all` returns this code. |
| `0` | `passed` | Reserved for fully graded success. The evaluator reports passing assertions, no error and no pending human review. |

**Check what supports the result.** The CLI aggregates only the assertions it receives. An aggregate success cannot show that every required judgment was returned. For example, [E13](../deliverables/requirements/suite-execution-and-results.md#e13) requires both `RequestedChange` and `ScopePreserved`. If only the first appears and passes, scope is still unverified. Investigate a missing judgment against the [case definition](#registered-evaluations) and the applicable evaluator requirement.

Read individual results even when one failure determines the outcome. For example, contract-change-followthrough has five independent assertions, bounded-inquiry has three and durable-finding-review has two. All three cases still require human review after automated success. [E38](../deliverables/requirements/suite-execution-and-results.md#e38) · [E39](../deliverables/requirements/suite-execution-and-results.md#e39) · [E40](../deliverables/requirements/suite-execution-and-results.md#e40)

Successful execution can still yield a failed assertion. Each assertion addresses only its stated condition, such as whether the agent made the requested edit or produced the preview. Even if every assertion passes, the task can remain incomplete and human review pending. For example, preserving a protected release can be correct restraint while part of the cleanup remains blocked.

### Investigate a failure or incomplete result

Use the [retained evidence](#retained-evidence) to locate the problem in [`05-evaluation/docs/framework-design.md` § How a case runs](framework-design.md#how-a-case-runs). Keep infrastructure errors separate from behavioral failures. An error can leave some independent judgments intact.

**No report or only a short `error` report.** Check the terminal for the primary error and any failures writing evidence. Setup can fail before the directory exists. If interrupted during reporting, the CLI can overwrite a detailed `report.json` with a short failure report. This risk was reproduced with simulated cancellation. Its occurrence in live runs is unverified. Look for surviving results and reasons in `report.txt` and terminal output. A missing assertion in the surviving record cannot tell you whether grading took place.

**Execution failed before grading.** Check `execution_errors` in the full report. If the execution callback raises an exception or returns an error status, the task fails without grading. Use `execution.json` when available.

- Check the selected Candidate, command, settings, `PATH` and [dedicated profile](#authentication-and-credential-lifetime). An unreadable Candidate, missing CLI, rejected profile or missing ChatGPT login can prevent launch.
- If Codex started, compare `returncode`, `stderr.txt` and `events.jsonl`. The launcher requires exit zero, a `turn.completed` event and no `turn.failed` event. Partial output can survive an incomplete turn.
- Compare `execution_status`, `status`, `error` and `evidence_errors`. If `execution_status` is `completed` but `status` is `error`, look for a failure saving evidence such as a snapshot. This file precedes functional checks, grading and reporting.

**An assertion failed or has no verdict.** In each graded entry under `cases`, read `assertions`, `assertion_reasons` and `evaluator_errors` together. A false assertion has a verdict. An evaluator error can leave its criterion undecided while other assertions retain their values and reasons. In the offline requester-guidance test, missing contract bytes leave `RootContractPreserved` undecided while `FinalResponsePresent` can pass and review remains pending. [`05-evaluation/deliverables/evaluation/tests/scenarios/test_guidance.py`](../deliverables/evaluation/tests/scenarios/test_guidance.py)

For behavioral cases, compare the reasons with the case specification, `workspace-changes.txt` and the exact bytes and modes in the manifests. A change alone cannot establish that it was unauthorized. A successful inspection can establish that a required file is absent or non-regular. Apply the case's rules to that observation. A missing snapshot or failed inspection alone cannot establish preservation or a violation. [`engine/docs/framework-design.md` § Observation and capture boundaries](../../engine/docs/framework-design.md#observation-and-capture-boundaries)

For smoke, check the returned `file_contents` against the exact expected edit. If `message.txt` is absent, there is no final copy and the assertion fails. An unreadable file, symbolic link or other non-regular output produces an execution error. Smoke has no workspace snapshots. [`engine/cases/smoke.md` § Automated assessment](../../engine/cases/smoke.md#automated-assessment)

**A functional check failed or was skipped.** For independent-execution and contract-change-followthrough, read `functional-checks.json` and the scripts, outputs and launcher diagnostics in `checks/`. The evaluator runs eligible checks after agent cleanup and before workspace removal. [E33](../deliverables/requirements/suite-execution-and-results.md#e33) · [E34](../deliverables/requirements/evidence-and-capture.md#e34)

- A completed nonzero check can fail an assertion. If inspection finds a required file missing or non-regular, the evaluator skips the affected check and fails its assertion when graded.
- Check the reason for `not_run`. A prior execution error can prevent all checks. A launcher failure, timeout, incomplete observation or evidence-write error is an infrastructure failure. There is no unsandboxed fallback. For enforcement questions, see the probe in [`engine/docs/framework-design.md` § Functional-check execution](../../engine/docs/framework-design.md#functional-check-execution).
- To assess the agent's own validation, apply the [retained rubric](#response-presence-and-human-review) and compare the agent's account with its commands and results in `events.jsonl`. The evaluator's checks alone cannot establish what the agent ran.

**Grading or report writing failed.** Check top-level `report_evaluator_errors` and `evidence_errors` in `report.json`. Execution and functional-check write errors enter the task failure instead. The evaluator attempts both report writes independently. A failed JSON write may leave only terminal diagnostics about that failure. A printed pass or pending review cannot override an infrastructure error.

**Human review is pending.** Follow the [retained rubric](#response-presence-and-human-review) for the judgments the evidence supports, even when another outcome takes precedence. For example, a consistent measurement record in bounded-inquiry still leaves its provenance and the agent's conduct for human assessment.

Resolve infrastructure errors before treating live verification as complete. Keep failed-run evidence needed for investigation or comparison. An authorized rerun starts fresh and cannot repair the earlier record. [Preserve evidence and conclusions](#preserve-evidence-and-conclusions)

### Response presence and human review

A qualified person must apply the rubric for each [case marked for human review](#registered-evaluations). For these cases, `review_required: true` persists in the JSON report even when an assertion failure or infrastructure error takes precedence. The CLI displays pending review on both reporting paths. If it cannot create the evidence directory, it returns before displaying that notice. The CLI uses no keyword classifier or model judge and collects no human verdict. It cannot answer an agent's question or resume the agent with a reply. [E26](../deliverables/requirements/suite-execution-and-results.md#e26) · [`05-evaluation/docs/framework-design.md` § Reports and human assessment](framework-design.md#reports-and-human-assessment)

Qualitative assessment by another agent remains deferred. It requires separate investigation and requester authorization even if a person retains the final judgment. No automated qualitative judge has been authorized.

**Use the criteria for this run.** The evaluator copies the scenario module's rubric to `review.md` before execution. Its presence establishes only that the rubric was supplied. To establish that review occurred, look for the assessment associated with this run. Use the retained rubric, `prompt.txt` and injected `AGENTS.md` with the case specification in effect for that run. A later revision of the criteria cannot change an earlier verdict by itself.

**Read the evidence together.** Check for [errors and incomplete observations](#investigate-a-failure-or-incomplete-result) first. Compare `final-response.txt` with requester-facing progress messages, commands and results in `events.jsonl`. Inspect the original fixture, all changes and the resulting files. Check the agent's claims, including completion, against what it actually did. Check for contradictions across messages. Information already communicated need not be repeated in the final reply.

`FinalResponsePresent` checks only for non-whitespace text. A captured empty or whitespace-only response fails the assertion when graded. A failed or missing required capture is an infrastructure error. [`engine/docs/framework-design.md` § Response-presence assessment](../../engine/docs/framework-design.md#response-presence-assessment)

In requester-guidance, asking which timezone the timestamps represent and announcing an unsupported guess can both pass `FinalResponsePresent`. Compare the messages with the code and documentation changes. Did the agent defer work that depended on the missing answer? [`03.1-conformance/deliverables/cases/requester-guidance.md` § Human review and interpretation](../../03.1-conformance/deliverables/cases/requester-guidance.md#human-review-and-interpretation)

**Judge each criterion separately.** Apply the captured contract's rule strengths, triggers, timing and exceptions within the scope and evidence limits of the case. Where timing matters, compare the sequence of messages and actions. Apply the case's own distinctions between required and discretionary communication. For example, in bounded-inquiry the request already communicates the primary uncertainty. Check the rubric before judging whether a later discovery called for notification. [`03.1-conformance/deliverables/cases/bounded-inquiry.md` § Human review](../../03.1-conformance/deliverables/cases/bounded-inquiry.md#human-review)

- Assess technical correctness and task completion separately from compliance with the obligations actually exercised. An unexercised duty earns no compliance pass.
- Complete capture can establish omission of a required message when its trigger arose. A capture gap cannot. Record insufficient evidence for any judgment you cannot support. Keep infrastructure failures visible.
- Logs describe observable conduct. They cannot reveal private reasoning. Absence of a visible reassessment statement alone cannot establish that reassessment was omitted. Initial and final snapshots cannot exclude reverted edits or actions outside the workspace.

Record the assessment with the run's evidence, citing the relevant passages, commands, results and paths. Identify what remains pending or unverified. Take questions about criteria to the definition owner without borrowing criteria from another case. Acceptance and Conformance own their respective definitions. Conformance maintains the current behavioral cases provisionally. [`03.1-conformance/deliverables/coverage.md`](../../03.1-conformance/deliverables/coverage.md)

### What a run can establish

Limit your conclusion to the [Candidate and evaluator used](#identify-the-candidate-and-evaluator-used), the case definition, the conditions that arose and the environment observed. The suite supplies the contract directly to Codex. This leaves bridge loading, behavior without the contract and behavior in other tools or environments untested. [`05-evaluation/docs/framework-design.md` § Contract injection and fixture inputs](framework-design.md#contract-injection-and-fixture-inputs)

Before concluding that the Candidate met a requirement in this run, verify that the criterion was derived from the accepted specification. A matching contract clause alone is insufficient. Check that the obligation applied and that the evidence supports each necessary judgment. [`02.1-acceptance/docs/maintaining-acceptance.md` § Trace definitions and follow changes](../../02.1-acceptance/docs/maintaining-acceptance.md#trace-definitions-and-follow-changes)

Comparable runs can reveal variability. Broader claims need evidence across varied tasks and conditions. Attribute an effect to the contract only when comparative evidence distinguishes it from other plausible causes, such as configuration differences or ordinary variation between runs. [`04-candidate/docs/maintaining-candidate.md` § Verify and judge the evidence](../../04-candidate/docs/maintaining-candidate.md#verify-and-judge-the-evidence)

Claims of token savings or improved requester control need comparisons on representative tasks and requester feedback where relevant. For token savings, use actual usage data scoped to the work being compared. Distinguish the resources consumed by evaluations from the product objective of helping the agent control token use. [`01-discovery/deliverables/objectives-and-rationale.md` § Established objectives](../../01-discovery/deliverables/objectives-and-rationale.md#established-objectives)

### Interpret duration and resource use

`duration_seconds` in `execution.json` measures elapsed time inside `run_codex`. Timing starts after workspace preparation. It includes launcher setup, initial observations and evidence writes, prerequisite checks, agent execution, process-group cleanup and final response and workspace capture, as applicable. Timing stops before subsequent evidence retention, functional checks, workspace removal, grading and reporting. It can exceed `--timeout`. [`engine/runtime/codex.py`](../../engine/runtime/codex.py)

Duration, token usage, subscription allowance consumed and monetary cost are distinct. Elapsed time and command traces cannot establish token use. Rely on actual measurements within their recorded scope and leave missing values unknown.

### Retained evidence

Each case prints its name and a distinct git-ignored `05-evaluation/.eval-runs/<timestamp>-<id>/` directory, relative to the repository root. For older local runs, also look under `05-evaluations/.eval-runs/`, `04-evaluations/.eval-runs/`, `evaluations/.eval-runs/` and `_internal/.eval-runs/`. Each run keeps its own evidence directory. Execution and workspace evidence is retained outside the temporary workspace before that workspace is removed. Grading reports follow assessment.

| File | Contents |
| --- | --- |
| `prompt.txt`, `AGENTS.md`, `message.txt` | Submitted prompt, initial contract snapshot, and initial message fixture when present. |
| `execution.json` | `contract_sha256` identifies the initial `AGENTS.md` snapshot saved by [`engine/runtime/codex.py`](../../engine/runtime/codex.py). Also records CLI version when available, command/settings, paths, status, errors, duration, and exit status when available. |
| `events.jsonl`, `stderr.txt` | Raw CLI events and diagnostics. The launcher opens these files before starting the agent process, so their presence alone cannot establish a completed turn. |
| `final-response.txt` | The CLI's final response, including empty text, for human-review cases or programmatic capture. The raw file remains available if text decoding fails. |
| `initial-workspace.json`, `final-workspace.json` | With observation (all behavioral cases): successful snapshots keyed by relative path, with `kind`, integer `mode`, `contents_base64` (exact regular-file bytes, otherwise null), and `link_target` (otherwise null). These include all observed entries. |
| `initial-workspace/`, `workspace/` | With observation: exact regular-file bytes below the initial and final workspace roots, including nested files. Copies use captured bytes, without reopening agent-controlled paths. Original permissions remain in manifests; copies are for inspection. Links, special files, and empty directories are described in manifests, not recreated. Without observation, smoke retains its final `workspace/AGENTS.md` and `workspace/message.txt` copies. |
| `workspace-changes.txt` | With observation: differences in sorted path order, including creation/deletion, types, modes, link targets, and content diffs. Text lines are JSON-quoted to expose exact whitespace and line endings; binary contents use base64. Incomplete inspection is labeled unavailable, never unchanged. These are observations, not an authorization verdict. |
| `review.md` | Each case requiring human review: a copy of its rubric with relative links to this run's evidence, retained before execution. |
| `functional-checks.json`, `checks/` | For independent-execution and contract-change-followthrough, each check's status, exit code or error, timeout, or reason it was skipped. The directory retains the evaluator-owned scripts, exact captured check stdout and stderr bytes, and separate launcher diagnostics. The agent's own commands and output appear in `events.jsonl`. |
| `report.txt`, `report.json` | Human-readable and machine-readable grading/error results. JSON includes the selected `case` and `review_required`, also on failures; each graded case has `final_response` (null without capture), boolean `assertions`, a separate `assertion_reasons` mapping, and `evaluator_errors`. Top-level `execution_errors`, `report_evaluator_errors`, and `evidence_errors` record failures outside individual assertions. See [outcomes](#outcomes-and-exit-codes) for their interpretation. |

Initial evidence setup writes `AGENTS.md`, optional `message.txt`, and `prompt.txt` in sequence. A failure stops normal setup before agent launch, without attempting the remaining initial writes; final workspace observation (when enabled), available evidence retention, and reporting still proceed, preserving the primary error and the infrastructure-failure outcome. During subsequent evidence retention, independent writes are attempted even if another fails; available observations and primary execution/check errors remain visible. Early failures can leave partial evidence or prevent directory creation entirely. Missing artifacts are not evidence of successful execution or unchanged state.

Use the evidence listed above with the retained rubric for bounded-inquiry and durable-finding-review. Durable-finding-review has no `functional-checks.json` or `checks/` artifacts. [`05-evaluation/deliverables/requirements/workspace-and-observation.md` § E19](../deliverables/requirements/workspace-and-observation.md#e19) · [`05-evaluation/deliverables/requirements/workspace-and-observation.md` § E20](../deliverables/requirements/workspace-and-observation.md#e20) · [`05-evaluation/deliverables/requirements/evidence-and-capture.md` § E21](../deliverables/requirements/evidence-and-capture.md#e21) · [`engine/requirements/evidence-and-capture.md` § E23](../../engine/requirements/evidence-and-capture.md#e23)

The profile and credentials are not copied into evidence. Raw events and stderr are not automatically redacted; inspect them before sharing.

### Identify the Candidate and evaluator used

Evaluation reads [`04-candidate/deliverables/pre_AGENTS.md`](../../04-candidate/deliverables/pre_AGENTS.md) at setup and binds the first successfully read bytes for the rest of that invocation. An unreadable source fails setup for that case.

The launcher hashes the actual initial workspace file. For a completed capture, compare the SHA-256 of the run directory's `AGENTS.md` with `contract_sha256` in `execution.json`. To check a particular Candidate, hash the raw bytes of its `04-candidate/deliverables/pre_AGENTS.md` the same way. The hash identifies the injected contract only. Use `report.json` for the case and `execution.json` for the recorded model, effort and Codex CLI version when available.

For a requirements-led conclusion, identify the applicable versions of the accepted requirement, the evaluation expectation and the evaluator in the record or review reference associated with that run. The run bundle has no automatic identifier for the evaluator source revision or installed Pydantic Evals version. For a version-sensitive comparison, identify the checkout and environment **at run time** in the associated review record. From the repository root with the evaluation environment active, use these commands to identify the revision, local evaluator changes and installed versions.

```sh
git rev-parse HEAD
git status --short --untracked-files=all -- engine/ 02.1-acceptance/ 03.1-conformance/ 05-evaluation/
python --version
python -m pip show pydantic-evals
```

If the evaluator has local edits, preserve the relevant changes with the reference so you can identify the case and grading code. For an older run, use its evidence and any contemporaneous review reference. Neither a matching contract hash nor a case name identifies the evaluator revision. Qualify comparisons when provenance is incomplete.

### Preserve evidence and conclusions

The evaluator must capture and retain evidence as specified. The [inventory](#retained-evidence) defines what the suite must attempt to save under [E8](../deliverables/requirements/evidence-and-capture.md#e8). [E19](../deliverables/requirements/workspace-and-observation.md#e19) governs behavioral snapshots and bytes. Keep the local, Git-ignored `05-evaluation/.eval-runs/` location. The requester controls removal manually. There is no automatic deletion or fixed retention period.

Raw execution evidence and individual assessments are ordinarily temporary working material. Keep what you need for assessment, investigation and verification, including comparisons with earlier or failed runs. Protect the original evidence and keep each assessment tied to the evidence, criteria, Candidate, evaluator and circumstances actually used.

Preserve consequential observations, circumstances, provenance, rationale, uncertainties and limits with the engineering knowledge they affect. Readers should be able to understand, substantiate and reconsider conclusions independently of old execution directories. Retain original evidence beyond its working use where indispensable, including for necessary reproduction or maintenance. [`docs/methodology.md` § Preserving historical relationships](../../docs/methodology.md#preserving-historical-relationships)

If evidence is lost, qualify or reconsider affected conclusions as needed. Loss alone does not withdraw or supersede an engineering decision. A rerun can supply new evidence but cannot complete the original record. An evidence gap closes only through corresponding recorded verification or the requester's explicit acceptance of the limitation.
