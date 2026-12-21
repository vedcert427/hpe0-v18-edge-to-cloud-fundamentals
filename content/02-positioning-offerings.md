# Recommend and position offerings for a use case

Objective area: Recommend and position HPE Edge-to-Cloud offerings (solutions, products, and services) for customer use cases (25%). This is the largest published objective area. Source 1.

## What to learn and why

Positioning means being able to say, for a stated use case: this offering fits, here is the requirement it answers, and here is what would change the answer. The exam tests that sentence in many forms. It rarely tests a memorised feature list in isolation.

## The positioning sentence

Train yourself to complete this sentence before you look at the options:

"The customer needs [requirement]. The constraint that controls the choice is [constraint]. So the offering to evaluate first is [offering], because [match]. I would change this if [condition]."

In a multiple response item, each option you select should complete that sentence. Options that name a familiar product without a requirement match are usually distractors.

## Three positioning decisions the scenarios repeat

### 1. Where the workload must run decides the platform conversation

Location comes before product family. A workload that must process data at a remote site with limited connectivity belongs in an edge conversation. A centralised, data intensive workload belongs in a different conversation. A routine enterprise service belongs in a third. Chapter 03 works through ProLiant, Edgeline, and Compute XD placement in detail. The positioning habit is the same across the portfolio: placement and workload character first, family name second.

### 2. Protection is a requirement, not a by-product of capacity

A customer who needs recovery after deletion or a primary system failure needs a protection approach: a separate copy and a defined recovery need. More capacity on the primary system does not answer that requirement. Chapter 04 works through storage protection, backup types, and the 3-2-1-1-0 rule named in the course outline. Source 3.

### 3. Management is part of the recommendation

Choosing hardware without choosing how it will be managed leaves the design unfinished. Scenarios test whether you separate the infrastructure lifecycle task from the data services task, and whether you insist on secure management for network devices. Chapters 05 and 06 cover those decisions.

## Worked example

A small legal office keeps active documents on a shared storage system. The owner wants a recoverable copy if files are deleted or the primary system fails.

Positioning sentence: the requirement is recovery, the controlling constraint is that a second copy must survive the loss of the primary, so evaluate a backup approach matched to the recovery need.

Distractors in this pattern: increase primary capacity (answers capacity, not recovery), move files to a faster tier (performance, not recovery), add user accounts (access control, not recovery). Each distractor is a sensible purchase for a different requirement.

## How the 25 percent area connects to the rest of the exam

- Chapter 10 adds ecosystem components to the same sentence: the offering may be HPE infrastructure plus a partner component, and you must verify the combination is supported before you position it.
- Chapter 11 adds review and growth: a positioned offering still has to survive a check against the original requirements, and a proposal to grow an installed solution starts from what is already running.
- Chapter 12 puts every element into one buildable design.

## Common mistakes

- Recommending the product you know best before restating the requirement.
- Treating two product families as interchangeable because both are HPE products. The course outline separates compute families by workload, storage products by tier, and networking portfolios by role. Sources 3, 5.
- Answering a recovery requirement with capacity, or a capacity requirement with a faster tier. Name the requirement type first: capacity, performance, protection, placement, management, or operating model.
- Forgetting the condition that would change your answer. Scenario options often hinge on one added detail, such as a power budget, an unstaffed site, or a retained existing system.

## Self-check

1. A scenario asks for recovery after accidental deletion. Which requirement type controls the answer? Protection, so a separate recoverable copy.
2. A scenario offers a larger server family without checking its supported configurations. What is missing in your positioning sentence? The evidence step from chapter 01: verify the configuration in QuickSpecs.
3. Complete the sentence for a branch that must operate through a head office link outage: "The customer needs local processing and data, the controlling constraint is limited connectivity, so evaluate [edge placement] because [the workload stays available near its data source]."

## Sources

- Source 1: objective area and weight, 25%.
- Source 3: course objectives, including recommend and position HPE solutions offerings for customer use cases, and architect and design HPE solutions based on customer needs.
- Source 5: HPE Networking Documentation, for confirming current networking portfolio roles.
