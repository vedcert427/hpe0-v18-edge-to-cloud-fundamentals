# From requirements to a recommendation

Objective area: Gather and analyze customer business and technical requirements (5%), and the first step inside every heavier objective.

## What to learn and why

Most HPE0-V18 scenarios are lost before product names appear. The scenario states a customer need, a constraint, or a risk. The correct option is the one that answers that need. Every other option usually describes a real product used for the wrong job.

This chapter gives you the sequence the exam rewards: establish the requirement, check it against evidence, then name a product or service.

## The sequence

1. **Name the requirement in the customer's words.** Workload type, location, scale, recovery need, operating model, and who manages the result. The course calls the opening module HPE Value Proposition and frames it as evaluating customer requirements and workloads supported on HPE systems, with design considerations and an architecting methodology. Source 3.
2. **Separate business requirements from technical requirements.** Business requirements answer why: growth, cost pressure, response time, risk. Technical requirements answer how: a processor family, a memory capacity, a power budget, a support boundary.
3. **Verify product fit with evidence, not family names.** Course module 1 lists the tools for this step: HPE QuickSpecs/Product Bulletin, HPE Ninja Online, HPE Power Advisor, HPE Seismic, HPE Demonstration Portal, HPE One Config Advanced, and HPE Juniper Resources. Source 3.
4. **Only then recommend.** The recommendation should be traceable back to step 1. If you cannot say which stated requirement an element serves, leave it out or mark it as an assumption to confirm.

## Two tools the scenarios return to

### QuickSpecs

QuickSpecs is the product bulletin for a named product. Use it to verify that a specific configuration supports what the customer asked for: a processor, a memory capacity, a drive type, a management feature. A family name such as ProLiant tells you a product line, not a confirmed configuration. Source 3 lists QuickSpecs/Product Bulletin as a tool for the requirements step. Source 6 gives a worked instance: the iLO QuickSpecs page states iLO generations by ProLiant generation, which is exactly the kind of configuration fact a scenario can test.

### Power Advisor

Power Advisor helps estimate power needs for supported HPE configurations. Its job in a scenario is a power budget: a room, a rack, or a circuit has a defined limit, and each candidate configuration needs an estimate before anyone commits. Source 3 lists HPE Power Advisor among the module 1 tools.

The distinction matters. QuickSpecs answers "does this configuration support the required component?" Power Advisor answers "what will this configuration draw?" Scenarios often offer one tool where the other is needed.

## Worked example

A customer needs a server that supports a specific processor and a stated memory capacity, and the proposal already names a candidate system.

Correct first step: review that system's QuickSpecs for the required processor and memory support.

Why the alternatives fail: using Power Advisor first answers a power question the customer did not ask. Selecting a larger system family without checking supported configurations repeats the original mistake, choosing by family name. Estimating capacity from the customer's current server model substitutes history for a stated requirement.

Notice the pattern. Three wrong answers each sound professional. Only one answers the question the scenario actually asked: confirm support.

## Common mistakes

- Choosing by product family before confirming a configuration. Family names are starting points for a search, not conclusions.
- Using the customer's current equipment as the estimate for a new configuration. Current drawn power and current capacity describe the old design, not the proposed one.
- Treating a requirement list as a shopping list. Requirements also include constraints: location, staffing, power, support boundaries, and delivery order. Chapters 10 and 11 return to constraints.

## Self-check

1. A scenario gives a room power budget and two candidate configurations. Which tool produces the comparison? Answer: Power Advisor, applied to each configuration.
2. A scenario asks whether a named system supports a specific processor. Which document settles it? Answer: that system's QuickSpecs.
3. Write one business requirement and one technical requirement for a branch office that must keep working when its link to the head office fails. A sound answer names the business outcome, continued local operation, and then the technical consequence, processing and data available locally.

## Sources

- Source 1: objective area, Gather and analyze customer business and technical requirements, 5%.
- Source 3: module 1, HPE Value Proposition, including design considerations, architecting methodology, and the tool list above.
- Source 6: iLO QuickSpecs as an example of a configuration fact in a product bulletin.

Next step: practice this topic in [practice questions](practice-questions.md).
