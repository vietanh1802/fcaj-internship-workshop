---
title: "Blog 1"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# Amazon S3 Annotations: Metadata That Can Be Updated and Queried per Object

![Blog post published on the AWS Study Group VN Facebook group](/images/BlogsPosted/blog1.png)
*Posted to the AWS Study Group VN Facebook group.*

Amazon S3 has always stored basic information about objects, such as size, storage class, tags, and user-defined metadata. Those options are useful, but modern data and AI workloads often need to attach much more context to each file.

For example, after a document, image, audio file, or video is processed, the system may create OCR text, a transcript, a short summary, extracted entities, classification labels, moderation results, PII flags, or processing status. If this extra information is stored in a separate database, the application has to keep that database synchronized with the object in S3.

Amazon S3 Annotations provides another approach: store named metadata entries directly with the object version they describe. These entries can be updated separately from the object and can be exposed through S3 Metadata for search and analysis.

## 1. Core idea

An annotation is a named piece of metadata attached to a specific version of an S3 object. Its value can be plain text or structured content such as JSON, XML, or YAML.

For a video object, annotations might look like this:

```text
videos/documentary-2026.mp4
├── media_details
├── transcript
├── ai_summary
├── moderation
└── license_info
```

In this example, `media_details` could store format and resolution, `transcript` could store spoken content, `ai_summary` could store a generated summary, `moderation` could store safety-review results, and `license_info` could store usage rights.

The important point is that each annotation is managed independently. A transcription pipeline can update the transcript without changing the original video file or overwriting metadata created by another pipeline.

Annotations also allow much larger and richer metadata than tags. Each object version can have up to 1,000 annotations, and each annotation can be up to 1 MiB. This makes the feature more suitable for detailed processing output than short key-value tags.

## 2. How annotations differ from tags and metadata

S3 already has several metadata mechanisms, and annotations are not meant to replace all of them.

### System-defined metadata

This is metadata that S3 manages automatically, such as object size, storage class, and creation time. It describes the object but is not designed for custom application data.

### User-defined metadata

This is useful for small values supplied when an object is uploaded. However, it is limited in size, and changing it usually requires rewriting the object.

### Object tags

Tags are best for operational tasks such as access control, lifecycle rules, and cost allocation. They are short key-value pairs, and each object version can only have a small number of them.

### S3 Annotations

Annotations fit cases where metadata is larger, structured, updated later, or useful for AI and analytics. Examples include transcripts, OCR results, extracted entities, moderation results, processing state, and licensing details.

A simple way to separate the use cases is this: tags help manage objects, while annotations help applications understand what is inside those objects and what has happened to them.

## 3. Querying metadata across a bucket

Attaching metadata to one object is helpful, but many real systems need to search across thousands or millions of objects. For example, a team may need to find all approved videos in a specific language, or all documents that contain sensitive information but have not been reviewed.

When annotations are connected to S3 Metadata, AWS can make those annotations available through an Apache Iceberg table. Tools such as Amazon Athena can then query that table without opening every object.

```text
S3 object -> annotations -> S3 Metadata -> Athena / Iceberg tools -> application
```

This is especially useful for AI agents and data-processing tools. Instead of reading every file blindly, the system can first filter objects by document type, language, status, sensitivity, or other annotated fields.

A user request such as:

> Find PG-rated movies with Spanish subtitles released in 2023.

can be translated into a metadata query before the application reads the actual video files.

## 4. Good use cases

S3 Annotations is a strong fit when the metadata:

* belongs directly to an S3 object;
* is too detailed for object tags;
* has a structure such as JSON, XML, or YAML;
* is produced or updated after upload;
* needs to be searched across a bucket;
* gives useful context to analytics tools or AI agents.

Common examples include:

* **AI document processing:** OCR text, classification, entity extraction, PII detection, review status.
* **Media libraries:** transcripts, subtitles, summaries, moderation results, license information.
* **Data pipelines:** schema versions, data quality checks, processing state, and lineage details.

However, annotations are not a replacement for every metadata store. Tags are still better for lifecycle and access policies. A separate database is still better when metadata has complex relationships, strict transaction needs, or very low-latency update requirements.

## 5. Points to consider

Before using S3 Annotations, there are a few limits and behavior details to keep in mind:

* annotations belong to object versions, so different versions can have different annotations;
* S3 Metadata is designed more for discovery and analytics than instant transactional updates;
* annotation storage is charged at S3 Standard rates;
* the maximum size should not be treated as a target for every object;
* object copies, replication, and versioning should be tested carefully if metadata consistency is important.

In other words, annotations are powerful, but they still need to be used with a clear data model.

## Conclusion

Amazon S3 Annotations gives applications a way to keep richer context close to the object it describes. Instead of storing every transcript, OCR result, status value, or moderation output in a separate system, a pipeline can attach that information to the S3 object version and later make it queryable through S3 Metadata.

The feature sits between object tags and a full metadata database: more expressive than tags, but still managed alongside the data stored in S3.

*Source: AWS – Amazon S3 User Guide, "Annotating your objects"*

**Reference link:** <https://docs.aws.amazon.com/AmazonS3/latest/userguide/annotations-overview.html>
