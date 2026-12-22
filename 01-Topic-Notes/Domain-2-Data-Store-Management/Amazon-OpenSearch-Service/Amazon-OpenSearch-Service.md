# Amazon OpenSearch Service (formerly Elasticsearch)

## Overview

Petabyte-scale search, analysis, and reporting.

- A **fork of Elasticsearch and Kibana** (Dashboards = the Kibana fork).
- Functions as: a **search engine**, an **analysis tool**, a **visualization tool** (Dashboards), and a **data pipeline** (Kinesis has replaced Beats & LogStash as the typical ingestion path into it).
- **Horizontally scalable.**
- Deeper dives live in their own notes:
  - [Architecture and Storage](Amazon-OpenSearch-Architecture-and-Storage.md) - shards/replicas, the managed service, hot/warm/cold storage, sizing
  - [Index Management and Security](Amazon-OpenSearch-Index-Management-and-Security.md) - ISM policies, rollups/transforms, cross-cluster replication, security, performance, Serverless

## Core Concepts

| Concept | What it is |
|---|---|
| **Documents** | The things you're searching for - any structured JSON, not just text. Each has a unique ID. |
| **Indices** | Power search across a collection of documents; contain inverted indices for fast full-text lookup. |
| ~~Types~~ | Deprecated - a document-schema grouping concept that no longer exists in current OpenSearch. |

## Applications

Full-text search, log analytics, application monitoring, security analytics, clickstream analytics.

## Anti-Patterns

| Need | Don't use OpenSearch - use instead |
|---|---|
| **OLTP** - transactions | **RDS or DynamoDB** (OpenSearch has no transactions) |
| **Ad-hoc SQL querying** of data in S3 | **Athena** |

> **Exam tip:** OpenSearch is fundamentally for **search and analytics**, not transactional storage or general-purpose ad-hoc querying - a question framing it as a primary transactional database or a replacement for Athena/S3 querying is testing the anti-pattern.

## Exam Tips / Gotchas

- OpenSearch is the **AWS-maintained fork** of Elasticsearch/Kibana, created after Elastic changed Elasticsearch's license - don't expect "Elasticsearch Service" branding on current material.
- "Dashboards" is OpenSearch's name for the Kibana-derived visualization layer.

## Related

- [AWS Glue Data Catalog](../AWS-Glue-Data-Catalog.md)
- [Amazon Athena](../../Domain-3-Data-Operations-and-Support/Amazon-Athena/Amazon-Athena.md)
- [Amazon Kinesis Data Streams](../../Domain-1-Data-Ingestion-and-Transformation/Amazon-Kinesis-Data-Streams/Amazon-Kinesis-Data-Streams.md)
- [Amazon QuickSight](../../Domain-3-Data-Operations-and-Support/Amazon-QuickSight/Amazon-QuickSight.md)
