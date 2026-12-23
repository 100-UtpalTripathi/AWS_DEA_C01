# AWS Database Migration Service (DMS)

> Part of the [Migration & Transfer](README.md) services. DMS Serverless details added from current AWS documentation - not covered in the source slides.

## Overview

- Quickly and securely **migrate databases** to AWS.
- Resilient and **self-healing**.
- The **source database remains available and usable** throughout the migration - this is the headline feature vs. a manual dump/restore.
- Runs on a replication instance (or DMS Serverless capacity) that you provision inside a VPC.

## Migration Types

- **Homogeneous migrations** - same engine on both ends (e.g. Oracle -> Oracle). No schema conversion needed.
- **Heterogeneous migrations** - different engines (e.g. Microsoft SQL Server -> Aurora). Requires the **AWS Schema Conversion Tool (SCT)** first, since schema/data types/stored procedures don't map 1:1.
- **Continuous Data Replication** via **Change Data Capture (CDC)** - after the initial full load, DMS keeps the target in sync with ongoing source changes, right up until cutover.

## Sources and Targets

**Sources:**

- On-premises/EC2-hosted databases: Oracle, MS SQL Server, MySQL, MariaDB, PostgreSQL, MongoDB, SAP, DB2
- Azure SQL Database
- Amazon RDS (including Aurora)
- Amazon S3
- DocumentDB

**Targets:**

- On-premises/EC2-hosted databases: Oracle, MS SQL Server, MySQL, MariaDB, PostgreSQL, SAP
- Amazon RDS
- Redshift, DynamoDB, S3
- OpenSearch Service
- Kinesis Data Streams
- Apache Kafka
- DocumentDB & Amazon Neptune
- Redis & Babelfish

> **Exam tip:** DMS's target list is intentionally broad. If a question describes moving data *out of* a database *into* an analytics/NoSQL/streaming target (Redshift, DynamoDB, Kinesis, OpenSearch...), DMS is usually in play - not just classic DB-to-DB moves.

## DMS Multi-AZ Deployment

- When enabled, DMS provisions and maintains a **synchronous standby replica** of the replication instance in a different AZ.
- Advantages: data redundancy, eliminates I/O freezes, minimizes latency spikes during the migration itself.

## DMS Serverless

A newer deployment option (not in most older course material):

- AWS **automatically provisions, scales, and manages** replication capacity - measured in **DCUs (DMS Capacity Units)** - instead of you sizing a replication instance yourself.
- Removes manual capacity planning and replication-engine version/patch management.
- You pay only for the capacity actually consumed (DCU-hours).
- Now supports **Amazon S3 as a source** (CSV/Parquet format).
- Supports **automatic storage scaling** - no more fixed default storage ceiling to work around.

> **Exam tip:** "Don't want to size/manage a DMS replication instance, workload is variable or unpredictable" -> **DMS Serverless**.

## Typical Architecture

```
Corporate Data Center --(schema conversion via SCT, if engines differ)--> AWS DMS Replication Instance (in a VPC)
                                                                                |
                                                                   full load + CDC
                                                                                |
                                                                                v
                                                                   Target DB (RDS / Redshift / etc.)
```

DMS first copies all existing data (**full load**), then continuously streams ongoing changes (**CDC**) so the target stays current until you're ready to cut over.

## Exam Tips / Gotchas

- Source stays **online and available** the whole time - DMS is not a "take the database offline to migrate it" tool.
- Heterogeneous migration (different engines) -> run **SCT first**, then DMS.
- Variable/unpredictable migration workload, don't want to size an instance -> **DMS Serverless**.

## Related

- [AWS Schema Conversion Tool (SCT)](AWS-Schema-Conversion-Tool-SCT.md)
- [AWS Application Migration Service (MGN)](AWS-Application-Migration-Service-MGN.md)
- [AWS DataSync](AWS-DataSync.md) - the equivalent tool when it's files/objects moving, not database rows
- [Amazon Redshift](../../Domain-2-Data-Store-Management/Amazon-Redshift/Amazon-Redshift.md)
