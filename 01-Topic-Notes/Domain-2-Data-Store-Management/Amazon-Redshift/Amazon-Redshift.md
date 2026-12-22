# Amazon Redshift

## Overview

- Fully managed, **petabyte-scale data warehouse** service.
- Claims roughly **10x better performance** than other data warehouses, achieved via:
  - Machine learning (query optimization/tuning)
  - Massively parallel query execution (MPP)
  - Columnar storage
- Designed for **OLAP** (analytical queries), **not OLTP** (transactional workloads).
- Cost-effective at scale.
- Interfaces: SQL, ODBC, JDBC.
- Scales up or down on demand.
- Built-in replication and backups.
- Monitoring via CloudWatch and CloudTrail.

This page covers the fundamentals. Deeper dives live in their own notes:

- [Data Modeling & Performance](Amazon-Redshift-Data-Modeling-and-Performance.md) - distribution styles, sort keys, compression, VACUUM
- [Data Loading & Integration](Amazon-Redshift-Data-Loading-and-Integration.md) - COPY/UNLOAD, zero-ETL, streaming ingestion, federated queries
- [Workload Management & Scaling](Amazon-Redshift-Workload-Management-and-Scaling.md) - WLM, concurrency scaling, SQA, resizing
- [Advanced Features](Amazon-Redshift-Advanced-Features.md) - RA3, Multi-AZ, data sharing, materialized views, Lambda UDFs
- [Redshift Serverless](Amazon-Redshift-Serverless.md) - RPUs, AI-driven scaling, serverless vs provisioned
- [Security & Operations](Amazon-Redshift-Security-and-Operations.md) - HSM, GRANT/REVOKE, Data API, system tables

## Use Cases

- Accelerating analytics workloads
- Unified data warehouse & data lake architectures
- Data warehouse modernization (migrating off legacy/on-prem DWs)
- Analyzing global sales data
- Storing historical stock trade data
- Analyzing ad impressions & clicks
- Aggregating gaming data
- Analyzing social trends

## Architecture

- **Client** applications connect via JDBC/ODBC.
- A single **Leader Node**:
  - Manages client connections.
  - Parses and plans queries.
  - Distributes compiled query plans to the compute nodes.
- One or more **Compute Nodes**:
  - Each compute node is divided into **node slices**.
  - Each slice processes a portion of the workload in parallel.
- **Node types:**
  - **Dense Storage (DS)** - optimized for large data volumes at a lower cost per TB.
  - **Dense Compute (DC)** - optimized for performance with SSD storage.
  - (Newer clusters typically use **RA3** - see [Advanced Features](Amazon-Redshift-Advanced-Features.md).)

## Redshift Spectrum

- Query **exabytes** of unstructured/semi-structured data directly in **S3**, without loading it into Redshift first.
- Effectively **limitless concurrency** and **horizontal scaling** for the query layer.
- Separates **storage and compute** - Spectrum compute scales independently of your cluster's own compute.
- Supports a wide variety of data formats.
- Supports **Gzip** and **Snappy** compression.

> **Exam tip:** "Query data sitting in S3 without first loading it into Redshift" -> **Redshift Spectrum**.

## Performance

Three pillars make Redshift fast for analytical queries:

- **Massively Parallel Processing (MPP)** - a query is split across many compute nodes/slices and executed in parallel.
- **Columnar Data Storage** - data is stored column-by-column rather than row-by-row, so a query that only needs a few columns reads far less data off disk.
- **Column Compression** - columnar data compresses extremely well (similar values stored together), further cutting I/O.

## Durability

- Data is **replicated within the cluster**.
- **Backed up to S3** automatically.
- Backups are **asynchronously replicated to another Region** (optional, for DR).
- **Automated snapshots** on a schedule.
- Failed drives/nodes are **automatically replaced**.
- **Historically limited to a single Availability Zone** - but **Multi-AZ is now available** for supported node types (see [Advanced Features](Amazon-Redshift-Advanced-Features.md)).

## Redshift Anti-Patterns

| Scenario | Why not Redshift | Use instead |
|---|---|---|
| Small datasets | Overhead of a full MPP cluster isn't worth it | **RDS** |
| OLTP (transactional) workloads | Redshift is built for analytical (OLAP) queries, not high-frequency small transactions | **RDS** or **DynamoDB** |
| Unstructured data | Needs structure/schema before Redshift can query it efficiently | ETL first (e.g. with **EMR**), or query in place via **Spectrum/Athena** |
| BLOB data | Redshift isn't built to store large binary objects | Store the file in **S3**, keep only a reference in Redshift |

## Exam Tips / Gotchas

- Redshift = OLAP; RDS = OLTP. A question describing joins-heavy transactional workloads at modest scale almost always wants RDS, not Redshift.
- "Query S3 data without loading it" -> **Redshift Spectrum**.
- Redshift's speed comes from **MPP + columnar storage + compression** - know all three, not just one.
- Historically single-AZ; Multi-AZ is a newer, opt-in capability on specific node types.

## Related

- [Amazon RDS](../Amazon-RDS.md)
- [Amazon S3](../Amazon-S3/Amazon-S3.md)
- [AWS Glue Data Catalog](../AWS-Glue-Data-Catalog.md)
