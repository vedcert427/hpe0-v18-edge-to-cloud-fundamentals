# Review a solution, then propose growth

Objective areas: Review an HPE Edge-to-Cloud solution based on customer needs (10%), and, given a customer's requirements, prepare an HPE Edge-to-Cloud proposal to grow an installed solution or expand to other solutions (10%). Source 1.

## What to learn and why

Positioning gets you a candidate design. Review decides whether that design deserves to reach the customer. Proposal work decides what happens next when the installed solution needs to grow. Together these areas carry 20 percent, and they share one habit: evidence before commitment.

## Reviewing a solution against customer needs

A review walks the proposed design back through the original brief. For each requirement, ask: which element answers it, and what evidence shows the element actually does so?

Check, in this order:

1. **Requirements traceability.** Every stated requirement maps to a design element. Every design element maps back to a requirement. Orphans on either side are findings.
2. **Sizing and capacity.** Observed demand and realistic growth, not a universal spare capacity percentage. Reserve capacity should cover demand likely to emerge during the time more capacity takes to deliver.
3. **Placement and paths.** Workloads sit where the scenario requires, and network paths exist with headroom. Peak utilisation near a connection limit contradicts a spare bandwidth assumption. Record it as a finding before commitment, not as a production surprise.
4. **Interoperability.** Combined components, including partner components from chapter 10, are supported in the proposed versions and configuration.
5. **Resilience and lifecycle.** The design survives the failures the scenario cares about, and support boundaries match what the customer was promised.
6. **Assumptions and constraints, recorded.** Documented assumptions, mandatory constraints, blockers, and acceptance conditions belong in the review record, with owners. Keep actual noncompliance distinct from accepted residual risk: a knowingly accepted risk with an owner is a decision, an unnoticed gap is a defect.

Review delivers its value before purchase and build commitments, when findings can still be corrected by revising the architecture. The same finding after procurement costs rework, delay, or disruption.

## Worked example

A customer operates sites staffed only during office hours. The nearest engineer is four hours from the remotest site. The brief asked for continuous availability of a particular service.

Review findings follow from the brief, not from the product list: unstaffed sites and distant engineers make local handling and remote operation part of the design. If the proposed solution depends on someone being on site, or on a central link the brief says can fail, the review records noncompliance against the continuous availability requirement, with the remediation, upgrade, or placement change assessed before commitment.

## Preparing a proposal to grow an installed solution

Growth proposals start from evidence in the running estate:

- **Current metrics.** Observed utilisation, growth trends, and service outcomes from the installed solution.
- **The previous business case.** Measurable evidence of realised performance and operational improvements. Compare intended outcomes with observed outcomes, then show how the expansion builds on that track record.
- **Remaining asset value.** Protect currently running workloads and account for what the customer already owns, including retained components from chapter 10.
- **Pressing constraint first.** Sequence deliverables to address the most pressing customer constraint, and honour dependencies: infrastructure, power, connectivity, and management in place before the workloads that rely on them.
- **Financial clarity.** Separate up-front investment, periodic charges, and consumption-linked payments. A cash-flow timing problem is not the same finding as a total cost problem, and a board-facing proposal needs the business problem, measurable outcomes, principal risks, financial impacts, and implementation implications in that order. Detailed configuration belongs in supporting documents.

## Common mistakes

- Reviewing product names instead of requirement coverage.
- Accepting a design because each component is reputable, without checking the combination.
- Deferring a known noncompliance finding to production.
- Proposing growth from a feature list instead of from current metrics and the previous business case.
- Replacing running workloads and discarding remaining asset value without counting either.
- Mixing cash-flow timing with total cost in a financial summary.

## Self-check

1. When does a design review deliver the most value? Before purchase and build commitments, while revision is still cheap.
2. A link runs near its limit at peak. What does the review record? A noncompliance finding against the spare capacity assumption, assessed before commitment.
3. Name three evidence sources for a growth proposal. Current metrics, the previous business case outcomes, and remaining asset value of the installed solution.
4. A growing estate proposal must do what to running workloads? Protect them, and sequence changes around dependencies.

## Sources

- Source 1: objective areas and weights, Review 10% and proposal to grow 10%.
- Source 3: course objectives, architect and design HPE solutions based on customer needs, and module 9, Building a Solution, including presenting a solution to a customer.
