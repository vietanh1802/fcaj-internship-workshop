---
title: "Blog 3"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.3. </b> "
---

# Amazon Aurora DSQL: Strong Consistency in a Distributed Database

![Blog post published on the AWS Study Group VN Facebook group](/images/BlogsPosted/blog3.png)
*Posted to the AWS Study Group VN Facebook group.*

Distributed relational databases often have to balance two goals that are difficult to achieve together: low latency and strong consistency. If every Region must synchronously coordinate every write, latency can become high. If the system reduces coordination too much, users may read stale data.

Amazon Aurora DSQL is designed for active-active, distributed SQL workloads where applications need PostgreSQL-style access while still maintaining strong consistency across locations. The interesting part is how the service separates database responsibilities into smaller components and uses optimistic validation at commit time.

## 1. Architecture split into separate roles

Traditional relational databases often package query execution, transaction handling, and storage closely together. Aurora DSQL takes a different approach by separating these responsibilities so each layer can scale and recover more independently.

- **Query Processor:** This layer receives PostgreSQL-compatible SQL statements and runs query work. Query processors are stateless, so they can be created or removed based on demand.
- **Adjudicator:** This layer checks whether a transaction can safely commit. Each adjudicator is responsible for a key range, and multiple adjudicators can coordinate when a transaction touches data across ranges.
- **Journal:** This component records committed transactions in order. It provides durability and helps the system confirm that a write has been accepted.
- **MVCC storage replicas:** The storage layer keeps multiple versions of data, allowing readers to access a consistent snapshot without blocking writers.

Because these components are separated, Aurora DSQL does not follow the classic model of one primary database instance handling all writes. The architecture is built to reduce dependency on a single primary point and support high availability across infrastructure boundaries.

## 2. Optimistic Concurrency Control

One key idea in Aurora DSQL is **Optimistic Concurrency Control (OCC)**. Instead of locking rows before doing work, the system allows transactions to run first and checks for conflicts only when they try to commit.

The idea is optimistic because the database assumes most transactions will not touch the same data at the same time. A transaction reads from a snapshot taken when it starts. At commit time, the system verifies whether another transaction changed the same data after that snapshot. If there is no conflict, the transaction commits. If there is a conflict, the transaction fails with a serialization error and the application needs to retry.

This design avoids problems such as deadlocks and long transactions blocking other users. However, it also means application code must be ready to handle retries as part of normal behavior, especially when many requests update the same row.

For a distributed database, the system also needs a reliable way to compare transaction times across machines. Aurora DSQL uses AWS time-synchronization mechanisms so commit decisions can be made consistently even when nodes are spread across locations.

Aurora DSQL provides strong snapshot isolation. Read-only transactions can usually continue without waiting for write locks, because they read from a consistent snapshot instead of competing with writers.

## 3. PostgreSQL compatibility with important differences

Aurora DSQL supports PostgreSQL-compatible SQL behavior in many common cases, which makes it easier for developers familiar with PostgreSQL to start using it. Still, it should not be treated as simply "Aurora PostgreSQL running in distributed mode." Its architecture is different, and that leads to some differences developers need to plan for.

- **Asynchronous DDL:** Schema changes such as `CREATE TABLE` or `ALTER TABLE` can run in the background. This helps reduce disruption, but applications may need to handle catalog refresh behavior when schema metadata changes.
- **Primary key design matters:** Data is organized by key ranges, so the primary key affects how writes are distributed. A poor key choice can concentrate too many writes in one place.
- **IAM integration:** Authentication can use AWS IAM, which fits well with centralized AWS identity and permission management.

AWS has also continued improving PostgreSQL compatibility over time, including support for commonly requested features such as sequences and identity columns.

## 4. Schema design under OCC

With OCC, conflicts are detected at the row level. This makes schema design very important.

Suppose an `account` row contains a balance, login counter, and last-updated timestamp. These fields may represent different business actions, but they still live in the same row. If many transactions update different fields in that row at the same time, they can still conflict because the database sees them as updates to the same row.

For this reason, applications should avoid placing many independently updated values into one frequently written row. Short transactions also help because the longer a transaction stays open, the more likely another transaction commits a conflicting update first.

Another common issue is a hot key or hot key range. If too many writes target the same key range, the system cannot benefit as much from distributed scaling because the load is concentrated on one part of the system.

## 5. When Aurora DSQL is a good fit

Aurora DSQL is useful for workloads that need relational data, multi-Region availability, and strong consistency. Examples include financial systems, SaaS platforms, leaderboards, social applications, and microservice backends where users in different locations should see consistent data.

It may be less suitable when an application depends heavily on PostgreSQL extensions or custom types that are not supported, or when the workload repeatedly updates the same row at very high frequency. In that case, the retry rate caused by OCC can reduce the benefit of the architecture.

The main lesson is that Aurora DSQL is not only a database choice; it also affects application and schema design. Teams need to design transactions, keys, and retry logic with distributed execution in mind.

## Conclusion

Aurora DSQL shows one way AWS approaches the old distributed database challenge of balancing performance, availability, and consistency. By separating database components and checking conflicts at commit time, it can support strongly consistent distributed workloads while keeping reads efficient.

For teams evaluating it, the important question is not only whether the service supports SQL, but whether the application's access patterns, schema design, and retry behavior fit the way Aurora DSQL works.

**Reference links:**
- <https://aws.amazon.com/blogs/database/concurrency-control-in-amazon-aurora-dsql/>
- <https://aws.amazon.com/blogs/database/dsql-sql-dialect-how-amazon-aurora-dsql-differs-from-single-instance-postgresql/>
- <https://aws.amazon.com/blogs/database/building-scalable-applications-on-amazon-aurora-dsql/>
- <https://aws.amazon.com/blogs/database/everything-you-dont-need-to-know-about-amazon-aurora-dsql-part-2-shallow-view/>
- <https://aws.amazon.com/rds/aurora/dsql/>
