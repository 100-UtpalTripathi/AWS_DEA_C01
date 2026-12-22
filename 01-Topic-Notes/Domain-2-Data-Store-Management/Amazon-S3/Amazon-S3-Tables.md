# Amazon S3 Tables

> Part of the [Amazon S3](Amazon-S3.md) notes. A newer, distinct S3 feature for tabular/analytics data, separate from general-purpose S3 buckets. Facts cross-checked against AWS's S3 Tables documentation.

## Overview

- Built around **Table Buckets** - a distinct bucket type that stores data in **Apache Iceberg** format.
- A **managed data lake** solution, purpose-built for tabular data.
  - Performs and costs better than storing Parquet/CSV files in regular S3 buckets and managing a table format yourself.
- The heart of AWS's emerging **data lakehouse** strategy.
  - The direction AWS is converging on as its core data platform.
  - Paired with **Amazon SageMaker Lakehouse**.
- Because the format is Iceberg, you can query it with **SQL through anything that supports Iceberg** - no proprietary query engine lock-in.

## What Is Apache Iceberg?

Apache Iceberg is an open **table format for data lakes** - originally built at Netflix, now an Apache project, designed for petabyte-scale tables. It gives plain files in object storage database-like properties:

- **ACID Compliance**
  - Transactional consistency for adds, removals, and modifications.
  - Supports row-level updates and deletes - important for GDPR-style "right to be forgotten" compliance.
- **Schema Evolution**
  - Update a table's schema safely as the data evolves, without rewriting the whole table.
- **Hidden Partitioning**
  - Partition evolution - update partition schemes and data volumes without breaking existing queries.
- **Time Travel**
  - Query historical snapshots of a table, verify changes between updates, and roll back easily.
- **Efficient Metadata Management**
  - Scalable metadata handling instead of listing millions of files directly.

**Engine support:**

- Works with **Spark, Flink, Trino, Presto, and Hive**.
- Integrated with **AWS Glue, Redshift, EMR, and Athena**.

## Why This Matters: Broad Compatibility

Because S3 Tables speaks Iceberg, it's compatible with a large and growing set of query/processing engines.

**AWS-native integrations:**

- Amazon SageMaker Unified Studio
- Amazon EMR
- Amazon Quick Suite
- Amazon Redshift
- AWS Glue ETL
- Amazon Athena
- Amazon Data Firehose (successor to Kinesis Data Firehose)
- Amazon SageMaker Lakehouse

**Open/third-party access:**

- An **Iceberg REST endpoint** lets Apache Spark, Flink, and other third-party tools talk to S3 Tables directly.

**Two integration paths:**

1. The **AWS Glue Data Catalog** or **SageMaker Lakehouse** connects AWS analytics services to S3 Tables.
   - Uses AWS Glue and Lake Formation under the hood.
   - Can incur Glue request/storage costs.
2. **Spark talks to S3 Tables directly** via the Iceberg REST endpoint, without going through the Glue Data Catalog at all.

## Features

- **Purpose-built for tabular data.**
  - Up to **3x faster query performance** than self-managed Iceberg tables in general-purpose S3 buckets.
  - Up to **10x higher transaction rates**.
  - Trade-off: it **costs more** than plain S3 storage.
- **IAM and Service Control Policy (SCP) integration.**
  - Table buckets live under their own distinct service namespace: **`s3tables`**.

### Managed Table Maintenance

S3 Tables automatically handles three maintenance jobs. All three are **enabled by default** - you can edit or disable each via a maintenance configuration.

**1. Compaction**

- Combines many small objects into fewer, larger ones to improve Iceberg query performance.
- Also applies any pending row-level deletes while it combines files.
- Target file size: **512MB by default**, configurable **64MB-512MB**.
- Strategies:
  - **Auto** (default) - picks `sort` if the table has a defined sort order, otherwise `binpack`.
  - **Binpack** - combines small files; default for unsorted tables.
  - **Sort** - hierarchical sort on specified columns; better for filtered queries.
  - **Z-order** - blends multiple columns into one sortable value; better for multi-dimensional queries.

**2. Snapshot Management**

- Expires old snapshots based on:
  - `MinimumSnapshots` - default **1**.
  - `MaximumSnapshotAge` - default **120 hours** (5 days).
- Expired snapshots' objects become "noncurrent," then are deleted after the `NoncurrentDays` set in your unreferenced file removal policy.
- **These deletes are permanent** - recovering a deleted noncurrent object requires contacting AWS Support.
- Fails (flagged `FAILED`, checkable via `GetTableMaintenanceJobStatus`) if:
  - The table has any user-defined tags or branches.
  - Iceberg's own `history.expire.*` table properties are set.
  - Fix: remove those tags/branches/properties to restore automatic snapshot expiration.

**3. Unreferenced File Removal**

- Cleans up orphaned files that no remaining snapshot points to anymore.

## Table Buckets

- ARNs use the `s3tables` namespace:
  - `arn:aws:s3tables:Region:OwnerAccountID:bucket/bucket-name`
- Table buckets contain **tables**, organized into **namespaces**.
  - Same concept as a "database" in other systems - a container for multiple related tables.
- Two types:
  - **Customer-managed** - the ones you create.
  - **AWS-managed** - e.g. the S3 metadata table, inventory tables.
- Naming rules:
  - Names only need to be unique **within your account** (same restriction applies to namespaces).
  - **Must be lowercase**, or the table bucket won't integrate with Lake Formation/Glue.
  - **Cannot be changed** after creation.
- May have **IAM policies** and **tags** attached.

## S3 Tables Intelligent-Tiering

A cost-optimization feature specific to table buckets - automatically moves table data between tiers based on access frequency:

1. **Frequent Access (Standard)** - default tier; accessing a table moves it back here. **Compaction maintenance only happens in this tier.**
2. **Infrequent Access** - triggered after 30 days untouched.
3. **Archive Instant Access** - triggered after 90 days untouched.

All tiers maintain **99.9% availability** and **99.999999999% (11 nines) durability**. Unlike general-purpose S3 Intelligent-Tiering, table buckets don't (yet) have separate opt-in "Archive Access"/"Deep Archive Access" tiers.

> **Exam gotcha:** compaction (the job that keeps query performance fast) **only runs while the table is in the Frequent Access tier**. A table that's drifted into Infrequent/Archive Instant Access isn't being compacted in the background.

## S3 Tables Replication

- Automatic replication for backup, availability, or compliance.
- Creates **read-only replicas**, potentially **across regions and across accounts**.
- **Intelligent-Tiering can apply to replicas** too, to minimize replica storage cost.

**Use cases:**

- Minimize latency with local (same-region-as-consumer) replicas.
- Centralize analytics by replicating many tables into a single region.
- Compliance / data residency requirements.
- Test/dev environments that need a copy of production data.

## S3 Tables Security

The standard S3 tools apply, plus some table-specific ones:

- **IAM identity-based policies** (user, group, or role).
- **Resource-based policies** (on the table bucket/table itself).
- **Amazon Organizations Service Control Policies (SCPs)**.
- **SQL commands** - SQL operations map to specific underlying IAM permissions.
- **Lake Formation** integration for fine-grained governance.
- **Encryption** - SSE-S3 or SSE-KMS.
  - You can enforce SSE-KMS via a table bucket policy, a KMS key policy, and/or an IAM policy, in any combination.
- **VPC endpoints via PrivateLink**.
  - Gateway and Interface endpoints for finer-grained control.
  - Endpoint policies may restrict access by table or bucket.
  - Dual-stack IPv4 and IPv6 endpoints supported.
- **Public access and plain HTTP are never allowed** - S3 Tables has no public-bucket equivalent, unlike general-purpose S3 buckets.

## Exam Tips / Gotchas

- "Need a managed Iceberg lakehouse on S3 with built-in compaction/snapshot management" -> **S3 Tables**, not a self-managed Iceberg table in a regular bucket.
- "Need SQL queryability across Spark/Flink/Trino/Athena/Redshift without engine lock-in" -> the Iceberg format is why **S3 Tables** works here.
- Compaction (performance maintenance) only runs in the **Frequent Access** tier of S3 Tables Intelligent-Tiering.
- Table bucket names **must be lowercase** and **can't be changed** after creation.
- No public access, no HTTP - S3 Tables is always private and can enforce encryption in transit/at rest.
- Snapshot-management deletes of noncurrent objects are **permanent** - no self-service recovery.

## Related

- [Amazon S3](Amazon-S3.md)
- [AWS Glue Data Catalog](../AWS-Glue-Data-Catalog.md)
- [AWS Lake Formation](../AWS-Lake-Formation.md)
