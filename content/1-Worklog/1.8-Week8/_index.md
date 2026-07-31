---
title: "Week 8 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.8. </b> "
---


### Week 8 Objectives:

* Finish the user-facing tier and validate the whole path from browser to answer over HTTPS.
* Put real monitoring in place: metrics, access logs, alarms bound to the actual resources, and email notification.
* Measure retrieval quality with numbers, and reconcile the documentation against what production actually runs.

### Tasks to be carried out this week:
| Day | Task                                                                                                                                  | Start Date | Completion Date | Reference Material                        |
| --- | ------------------------------------------------------------------------------------------------------------------------------------ | ---------- | --------------- | ----------------------------------------- |
| 4   | - Deploy the React/Vite frontend on AWS Amplify (monorepo root `frontend`, `VITE_API_BASE_URL` pointing at the API Gateway HTTPS URL) <br> - **Practice:** enable API Gateway detailed metrics, write JSON access logs to `/aws/apigateway/rag-ec2-backend`, and create the alarms `rag-apigw-5xx` and `rag-ec2-high-cpu` bound to `ApiId` and `InstanceId`, notifying the SNS topic `rag-alerts` | 07/29/2026 | 07/29/2026      |                                            |
| 5   | - Investigate why answers cited sources that were not the real evidence, and measure gold-title coverage on the production corpus <br> - Rebuild the corpus from the `distractor` subset as `v002` and add a coverage assertion that runs before the embedding step | 07/30/2026 | 07/30/2026      |                                            |
| 6   | - Build the evaluation harness on a separate branch calling the production pipeline directly, and measure retrieval quality across the Candidate → Selected → Context stages <br> - Reconcile the documentation with the running configuration, then write up the architecture, limitations and teardown procedure | 07/31/2026 | 07/31/2026      |                                            |


### Week 8 Achievements:

* Completed the end-to-end deployment across six AWS services and validated the full path in the browser: Amplify → API Gateway → EC2 → S3 + S3 Vectors → Groq, returning an answer with its supporting sources over HTTPS.

* Measured a real request through API Gateway: **17.4 s total**, of which retrieval took 9.6 s and generation ~7.5 s, considering 36 candidates and returning 20 sources. Availability checks: frontend 200 in 0.14 s, `GET /health` through API Gateway 200 in 0.20 s, and 0.07 s directly against EC2.

* **Found a silent data defect that the system gave no symptom of.** Answers were being produced normally, but the cited sources were not the actual evidence paragraphs. Measuring gold-title coverage on the production corpus showed only **148/500 questions (29.6%)** had their full supporting evidence present — meaning roughly 70% of questions were unanswerable from the corpus no matter how good the retriever was.

* Traced the cause to the corpus having been built from HotpotQA's `fullwiki` subset, which does not guarantee the gold paragraphs are in context. Rebuilt from the `distractor` subset as `v002` (4,937 documents, 8,279 child chunks), raising gold coverage from **29.6% to 100%**, and versioned it separately so the running index was not overwritten.

* Added an automated quality gate to the build notebook that asserts gold-title coverage **before** the expensive embedding step, so the same defect cannot reach production again. Verified it against real data: it stops on the old corpus with 352 incomplete questions and reports 500/500 on the new one.

* Set up monitoring that points at the real resources rather than generic configuration: detailed API Gateway metrics, JSON access logs, and two alarms scoped to `ApiId=b6asncvgs6` and `InstanceId=i-080746404b3ad8ed9`, delivering to a confirmed email subscription.

* Built the evaluation harness on a separate branch without modifying a single line of the production application, calling `app.main.get_pipeline()` so the measurements describe the deployed pipeline and not a reimplementation.

* Compared the written documentation against the configuration actually loaded by the running process and found two values that disagreed (`MAX_ADAPTIVE_HOPS` and `RERANK_TOP_N`). Concluded the documentation was wrong and the running configuration was correct, and corrected the documentation rather than changing production.

* Recorded the known limitations honestly: the API Gateway 30-second hard timeout, port 8000 still reachable without authentication, S3 versioning not yet enabled, a single Availability Zone, and infrastructure built by hand with no IaC — each with the intended remediation.
