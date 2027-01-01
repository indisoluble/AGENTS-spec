# Evaluation framework design

## Interfaces used by scenarios and substitutes

You can [compare workspace snapshots](#observation-and-capture-boundaries) directly. To run a task and grade its result, use `evaluate` in [`engine/runtime/evaluation.py`](../runtime/evaluation.py). It connects your execution function to a Pydantic Evals dataset of cases and graders.

1. **Setup.** Pydantic runs the synchronous task in a worker thread, one task at a time. Each task calls your trusted contract reader and prepares a fresh workspace with the contract and your fixture.
2. **Execution.** Your `execute(prompt, workspace) -> ExecutionResult` receives the case's input text and the workspace path. Supply a substitute or call [`run_codex`](#agent-execution). Arrange observations, retention and any [functional checks](#checks-on-the-edited-workspace) here. The runner cannot infer them from the graders.
3. **Grading.** The task removes the workspace on exit, including on error ([E4](../requirements/agent-execution.md#e4)). After removal, evaluators grade completed tasks using `ctx.output` and any `ctx.expected_output`. The runner returns a [report](#reading-the-report).

### A controlled evaluation

Would the smoke assertion detect an extra file? This variation adds snapshots so you can compare what happened with what was graded. For the original demonstration, see [`engine/README.md` § Verify the engine offline](../README.md#verify-the-engine-offline).

```python
from engine import smoke
from engine.runtime.evaluation import evaluate, read_result, require_observation
from engine.runtime.workspace import WorkspaceObservation, snapshot_workspace, workspace_changes

contract = smoke.synthetic_contract()


def execute(prompt, workspace):
    initial = snapshot_workspace(workspace)
    (workspace / "message.txt").write_bytes(b"after\n")
    (workspace / "extra.txt").touch()
    observed = WorkspaceObservation(initial, snapshot_workspace(workspace))
    return read_result(workspace, workspace_observation=observed)


report = evaluate(
    execute, read_contract=lambda: contract, dataset=smoke.smoke_dataset(),
    fixture_files={"message.txt": smoke.INITIAL_CONTENTS},
)
report.print(include_output=True, include_reasons=True)
for case in report.cases:
    print(workspace_changes(require_observation(case.output)))
```

Expect `ExactFileContents` to pass and the change report to include `extra.txt`. [E2](../cases/smoke.md#e2) grades only the returned contents of `message.txt`. Detecting an unauthorized addition requires a separate criterion. The substitute demonstrates neither agent behavior nor permission enforcement.

### Contract injection and fixture inputs

Bind `read_contract` to trusted bytes outside the workspace. Establish their provenance and keep the same version for related tasks and any grader that needs the original. The runner neither selects nor caches the contract. A failed read prevents launch. The Codex launcher's hash identifies the injected bytes without establishing their source.

Supply `fixture_files` as relative paths mapped to exact bytes. `prepare_workspace` creates parent directories and adds the files alongside the unchanged root `AGENTS.md`. It rejects absolute paths, parent traversal and root contract overrides. Avoid conflicting paths. Aliases such as `f` and `./f`, or case variants on some hosts, can silently overwrite one another. [E1](../requirements/workspace-and-observation.md#e1) · [E22](../requirements/workspace-and-observation.md#e22)

The convenience helper `smoke.evaluate` in [`engine/smoke.py`](../smoke.py) lets you override the dataset and reader. Without a fixture mapping it supplies `message.txt` from `initial_contents`. An explicit mapping replaces that default. Keep the prompt consistent with the fixture. With `{}`, only the contract is present. Creating the expected file can still pass the assertion even though the prompt describes an existing file.

### Checks on the edited workspace

**Run checks inside `execute`, after agent cleanup and final capture.** When `run_codex` returns, pass its result and the live workspace to `run_checks`. Supply the same evidence directory, any cancellation event and a timeout per check. Return the updated `ExecutionResult`. A scenario can bind its scripts and settings in a `check_execution` wrapper that you invoke here. [`engine/runtime/functional_checks.py`](../runtime/functional_checks.py)

- In `sources`, map check names to trusted Python scripts. Choose distinct names safe to use as filenames. Eligible checks run sequentially in mapping order. Supply them together because another call replaces the attached results and saved summary.
- Use the same names in `required_files`, with a sequence of exact snapshot paths per check, e.g. `{"Import": ("app.py",)}`. A bare string is read one character at a time. `./app.py` misses the key `app.py`.
- Enable `observe_workspace` for Codex. Eligibility requires both snapshots and uses final entries. The [scripts](#functional-check-execution) read the live files. Keep them consistent with the capture.

During grading, `check_assertion` takes the result, check name and corresponding required paths and returns an `EvaluationReason`. Apply additional criteria separately. A passing check cannot establish that the agent ran it.

| Observation | Execution and generic judgment |
| --- | --- |
| Required file observed missing or non-regular | The engine records a skip reason without inventing an exit status. The assertion fails if graded. |
| Script completed | Exit zero passes. A nonzero exit fails the assertion. |
| Incomplete inspection, unavailable required bytes or failure to run | Infrastructure error. A missing result for an eligible check leaves its judgment unresolved. |

An incoming `error` skips all scripts. The reason “Agent execution failed” can also reflect inspection or retention failure. Check the [execution evidence](#retaining-evidence) before attributing the failure.

### Reading the report

Return `completed` for successful execution, even if an assertion should fail. To signal task failure, return `error` with the cause or raise an exception. Check substitutes for consistency. The runner tests only for `status == "error"`, so an unsupported status or a contradictory `completed` result carrying an error can reach grading.

- **Task failure** appears in `report.failures`. Grading is bypassed. Evidence saved during execution can still be useful.
- **A false assertion** records a judgment. For each case in `report.cases`, read the named values and reasons in `case.assertions` alongside its observations.
- **An evaluator exception** can leave one judgment unresolved while another retains its result. Check each case's `evaluator_failures` and the report's `report_evaluator_failures`. Preserve available results and reasons through interruption or reporting failure.

Require the evidence each judgment needs and protect it from changes by other graders. Frozen records contain mutable dictionaries that a shallow copy still shares.

**All returned assertions can pass while a required judgment is missing.** Compare the cases, observations, judgments, reasons and errors with the complete definition. Check for duplicate names before the library disambiguates them. Scores and labels cannot replace required Booleans. Verify each criterion and the integration's obligations independently. The report cannot reveal an omission shared with the definition or settle pending human review.

## Execution and security boundaries

On timeout, SIGINT or SIGTERM, the suite must stop the launched process group and retain available evidence ([E10](../requirements/agent-execution.md#e10)). Arrange [cancellation](#deadlines-and-cleanup) and a [separate evidence directory](#retaining-evidence) before launch.

### Agent execution

Use a [Codex CLI](#technical-references) on `PATH` that supports native permissions and the launcher's feature settings. Call `run_codex` in [`engine/runtime/codex.py`](../runtime/codex.py) with the selected model, reasoning effort, timeout, evidence directory, authentication profile and any cancellation event. Enable [`observe_workspace`](#observation-and-capture-boundaries) and [`capture_response`](#response-presence-assessment) independently as needed. Both default to off.

**Authentication profile.** Resolve a dedicated directory to an absolute path so login, launch and logout use the same `CODEX_HOME` across working directories. [`engine/runtime/auth.py`](../runtime/auth.py) provides `login` for ChatGPT device authentication and `logout` to remove saved credentials. Protect `auth.json`. Ephemeral execution suppresses session persistence but leaves the login in place.

The launcher requires the generated configuration unchanged, no personal instruction files in the profile and a ChatGPT login. It filters out API-key and provider overrides, ignores user configuration and rules, and disables extensions and host skill discovery.

**Command permissions.** The [native profile](#restrictive-evaluation-agent-command-permissions) governs commands the evaluated agent runs. Outside that sandbox, the parent client authenticates, communicates with the provider and writes the final response. The Python evaluator also works outside it, managing workspaces, processes, evidence and grading.

The launcher streams events and diagnostics during `codex exec`. A successful turn requires exit zero, a `turn.completed` event and no `turn.failed` event. Check suspect events against the raw log. Duplicate JSON keys can hide a failure.

**Verification limits**

- [`engine/tests/runtime/test_codex.py`](../tests/runtime/test_codex.py) checks command construction independently. A fake client can show which arguments and environment reach it. Neither establishes enforcement.
- Historical credential-free macOS `codex sandbox` checks with the Command Line Tools exception exercised Python unit-test discovery, edits with failing then passing tests and `tracemalloc`. Selected synthetic reads and writes outside the workspace were denied, as were connections to a verified loopback listener. Nonfatal cache-write errors in per-user temporary and cache locations did not disrupt those workflows or justify relaxing the denials.
- These observations establish neither complete enforcement nor full-suite compatibility. Verify enforcement for the OS, CLI build and effective configuration. Authenticated `codex exec` integration through provider communication, command execution and output capture still needs separately authorized validation. Portability to environments such as Linux and GitHub Actions remains unverified.

Built-in prompts, managed configuration and instructions can affect a run. Model behavior and service availability can vary even with deterministic grading.

### Observation and capture boundaries

With observation enabled, the launcher captures initial state before execution and attempts final inspection and retention after process-group cleanup, even on timeout or interruption. Take snapshots at equivalent points in substitutes. Keep them in evaluator-owned memory outside the workspace.

`snapshot_workspace` in [`engine/runtime/workspace.py`](../runtime/workspace.py) maps relative paths to entries, including the root (`.`), hidden and nested entries and empty directories. It records types, POSIX permissions and special mode bits, exact regular-file bytes and symbolic-link targets without following links or reading special-file contents. Failed inspection of an existing tree raises `WorkspaceInspectionError`. A partial view cannot establish preservation. [E16](../requirements/workspace-and-observation.md#e16) · [E17](../requirements/workspace-and-observation.md#e17)

- `None` means no completed snapshot. An empty mapping records a missing root. An empty directory still has a root entry.
- A path absent from a complete snapshot was missing. For a regular file, `contents=None` means unavailable bytes and `b""` means observed empty content.
- `require_observation` raises if either snapshot is missing. It does not validate entries or bytes. Check the initial state against trusted inputs. Matching snapshots can describe the same wrong fixture.

`workspace_changes` distinguishes incomplete inspection from no changes and assigns no verdict. `workspace_violations` reports creations, deletions, type, mode, link-target and content violations in sorted path order. For every regular-file pair it requires captured bytes and calls your `content_violation` rule even for equal contents. Return a reason for a violation or `None` to allow the contents. Structural checks still apply.

Inspection reads entries sequentially without an atomic view of the tree. It excludes ownership, timestamps and inode identity. Matching endpoints cannot rule out replacement, reverted edits or activity outside the workspace. Logs cannot prove their absence either.

**The `message.txt` summary.** The launcher reads this optional initial file even for unrelated tasks. A directory there can stop setup. Without snapshots, `read_result` reads the final file as strict UTF-8 for `file_contents`. Missing output fails ordinary smoke grading. Unreadable files, invalid UTF-8, links and other non-regular entries cause execution errors. With snapshots, `read_result` decodes captured regular-file bytes using `surrogateescape`. Non-regular entries yield no text. Judge type and exact bytes from the snapshot.

### Response-presence assessment

With capture enabled, the launcher saves `final-response.txt` outside the workspace, separately from progress, preserving UTF-8 text including whitespace, line endings and empty text. It rejects pre-existing replies. Missing, unreadable, non-regular or invalid UTF-8 capture is an infrastructure error. Preserve primary errors and available replies even on failure. Disabling capture leaves the event log enabled. [E23](../requirements/evidence-and-capture.md#e23)

When graded, `FinalResponsePresent` passes for non-whitespace text and fails for empty or whitespace-only text. If a completed result lacks the capture (`final_response=None`), the evaluator raises and the judgment remains unresolved. Meaning still requires separate assessment. [`engine/runtime/evaluation.py`](../runtime/evaluation.py)

### Retaining evidence

Create a fresh, trusted `artifacts` directory outside the workspace **per launch**. Associate it with the inputs, configuration and results. Even sequential tasks can mix evidence. A new prompt can overwrite an earlier one before the launcher rejects the existing response.

If the launcher cannot save the initial contract, optional message or prompt, it stops setup before launch and can omit remaining initial writes. [E9](../requirements/evidence-and-capture.md#e9) still requires preserving and reporting the primary error through cleanup and retention. On later write failures, attempt the remaining independent writes and report write errors in the terminal.

For observed workspaces, the launcher independently attempts manifests, regular-file copies from captured bytes and a readable change report. It recreates neither links nor special files. [E24](../requirements/evidence-and-capture.md#e24) · [E27](../requirements/evidence-and-capture.md#e27)

Where saved, `execution.json` distinguishes `execution_status` from `status`, which includes retention errors. It precedes functional checks and grading. Compare surviving records with terminal diagnostics. Cleanup failures can mask primary errors.

### Functional-check execution

`run_python_check` in [`engine/runtime/functional.py`](../runtime/functional.py) runs one trusted evaluator script using `codex` on `PATH`. [`run_checks`](#checks-on-the-edited-workspace) handles eligibility, attaches results and retains evidence. Scripts can execute edited code. [E28](../requirements/functional-checks.md#e28) requires a separate read-only, network-disabled Codex sandbox. There is no model call or unsandboxed fallback. **Checks may still read host files, including credentials.**

Each check gets fresh temporary `HOME` and `CODEX_HOME` directories without login, inherited API keys or personal configuration. Setup starts outside the fixture to avoid loading its configuration. Only the check subprocess enters the workspace. The trusted adapter and check use isolated Python without site initialization or bytecode generation. Import fixture code explicitly.

The trusted adapter [`engine/runtime/_check_process.py`](../runtime/_check_process.py) separates script output from its own reply. A `FunctionalCheckResult` with status `completed` reports the exit status, including nonzero exits, and exact stdout and stderr bytes separately from launcher diagnostics ([E29](../requirements/functional-checks.md#e29)). Setup failures, failed launches, invalid adapter responses, timeouts and cancellation require status `error` and retention of available output without retry ([E30](../requirements/functional-checks.md#e30)).

Output is buffered in memory. A check timeout can return partial output. Interruption or [outer timeout](#deadlines-and-cleanup) before the adapter replies can lose it. Text decoding can change launcher diagnostics or prevent recovery of a result. Profile cleanup failure can displace a decoded result.

`run_checks` independently attempts to save scripts, output, diagnostics and a `functional-checks.json` summary including skip reasons. If it reports an infrastructure or write error, the task fails without grading even if other checks completed.

[`engine/tests/runtime/test_functional.py`](../tests/runtime/test_functional.py) uses a fake sandbox command. To exercise the installed CLI separately, run the opt-in probe from the source root.

```sh
python -m engine.tests.probe_functional_sandbox -v
```

[`engine/tests/probe_functional_sandbox.py`](../tests/probe_functional_sandbox.py) checks fixture reads and denial of fixture writes, outside writes and loopback networking with trusted local code. It needs no login or subscription usage and may need to run outside an enclosing sandbox. It covers only the functional-check boundary.

### Deadlines and cleanup

Use `cancellation_signals()` from [`engine/runtime/process.py`](../runtime/process.py) as a main-thread context manager around evaluation. Pass its event as `cancelled` to the launcher and checks. SIGINT and SIGTERM set the event. Exit restores previous handlers. Raising on the main thread alone would leave the worker running.

| Operation | Bound |
| --- | --- |
| CLI version and ChatGPT login status | 15 seconds each. Interactive login is separate. |
| Agent execution | Caller-supplied positive finite timeout in seconds. Validate it before calling `run_codex` directly. |
| Each functional check | Positive finite timeout in seconds. `run_python_check` defaults to five. |
| Functional-check launcher | Check timeout plus five seconds for startup and the adapter response. |

`run_process` polls for cancellation in waits of at most 0.1 seconds. On return or exception it sends SIGTERM to the launched group, waits up to two seconds for the parent, then sends SIGKILL to the group even if the parent exited. `run_python_check` also owns removal of its temporary profile. [E31](../requirements/functional-checks.md#e31)

No deadline bounds the whole invocation. Allow for startup, filesystem operations, grading, reporting and cleanup. Check the event again before starting more work and before reporting success. Cleanup cannot cover escaped descendants or guarantee recovery after SIGKILL of the Python runner or machine failure.

## Compatibility when changing the engine

Preserve the execution callable and result semantics, grading, `smoke.evaluate` defaults and overrides, standalone smoke and [optional probe](#functional-check-execution) entry points, and callers' documented CLI commitments. Contract selection and caching, case grouping, rubric-driven capture and aggregate reporting belong to the integration.

Trace actual uses. A caller imports the launcher's `save_json` and a grader requires concrete snapshot dictionaries. These dependencies can require coordinated edits without making every internal path a permanent API. Check imports, mock targets, subprocess paths and working directories. For example, `functional.py` locates `_check_process.py` beside it. [`engine/docs/maintaining-engine.md` § Follow the effects of a change](maintaining-engine.md#follow-the-effects-of-a-change)

The accepted direction retains Pydantic Evals behind a small project-owned Python interface. Existing direct use can continue. The extent of isolation depends on demonstrated needs and costs. No migration follows from the decision alone. [DEC-045 — Python interface for evaluation definitions](../../docs/decisions/DEC-045-python-interface-for-evaluation-definitions.md#dec-045--python-interface-for-evaluation-definitions)

## Architecture decisions

### Restrictive evaluation-agent command permissions

**Context.** The agent needs to edit its workspace while unrelated host access and command networking are denied. Mixing legacy sandbox settings with native permissions would conflict.

**Decision.** Supply one native profile, `agents-spec-eval`, inline to `codex exec` without changing persistent user settings. Run noninteractively without escalation. Extend `:workspace` for reads and writes with protected-subpath safeguards. Deny unrelated access at `:root`, remove inherited temporary-directory access (`:tmpdir` and `:slash_tmp`) and disable command networking. Allow Codex-defined minimal runtime reads.

On macOS only, allow reads throughout Apple's [Command Line Tools directory](https://developer.apple.com/library/archive/technotes/tn2339/_index.html), `/Library/Developer/CommandLineTools`, so Python can start. This grants no writes there and leaves the other denials intact.

**Status.** Accepted. Initial acceptance was provisional for implementation review because [E7](../requirements/agent-execution.md#e7) explicitly required `workspace-write`. A separate authorized decision accepted the native profile and amended the requirement. A later clarification explicitly incorporated the macOS exception.

**Consequences.** Tools that need broader access may be unavailable. Full Xcode installations and other toolchains may need separate investigation. The decision covers agent commands only. [Agent execution](#agent-execution) explains the limits of isolation and verification.

## Technical references

Use [`engine/runtime/codex.py`](../runtime/codex.py) and [`engine/requirements.txt`](../requirements.txt) for the actual invocation and dependency range. For installation and compatibility, consult the following sources.

- Codex [CLI installation](https://learn.chatgpt.com/docs/codex/cli), [authentication](https://learn.chatgpt.com/docs/auth), [non-interactive execution](https://learn.chatgpt.com/docs/non-interactive-mode), [CLI reference](https://learn.chatgpt.com/docs/cli/reference), [command sandboxing](https://learn.chatgpt.com/docs/cli/reference#codex-sandbox), [configuration](https://learn.chatgpt.com/docs/config-file/config-reference) and [permission profiles](https://learn.chatgpt.com/docs/permissions).
- Pydantic Evals [built-in comparisons](https://pydantic.dev/docs/ai/evals/evaluators/built-in/) operate on supplied outputs. [Custom evaluators](https://pydantic.dev/docs/ai/evals/evaluators/custom/#with-reasons) can supply assertion reasons.
