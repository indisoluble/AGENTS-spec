# DEC-004 — Responsibility-based BDD organization

**Superseded in part.** The owner accepted the responsibility-based organization. Product acceptance has its own owner-reported scope ([`02.0-formulation/docs/acceptance-record.md` § Behavioral acceptance and editorial provenance](../../02.0-formulation/docs/acceptance-record.md#behavioral-acceptance-and-editorial-provenance)).

The [five-stage decision (DEC-009)](DEC-009-five-stage-bdd-aligned-engineering-pipeline.md#dec-009--five-stage-bdd-aligned-engineering-pipeline) retained grouping by durable responsibility while giving Discovery and Formulation distinct owners. Discovery, Formulation, and Automation iterate across those owners. One directory per activity would scatter each subject across handoffs and invite competing definitions. A tree organized solely by subject would leave readers without a clear starting point for a behavioral question. The BDD entry path ([`docs/methodology.md` § Applying the three practices](../methodology.md#applying-the-three-practices)) provides that starting point. Passing checks does not confer acceptance, and consumers have no obligation to adopt BDD.

The dedicated `automation/` stage was a rejected alternative. Moving the evaluator to mirror one BDD activity would disrupt its package, fixture, and evidence relationships without improving ownership.
