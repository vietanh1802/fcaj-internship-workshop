---
title: "Blogs Posted"
date: 2026-07-31
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Besides working on the CloudHop RAG project, our team also wrote three technical posts for the **AWS Study Group VN** community. The goal was to study AWS topics that were not limited to our main project and then explain them in a way that other learners could follow.

Each post focuses on a different area of AWS. One discusses metadata for S3 objects, one looks at cloud cost optimization, and one introduces the architecture ideas behind a distributed database service.

### [Blog 1 - Amazon S3 Annotations: Metadata That Can Be Updated and Queried per Object](3.1-Blog1/)

The first article explains **Amazon S3 Annotations** and how they can store richer metadata directly beside S3 objects.

This topic is useful for data and AI workflows where files often produce extra information after processing, such as OCR text, transcripts, summaries, labels, status values, or moderation results. The post also explains how annotations differ from tags and user-defined metadata, and how they can later support search through S3 Metadata.

### [Blog 2 - AWS Cost Optimization: Looking Beyond the Monthly Bill](3.2-Blog2/)

The second article discusses **AWS cost optimization** as an engineering practice, not just a budgeting activity.

It focuses on understanding where cost comes from, connecting spending with business output, adjusting resources based on real usage, assigning clear ownership, and reviewing cost regularly. This helped us see that a cloud system should be evaluated not only by whether it works, but also by whether it uses resources sensibly.

### [Blog 3 - Amazon Aurora DSQL: Strong Consistency in a Distributed Database](3.3-Blog3/)

The third article introduces **Amazon Aurora DSQL** and the distributed database concepts behind it.

The post explains how Aurora DSQL separates query execution, transaction validation, journaling, and storage. It also covers Optimistic Concurrency Control and why schema design matters when many users update data at the same time.

Writing these posts helped our team learn AWS from a wider perspective and practice turning technical research into clear, practical explanations.
