# HPE storage solutions

Course module 3: HPE Storage Solutions. Source 3.

## What to learn and why

Storage scenarios separate three requirement types that candidates often merge: capacity (how much room), performance (how fast), and protection (how recovery works). The correct answer depends on which type the scenario states. Capacity alone never answers a protection requirement.

## Storage fundamentals in the course outline

Module 3 starts with basic storage and data protection concepts: drive types and interfaces (SATA, SAS, NVMe), storage array technologies (compression, deduplication, thin provisioning), RAID, the 3-2-1-1-0 rule, backup types, and security industry standards. Source 3.

Learn each term by the question it answers:

- Drive types and interfaces answer what media sits behind the capacity.
- Compression and deduplication answer how much logical data fits in less physical space, or how repeated data is stored once.
- Thin provisioning answers allocation: capacity is assigned for use as data arrives, rather than fully reserved up front.
- RAID answers resilience inside one array against drive failures. It is not, by itself, a backup copy in a separate location.
- Backup types answer recovery: what the copy contains and how far back it reaches.
- The 3-2-1-1-0 rule is the course's shorthand for a protection posture. Learn it as the named rule from the outline, and be ready to connect a scenario's recovery requirement to separate, recoverable copies rather than to primary capacity.

## SMB-level products named in the course

Module 3 outlines select SMB-level HPE Storage products: HPE MSA and HPE Alletra Storage MP B10000, plus their management options. Source 3.

Positioning guidance at fundamentals level:

- HPE MSA is the course's SMB entry point for block storage. When a scenario describes a small business needing shared storage with a defined protection plan, MSA is the family the course points to for evaluation.
- HPE Alletra Storage MP B10000 sits in the same module as the scale-up option. Evaluate it when the scenario stresses growth, performance, or a larger consolidated requirement beyond an entry system.

Confirm current positioning on vendor pages before you quote capabilities. This repository does not state capacities, speeds, or limits for either product, because the sources checked for this repository do not publish them in a form this chapter can cite.

## Storage networking

Module 3 explains basic storage networking concepts: SAN concepts, storage protocols (FC, iSCSI, NVMe-oF), storage adapters, and transceivers. Source 3.

- A SAN separates storage traffic from general LAN traffic by design and by protocol choice.
- FC, iSCSI, and NVMe-oF are named protocol options. In a scenario, the protocol usually follows from what the existing environment already uses, or from a stated requirement. Do not select a protocol by preference alone.
- Adapters and transceivers are the hardware that connects hosts to the storage network. Scenarios mention them when a design must check that hosts, adapters, and the fabric actually connect.

## Worked example

A small legal office keeps active documents on a shared storage system. The owner wants a recoverable copy if files are deleted or the primary system fails.

Requirement type: protection. Correct direction: create a backup copy using an approach suited to the office's recovery needs, and define those recovery needs explicitly: what must be recoverable, and after which failures.

Wrong turns: increase primary capacity (capacity answer), move files to a faster tier (performance answer), add user accounts (access answer). A second folder on the same primary system is also not a protection plan, because the same failure removes both copies.

Harder variant: an SMB must protect project files against accidental deletion and loss of its primary storage. Two actions fit together: maintain a separate backup copy, and define the recovery needs the backup approach must support. The second action is easy to skip under time pressure, and it is often the option the scenario is testing.

## Common mistakes

- Treating extra primary capacity as protection.
- Treating RAID, resilience inside an array, as a substitute for a separate recoverable copy.
- Recommending a faster tier for a recovery requirement, or a backup product for a pure capacity requirement.
- Skipping the recovery definition step. "We take backups" is incomplete until the scenario states what recovery must achieve.

## Self-check

1. Name the three requirement types storage scenarios mix up. Capacity, performance, protection.
2. A scenario stresses surviving a drive failure inside one array. Which concept answers it? RAID, as listed in module 3. Source 3.
3. A scenario stresses recovering files after the primary system is lost. What must the design include? A separate backup copy, matched to defined recovery needs.

## Sources

- Source 3: module 3, HPE Storage Solutions, including drive types, array technologies, RAID, the 3-2-1-1-0 rule, backup types, MSA, Alletra Storage MP B10000, SAN protocols FC, iSCSI, and NVMe-oF, adapters, and transceivers.
- Source 1: positioning objectives that storage scenarios feed.
