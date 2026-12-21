# HPE compute solutions

Course module 2: HPE Compute Solutions. Source 3. Exam relevance: this module feeds the positioning objectives in chapters 02 and 10, and the build objective in chapter 12.

## What to learn and why

Compute scenarios test placement. The same application can belong on different platforms depending on where it must run, how demanding it is, and how it will be managed. Learn each family by the workload character that points to it.

## The portfolio, by the job it does

Course module 2 lists the HPE Compute portfolio as ProLiant ML, ProLiant DL, ProLiant DL XD, Edgeline, Synergy, Compute Scale-Up Server, and Superdome Flex. Source 3. Position them like this:

| Family or group | Position it when the scenario stresses |
|---|---|
| ProLiant ML and DL | General purpose enterprise workloads in a conventional server role. ML by tower form, DL by rack form, as the family names indicate |
| ProLiant DL XD and Compute XD | Demanding, data intensive workloads. The course separates an HPC and AI-era portfolio: HPE Cray, HPE Compute XD, and HPE ProLiant XD. Source 3 |
| Edgeline | Workloads that must run at the edge, close to operational technology and data sources, including remote sites with limited connectivity |
| Synergy | Composable infrastructure, where compute, storage, and networking elements are composed for a workload. The course asks candidates to distinguish Synergy components and explain their use. Source 3 |
| Compute Scale-Up Server and Superdome Flex | Larger scale, shared memory style designs. Treat these as scale options to verify against a stated requirement, not as default answers |

Private Cloud PC7000 QuickSpecs, linked from the HPE GreenLake resources, also illustrates a current ProLiant generation in use inside a private cloud platform, with ProLiant Gen 11 servers listed among its platform components. That page is a vendor source for a specific offering, not a general rule for every scenario. When a scenario names a generation or a platform component, confirm it on the current vendor page before you rely on it. Source 4.

## Management and security inside the compute decision

The course pairs the compute portfolio with its management options: HPE Compute Ops Management, OneView, and iLO, plus ProLiant Gen12 security features. Source 3. Chapter 06 covers the management tools in depth. For compute scenarios, remember two points:

- iLO is embedded in HPE servers and supports setup, health monitoring, and power and thermal control from the management processor. Source 6.
- A compute recommendation that ignores how the servers will be deployed, monitored, and updated is incomplete. Name the management option the scenario points to.

## HPC, AI workloads, and liquid cooling

Module 2 also covers the HPC and AI portfolio, HPE Slingshot, HPE HPC software solutions, and HPE liquid cooling technologies. Source 3. At fundamentals level, the exam skill is recognition and placement: a demanding data intensive or AI workload points to the XD and HPC conversation, and cooling is a facility constraint to check when densities rise, not a workload feature to select on its own.

Do not invent performance figures for these platforms. If a scenario needs a number, it will state the requirement and expect you to verify the configuration with the tools from chapter 01.

## Worked example

A utility company must process sensor data at remote substations. Connectivity to the central site is limited. Equipment must operate close to the sensors.

Placement analysis: the controlling requirements are proximity to the data source and operation with limited connectivity. Evaluate Edgeline first, because that family is positioned for edge environments.

Wrong turns: ProLiant for a centralised environment answers a different placement. Compute XD answers a centralised data intensive workload, not a remote placement requirement. A standard office workstation ignores supportability and management in an operational technology setting.

Second example, for contrast: a research group has a centralised workload with high data processing demands, plus routine enterprise services. Evaluate Compute XD for the demanding workload and ProLiant for the routine services. One estate can contain two answers, because it contains two workload characters.

## Common mistakes

- Matching a workload to a familiar platform without checking where it must run.
- Treating ProLiant, Edgeline, and Compute XD as interchangeable names for "server".
- Choosing a platform by counting the systems already installed, instead of by workload character and placement.
- Forgetting form factor and environment: a remote substation, a small office, and a data centre are different operating conditions, and the course frames module 2 around exactly those conditions. Source 3.

## Self-check

1. A workload must run near its sensors with limited backhaul. Which family do you evaluate first, and why? Edgeline, for edge placement near the data source.
2. A centralised, demanding data intensive workload sits beside routine enterprise services. Name two families and the requirement each answers. Compute XD for the demanding workload, ProLiant for general purpose services.
3. A scenario mentions server deployment, health monitoring, and power control from the embedded management processor. Which technology is that? iLO. Source 6.

## Sources

- Source 3: module 2, HPE Compute Solutions, including the portfolio list, management options, HPC and AI portfolio, Slingshot, liquid cooling, and Synergy components.
- Source 6: iLO QuickSpecs, role of iLO and its integration with Compute Ops Management and OneView.
