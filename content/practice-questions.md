# Practice questions

Work through these questions by objective area. For each question, name the requirement in the scenario that controls the answer before you look at the options. Check your answer, read the explanation, and then return to the chapter named in the explanation for anything you missed. Redo every question you got wrong the next day, without looking at the explanation first.

The questions below are grouped by the nine objective areas in source 1. Weight guidance: spend the most attempts on positioning (25%), ecosystem positioning (20%), and private cloud (15%). The 5% areas still appear in the exam, so cover them as well.

---

## Gather and analyze customer business and technical requirements (5%)

### Question 1

A customer needs a server supporting a specific processor and a stated memory capacity. The proposal names a candidate system whose configuration is not yet confirmed. What should the architect check first?

A. Use Power Advisor to confirm the operating system is supported.
B. Review the system's QuickSpecs for the required processor and memory support.
C. Select a larger system family without checking its supported configurations.
D. Estimate the required capacity from the customer's current server model.

**Answer: B.** The controlling requirement is confirmed component support. QuickSpecs verifies whether a named configuration supports the required processor and memory. Power Advisor answers a power question, a larger family name confirms nothing, and the current model describes the old design. Chapter 01.

### Question 2

A customer is comparing two supported HPE server configurations for a new equipment room with a defined power budget. Which TWO actions best support the comparison? Select TWO.

A. Choose the configuration with the highest processor count without checking power.
B. Use Power Advisor to estimate the power needs of each configuration.
C. Treat the server's product family name as its confirmed power rating.
D. Use the current server's power draw as the estimate for both new configurations.
E. Use QuickSpecs to verify that both configurations support the required components.

**Answer: B and E.** The room constraint is power, so estimate each configuration with Power Advisor. Verification of component support comes from QuickSpecs. Processor count is not a power estimate, a family name is not a rating, and the current server does not describe either new configuration. Chapter 01.

---

## Recommend and position HPE Edge-to-Cloud offerings (25%)

### Question 3

A small legal office keeps active documents on shared storage. The owner wants a recoverable copy if files are deleted or the primary system fails. Which recommendation addresses the requirement?

A. Create a backup copy using a protection approach suited to the office's recovery needs.
B. Increase the primary storage capacity and keep all files on the same system.
C. Move the active files to a faster tier without creating another copy.
D. Add more user accounts so staff can restore files from their own folders.

**Answer: A.** The requirement type is protection. A separate backup copy matched to defined recovery needs answers it. Capacity, tier speed, and accounts answer different requirements. Chapter 04.

### Question 4

An SMB must protect project files against accidental deletion and loss of its primary storage system. The owner wants a plan that supports recovery, not just continued access to primary data. Which TWO actions fit? Select TWO.

A. Keep a second directory on the same primary storage and call it a backup.
B. Maintain a separate backup copy of the protected project files.
C. Expand the primary storage and assume extra capacity prevents data loss.
D. Define the recovery needs that the backup approach must support.
E. Replace the primary storage with a higher-performance model without a protection plan.

**Answer: B and D.** Recovery needs a separate copy and an explicit definition of what recovery must achieve. A second directory shares the failure domain, capacity is not protection, and a faster model without a protection plan leaves the requirement unanswered. Chapter 04.

### Question 5

A utility company must process sensor data at remote substations where connectivity to the central site is limited. Equipment must operate close to the sensors. Which platform family should the architect evaluate first?

A. ProLiant systems for a centralised general-purpose server environment.
B. Compute XD systems for a centralised data-intensive environment.
C. Edgeline systems for compute close to operational technology and data sources.
D. A standard office workstation for processing at the remote site.

**Answer: C.** Placement controls the choice. Limited connectivity and proximity to sensors point to an edge compute family. The other options answer a centralised placement or ignore supportability at a remote operational site. Chapter 03.

### Question 6

A research group is evaluating platforms for a centralised workload with high data processing demands, plus separate routine enterprise services. Which TWO statements should guide the comparison? Select TWO.

A. Choose Edgeline for both workloads because all compute should run at the edge.
B. Evaluate Compute XD for the demanding data-intensive workload.
C. Choose a platform solely by the number of systems in the current environment.
D. Evaluate ProLiant for the routine general-purpose enterprise services.
E. Treat ProLiant, Edgeline, and Compute XD as interchangeable platform names.

**Answer: B and D.** Two workload characters need two evaluations. Installed counts and name familiarity are not requirements, and the families are positioned for different workloads. Chapter 03.

---

## Review an HPE Edge-to-Cloud solution (10%)

### Question 7

A proposed design relies on a site link that the brief describes only as adequate. Review data shows peak utilisation close to the connection limit. What should the review record?

A. An assumption that spare bandwidth will be available in production.
B. A noncompliance finding, with upgrade, optimisation, or placement options assessed before commitment.
C. Approval on the basis that every component downstream is reputable.
D. A note to revisit capacity after the first production incident.

**Answer: B.** Peak utilisation near the limit contradicts the spare bandwidth assumption. Design review exists to surface that finding while revision is still cheap, before procurement and deployment. Chapter 11.

### Question 8

An architect demonstrates a completed solution against a customer brief. Which TWO items constitute acceptable evidence that a requirement is met? Select TWO.

A. The component was delivered to site.
B. A test against the stated requirement, with the result recorded and agreed.
C. Exclusion of the unbuilt recovery site from the demonstration scope without customer agreement.
D. An open acceptance item with an agreed test method, owner, and completion condition where evidence is not yet available.

**Answer: B and D.** Installation is not evidence of requirement satisfaction. Demonstrated results, or formally agreed open acceptance items with owners and test methods, are. Silently excluding scope is neither. Chapter 12.

---

## Position solutions with ecosystem components (20%)

### Question 9

A customer recently purchased a partner software stack that must keep running inside the new solution. What should the proposal do?

A. Replace the stack with HPE components to keep the design uniform.
B. Validate new HPE components around the retained stack and its supported integrations.
C. Include the stack without checking supported versions or integration points.
D. Defer all compatibility questions until after deployment.

**Answer: B.** The recent purchase is a stated retention constraint. The design validates supported combinations around it. Uniformity is not a requirement, and unverified combinations fail at their interfaces. Chapter 10.

### Question 10

A combined HPE and partner solution is proposed for a specialised workload. Before including it in the proposal, what must the architect verify? Select the closest complete action.

A. That each product is individually reputable.
B. That the specific combination is supported and tested for the intended configuration, including versions, compatibility, data paths, and support ownership.
C. That the partner component is the lowest cost option available.
D. That both suppliers offer a discount for joint deals.

**Answer: B.** Multi-supplier risk concentrates at interfaces. Individual reputation, price, and discounts say nothing about whether the combination works or who supports it. Chapter 10.

---

## Prepare a proposal to grow an installed solution (10%)

### Question 11

A customer is happy with its installed solution and wants to expand it. Which evidence should the growth proposal lead with?

A. The vendor's current feature list.
B. Measured outcomes from the installed solution compared with the original business case, plus current growth metrics.
C. A competitor teardown with no reference to the installed estate.
D. A universal spare capacity percentage applied to every site.

**Answer: B.** Growth proposals build on evidence: realised outcomes against the previous business case, current metrics, and realistic forecasts. Feature lists and universal percentages are not evidence. Chapter 11.

### Question 12

A growth proposal must sequence its deliverables. What determines the order?

A. The most expensive components first.
B. The customer's most pressing constraint, honouring dependencies such as power, connectivity, and management before dependent workloads.
C. Alphabetical order by product family.
D. Whatever the supplier can ship soonest, regardless of dependencies.

**Answer: B.** Sequence by pressing constraint and by dependency. Protecting running workloads and accounting for remaining asset value come with the sequence. Chapter 11.

---

## Describe HPE Edge-to-Cloud Solutions Management (5%)

### Question 13

An infrastructure team needs consistent management of supported HPE infrastructure through deployment and maintenance. The request concerns infrastructure lifecycle, not data services administration. Which option should the team evaluate?

A. Data Services Cloud Console for every server lifecycle task.
B. A separate manual process for each system.
C. HPE OneView for infrastructure management and lifecycle tasks.
D. A backup application as the primary infrastructure lifecycle console.

**Answer: C.** Match the console to the task. Lifecycle management of infrastructure points to OneView. The data services console answers a different task, and a backup tool is not a lifecycle console. Chapter 06.

### Question 14

A team has two requests: manage infrastructure through its lifecycle, and manage data services through a cloud console. Which TWO mappings fit? Select TWO.

A. Use Data Services Cloud Console as the automatic choice for all infrastructure tasks.
B. Evaluate HPE OneView for the infrastructure lifecycle request.
C. Evaluate Data Services Cloud Console for the data services request.
D. Use HPE OneView as the automatic choice for every data services task.
E. Treat the two management options as names for the same console.

**Answer: B and C.** Each console answers its own task. Automatic cross-application and treating the consoles as interchangeable are exactly the errors this objective tests. Chapter 06.

---

## Explain HPE Private Cloud Solutions (15%)

### Question 15

A small manufacturer wants infrastructure hosted at its own facility, has staff to operate it, and requires applications to remain within the site. Which hosting approach should the architect assess first?

A. A public cloud environment, because it always meets site restrictions.
B. On-premises hosting that keeps infrastructure at the manufacturer's site.
C. A remote edge deployment that moves all applications away from the facility.
D. A private cloud model selected without checking where it will be hosted.

**Answer: B.** The stated requirements are site location and in-house operation. Assess the model that matches them first, and check hosting location explicitly in any private cloud conversation. Chapter 08.

### Question 16

An SMB compares an on-premises refresh with an HPE GreenLake option and wants the model that fits its operating and hosting requirements. Which TWO steps should the architect take? Select TWO.

A. Recommend GreenLake solely because the customer is an SMB.
B. Assume an on-premises system always provides a cloud operating experience.
C. Compare the customer's hosting requirements with each model.
D. Assess the customer's operating needs before positioning GreenLake.
E. Choose a model before gathering the customer's requirements.

**Answer: C and D.** Requirements decide between models. Company size, assumptions about operating experience, and choosing before gathering requirements all bypass the comparison the customer asked for. Chapter 08.

---

## Describe HPE Services (5%)

### Question 17

An organisation has not selected an architecture for a new HPE environment. Leaders need help assessing requirements and shaping a plan before deployment. Which service type should they consider first?

A. Advisory Services to help assess requirements and plan the approach.
B. Professional Services to perform implementation before a plan exists.
C. Managed Services to operate an environment that is not deployed.
D. A product warranty as a substitute for architecture planning.

**Answer: A.** Timing controls the answer. Planning help comes before a design exists, so Advisory Services fit first. Implementation and managed operations belong later in the lifecycle. Chapter 09.

### Question 18

A company wants help with technical implementation during deployment, and continuing operational support after launch. Which TWO service types align? Select TWO.

A. Advisory Services as a replacement for all implementation work.
B. A one-time product purchase as continuing operational support.
C. Managed Services only for architecture planning before deployment.
D. Professional Services for the defined implementation work.
E. Managed Services for ongoing operational support.

**Answer: D and E.** Defined implementation maps to Professional Services, continuing operations map to Managed Services. Advisory work does not replace building, and a purchase is not operational support. Chapter 09.

---

## Display an ability to build an HPE Edge-to-Cloud solution (5%)

### Question 19

A distribution centre must inspect packages and respond locally when its connection to the central site is unavailable. The solution still needs compute, storage, and networking. Where should time-sensitive processing be placed?

A. Only in a central site that depends on the unavailable connection.
B. In a remote environment without a local response path.
C. On a storage system, without selecting compute or networking.
D. At the edge, near the package inspection process.

**Answer: D.** Local response through a link outage requires edge placement near the process, with compute, storage, and networking planned together around it. Chapter 12.

### Question 20

An SMB has not decided between edge, on-premises, and GreenLake models. Application location, infrastructure needs, and operating requirements must all inform the design. Which TWO actions should the architect take? Select TWO.

A. Select GreenLake before clarifying application placement.
B. Plan compute, storage, and network placement around the workload requirements.
C. Justify the hosting model by comparing it with the customer's requirements.
D. Choose compute first and defer storage and networking decisions.
E. Use the same placement model for every workload in the solution.

**Answer: B and C.** Placement follows requirements, and the layers are planned together. Selecting a model first, deferring dependent layers, and forcing one placement on every workload all contradict the brief. Chapter 12.

---

## Scoring your attempts

Count attempts by objective area, not only overall. If positioning questions (3 to 6) are mostly correct but private cloud questions (15 and 16) are not, your next study block is chapter 08, not more general review. Source 1 weights are the guide: 25% positioning, 20% ecosystem, 15% private cloud, 10% review, 10% growth proposal, 5% each for requirements, management, services, and building. Weight is a study budget, not an exact question count.

Redo the questions you missed after each chapter, while the chapter is fresh, then again a week later without notes.
