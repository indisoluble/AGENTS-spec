# Product objectives and rationale for AGENTS-spec

The requester wants to delegate work to a coding agent without losing control of consequential decisions or the ability to change the software later. These objectives explain what the operating contract (`AGENTS.md`) is meant to achieve.

## Established objectives

On 1 January 2027 the requester confirmed token control as the first priority. Two goals share second priority, with no precedence between them. One concerns the requester's ability to follow and direct the agent's work. The other concerns people's ability to review and change the resulting software. They can reinforce each other. Understanding the effects of a proposed change, for instance, helps the requester decide whether to proceed. Knowledge continuity supports all three.

The numbers identify objectives independently of priority. The R headings explain how particular behaviors can help. The requester decides which rules and examples an accepted specification covers. Selecting a solution and authorizing implementation are separate decisions. All accepted requirements retain equal authority. No priority excuses a breach of a mandatory obligation.

Assessing results takes comparative evidence and requester feedback where relevant. Contract size and message counts alone cannot establish savings, understanding or adherence. The objectives set no quantitative thresholds or comprehensive acceptance criteria.

### DIS-OBJ-001 — Control token consumption

**First priority.** An agent can spend most of its available tokens pursuing one approach before learning from results, reconsidering its direction or telling the requester about a problem that affects the next decision.

The aim is to control token consumption indirectly. Small, coherent and proportionate commitments limit how much work the agent takes on before reassessing. A short task can fit in one step. The objective sets no universal step size, token quota or cap on the total effort needed to investigate, reason, implement and validate a sound solution. Separate requester limits still apply. Demonstrating savings requires actual usage data for comparable work.

#### R1 — Proportionate commitments and bounded inquiry

A focus on the next meaningful decision or result helps avoid speculative work while allowing enough reasoning, related changes and validation. A small correction can justify extensive investigation without authorizing a materially broader implementation. [`01-discovery/deliverables/open-questions.md` § A request for a small correction](open-questions.md#a-request-for-a-small-correction)

Investigating the question that blocks the next decision makes it easier to stop when the evidence is sufficient. An inconclusive attempt alone gives no reason to repeat it. What the agent learned may justify a targeted retry or a different approach. Comparing cumulative progress and remaining work with the agreed direction and limits can reveal unnecessary growth even when each step looks small.

### DIS-OBJ-002 — Requester awareness and control

**Equal second priority.** The requester needs to know what matters in time to direct the work. Learning about a consequential choice only after the agent has acted can mean costly rework. Having to supervise every routine choice would defeat much of the purpose of delegation.

#### R2 — Autonomy, timely information and prior direction

Discretion over easily reversible local choices lets the agent handle routine work within established direction, authorization and limits. Explaining a blocker and its significance keeps the requester informed without necessarily seeking approval. A progress report describes what has happened. Consultation seeks direction while the choice is still open. Where prior direction is required, neither notice nor a later report can supply it. If the requester already authorized that specific choice, the agent can rely on that direction.

Small increments offer opportunities to communicate. Completing one alone creates no reporting duty or approval checkpoint.

Two questions remain open. When, if ever, should routine autonomy be recommended or required as well as permitted? If the requested change is blocked but safe preparation is possible, when should the agent present alternatives and seek direction? [`01-discovery/deliverables/open-questions.md` § Routine local choices](open-questions.md#routine-local-choices) · [`01-discovery/deliverables/open-questions.md` § When no safe step is possible](open-questions.md#when-no-safe-step-is-possible)

### DIS-OBJ-004 — Human reviewability, maintainability and evolvability

**Equal second priority.** People need to understand how the software works, review changes, anticipate their effects and maintain or extend it safely without unnecessary difficulty or reliance on the original agent.

The requester has encountered agent-generated software that worked as requested yet was difficult to follow or change. This experience motivates the objective without establishing a general deficiency in such software.

Imagine two implementations that calculate the same correct price. In one, a maintainer can easily tell which customers a discount change would affect. In the other, even a careful review leaves doubt about unintended effects.

An independent investigation proposed a broader objective of correctness and maintainability. The requester chose to focus this objective on what people can understand and do. Correctness obligations stand independently.

The choice of techniques to promote this outcome reflects the requester's engineering judgment. Other developers may reasonably choose different means. Existing selections retain their force and qualifications. Further exploration may clarify which artifacts maintainability expectations cover, how strongly they apply and how to handle consequential trade-offs.

### DIS-OBJ-003 — Knowledge continuity

**Supporting objective.** Decisions, constraints and evidence can disappear with a conversation even when the code survives. People and agents need to recover and apply consequential knowledge in later work. This objective has no assigned rank.

- Reusing established findings helps control token use by avoiding unnecessary reinvestigation.
- Recovering commitments, decisions and their reasons helps keep work within the requester's direction.
- Knowing which behavior matters and why helps reviewers and maintainers anticipate what a change might break.

#### R4 — Reliable records and actionable handoffs

A canonical source for each fact gives people and agents a place to check it. Keeping affected documentation consistent with that source helps users and maintainers distinguish requirements, current behavior and proposals. Preserving reasons makes lasting choices easier to reassess. Evidence behind a finding can outlast the approach that revealed it.

Documentation plays an important part in preserving knowledge. Other forms can help too. A test, for instance, can demonstrate an edge case.

A useful handoff lets someone recover what remains to be done, the evidence and uncertainty, and the direction, permissions and limits in force. That includes how much of any allowance has been used. A handoff cannot renew it.

Preserving what matters need not turn every discussion or attempt into a permanent record or every method into a deliverable. A need to record something grants no additional authority to edit or implement it.

## R3 — Evidence, learning and preservation across objectives

Planning depends on distinguishing intended behavior and completion conditions from observations, assumptions and predictions. Even a passing test can reflect a misunderstanding of what was requested.

Results help the agent decide whether to keep, revise or discard an approach. Suppose the question is whether a parser keeps a quoted field intact. Seeing it split the field can disprove a prediction and still answer the question. A requested repair remains unfinished. Learning alone cannot change the requirements or supply missing evidence of completion.

Even a focused change can break a guarantee elsewhere. Preserving unaffected guarantees and validating the result against the agreed conditions help keep work correct, complete and consistent. Validation matters before treating a step as complete, whether or not a report is due.

Evidence helps control token use by showing whether further effort is justified. It gives the requester a sound basis for decisions and helps people review changes. A correct, well-validated result can still be difficult to understand or modify.

## Original priorities

Earlier records used **O1** for the first priority, [DIS-OBJ-001 — Control token consumption](#dis-obj-001--control-token-consumption). They used **O2** for the second, [DIS-OBJ-002 — Requester awareness and control](#dis-obj-002--requester-awareness-and-control), then called “Requester awareness and consequential control”. [DIS-OBJ-003 — Knowledge continuity](#dis-obj-003--knowledge-continuity) supported both through reliable project documentation. No reason was recorded for ranking token control ahead of requester control. The January explanation of why token control matters does not fill that gap.

In January the requester added [DIS-OBJ-004 — Human reviewability, maintainability and evolvability](#dis-obj-004--human-reviewability-maintainability-and-evolvability) as an independent objective. The earlier [R3 — Evidence, learning and preservation across objectives](#r3--evidence-learning-and-preservation-across-objectives) retains its separate purpose.
