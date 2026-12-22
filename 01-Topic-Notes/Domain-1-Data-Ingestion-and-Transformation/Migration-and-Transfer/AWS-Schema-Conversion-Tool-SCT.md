# AWS Schema Conversion Tool (SCT)

> Part of the [Migration & Transfer](README.md) services.

## Overview

- Converts a database's **schema** from one engine to another.
- Used specifically for **heterogeneous** migrations (different source/target engines) - if source and target use the *same* engine, you don't need SCT at all.

> **Example - SCT needed:** OLTP: SQL Server or Oracle -> MySQL, PostgreSQL, or Aurora. OLAP: Teradata or Oracle -> Amazon Redshift.
>
> **Example - SCT NOT needed:** On-premises PostgreSQL -> RDS for PostgreSQL. The engine is still PostgreSQL either way - RDS is just the hosting platform, not a different engine. Plain DMS is sufficient here.

## Practical Notes

- Prefer **compute-intensive EC2 instance types** when running SCT, to speed up the conversion analysis.
- SCT typically runs *before* DMS in a heterogeneous migration: SCT converts the schema first, then DMS migrates (and continuously replicates) the actual data into that converted schema.

## SCT vs. DMS

| Criteria | SCT | DMS |
|---|---|---|
| What it converts/moves | Schema (table definitions, stored procedures, functions) | Data (rows) |
| When you need it | Only for heterogeneous migrations (different engines) | Every migration, homogeneous or heterogeneous |
| Typical order | Runs first | Runs after the schema is ready |

> **Exam tip:** "Migrating Oracle to Aurora PostgreSQL" (different engines) -> need **both SCT (schema) and DMS (data)**. "Migrating on-prem MySQL to RDS for MySQL" (same engine) -> **DMS alone** is enough.

## Related

- [AWS DMS](AWS-DMS.md)
- [Amazon Aurora](../../Domain-2-Data-Store-Management/Amazon-Aurora.md)
