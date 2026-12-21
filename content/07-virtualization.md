# Virtualization and containers

Course module 6: HPE Virtualization Solutions. Source 3.

## What to learn and why

Virtualization scenarios test whether you read the application architecture before choosing a deployment model. A stable application that needs a whole operating system environment is a different conversation from a new application built as independently deployable components. The technology follows the architecture, not the other way round.

## Concepts

Module 6 covers the fundamental concepts and components of virtual and containerised workloads, then outlines the features, components, and benefits of HPE Morpheus VM Essentials. Source 3.

Plain language versions:

- **Virtual machine.** A complete operating system environment running on shared physical infrastructure. Several virtual machines can share one server while each keeps its own operating system. Choose this conversation when the application expects a full operating system environment and consolidation onto shared servers is the stated goal.
- **Containers.** Application components packaged with their dependencies for deployment in container based environments. Choose this conversation when the application is made of independently deployable components that the team wants to assess for container placement.
- **Virtualization platform.** The layer that runs and manages the virtual machines. In this course, HPE Morpheus VM Essentials is the named HPE option. Source 3. Its job in a scenario is the virtualised estate: provisioning and looking after virtual machines as part of the wider solution.

Virtual machines and containers are not the same deployment model, and containers are not a compulsory step before virtualisation. A scenario that insists every component must run in a separate virtual machine, or that splits an application into containers before assessing its requirements, is testing whether you will notice the missing step: identify how the application is built and how its components will be deployed.

## Worked example

A business runs a stable application that requires a full operating system environment. It has no stated need for independent components. The team wants to consolidate it with other workloads on shared physical servers.

Correct direction: run the application in a virtual machine on shared server infrastructure.

Why: the stated architecture needs a full operating system environment, and consolidation is the stated goal. Splitting the application into containers first answers a requirement nobody stated. Placing it on an edge platform ignores its centralised requirement. Using a storage console as the compute environment confuses the management layer with the workload layer, a distinction chapter 06 covers.

## Harder variant

A development team plans a new application from independently deployable components. It wants to assess container options and match HPE features to operational requirements.

Two actions fit: assess container options for the independently deployable components, and match HPE features to the application's operational requirements. Choosing a platform before identifying how the components will be deployed reverses the method. Treating containers and virtual machines as identical deletes the distinction the scenario is testing.

## Where virtualization sits in the wider exam

Module 6 is a course module, not a separately weighted exam objective. Its content feeds the positioning objectives and the private cloud chapter: private cloud offerings also present virtualised and containerised resources, and chapter 08 keeps those levels separate. Source 3 and source 4.

## Common mistakes

- Containerising an application before assessing its architecture.
- Assuming every component needs its own virtual machine.
- Treating containers and virtual machines as identical.
- Selecting a platform before identifying deployment requirements.
- Answering a compute placement question with a management console.

## Self-check

1. A stable application needs a full operating system environment on shared servers. Which model fits? A virtual machine.
2. A new application consists of independently deployable components. What do you assess first? Container options, matched to operational requirements.
3. Which HPE product does module 6 name for virtualisation? HPE Morpheus VM Essentials Software. Source 3.

## Sources

- Source 3: module 6, HPE Virtualization Solutions, including virtual and containerised workload concepts and HPE Morpheus VM Essentials.
- Source 4: HPE GreenLake page, for how private cloud services present different resource types.
