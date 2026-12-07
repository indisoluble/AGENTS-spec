# Evaluation engine

The engine wraps Pydantic Evals for coding-agent trials with a contract supplied by its caller. It creates disposable workspaces, launches and cleans up processes, captures observations and evidence, and runs evaluator-owned functional checks. The caller supplies trusted contract bytes through a reader, together with the dataset, fixtures, optional checks and execution configuration. Product expectations, rubrics, suite policy and interpretation of results belong to callers. The interfaces and execution boundaries ([`engine/docs/framework-design.md`](docs/framework-design.md)) describe the results a caller can interpret. The maintenance guide ([`engine/docs/maintaining-engine.md`](docs/maintaining-engine.md)) covers changes to shared behavior.

Use Python 3.11 or newer on POSIX. From the directory containing this package, with the intended Python environment active, run:

```sh
python -m pip install -r engine/requirements.txt
python -m unittest discover -s engine/tests -t . -v
python -m engine.tests.offline_smoke
```

The standalone smoke ([`engine/cases/smoke.md`](cases/smoke.md)) uses synthetic contract bytes and a test-authored edit. A caller can also register that smoke definition and bind its own selected contract. Success establishes the exercised execution and grading path. Behavioral compliance needs separate criteria and observations. Offline engine verification uses controlled substitutes and requires no product checkout or authenticated agent. The optional functional sandbox probe ([`engine/docs/framework-design.md` § Functional-check execution](docs/framework-design.md#functional-check-execution)) separately exercises an installed Codex command sandbox without an authenticated agent. Authenticated live-agent execution additionally requires the actual client, credentials and provider interaction.

Engine requirements cover agent execution ([`engine/requirements/agent-execution.md`](requirements/agent-execution.md)), workspaces ([`engine/requirements/workspace-and-observation.md`](requirements/workspace-and-observation.md)), evidence ([`engine/requirements/evidence-and-capture.md`](requirements/evidence-and-capture.md)), functional checks ([`engine/requirements/functional-checks.md`](requirements/functional-checks.md)) and smoke grading ([`engine/cases/smoke.md` § E2](cases/smoke.md#e2)).
