---
title: "Week 3 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.3. </b> "
---


### Week 3 Objectives:

* Understand how to observe an AWS workload with Amazon CloudWatch: metrics, logs, and alarms.
* Learn how an alarm turns into a notification a human actually receives, using Amazon SNS.
* Compare content-delivery options for a future frontend and record which one fits this project.

### Tasks to be carried out this week:
| Day | Task                                                                                                                                                                                  | Start Date | Completion Date | Reference Material                        |
| --- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | --------------- | ----------------------------------------- |
| 4   | - Learn CloudWatch: <br>&emsp; + Metrics, namespaces and **dimensions** <br>&emsp; + Log groups & log streams <br>&emsp; + Alarms, thresholds and evaluation periods                | 06/24/2026 | 06/24/2026      |                                            |
| 5   | - **Practice:** create an alarm on EC2 `CPUUtilization`, scoped to a specific `InstanceId` dimension, and ship instance logs into a CloudWatch log group                            | 06/25/2026 | 06/25/2026      |                                            |
| 6   | - Learn Amazon SNS: topics, subscriptions, confirmation flow <br> - **Practice:** wire an alarm to an SNS topic and confirm an email subscription end to end                        | 06/26/2026 | 06/26/2026      |                                            |
| 2   | - Learn structured access logging (JSON log format) and why parseable logs beat free-text lines <br> - Compare Amazon CloudFront + S3 against a managed hosting service for a static frontend | 06/29/2026 | 06/29/2026      |                                            |
| 3   | - Build a small dashboard combining compute and request metrics <br> - Review the week's work with mentor                                                                           | 06/30/2026 | 06/30/2026      |                                            |


### Week 3 Achievements:

* Learned the CloudWatch model properly, and in particular that **an alarm is only meaningful when it is bound to a dimension identifying a real resource**. An alarm on an aggregate metric watches nothing in particular; an alarm scoped to a specific `InstanceId` or `ApiId` is what actually proves a given system is being monitored. This distinction drives how the project's alarms are configured in Week 8.

* Practised the full alerting chain rather than just the alarm: metric → threshold → alarm state change → SNS topic → confirmed email subscription. An unconfirmed subscription silently delivers nothing, which is worth learning on a test resource rather than during an incident.

* Learned to emit access logs in **JSON** instead of free text, so fields like status code, route and latency can be filtered and aggregated later instead of parsed by hand.

* Compared CloudFront + S3 against a managed Git-connected hosting service for the future frontend, and recorded the trade-off: CloudFront gives finer control but requires a bucket, a distribution, a certificate and an origin access policy to be assembled by hand, whereas a managed service provides build-on-push, TLS and a CDN with no manual configuration. For a single-page demo frontend the managed option is the proportionate choice — a decision applied in Week 8.

* Came away with the view that monitoring is part of the deliverable, not something added after the system works.
