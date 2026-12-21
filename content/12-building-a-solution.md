# Building a solution: one design from brief to presentation

Objective area: Display an ability to build an HPE Edge-to-Cloud solution (5%). Course module 9: Building a Solution. Sources 1 and 3.

## What to learn and why

Module 9 asks you to plan the compute, networking, and storage components of an HPE solution, then present it to a customer. Source 3. At exam level, this objective is an integration test: every earlier chapter contributes one decision, and the scenario checks whether the decisions fit together.

## The build sequence

1. **Restate the brief as requirements and constraints.** Workload character, placement, protection need, management model, staffing, power, and financial shape. Chapter 01.
2. **Place each workload.** Edge near its data source, on-premises at the customer's site, or a cloud consumption model, justified per workload rather than one placement for everything. Chapters 03 and 08.
3. **Plan compute, storage, and networking as one design.** Each layer checked against the layer beside it: hosts that connect to the storage fabric, adapters and transceivers present, protocols matching the environment. Chapters 03, 04, and 05.
4. **Add the management and operating model.** Which console answers which lifecycle task, secure administrator access, and who operates the result day to day. Chapters 05, 06, and 09.
5. **Add ecosystem components only where they contribute, and verify the combination.** Chapter 10.
6. **Review against the brief before presenting.** Chapter 11. Findings fixed now are cheap. Findings delivered later are change requests.
7. **Present for a decision.** Business problem, recommendation, measurable outcomes, principal risks, financial impacts, and implementation sequence. Technical configuration detail supports the presentation, it does not replace it.

Sequence inside the build also matters. Physical infrastructure, power, switching, storage connectivity, and management services come before the workload platforms that depend on them. Dependency-led sequencing prevents rework regardless of component cost or popularity.

## Worked example: a distribution business with three site types

Brief: a head office data centre, two regional depots staffed in office hours, and package inspection points that must keep working when the depot link drops. The business wants growth headroom, recoverable project data, and one operating picture across sites.

Build, decision by decision:

- **Placement.** Inspection processing at the edge near the inspection process, because the requirement is local response through a link outage. Routine enterprise services remain centralised. The design uses two placements because the brief contains two workload characters.
- **Compute.** Edge suitable compute at the inspection points, general purpose ProLiant class systems for central enterprise services. Chapter 03.
- **Storage and protection.** Shared storage for central services with a separate backup copy matched to defined recovery needs. Edge sites hold the local data they need to operate through an outage, and send suitable summaries back when connectivity returns, rather than replicating every record. Chapter 04.
- **Networking.** Depot networking matched to access requirements, with secure management for administrators under SSH, AAA, and RBAC, and enough path headroom verified in review. Chapter 05 and chapter 11.
- **Management.** Infrastructure lifecycle through HPE OneView from the central team, iLO underneath for server level monitoring and control, and a data services console only for the data services task. One operating picture comes from consistent policy and visibility, not from identical hardware at every site or administrators travelling to each depot. Chapter 06.
- **Operating model and services.** Advisory input is no longer needed once the design is agreed. Professional Services cover the defined deployment, education prepares depot staff, and managed or support arrangements cover ongoing operation. Chapter 09.
- **Review evidence.** Requirement by requirement: local operation through link loss is demonstrated by disconnecting the link in acceptance testing, not asserted. Recovery is demonstrated by restoring a deleted project file from the backup copy. Anything not yet demonstrable is handed over as an open acceptance item with an owner, a test method, and a due date, agreed with the customer.

That last point is the professional habit this objective rewards: delivery follows the approved design and dependency sequence, site prerequisites and compatibility are verified, and acceptance evidence shows each requirement met. A solution is not finished because it was installed. It is finished when its requirements are demonstrated or formally accepted as open.

## Presenting the solution

Module 9 includes presenting a solution to a customer and HPE demonstration resources. Source 3. Structure the presentation as the customer will decide:

1. The business problem in their terms.
2. The proposed design, layer by layer, each element tied to a requirement.
3. Measurable outcomes and how acceptance will demonstrate them.
4. Principal risks and how the review handled them.
5. Financial implications, with up-front, periodic, and consumption elements separated.
6. Implementation sequence by dependency, and what the customer must provide at each step.

## Common mistakes

- One placement model for every workload in the solution.
- Planning compute first and deferring storage and networking, then discovering the layers do not connect.
- Declaring success on installation instead of on demonstrated requirements.
- Presenting configuration detail to an audience that needs a decision, or a slogan to an audience that needs evidence.
- Building workload platforms before the infrastructure and management they depend on.

## Self-check

1. Recite the build sequence from brief to presentation. Requirements, placement, combined layers, management and operating model, verified ecosystem elements, review, decision presentation.
2. A design is installed but one requirement cannot yet be demonstrated. What does professional handover look like? An agreed open acceptance item with owner, test method, due date, and operational risk stated.
3. Which presentation element belongs first for a board audience? The business problem, then measurable outcomes and financial impacts.

## Sources

- Source 1: objective area, Display an ability to build an HPE Edge-to-Cloud solution, 5%.
- Source 3: module 9, Building a Solution, including planning compute, networking, and storage components, presenting a solution to a customer, and demonstration resources.
