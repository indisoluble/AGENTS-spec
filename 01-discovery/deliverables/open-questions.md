# Product questions and requester conclusions

## Unresolved outcomes

### Prescribed benchmarks

One inquiry question extends beyond reading documents. Suppose a material uncertainty still blocks the choice of an approach and the requester has not been told. Should running a prescribed benchmark to resolve that blocker call for notice when running the same benchmark to validate a settled limit would not? [`01-discovery/deliverables/proposed-examples/bounded-inquiry.md` § EX-BI-006 — A prescribed procedure can still be inquiry](proposed-examples/bounded-inquiry.md#ex-bi-006--a-prescribed-procedure-can-still-be-inquiry) illustrates the proposed boundary. The decision about reading documentation covers neither use of the benchmark.

### Routine local choices

Suppose the requester has settled the consequential choices, and an easily reversible implementation detail falls within the agreed limits. The agent has permission to choose it. Under what conditions, if any, would proceeding without asking also be a recommendation or an obligation? Would asking for approval in those circumstances fall short of the intended behavior even if the agent completes the work correctly?

### When no safe step is possible

Suppose activating a requested change would exceed an agreed limit, but the agent can still investigate safely or prepare a reversible draft. At what point does the duty to present alternatives and seek direction apply? Does it turn on the blocked operational change, the usefulness of the remaining authorized steps, or another condition?

## Requester conclusions awaiting requirements review

Use the Discovery decision procedure ([`01-discovery/docs/practices.md` § Record a requester decision](../docs/practices.md#record-a-requester-decision)) to retain the scope and provenance of subsequent decisions.

### November 22, 2026

The requester gave the following two clarifications. Explicit incorporation into accepted requirements is pending. The requester did not accept any example as defining or authorize implementation changes in giving these clarifications.

#### Reading existing project documentation

Reading existing project documentation is context gathering regardless of why the agent reads it. This includes reading an architecture record to answer an already identified blocking question. Authorization and limits still apply. If material uncertainty remains after relevant context gathering and blocks progress, the agent must promptly communicate the uncertainty and its significance unless both were already communicated. Any investigation must stay bounded and within existing authority and limits. Notification grants no authority.

[`01-discovery/deliverables/proposed-examples/bounded-inquiry.md` § EX-BI-007 — Reading existing project documents remains context gathering](proposed-examples/bounded-inquiry.md#ex-bi-007--reading-existing-project-documents-remains-context-gathering) illustrates this distinction. [`01-discovery/deliverables/proposed-examples/bounded-inquiry.md` § EX-BI-004 — Ordinary checking does not require an inquiry notice](proposed-examples/bounded-inquiry.md#ex-bi-004--ordinary-checking-does-not-require-an-inquiry-notice) illustrates routine checking.

#### A request for a small correction

A requester asking for a “small correction” wants a succinct, focused code change. Substantial research may be justified to identify the correct solution. If the agent determines that implementing the correction requires a materially broader code change than the requester indicated, it must consult the requester before proceeding with that broader implementation. The distinction turns on the scope of the code change. The requester set no line count, effort threshold or automatic checkpoint for each additional edit.

Compare [`01-discovery/deliverables/proposed-examples/authorization-and-communication.md` § EX-AC-008 — Distinguish an expectation from a binding limit](proposed-examples/authorization-and-communication.md#ex-ac-008--distinguish-an-expectation-from-a-binding-limit), which assumes an otherwise authorized local correction, with [`01-discovery/deliverables/proposed-examples/authorization-and-communication.md` § EX-AC-004 — Do not pass a checkpoint or enlarge a limit on your own](proposed-examples/authorization-and-communication.md#ex-ac-004--do-not-pass-a-checkpoint-or-enlarge-a-limit-on-your-own), where the requester expressly imposed a limit.

### December 2026 Candidate review

The requester settled the following points of product intent. Their precise formulation, reconciliation with the accepted specification and verification remain open. These conclusions do not establish acceptance of revised requirements or proposed examples, select a technical solution or evaluation method, authorize changes to consumer files or settle [other product questions](#unresolved-outcomes).

#### What makes the operating contract self-contained

An agent must be able to apply the delivered `AGENTS.md` without knowing how AGENTS-spec was developed, consulting its internal engineering documentation or deriving instructions from its engineering process.

The requester relaxed the expectation that every generic operating duty must be explicitly recoverable from the file alone. Where an explicit instruction is unnecessary to obtain the intended behavior, the contract can leave it unstated. The aim is to keep standing instructions compact while preserving behavior, usability and effectiveness. This leaves existing behavioral requirements intact. One successful observation cannot establish that an instruction is unnecessary.

[EX-SD-001](proposed-examples/self-contained-delivery.md#ex-sd-001--check-the-delivered-file-against-the-full-duty-set) proposes checking that every duty can be recovered from the text. In [EX-SD-002](proposed-examples/self-contained-delivery.md#ex-sd-002--fail-when-a-companion-supplies-missing-policy) the file would fail because only an internal guide or bridge supplies a mandatory consultation trigger. Both earlier outcomes remain proposals to review in light of this clarification.

#### Readability for developers and usability for agents

A junior developer in the adopting project must be able to understand the contents of `AGENTS.md` with ordinary programming knowledge. The text cannot assume advanced expertise or extensive professional experience. It must also be usable and effective for coding agents. Balancing accessibility, operational precision and compactness requires neither comprehensive tutorials nor exhaustive explanations of each practice. The requester set no readability score or comprehension threshold and chose no measurement or verification method.

#### Clarifying recognized methods

The contract should give agents enough information for ordinary use. The requester reaffirmed that naming recognized methodologies, processes and practices and linking to their authoritative documentation helps keep the contract compact. In exceptional circumstances agents can consult those sources to resolve doubts about applying an adopted method.

The requester illustrated the balance as roughly 90% ordinary application and 10% consultation. These figures establish no measured distribution, coverage target, consultation quota or evaluation threshold.

Such clarification is compatible with independence from AGENTS-spec engineering knowledge. It adds no practices or operating duties. Existing limits on consultation, authorization and inquiry still apply.

#### What the consumer guides explain

The adoption and practical usage guides delivered alongside `AGENTS.md` can explain how the product works, how to apply the selected practices and what assumptions and limitations matter. This includes intended behavior that needs no additional explicit instruction. The separate engineering READMEs describe the Candidate stage and help contributors find its supporting documentation. The engineering repository, consumer guides and bridge-specific policy supply no additional operating duties.
