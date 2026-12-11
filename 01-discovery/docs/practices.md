# Discovery practices

Work from a concrete situation in which the agent's behavior matters to the requester. A need, an example, an existing rule or an unanswered question can each be a starting point. Use as much structure as it takes to understand the behavior and explain what is still open. The shared methodology establishes how to apply reference BDD and resolve methodological questions. [Cucumber's Discovery workshop](https://cucumber.io/docs/bdd/discovery-workshop/) · [`docs/methodology.md` § Applying engineering practices proportionately](../../docs/methodology.md#applying-engineering-practices-proportionately) · [`docs/methodology.md` § Resolving methodological questions](../../docs/methodology.md#resolving-methodological-questions)

## Investigate a behavioral question

Describe what the requester experienced, what they wanted to achieve and why the difference matters. If no established objective explains the need, keep a short account of the situation and the open question where the need can be revisited. It may help refine an existing objective or lead to a new one.

When feedback prompts the question, record what was tried, the conditions, what was observed and why it matters. Distinguish the observation from possible explanations. For example, a log showing that an agent sent a reply may leave open whether it explained a blocker. Keep the facts and the limits of the evidence understandable within Discovery so the observation can inform further exploration. [`docs/architecture.md` § Direction of stage references](../../docs/architecture.md#direction-of-stage-references)

## Establish or revise an objective

State the desired outcome in the requester's terms. Compare it with existing objectives to see whether the difference concerns the outcome, its priority, the reason for pursuing it or simply a possible way to achieve it. Check the scope and source of existing direction. Ask the requester to settle a new outcome, a change of priority or a tradeoff that their direction leaves open. Preserve a proposed change as such until decided.

## Develop a proposed behavioral rule

Describe what the agent could do under the relevant conditions and how that could contribute to the intended outcome. Try a case where the rule would help. Vary a fact such as the requester's permission or the purpose of the action. Would the same behavior still serve the objective? A counterexample can reveal an exception, narrow an overbroad rule or distinguish two plausible interpretations. Conversely, several cases can suggest a rule that explains them.

Check the cases against the scope, permissions and exceptions in the requester's recorded direction. Consider what the agent could know or do in each case and what an observer could see that distinguishes the outcomes. These questions expose assumptions about feasibility and evaluability while leaving the choice of solution open. Investigate a missing fact at its source. When the choice depends on what the requester wants, present the distinguishing case, the plausible outcomes and their consequences for a product decision.

For example, the requester settled how to treat reading existing documentation, including reading to resolve a blocker. That decision leaves open whether using a prescribed benchmark to choose an approach calls for different communication than using it to validate a settled limit. The purpose of the benchmark distinguishes the cases worth putting to the requester. [`01-discovery/deliverables/open-questions.md` § Reading existing project documentation](../deliverables/open-questions.md#reading-existing-project-documentation) · [`01-discovery/deliverables/open-questions.md` § Prescribed benchmarks](../deliverables/open-questions.md#prescribed-benchmarks)

Example Mapping is recommended when several rules, cases or questions are easier to understand together. Name the need under exploration, group cases around the rules they illustrate or challenge, and note questions or assumptions as they arise. A sketch, short notes or a conversation can serve the purpose. The usefulness of an example determines whether to record it. [Cucumber's Example Mapping](https://cucumber.io/docs/bdd/example-mapping/)

## Add or revise a proposed example

For a recorded example, prefer **Given/When/Then**. This familiar structure makes a case easy to read and saves deciding on a format each time.

- **Given** describes the initial circumstances that affect the answer, including relevant permissions or limits.
- **When** identifies the action or event under consideration.
- **Then** describes the proposed observable outcome.

Include the details that make the case turn out this way. If two outcomes are plausible, explain which assumption distinguishes them and leave the choice open. Ordinary prose or another representation is appropriate when it conveys the distinction more clearly. Discussion, sketches and working notes can use any convenient form. [Cucumber's guidance on concrete examples](https://cucumber.io/docs/bdd/examples/)

Write precisely enough for a reader to understand and challenge the proposed outcome. Given/When/Then can be used without executable Gherkin or pass/fail criteria. An existing example uses it to illustrate the decision about reading project documents. The case itself remains proposed, and its notes explain exactly what the requester settled. Preserve that distinction when revising a case. [EX-BI-007 — Reading existing project documents remains context gathering](../deliverables/proposed-examples/bounded-inquiry.md#ex-bi-007--reading-existing-project-documents-remains-context-gathering)

## Record a requester decision

Record who decided what and when, the proposal or version reviewed, the reasons given and the conditions, exceptions and cases covered. Mark the question settled to that extent. Keep any remaining question open and identify uncertainty about what can be attributed to the decision.

A requester conclusion may settle a product question while requirement acceptance is pending. If a conclusion addresses only one aspect of an example, record that limit with the case. Retaining the example preserves the exploration. Formulation records the behavior covered by a product acceptance decision. Implementing a change requires its own authorization.

## Consolidate a bounded increment

When completing a bounded increment of Discovery work, bring the resulting knowledge together with the existing objectives, rules, examples, questions and conclusions it affects. Follow the effects beyond the original subject. For example, a new exception to one rule may change how a case shared with another rule should be understood.

Compare overlapping accounts, merge what they establish in common and preserve distinctions that change an outcome or the scope of a decision. Where accounts conflict, identify the incompatible claims, their sources and what would resolve the conflict. Keep established decisions within their recorded scope. Retain the reasons, qualifications, uncertainties and references someone needs to continue or revisit the work. Remove redundant cases, incidental observations and working material once their consequential content is preserved.

An increment can finish with an unresolved question. Record what was learned, what remains open and which proposals are affected. This consolidation is part of completing the work, including when the subject needs further exploration before Formulation.

In Formulation, contributors use this knowledge to define precisely the behavior and constraints the requester accepts. A proposal may inform several requirements, several rules may contribute to one requirement, and some proposals or alternatives may go no further. Preserve enough of the distinguishing cases and the requester's reasoning to make those choices understandable without reconstructing the exploration.
