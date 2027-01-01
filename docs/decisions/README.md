# Shared engineering decisions

Start with the current specification to see what applies. Use these records to understand why. Decisions specific to one stage or the shared engine stay with that owner.

## Find a record

- **By identifier.** In [`docs/decisions/`](./), open the file whose name starts with the identifier. Search the repository for that identifier to find references and later qualifications.
- **By subject.** Browse filenames or search the records for a distinctive phrase. Try `first-line greeting` to find [DEC-013 — Ownership of integrated evaluator requirements](DEC-013-ownership-of-integrated-evaluator-requirements.md#dec-013--ownership-of-integrated-evaluator-requirements). Its status paragraph explains why the comparison stayed with the case.
- **From a specification.** Follow links beside the relevant rule. For example, [`docs/architecture.md` § Direction of stage references](../architecture.md#direction-of-stage-references) links to the decision explaining why test-first work gives Candidate no additional inputs.

## Questions that filenames can miss

- **What can I rely on when starting Discovery?** For established knowledge, see [DEC-036 — Reliance on established engineering knowledge](DEC-036-reliance-on-established-engineering-knowledge.md#dec-036--reliance-on-established-engineering-knowledge). For the status of examples, see [DEC-034 — Specification-level acceptance](DEC-034-specification-level-acceptance.md#dec-034--specification-level-acceptance).
- **Must stage guides follow the same layout?** Compare the required entry points in [DEC-027 — Documentation roles within numbered stages](DEC-027-documentation-roles-within-numbered-stages.md#dec-027--documentation-roles-within-numbered-stages) with the recommendations and partial withdrawal in [DEC-033 — Consistency across stage documentation](DEC-033-consistency-across-stage-documentation.md#dec-033--consistency-across-stage-documentation).
- **Why split testing across stages?** See [DEC-012 — Seven-stage pipeline and shared evaluation engine](DEC-012-seven-stage-pipeline-and-shared-evaluation-engine.md#dec-012--seven-stage-pipeline-and-shared-evaluation-engine) for why tests have different owners and [DEC-022 — Complete solution specification and evaluation independence](DEC-022-complete-solution-specification-and-evaluation-independence.md#dec-022--complete-solution-specification-and-evaluation-independence) for when a complementary check is needed. For the rejected `automation/` stage, see [DEC-004 — Responsibility-based BDD organization](DEC-004-responsibility-based-bdd-organization.md#dec-004--responsibility-based-bdd-organization).
- **Where did the Authority guide go?** Trace its contents in [DEC-018 — Redistribution of Authority](DEC-018-redistribution-of-authority.md#dec-018--redistribution-of-authority). For the separate policy change, see [DEC-026 — Requester-only engineering decision authority](DEC-026-requester-only-engineering-decision-authority.md#dec-026--requester-only-engineering-decision-authority).

## Follow a change

Check the status of the provision you need. A later decision can leave part of an earlier one in force. Follow the distribution and adoption link in [DEC-014 — Conventional Candidate stage with a five-file staging boundary](DEC-014-conventional-candidate-stage-with-a-five-file-staging-boundary.md#dec-014--conventional-candidate-stage-with-a-five-file-staging-boundary) to see which installation guidance still applies.

To revisit an alternative, search for the constraint behind the choice. For example, `EV-04` leads from an assessment to [DEC-045 — Python interface for evaluation definitions](DEC-045-python-interface-for-evaluation-definitions.md#dec-045--python-interface-for-evaluation-definitions). Look for `hybrid` there to see when the cost of isolating a library might justify another comparison. Follow only the relationships that bear on your question.
