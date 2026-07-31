---
title: "Week 2 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.2. </b> "
---


### Week 2 Objectives:

* Understand core AWS storage and identity services: Amazon S3 and IAM.
* Understand basic AWS networking concepts with Amazon VPC and security groups.
* Practice securing cloud resources following least privilege, and find a way to administer a server without leaving SSH open.

### Tasks to be carried out this week:
| Day | Task                                                                                                                                                                                                     | Start Date | Completion Date | Reference Material                        |
| --- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | --------------- | ----------------------------------------- |
| 4   | - Learn Amazon S3: <br>&emsp; + Buckets & objects, prefixes as a naming contract <br>&emsp; + Storage classes <br>&emsp; + Versioning and Block Public Access <br> - **Practice:** create a bucket, upload/download objects, and design a prefix layout that a program can read predictably | 06/17/2026 | 06/17/2026      |                                            |
| 5   | - Learn IAM: <br>&emsp; + Users, groups, roles, instance profiles <br>&emsp; + Policies, least privilege, and why long-lived access keys on a server are a liability <br> - **Practice:** create an IAM role with a scoped-down read-only policy and test it from an EC2 instance | 06/18/2026 | 06/18/2026      | <https://cloudjourney.awsstudygroup.com/> |
| 6   | - Learn VPC basics: <br>&emsp; + VPC & subnets (public/private) <br>&emsp; + Route tables & internet gateway <br>&emsp; + Security groups vs. NACLs                                                     | 06/19/2026 | 06/19/2026      |                                            |
| 2   | - **Practice:** build a VPC with public/private subnets; launch an EC2 instance inside it and control inbound access with security groups                                                               | 06/22/2026 | 06/22/2026      |                                            |
| 3   | - Learn AWS Systems Manager Session Manager as a replacement for inbound SSH, and S3 Gateway endpoints for private connectivity <br> - Review the week's work with mentor                               | 06/23/2026 | 06/23/2026      |                                            |


### Week 2 Achievements:

* Understood core S3 concepts and, more importantly, learned to treat the **prefix layout as an interface**: if the object keys follow a predictable pattern, a running service can locate its own data without any hard-coded file list. This idea becomes the foundation of the project's artifact layout in Week 7.

* Learned that S3 versioning is the safety net for the case where a build overwrites objects a running system is still serving, and noted it as a hardening step to apply to the project bucket.

* Understood IAM roles and instance profiles, and settled a decision that holds for the rest of the project: **the application will carry no AWS access key**. An EC2 instance profile supplies temporary credentials through the instance metadata service, so there is no key to leak, rotate, or accidentally commit.

* Built a VPC with public and private subnets and controlled traffic with security groups, understanding the difference between stateful security groups and stateless NACLs.

* Learned Session Manager and decided to close inbound port 22 entirely on the project's server. Beyond removing an attack surface, this eliminates the "allow my current IP" security-group rule that breaks every time you change network, and it leaves an auditable record of every administrative session.

* Gained a clear picture of how storage, identity, and networking combine to secure a workload — the three pieces that Week 7 assembles into the real deployment.
