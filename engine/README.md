# Evaluation engine

The shared engine provides reusable infrastructure for evaluating coding agents. It prepares disposable workspaces, launches and cleans up processes, captures observations, runs evaluator-owned functional checks and preserves evidence. Engine maintainers verify these facilities independently. The implementation, documentation and tests must work with all numbered stages absent.

Callers own product expectations and suite policy. An evaluation definition specifies what to observe and how to judge it, including any rubric for human review. The integrated evaluator selects and orders cases, binds them to the product under evaluation and reports the results. Those assessing the results draw engineering conclusions within the limits of the criteria, actual conditions and available evidence.

## Working on the engine

As you change the engine, preserve the distinctions that make evaluations trustworthy. A captured blank reply fails a check for non-whitespace text. Failure to capture a required reply is an infrastructure error. Even a passing presence check leaves the meaning of the reply open.

- To investigate a need or change a facility, see [`engine/docs/maintaining-engine.md` § Develop and maintain reusable evaluation infrastructure](docs/maintaining-engine.md#develop-and-maintain-reusable-evaluation-infrastructure).
- For design guidance and coding choices, see [`engine/docs/maintaining-engine.md` § Implementation quality](docs/maintaining-engine.md#implementation-quality) and [`engine/docs/maintaining-engine.md` § Current Python conventions](docs/maintaining-engine.md#current-python-conventions).
- To assess compatibility or retire a facility, see [`engine/docs/maintaining-engine.md` § Follow the effects of a change](docs/maintaining-engine.md#follow-the-effects-of-a-change).

## Current engine

The engine wraps Pydantic Evals. The caller supplies a reader for trusted contract bytes, the dataset, fixtures, optional checks and execution configuration. The runner returns a Pydantic Evals report. For the interfaces, execution boundaries and limits on interpreting results, see [`engine/docs/framework-design.md`](docs/framework-design.md).

### Engine requirements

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

Offline checks use controlled substitutes and require no product checkout or authenticated agent. The standalone smoke demonstration ([`engine/cases/smoke.md`](cases/smoke.md)) uses synthetic contract bytes and a test-authored edit. Check the printed report for the exact-content assertion. A pass establishes the exercised execution and grading path. A caller can also register that definition and bind its own selected contract. Behavioral compliance needs separate criteria and observations in either setting.

The optional functional sandbox probe separately exercises an installed Codex command sandbox without an authenticated agent. Authenticated live-agent execution additionally requires the actual client, credentials and provider interaction. [`engine/docs/framework-design.md` § Functional-check execution](docs/framework-design.md#functional-check-execution) · [`engine/docs/framework-design.md` § Agent execution](docs/framework-design.md#agent-execution)
