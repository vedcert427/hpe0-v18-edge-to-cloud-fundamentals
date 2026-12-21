# HPE networking solutions

Course module 4: HPE Networking Solutions. Source 3.

## What to learn and why

Networking scenarios test two skills at once: recognising which part of the HPE networking portfolio fits a requirement, and insisting that administrator access to those devices is secure. Candidates who answer only the first half miss the point the scenario is making.

## The portfolio, as the course presents it

Module 4 describes the HPE Networking portfolio as: HPE Aruba Networking CX portfolio, HPE Aruba Networking Central, HPE Comware-based switches, and HPE Juniper Networking portfolio, with HPE Juniper Mist AI. It also covers AOS-CX concepts. Source 3. Source 5 is the vendor documentation portal covering both Juniper Networking products, such as Mist and Junos OS, and Aruba Networking products, such as Aruba Central, AOS-10, and AOS-CX.

Positioning guidance at fundamentals level:

- Match the portfolio element to the network requirement in the scenario: campus and branch access, data centre switching, routing, or management and observability. Do not select a brand first and justify it later.
- Aruba Central and Mist AI belong to the management and insight side of the conversation. When a scenario stresses operating many sites from one place, that management requirement is part of the networking answer.
- Comware-based switches are named in the course alongside the Aruba CX portfolio. Treat them as a distinct portfolio element to evaluate against stated requirements, and confirm current roles on source 5.

This chapter deliberately does not assign products to scenarios by feature lists, because the checked sources describe the portfolio structure rather than a per-scenario product matrix. The exam skill is the matching method: requirement first, portfolio element second, secure management always.

## Secure management: SSH, AAA, and RBAC

Module 4 explains networking security and secure management protocols: SSH, AAA, and RBAC. Source 3.

- SSH protects the management connection itself, so administrator sessions are not exposed in clear text.
- AAA covers authentication, authorisation, and accounting for who may manage devices and what they do.
- RBAC, role based access control, limits each administrator role to the actions that role needs.

A scenario that mentions staff managing devices over an unprotected connection is pointing at this trio. The correct direction is to adopt a secure management method supported by the devices, not to restrict logins to office hours while leaving the connection exposed, and not to move user traffic to a separate subnet while leaving management unchanged. Separating user traffic is a sound design habit, but it does not protect the management session the scenario asked about.

## Worked example

A school district reviews administrator access to its network devices. Staff currently manage equipment over an unprotected connection. The district wants to reduce exposure of management traffic.

Controlling requirement: secure management. Correct direction: prioritise a secure management method supported by the devices, covering protected sessions and controlled administrator access, per SSH, AAA, and RBAC in module 4. Source 3.

Distractors: continue on the current connection with office hours limits (the exposure remains), change device names so they do not reveal the vendor (cosmetic, not a management control), rework user subnets only (answers a different question).

Second example: a customer planning a mixed network wants to evaluate Aruba and Juniper options and also wants secure administrator management. Two considerations belong in the design together: match portfolio elements to network requirements, and select secure management options for the devices being considered. Choosing a portfolio does not automatically secure administrator access. That assumption is the trap this scenario type sets.

## Common mistakes

- Answering a secure management requirement with a portfolio name.
- Assuming that selecting Aruba or Juniper products automatically secures who can log in and what they can change.
- Choosing a portfolio by headcount of administrators, or deferring all management decisions until after deployment.
- Confusing user traffic separation with protected management access. Both can matter. They answer different requirements.

## Self-check

1. A scenario emphasises unprotected administrator sessions. Name the three module 4 concepts that answer it. SSH, AAA, and RBAC. Source 3.
2. A scenario asks you to evaluate Aruba and Juniper options. What else must the design include? Secure management options for the chosen devices.
3. Where would you confirm a current role for a named networking product family? Source 5, the HPE Networking Documentation portal.

## Sources

- Source 3: module 4, HPE Networking Solutions, including AOS-CX concepts, the Aruba Networking and Juniper Networking portfolios, Comware-based switches, Mist AI, SSH, AAA, and RBAC.
- Source 5: HPE Networking Documentation portal.
