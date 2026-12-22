# AWS Lake Formation

> Related: see [AWS Lake Formation (Security & Governance)](../Domain-4-Data-Security-and-Governance/AWS-Lake-Formation-Security.md) for permissions, data filters, and cross-account access.

## Overview

- **"Makes it easy to set up a secure data lake in days"** - a managed layer for building and governing an S3-based data lake.
- **Built on top of AWS Glue** - it doesn't replace crawlers/ETL/the Data Catalog, it wraps and governs them.
- Covers:
  - Loading data & monitoring data flows
  - Setting up partitions
  - Encryption & key management
  - Defining and monitoring transformation jobs
  - Access control
  - Auditing

## Architecture

```
Sources (on-prem or AWS)          Lake Formation                           S3 Data Lake
  S3 ------------\                  Crawlers, ETL, data catalog,
  RDBMS -----------> Lake Formation  security, ACL, cleaning,      <--->   S3 Data Lake
  NoSQL ----------/                  transformations (Parquet/ORC) -
                                      basically anything Glue can do
                                             |
                                             v
                                   Athena / Redshift / EMR
```

- Lake Formation sits in front of the same crawlers/ETL/catalog machinery Glue already provides - "basically anything Glue can do" - then layers governance and access control on top.
- Downstream consumers (**Athena, Redshift, EMR**) read from the governed S3 data lake.

## Pricing

- **No cost for Lake Formation itself.**
- You still pay for the **underlying services** it orchestrates: Glue, S3, EMR, Athena, Redshift.

## Building a Data Lake - The Steps

1. Create an **IAM user** for the data analyst.
2. Create an **AWS Glue connection** to your data source(s).
3. Create an **S3 bucket** for the lake.
4. **Register the S3 path** in Lake Formation, and grant permissions.
5. **Create a database** in Lake Formation for the data catalog, and grant permissions.
6. Use a **blueprint** for a workflow (e.g. a database snapshot).
7. **Run the workflow.**
8. **Grant SELECT permissions** to whoever needs to read the data (Athena, Redshift Spectrum, etc.).

> **Exam tip:** notice permissions get granted **twice** in this flow - once on the registered S3 path/database during setup, and again (SELECT) to the actual consumers at the end. Skipping the second grant is a common "why can't my analyst query this" scenario.

## Exam Tips / Gotchas

- Lake Formation is **Glue plus governance** - if a question's answer is just "crawl S3, build a catalog, run ETL" with no access-control angle, plain **Glue** is probably the intended answer, not Lake Formation.
- **No separate Lake Formation charge** - cost questions should point you at the underlying Glue/S3/EMR/Athena/Redshift usage instead.

## Related

- [AWS Glue](../Domain-1-Data-Ingestion-and-Transformation/AWS-Glue/AWS-Glue.md)
- [AWS Glue Data Catalog](AWS-Glue-Data-Catalog.md)
- [AWS Lake Formation (Security & Governance)](../Domain-4-Data-Security-and-Governance/AWS-Lake-Formation-Security.md)
- [Amazon Athena](../Domain-3-Data-Operations-and-Support/Amazon-Athena/Amazon-Athena.md)
- [Amazon DataZone](Amazon-DataZone.md) - business catalog + subscription workflow built on top of Lake Formation
