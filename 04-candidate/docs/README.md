# Working in Candidate

For an introduction to the work and the five staged files, see [`04-candidate/README.md`](../README.md). Find the selected solution through [`03.0-design/README.md` § Documentation](../../03.0-design/README.md#documentation) and the accepted requirements and constraints in [`02.0-formulation/deliverables/baseline.md`](../../02.0-formulation/deliverables/baseline.md).

## Realize the selected solution

| Contributor question | Where to start |
| --- | --- |
| Where do I start without a contract? How do I recognize a gap in Design? | [`04-candidate/docs/maintaining-candidate.md` § Establish what to realize](maintaining-candidate.md#establish-what-to-realize) |
| How do I work test-first and use feedback without tailoring instructions to a test? | [`04-candidate/docs/maintaining-candidate.md` § Work with test-first evaluation](maintaining-candidate.md#work-with-test-first-evaluation) |
| Can I simplify or move an instruction within my authorization? | [`04-candidate/docs/maintaining-candidate.md` § Decide how to express the solution](maintaining-candidate.md#decide-how-to-express-the-solution) |
| Does the whole package preserve the solution, including interactions? | [`04-candidate/docs/maintaining-candidate.md` § Trace the realization in both directions](maintaining-candidate.md#trace-the-realization-in-both-directions) |
| Can I rely on what an agent or tool already does? | [`04-candidate/docs/maintaining-candidate.md` § Investigate agent and tool capabilities](maintaining-candidate.md#investigate-agent-and-tool-capabilities) |
| What does earlier evidence still support after a change? | [`04-candidate/docs/maintaining-candidate.md` § Verify and judge the evidence](maintaining-candidate.md#verify-and-judge-the-evidence) |
| How do I investigate a failure, inconclusive result or implementation limit? | [`04-candidate/docs/maintaining-candidate.md` § Investigate findings and reconsider](maintaining-candidate.md#investigate-findings-and-reconsider) |
| What else needs checking or updating to complete the increment? | [`04-candidate/docs/maintaining-candidate.md` § Follow changes through the package](maintaining-candidate.md#follow-changes-through-the-package) |

## Work on the files

- **Contract.** Check self-containment, measure size and assess loading headroom. [`04-candidate/docs/maintaining-candidate.md` § Keep the contract self-contained and portable](maintaining-candidate.md#keep-the-contract-self-contained-and-portable)
- **Consumer guides.** Revise an adoption explanation or practical walkthrough and check what readers can understand and do. [`04-candidate/docs/consumer-guides.md`](consumer-guides.md)
- **Bridges.** Check the import or instruction to follow the contract and investigate what actually loaded. [`04-candidate/docs/delivery.md` § Diagnose a delivery or loading issue](delivery.md#diagnose-a-delivery-or-loading-issue)
- **Delivery.** Find the file mapping and verify references in staging, future distribution or an adopting project. [`04-candidate/docs/delivery.md`](delivery.md) · [`04-candidate/docs/delivery.md` § Known delivery defects](delivery.md#known-delivery-defects)

## Find a decision

- Why use one practice? Which test-driven development (TDD) techniques apply? [`04-candidate/docs/maintaining-candidate.md` § One practice with selected TDD techniques](maintaining-candidate.md#one-practice-with-selected-tdd-techniques)
- What changed about requester review of wording compromises? [`03.0-design/docs/decisions.md` § Selected design and retained decisions](../../03.0-design/docs/decisions.md#selected-design-and-retained-decisions)
- Why distribute five files and retain the origin URL? [`docs/decisions.md` § Distribution, adoption and repository attribution](../../docs/decisions.md#distribution-adoption-and-repository-attribution)
