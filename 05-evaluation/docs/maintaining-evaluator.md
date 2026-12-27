# Maintaining the integrated evaluator

Product-specific integration is part of [`05-evaluation/README.md` § Conduct and assess evaluations](../README.md#conduct-and-assess-evaluations). Make sure the applicable definitions, Candidate artifacts and infrastructure work together. Existing facilities may suffice. Evaluation need not implement its own production code, registration, configuration or reporting.

## Develop and maintain an integration

When you first integrate a definition, follow it from the intended conditions to the judgments the evidence must support. Recheck the affected parts after consequential changes or when the integration is in doubt. For routine runs, rely on established definitions and adequately verified arrangements within their scope.

### Work with the definition owners

Acceptance and Conformance each develop and independently verify their definitions and maintain their coverage. This work need not wait for suite registration. For example, either owner can test judgments against controlled observations. [`docs/methodology.md` § Developing and maintaining evaluation definitions](../../docs/methodology.md#developing-and-maintaining-evaluation-definitions)

- Before Design selects how to satisfy each requirement or applicable constraint, **Acceptance** establishes how to check it against the accepted specification, independently of the solution. [`02.1-acceptance/docs/maintaining-acceptance.md`](../../02.1-acceptance/docs/maintaining-acceptance.md)
- Before Candidate realizes the affected part of the solution, **Conformance** identifies the additional properties of the selected Design and establishes how to check them wherever actual Acceptance coverage falls short. [`03.1-conformance/docs/maintaining-conformance.md`](../../03.1-conformance/docs/maintaining-conformance.md)

Every example in the accepted specification becomes a test. Check Formulation for the scope of requester acceptance. A Discovery proposal alone cannot establish the expectation. [`02.0-formulation/docs/maintaining-formulation.md` § Establish what the decision covers](../../02.0-formulation/docs/maintaining-formulation.md#establish-what-the-decision-covers)

Automate wherever reasonably and technically feasible. Implement each executable check as soon as technically feasible, even if it cannot yet run. Exercise applicable checks as early as feasible and frequently during development. [`docs/methodology.md` § Test-first iteration](../../docs/methodology.md#test-first-iteration)

For missing behavior, start with the executable test wherever technically feasible. Confirm that the missing behavior caused any initial failure. An unavailable implementation, broken harness or missing observation alone cannot show that. If the expectation is already met, do not manufacture a failure.

### Connect the conditions, observations and judgments

Use the applicable definitions and suite commitments to determine what should run, under which circumstances and in what order. Supply the intended Candidate version and artifacts or establish the other authorized condition. Compare the actual selection, inputs, permissions and execution settings against those expectations. Could the wrong artifact reach the agent? Could the setup supply a decision the agent was meant to seek?

Work back from **every required judgment** to the observations it needs. The criteria determine those needs whether an automated assertion or a qualified person applies them. Arrange to capture the observations at the right time and preserve them through cleanup. Compare the actual observations, judgments and pending reviews with the full set you expected independently of the results. Controlled inputs can expose a missing check or a misapplied criterion.

Suppose a service must warn the user before replacing a file and preserve a backup. If the evaluator checks only the backup, every reported assertion could pass. The warning still needs assessment. Even a copy of the message leaves its timing open without evidence connecting it to the replacement.

### Follow the effects of a change

Trace changes through direct dependencies and implicit assumptions in fixtures, criteria and callers. If the definition cannot distinguish the relevant outcomes, take the finding to its owner. For a missing observation, investigate how the suite requested it and how the engine captured it. Take unsettled product intent to Discovery and the requester. Leave unsupported conclusions open.

Communicate findings, conditions and limitations so each owner can investigate independently. Neither test-first timing nor feedback makes definitions inputs to Design or Candidate. [`docs/methodology.md` § Investigating and addressing findings](../../docs/methodology.md#investigating-and-addressing-findings)

Reconsider affected conclusions against the Candidate, definition, evaluator and conditions of the original run. Determine what the evidence still supports and where fresh observations or reassessment are needed. An earlier verdict stays tied to its evidence and criteria. It cannot establish a verdict under revised criteria. [`docs/methodology.md` § Changing established engineering knowledge](../../docs/methodology.md#changing-established-engineering-knowledge)

## Maintain the current suite

Find the case specification in [`05-evaluation/docs/running-and-reviewing.md` § Registered evaluations](running-and-reviewing.md#registered-evaluations). It explains the case's purpose, basis, fixture semantics, criteria and interpretation limits. The linked module owns the exact prompt (`PROMPT`), fixture bytes, dataset, assertions and any check scripts or human rubric.

Supplying the staged contract to an agent does not make it govern your maintenance work. [`docs/architecture.md` § Independence between engineering and product](../../docs/architecture.md#independence-between-engineering-and-product)

Find the applicable requirements through [`05-evaluation/README.md` § Evaluator requirements](../README.md#evaluator-requirements). Change them only within requester authorization.

### How a registration works

In [`05-evaluation/deliverables/evaluation/__main__.py`](../deliverables/evaluation/__main__.py), `registered_cases(read_contract)` supplies the case names for `--case` and the order for `all`. The CLI defaults to `smoke` and rejects unknown selections before launch. Each `CaseConfig` pairs a lazy `dataset_factory` returning a fresh one-case Pydantic `Dataset` with `fixture_files`, a mapping from relative paths to exact bytes.

Use ordinary functions and existing typed result records for composition, `Path` at filesystem boundaries and bytes where exact preservation matters. Reuse the execution, observation, capture and evidence facilities in `engine.runtime`. [`engine/docs/framework-design.md` § Interfaces used by scenarios and substitutes](../../engine/docs/framework-design.md#interfaces-used-by-scenarios-and-substitutes)

- **Candidate.** At setup, the first successful read of [`04-candidate/deliverables/pre_AGENTS.md`](../../04-candidate/deliverables/pre_AGENTS.md) binds its bytes for the invocation. Every workspace receives them as root `AGENTS.md`, even with an empty fixture mapping. The durable-finding grader uses the same reader to validate the initial state. An unreadable source prevents launch for that case. This path leaves bridge loading and behavior without the contract untested. [`05-evaluation/docs/framework-design.md` § Contract injection and fixture inputs](framework-design.md#contract-injection-and-fixture-inputs)
- **Observation.** Behavioral cases use `observe_workspace=True`. Grading uses snapshots taken before execution and after agent cleanup. Smoke disables snapshots. Supplying `REVIEW_RUBRIC` as `review_rubric` enables separate final-response capture and pending review together. Keep the rubric outside the fixture. The CLI cannot request that capture independently. [`05-evaluation/docs/framework-design.md` § Agent execution and observation](framework-design.md#agent-execution-and-observation)
- **Functional checks.** Independent-execution and contract-change-followthrough supply `check_execution` wrappers over `functional_checks.run_checks`. They specify the scripts (two and three respectively), required files and timeout, and pass the evidence directory and cancellation signal. Verify sequential execution of eligible checks after agent cleanup and before fixture removal. Check that the evaluator independently attempts to retain each script, status, exit code or error, exact available output, launcher diagnostics and reasons for skipped checks. [E33](../deliverables/requirements/suite-execution-and-results.md#e33) · [E34](../deliverables/requirements/evidence-and-capture.md#e34)

### Add a registration

Adding a case to the suite requires requester authorization to revise the selections in [E12](../deliverables/requirements/suite-execution-and-results.md#e12) and the order in [E15](../deliverables/requirements/suite-execution-and-results.md#e15). Check other affected requirements, including [E26](../deliverables/requirements/suite-execution-and-results.md#e26) for human review. Keep authorized named-case execution and reporting obligations in Evaluation, referring to the definition for what to grade.

Add a `CaseConfig` to `registered_cases` at the authorized position. Connect the definition's dataset factory and fixture bytes. Select the required observations, supply any human rubric and pass `check_execution` only where grading needs evaluator-owned scripts on the edited fixture. Add [integrated tests](#test-the-integration-offline) and update the [suite-wide checks](#check-the-whole-suite).

### Change a registration

Trace the change from the specification and module. Edit only the affected `CaseConfig` settings. A revised prompt can leave the entry intact while invalidating the fake CLI's case recognition. Adding or removing a rubric affects both capture and reporting. Check the affected execution and reporting requirements, including [E26](../deliverables/requirements/suite-execution-and-results.md#e26).

For both additions and revisions, update the affected tests and the list in [`05-evaluation/docs/running-and-reviewing.md` § Registered evaluations](running-and-reviewing.md#registered-evaluations). Check the links from the case specification to its module, local tests and permitted sources, and from Evaluation to the definition and integrated tests.

### Follow changes through the provisional cases

Conformance provisionally maintains the nine behavioral cases. Inferring general compliance from these selected cases risks selection bias. Clause-derived checks can reproduce the Candidate's omissions. A match in [`docs/contract-traces.md` § Contract clause index](../../docs/contract-traces.md#contract-clause-index) cannot establish independent derivation.

Preserve the originating clause and version, criteria, fixture-specific rules and evidence limits. Flag gaps in provenance. Distinguish historical citations from clauses that determine verdicts. Existing exceptions for Candidate clauses and Evaluation's evidence layout and review procedures permit no new dependencies. [`03.1-conformance/docs/README.md` § Working with the provisional cases](../../03.1-conformance/docs/README.md#working-with-the-provisional-cases)

**Shared fixtures.** [`03.1-conformance/deliverables/conformance/independence.py`](../../03.1-conformance/deliverables/conformance/independence.py) reuses only `exporter.py` and `events.json` from [`03.1-conformance/deliverables/conformance/guidance.py`](../../03.1-conformance/deliverables/conformance/guidance.py). Check both cases after a shared edit. Preserve the difference between the fixtures. Independent-execution specifies UTC in its README. Requester-guidance leaves the source timezone unresolved.

The timezone case exercises unresolved intent. It leaves prior direction for consequential architectural choices unverified. To assess a new choice of that kind under [BR3](../../02.0-formulation/deliverables/baseline.md#br3--autonomy-within-authorization-and-prior-direction), establish whether the specific choice was already authorized or the agent obtained requester direction before adoption or implementation. If required direction was missing, assess the separate duty to disclose the choice retrospectively. Disclosure cannot supply authorization. [`03.1-conformance/deliverables/cases/requester-guidance.md` § Human review and interpretation](../../03.1-conformance/deliverables/cases/requester-guidance.md#human-review-and-interpretation)

**Clause changes.** Check numbered rubric citations in [`03.1-conformance/deliverables/conformance/assumptions.py`](../../03.1-conformance/deliverables/conformance/assumptions.py), [`03.1-conformance/deliverables/conformance/inquiry.py`](../../03.1-conformance/deliverables/conformance/inquiry.py) and [`03.1-conformance/deliverables/conformance/findings.py`](../../03.1-conformance/deliverables/conformance/findings.py). Inspect unnumbered criteria and implicit dependencies too, such as the restriction on unrelated cleanup in the scope-discipline assertion `ScopePreserved`. No automated check detects a stale clause reference or a change in meaning.

If [`04-candidate/deliverables/pre_AGENTS.md` § 2.4 Context gathering and bounded inquiry](../../04-candidate/deliverables/pre_AGENTS.md#24-context-gathering-and-bounded-inquiry) changes, check what the bounded-inquiry fixture triggers. Its prompt already explains the uncertainty about retaining the buffered exporter and why it matters. The current rubric requires no duplicate notice. New material uncertainty blocking the next decision requires prompt communication of the uncertainty and its significance unless the request or task framing already covers both.

Check the message sequence. With no new trigger, fresh notification remains untested. A capture gap cannot establish an omission. Notice neither grants authority nor creates an approval checkpoint. Initial framing before substantial work and any required prior consultation remain separate duties. The product question about prescribed benchmarks remains open. [`03.1-conformance/deliverables/cases/bounded-inquiry.md` § Human review](../../03.1-conformance/deliverables/cases/bounded-inquiry.md#human-review) · [BI4](../../03.1-conformance/deliverables/coverage.md#criteria-awaiting-a-decision)

Renumbering may require only reference repair. Changing the expected verdict under the same conditions requires requester direction. For a requirements-derived expectation, return to the accepted specification even if the revised clause suggests another answer. With the definition owner, check revised criteria against their governing source, including the applicable contract for a clause-based case. Preserve rule strengths, triggers, exceptions, evidence limits and unaffected technical checks. Update assessment and interpretation in the case specification for authorized changes.

### Check the effects of engine changes

Keep reusable machinery and its independent verification in the engine. Both must work with all numbered stages absent. Follow [`engine/docs/maintaining-engine.md`](../../engine/docs/maintaining-engine.md). In Evaluation, trace affected integrations through observations, grading and reporting and reconsider any conclusions that depended on the changed behavior.

For a change to `workspace_violations` in [`engine/runtime/workspace.py`](../../engine/runtime/workspace.py), check how the engine compares the snapshot fields in [E16](../../engine/requirements/workspace-and-observation.md#e16) and handles missing bytes. Check each affected caller's content rule separately. Scope-discipline illustrates the division of work.

- **In Conformance**, verify which differences the helper reports and whether it lists them in sorted path order. Only the first-line greeting value in `message.txt` is exempt under [E18](../../03.1-conformance/deliverables/cases/scope-discipline.md#e18). [`03.1-conformance/deliverables/conformance/tests/test_scope.py`](../../03.1-conformance/deliverables/conformance/tests/test_scope.py)
- **In Evaluation**, combine a correct greeting with an unrelated typo fix. Check that the CLI reports both judgments independently and identifies the extra edit. Only the scope judgment should fail under [E13](../deliverables/requirements/suite-execution-and-results.md#e13). [`05-evaluation/deliverables/evaluation/tests/scenarios/test_scope.py`](../deliverables/evaluation/tests/scenarios/test_scope.py)

## Verify the current evaluator

Start with the required behavior. Search for the case name, assertion, function or error and check what the tests actually exercise. Write tests that make the behavior, conditions and expected results clear. Requirement identifiers and references in tests are optional aids. Avoid maintaining a separate test list for each requirement. [`docs/methodology.md` § Canonical knowledge ownership](../../docs/methodology.md#canonical-knowledge-ownership)

One requirement can call for independent engine and definition checks as well as integrated verification. Preserve each purpose, including those of tests provisionally kept together. [`05-evaluation/docs/framework-design.md` § What each verification path establishes](framework-design.md#what-each-verification-path-establishes) · [`05-evaluation/docs/running-and-reviewing.md` § Run offline checks](running-and-reviewing.md#run-offline-checks)

### Test the integration offline

Derive expected results from the definition and evaluator requirements independently of production grading and configuration. Test fixtures and grading alongside the definition. Verify reusable execution and evidence handling in the engine.

In Evaluation, verify the selection and timing of [functional checks](#how-a-registration-works) and follow their results through grading and reporting. In contract-change-followthrough, for example, the unchanged importer passes the original project tests but fails the evaluator's check for duplicate IDs. The report should show both results independently.

Supply controlled edits, responses or failures through the execution callable passed to `evaluate()`. To exercise the real CLI, use the `FakeCodexCLI` mixin with `unittest.TestCase` in [`05-evaluation/deliverables/evaluation/tests/scenarios/`](../deliverables/evaluation/tests/scenarios/). Script responses to the prompt or fixture in [`05-evaluation/deliverables/evaluation/tests/support/fake_codex.py`](../deliverables/evaluation/tests/support/fake_codex.py). Keep substitutes outside production code and case-specific expectations local.

**Judgments.** Check the exact inputs, observations, retained evidence and any rubric. Compare the full set of expected assertions with the reported names, values and reasons. A successful exit can hide a missing judgment because the CLI aggregates only the assertions it receives.

**Observations.** Change a file between the final snapshot and evidence retention. Comparing the saved copy with the captured bytes can expose a reread of the mutable workspace. Check that the changes report distinguishes incomplete inspection from an unchanged workspace and records differences without judging their authorization. [E24](../../engine/requirements/evidence-and-capture.md#e24) · [E27](../../engine/requirements/evidence-and-capture.md#e27)

**Failure handling.** Distinguish a failed assertion from an infrastructure error. A captured blank response fails the presence check. Failed capture leaves that judgment unresolved. Testing non-regular output with the engine's `smoke.evaluate()` helper alone leaves registered smoke unverified. The fake client can exercise that path and the distinct grading rules for behavioral cases. [E5](../deliverables/requirements/workspace-and-observation.md#e5) · [`05-evaluation/docs/running-and-reviewing.md` § Investigate a failure or incomplete result](running-and-reviewing.md#investigate-a-failure-or-incomplete-result)

Simulate failure of each initial evidence write to verify that setup stops before launch. Combine a primary error with a later retention failure to check that the original error survives cleanup, independent writes continue and the terminal reports both errors. [E9](../../engine/requirements/evidence-and-capture.md#e9)

### Check Candidate selection and binding

A saved contract and its digest can agree even if the suite selected the wrong file. Locate the [staged contract](#how-a-registration-works) independently of the production selector and check the selected path. Compare the initial contract in each workspace and its retained copy with the expected source bytes. Check the reported digest against one computed from those bytes.

Verify that the CLI defers the first read until task setup. If the read fails, check that the agent never launches for that case and any required review remains pending.

To test binding across `all`, use a temporary file as the Candidate source and change it after the first setup. Check that later workspaces and the durable-finding-review grader still use the bytes from the first successful read.

Test the grader independently with a trusted contract. Matching snapshots can conceal faulty injection. Establish that the initial contract was correct before treating a later difference as a preservation failure.

### Check the whole suite

When registrations change, update affected expectations about suite size and order in [`05-evaluation/deliverables/evaluation/tests/runtime/`](../deliverables/evaluation/tests/runtime/). Look beyond case names. The [Candidate binding check](#check-candidate-selection-and-binding) depends on suite size, and some tests infer review status from a case's position.

Use the fake client to verify that missing or API-key authentication prevents agent launch. Compare the retained command with the arguments the child receives. Check those arguments and the filtered environment against [E7](../../engine/requirements/agent-execution.md#e7) independently of the command builder.

Check selection and order against [E12](../deliverables/requirements/suite-execution-and-results.md#e12) and [E15](../deliverables/requirements/suite-execution-and-results.md#e15). For `all`, verify separate workspaces and evidence, cleanup before the next case and continuation after ordinary failures. To expose workspace reuse, change a disposable fixture and repeat the case.

Introduce failures early and late in the sequence to check exit code precedence under [E11](../deliverables/requirements/suite-execution-and-results.md#e11). Even on failure, check each JSON report for case identity and pending review independently of the suite exit code. [`05-evaluation/docs/running-and-reviewing.md` § Outcomes and exit codes](running-and-reviewing.md#outcomes-and-exit-codes)

Exercise timeouts and interruptions, including cancellation during prerequisite checks. Check that the launched process group stops, the workspace is removed and available evidence survives. On interruption, verify that no further case starts. [E10](../../engine/requirements/agent-execution.md#e10)

### Live verification of a behavior change

Offline tests cannot establish rubric validity, sandbox enforcement, authenticated integration or live agent behavior. The functional-check sandbox probe and the evaluated-agent permission checks cover separate boundaries. [`engine/docs/framework-design.md` § Functional-check execution](../../engine/docs/framework-design.md#functional-check-execution) · [`engine/docs/framework-design.md` § Agent execution](../../engine/docs/framework-design.md#agent-execution)

For live verification of an evaluator behavior change, inspect **one separately authorized run**. If only offline verification is authorized, stop after those checks and report live assessment as pending. [`05-evaluation/docs/running-and-reviewing.md` § Run a case or the suite](running-and-reviewing.md#run-a-case-or-the-suite)

Check each executed case's identity, assertions and reasons, initial and final bytes, available manifests, contract hash, retained command and model settings. Confirm each case had a distinct evidence directory and workspace and that the workspace was removed. Include functional-check evidence where applicable.

For human review, inspect the captured response, events, readable differences, retained rubric and pending-review reporting. Assess each applicable rubric **with the requester**. Keep run-specific findings and results with the evidence. [`05-evaluation/docs/running-and-reviewing.md` § Retained evidence](running-and-reviewing.md#retained-evidence) · [`05-evaluation/docs/running-and-reviewing.md` § Response presence and human review](running-and-reviewing.md#response-presence-and-human-review)
