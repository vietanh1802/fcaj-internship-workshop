---
title: "Week 7 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.7. </b> "
---


### Week 7 Objectives:

* Map each pipeline component onto the AWS service that actually fits it, instead of defaulting to serverless.
* Build the offline artifacts once on a GPU runtime and publish them to S3 in a layout the online service can load directly.
* Stand up the serving tier on EC2 using an IAM role rather than access keys, and put HTTPS in front of it.

### Tasks to be carried out this week:
| Day | Task                                                                                                                                       | Start Date | Completion Date | Reference Material                                              |
| --- | --------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | --------------- | ----------------------------------------------------------------- |
| 4   | - Compare service options for each component and record the reasoning: EC2 over Lambda (the embedding model and corpus must stay in RAM between requests), Amazon S3 Vectors over a self-managed vector database, API Gateway for TLS termination | 07/22/2026 | 07/22/2026      | <https://cloudjourney.awsstudygroup.com/> |
| 5   | - **Practice:** build the offline artifacts on a Colab GPU runtime: <br>&emsp; + Normalise HotpotQA into `corpus.jsonl` / `eval.jsonl` <br>&emsp; + Split parent/child chunks (500 characters, 100 overlap) <br>&emsp; + Build the BM25 index with `bm25s` <br>&emsp; + Embed the child chunks with `BAAI/bge-m3` (1024 dimensions) <br> - Upload the artifact tree to `s3://aws-rag-bucket-vanh1234/rag/` | 07/23/2026 | 07/23/2026      |                                                                     |
| 6   | - **Practice:** create the vector bucket `rag-vectors-vanh1234` and an index (`float32`, dimension 1024, `cosine`), then ingest the `put_vectors_*.json` batches through `PutVectors` | 07/24/2026 | 07/24/2026      |                                                                     |
| 2   | - **Practice:** launch the EC2 instance (`t3.xlarge`) with instance profile `rag-ec2-runtime-role`, associate an Elastic IP, and run FastAPI under `systemd` as `aws-rag-api` <br> - Close inbound port 22 and use AWS Systems Manager Session Manager for administration | 07/27/2026 | 07/27/2026      |                                                                     |
| 3   | - **Practice:** put an API Gateway HTTP API in front of the instance with one integration per route, and configure CORS on both API Gateway and FastAPI <br> - Review progress with mentor | 07/28/2026 | 07/28/2026      |                                                                     |


### Week 7 Achievements:

* Chose EC2 for the serving tier with a documented reason: the pipeline keeps `BAAI/bge-m3` and the whole corpus in memory between requests, which Lambda's cold start and execution limits do not accommodate.

* Produced the offline artifacts on a GPU runtime and published them to S3 in a layout the online loader reads directly — the service loads prebuilt artifacts and never chunks or embeds at request time.

* Stored 8,000+ embedding vectors in Amazon S3 Vectors without operating a vector database, with the index committed to 1024 dimensions and cosine distance to match how the vectors were normalised.

* Ran the backend with no AWS access key on the instance: the EC2 instance profile `rag-ec2-runtime-role` supplies temporary credentials through IMDSv2, scoped to read-only S3 and S3 Vectors query operations.

* Eliminated SSH entirely — port 22 stays closed and administration goes through Session Manager, which also leaves an auditable session record.

* Fixed the address to an Elastic IP so the API Gateway integration keeps pointing at the right host across instance restarts.
