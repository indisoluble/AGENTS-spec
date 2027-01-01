# Maintaining the evaluation engine

## Develop and maintain reusable evaluation infrastructure

What must a caller be able to rely on, and how could a change make an evaluation misleading? These questions guide new development, investigation and maintenance alike. Apply the shared methodology starting with the concern at hand and follow its effects as far as they extend. [`docs/methodology.md` § How the practices work together](../../docs/methodology.md#how-the-practices-work-together)

### Identify the need and its owner

When no requirement or component exists yet, describe the situation that calls for new behavior. Compare two outcomes the caller needs to distinguish. What would you have to observe, and when? For existing behavior, start with the applicable requirements and the component that implements them. [`engine/README.md` § Engine requirements](../README.md#engine-requirements)

Suppose a caller asks whether a file was preserved. An untouched file and a replacement with identical bytes and permissions can produce the same initial and final snapshots. Those snapshots let you compare the recorded states. They cannot establish that the file was never replaced.

Distinguish a missing observation in one run from a limit of the method itself. Take the example, the limit and its consequences to the definition owner. If the intended guarantee is unclear, follow the question back to the owner of the requirement. Keep the stronger conclusion open even if every comparison passes. [`docs/methodology.md` § Progressive refinement](../../docs/methodology.md#progressive-refinement)

Can you specify and verify the technical behavior independently of a particular product expectation? One caller may need a reusable facility. Two callers alone do not justify a generic utility. Similar checks can express different policies.

For example, the engine can compare captured bytes. The definition owner specifies which differences the criteria allow. The integrated evaluator determines which checks to run together and verifies that the intended inputs and judgments reach the right cases.

### Choose how to meet the need

Try the existing facilities, alone or in combination. For a final-state rule, the caller might only need to supply a specialized content comparison to the existing snapshot checker. That leaves the engine unchanged. A criterion about intervening actions would require a different observation method.

Where a technical capability is missing, compare extending a component with introducing or replacing one. Weigh what each alternative can establish, how it fails, what callers would have to change and the effort to learn, verify and maintain it. [`docs/methodology.md` § Selecting complementary engineering practices](../../docs/methodology.md#selecting-complementary-engineering-practices)

For evaluation definitions, the accepted direction is a small project-owned Python interface developed from demonstrated needs, retaining Pydantic Evals behind it. Existing direct library use can continue. The decision alone authorizes no implementation, migration, dependency changes or revision of evaluator requirements. [DEC-045 — Python interface for evaluation definitions](../../docs/decisions/DEC-045-python-interface-for-evaluation-definitions.md#dec-045--python-interface-for-evaluation-definitions)

Keep the engine usable and independently verifiable without numbered stages. Check indirect dependencies too, including examples, test data, helpers, subprocess commands, import paths and working directories. You can investigate effects on a caller without making its files necessary to maintain the engine. [`docs/architecture.md` § Direction of stage references](../../docs/architecture.md#direction-of-stage-references)

### Develop and verify a bounded change

Before implementation, establish what the caller must supply, what the engine guarantees, the limits of those guarantees and how to verify them. Include observable effects, failure behavior and what evidence must survive. Take unresolved choices about required behavior to the requester with their consequences. Check authorization for the work itself and exercise discretion over implementation details within that scope. [`docs/methodology.md` § Recording and respecting decisions](../../docs/methodology.md#recording-and-respecting-decisions)

Definitions and infrastructure can develop together. Bring forward the work needed to preserve both test-first relationships and Automation. A planned delay in engine work does not establish technical infeasibility. Wherever automation is reasonably and technically feasible, implement the check as soon as technically possible, even when execution must wait. [`docs/methodology.md` § Test-first iteration](../../docs/methodology.md#test-first-iteration)

For missing behavior, start with the applicable executable test wherever technically feasible. Confirm that an initial failure comes from the missing behavior. A broken substitute, for example, can prevent a test from reaching the code in question. Exercise applicable checks as early as feasible and frequently as you work.

Derive expected results independently of the implementation. Supply controlled execution substitutes through the documented interfaces. For a snapshot change, check comparison and missing-byte handling in the engine before verifying the consuming case. Preserve independent negative controls, including cleanup and evidence failures. [`engine/docs/framework-design.md` § Interfaces used by scenarios and substitutes](framework-design.md#interfaces-used-by-scenarios-and-substitutes) · [`engine/README.md` § Verify the engine offline](../README.md#verify-the-engine-offline)

Work in coherent increments, keeping the engine testable between them wherever feasible. Completing an increment includes consolidating what you learn with the owners of the affected requirements, guidance, code and tests. Preserve consequential findings, unsuccessful investigations and remaining uncertainty even when the implementation stays unchanged. [`docs/methodology.md` § Consolidating engineering knowledge](../../docs/methodology.md#consolidating-engineering-knowledge)

### Implementation quality

Professional implementation quality is required across all maintained engine software, including tests, fixtures, substitutes and supporting utilities. Match the effort to the complexity and consequences of the work. Choose techniques for the problems they solve.

Kent Beck's **Simple Design**, adapted here from [Martin Fowler's account](https://martinfowler.com/bliki/BeckDesignRules.html), is the principal recommendation for implementation design.

- **Satisfy requirements and pass applicable tests.** Check what a pass establishes and what remains unverified. A test that checks only the exit status can miss a lost diagnostic or a missing judgment.
- **Express intent.** Use descriptive names and structure to explain responsibilities. Make the starting conditions, action and expected outcome clear in tests. Explain reasons and limits that the code leaves unclear.
- **Avoid duplicated knowledge.** When several places must change for the same reason, look for a single decision you can maintain in one place. Similar code can express independent decisions. Keep test expectations independent too. Computing the expected result with the function under test can hide a defect.
- **Retain only necessary elements.** Justify abstractions, configuration and optimization by present needs or evidence. A shorter implementation that obscures ownership or combines unrelated responsibilities can be harder to change.

#### Keep changes local

Give each component a focused interface. Make its dependencies and side effects visible, especially where it starts processes, changes files or publishes results. Keep details likely to change together near their owner. Supplying an execution function lets the same runner use a real launcher or a substitute without embedding either choice in the runner.

Name consequential constants by purpose and include units where relevant. Keep each value with the decision it implements and explain non-obvious bounds. The default check timeout and the launcher's additional allowance happen to be five seconds each. Changing the time allowed for a check need not change the allowance for startup and returning the result. [`engine/docs/framework-design.md` § Deadlines and cleanup](framework-design.md#deadlines-and-cleanup)

#### Protect observations and independent judgments

Validate data where invalid or ambiguous inputs could change a conclusion. Keep observations associated with the execution that produced them. Distinguish an absent observation from an observed empty state, missing bytes from empty bytes and an infrastructure error from a false assertion.

One judgment must never alter another's evidence. Consider immutable values or isolated copies where sharing would allow interference. Check nested data and retained evidence too. When changing a representation, check what callers actually accept, even if the new representation carries the same information.

#### Preserve results through failure and cleanup

Make clear who acquires, uses and releases each resource. Follow the lifetime of workspaces, processes and evidence through partial setup, timeout, interruption and cleanup. Preserve the primary failure and available results when another operation fails. Report secondary failures distinctly.

For example, under [E9](../requirements/evidence-and-capture.md#e9), stop normal setup before launch if an initial evidence write fails. During later retention, attempt the remaining independent writes even if one fails. Simulate a failed execution followed by a failed write. Check which errors reach the terminal and what evidence survives.

### Follow the effects of a change

- When [refactoring](https://martinfowler.com/bliki/DefinitionOfRefactoring.html), preserve observable behavior, including diagnostics and failure paths. Establish how to detect a regression before restructuring.
- When correcting a defect, verify the correction against the original failure conditions and the existing requirement.
- Changing what counts as correct requires the requester's acceptance. Establish the revised expectations before changing the implementation.

Keep substantial restructuring distinguishable from behavior changes where that helps you verify each. Trace the effects through supported calls and entry points, implicit caller assumptions, stored evidence and reports. On dependency upgrades, recheck affected behavior such as cancellation, result types, judgment names, Pydantic Evals assertion reasons and rendering. Preserve compatibility, security boundaries and guarantees outside the intended change. [`docs/methodology.md` § Changing established engineering knowledge](../../docs/methodology.md#changing-established-engineering-knowledge)

Verify the infrastructure independently. Work with the respective owners to verify affected definitions against their governing expectations and check the integration against its own commitments. For example, a report can display every judgment it received while omitting one the caller required.

Revisit earlier conclusions for the versions and conditions affected. Could the original observations support a fresh assessment? A reporting defect might leave them intact. An observation never captured remains unavailable for that run. Identify where new observations are needed and report what remains unverified. [`docs/methodology.md` § Adequate validation](../../docs/methodology.md#adequate-validation)

#### Simplify, replace or retire a facility

Before combining similar code, compare what each operation promises. In [`engine/runtime/workspace.py`](../runtime/workspace.py), `workspace_changes` skips identical entries when reporting differences. For two regular files, `workspace_violations` checks that both sets of bytes are available and calls the supplied content rule even for equal bytes. Sharing the shortcut would hide missing bytes and could let an unchanged file pass a rule that requires an edit.

Before removing a facility, establish which uses have ended and how remaining obligations will be met. Even if every known caller supplied an explicit fixture mapping, [E22](../requirements/workspace-and-observation.md#e22) would still require the smoke helper's default when the mapping is omitted. An explicitly empty mapping must suppress that default.

Verify any replacement and preserve each necessary verification purpose. Keep the reasons, evidence and relationships needed to interpret earlier results or reproduce the work. Retiring code alone leaves accepted decisions in force. [`docs/methodology.md` § Preserving historical relationships](../../docs/methodology.md#preserving-historical-relationships)

## Current Python conventions

These recommendations apply only to the current engine and require no retrospective migration.

- Follow applicable [PEP 8](https://peps.python.org/pep-0008/) guidance and sound existing project conventions.
- Prefer ordinary functions and cohesive modules where sufficient. Use classes when their responsibilities justify them.
- Use meaningful types and typed records to preserve consequential distinctions. Reuse existing result records where suitable. Add annotations where they clarify interfaces or assumptions, improve understanding or aid verification.
- Use `pathlib.Path` at ordinary filesystem boundaries. Preserve lower-level operations where correctness or security depends on them, such as inspecting entries without following links. Use bytes wherever exact preservation matters.
- Prefer context managers and structured cleanup where they preserve available results and primary failures.
- Continue using `unittest` and controlled substitutes where they provide adequate verification.

## Why one practice with Simple Design

**Accepted.** New facilities and changes to existing ones raise the same questions about ownership, evidence and preservation of guarantees. Separate practices would repeat that work. The shared methodology guides development and verification but leaves many implementation choices open.

Simple Design gives contributors common grounds for reviewing those choices. A prescribed set of techniques would add learning and maintenance costs even for small changes. The engine therefore requires professional quality, recommends Simple Design and leaves individual techniques to engineering judgment. Contributors still need to examine risks specific to evaluation, such as interference between judgments and loss of evidence during cleanup.

The linked accounts of Simple Design, refactoring and Python style are freely accessible. [Article 2 of the WIPO Copyright Treaty](https://www.boe.es/buscar/doc.php?id=BOE-A-2010-9638) excludes procedures and methods of operation as such from copyright protection. This supports applying the techniques without charge in original commercial work. Reproducing the sources is a separate matter.
