# Evaluation engine

The shared engine provides reusable infrastructure for evaluating coding agents. It prepares disposable workspaces, launches and cleans up processes, captures observations, runs evaluator-owned functional checks and preserves evidence. Engine maintainers verify these facilities independently. The implementation, documentation and tests must work with all numbered stages absent.

Callers own product expectations and suite policy. An evaluation definition specifies what to observe and how to judge it, including any rubric for human review. The integrated evaluator selects and orders cases, binds them to the product under evaluation and reports the results. Those assessing the results draw engineering conclusions within the limits of the criteria, actual conditions and available evidence.

## Current engine

Try the [standalone smoke demonstration](#verify-the-engine-offline). [`engine/smoke.py`](smoke.py) defines the initial files (the fixture), prompt and assertion. [`engine/tests/offline_smoke.py`](tests/offline_smoke.py) supplies the execution function. You can replace it to try a different edit against the same criterion.

Use the Python modules in [`engine/runtime/`](runtime/) from the source checkout. For a dataset evaluation, supply a trusted contract reader, fixture and execution function. There is no general engine CLI.

| Task | Where to start | Executable example |
| --- | --- | --- |
| Inspect a tree or compare two states directly, without a dataset or agent | `snapshot_workspace` and the comparison helpers in [`engine/runtime/workspace.py`](runtime/workspace.py) | [`engine/tests/runtime/test_workspace.py`](tests/runtime/test_workspace.py) |
| Run a controlled evaluation | `evaluate` in [`engine/runtime/evaluation.py`](runtime/evaluation.py) runs your substitute in a fresh workspace and returns a Pydantic Evals report. | [`engine/tests/test_smoke.py`](tests/test_smoke.py) |
| Run an agent with the same runner | Call `run_codex` in [`engine/runtime/codex.py`](runtime/codex.py) inside the execution function and select what to capture. | [`engine/tests/runtime/test_capture.py`](tests/runtime/test_capture.py) uses a fake client. |
| Check the edited project before workspace removal | `run_checks` in [`engine/runtime/functional_checks.py`](runtime/functional_checks.py) runs eligible scripts through [`engine/runtime/functional.py`](runtime/functional.py) and attaches the results. | [`engine/tests/runtime/test_functional_checks.py`](tests/runtime/test_functional_checks.py) |

For a worked example and help interpreting results, see [`engine/docs/framework-design.md` § Interfaces used by scenarios and substitutes](docs/framework-design.md#interfaces-used-by-scenarios-and-substitutes). Before launching processes, see [`engine/docs/framework-design.md` § Execution and security boundaries](docs/framework-design.md#execution-and-security-boundaries).

## Working on the engine

As you change the engine, preserve the distinctions that make evaluations trustworthy. A captured blank reply fails a check for non-whitespace text. Failure to capture a required reply is an infrastructure error. Even a passing presence check leaves the meaning of the reply open.

- To investigate a need or change a facility, see [`engine/docs/maintaining-engine.md` § Develop and maintain reusable evaluation infrastructure](docs/maintaining-engine.md#develop-and-maintain-reusable-evaluation-infrastructure).
- For design guidance and coding choices, see [`engine/docs/maintaining-engine.md` § Implementation quality](docs/maintaining-engine.md#implementation-quality) and [`engine/docs/maintaining-engine.md` § Current Python conventions](docs/maintaining-engine.md#current-python-conventions).
- To assess compatibility or retire a facility, see [`engine/docs/maintaining-engine.md` § Follow the effects of a change](docs/maintaining-engine.md#follow-the-effects-of-a-change) and [`engine/docs/framework-design.md` § Compatibility when changing the engine](docs/framework-design.md#compatibility-when-changing-the-engine).

## Engine requirements

- [`engine/requirements/agent-execution.md`](requirements/agent-execution.md)
- [`engine/requirements/workspace-and-observation.md`](requirements/workspace-and-observation.md)
- [`engine/requirements/evidence-and-capture.md`](requirements/evidence-and-capture.md)
- [`engine/requirements/functional-checks.md`](requirements/functional-checks.md)
- Smoke grading ([`engine/cases/smoke.md` § E2](cases/smoke.md#e2))

## Verify the engine offline

Use Python 3.11 or newer on POSIX. Run these commands from the directory containing this package with the intended Python environment active.

```sh
python -m pip install -r engine/requirements.txt
python -m unittest discover -s engine/tests -t . -v
python -m engine.tests.offline_smoke
```

Offline checks use substitutes and require no product checkout or authenticated agent. To check isolation, run the tests and demonstration with only [`engine/`](./) in a clean directory. Keep the checkout off the import path, including for subprocesses. Restrictions on `/bin/ps`, Unix sockets or special mode bits can prevent tests from establishing the conditions they need.

In the printed report, check the **Assertions** column for `replace-message`. The only assertion, `ExactFileContents`, should pass. The demonstration uses synthetic contract bytes and a substitute that ignores the prompt and writes `after\n`. A pass establishes the exercised execution and grading path. A caller can also register the definition and bind its own selected contract. Behavioral compliance needs separate criteria and observations in either setting. [`engine/cases/smoke.md`](cases/smoke.md)

The optional functional sandbox probe separately exercises an installed Codex command sandbox without an authenticated agent. Authenticated live-agent execution additionally requires the actual client, credentials and provider interaction. [`engine/docs/framework-design.md` § Functional-check execution](docs/framework-design.md#functional-check-execution) · [`engine/docs/framework-design.md` § Agent execution](docs/framework-design.md#agent-execution)
