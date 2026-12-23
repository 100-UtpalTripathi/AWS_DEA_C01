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

## Tag-Based Access Control (LF-Tags) for Column-Level PII

**Scenario:** an S3 data lake, registered in Lake Formation, cataloged in Glue, queried via Athena. `ClinicalResearch` analysts should query **non-PII columns only**; `Compliance` analysts should query **both PII and non-PII columns**. Tables/columns are added frequently - minimize ongoing permission maintenance.

- **LF-Tags** - key-value tags attached to databases/tables/**columns** in the Glue Data Catalog (e.g. `classification=PII` / `classification=non-PII`). Columns inherit a tag from their table but can **override** it individually - this is the specific feature that makes "same table, different column visibility per role" possible without splitting the table in two.
- **The two-step answer:** (1) **RBAC via IAM roles** - one role per job function (`ClinicalResearch`, `Compliance`); analysts assume the matching role rather than getting a personal one-off grant. (2) **LF-Tags on columns by sensitivity**, with SELECT granted to each role based on matching tag values, instead of a grant per physical table/column. Onboarding new data becomes "apply the right tag to the new table/column," not "write a brand-new grant" - directly satisfying "minimize ongoing permission maintenance."

> **Correction:** this scenario is sometimes described using the term "policy tags" - that term does **not** appear in AWS Lake Formation documentation. AWS's actual term is **LF-Tag** ("In Lake Formation, these attributes are called LF-Tags"). "Policy tags" is a *different* product's feature name (Google BigQuery's column-level security) - don't let that wording imply AWS has a separate "policy tag" feature.

**Doesn't work:**
- Bucket/prefix-level or whole-table access control - too coarse; can't separate PII columns from non-PII columns sitting in the *same* table.
- Physical data separation (duplicating PII into a separate bucket/table/pipeline) - shifts the problem into costly, complex data duplication and ETL maintenance.
- Encryption-based schemes (e.g. different KMS keys per column) - confuses **encryption** (protects data at rest/in transit) with **authorization** (who is allowed to see which columns).

**Named-resource grants vs. LF-TBAC:** named grants scale as `principals x resources`; LF-TBAC scales as `principals + resources` - the entire reason it fits a frequently-growing data lake better than per-table/per-column grants.

> **Exam tip:** "job-function-based access" + "PII vs non-PII columns" + "data grows, minimize ongoing permission maintenance" -> **RBAC (IAM roles) + Lake Formation LF-Tags** - not bucket/prefix controls, not physical data duplication, not encryption-as-authorization. If a question says "policy tags" in a Lake Formation context, mentally translate that to **LF-Tags**.

## The Lakehouse Pattern: S3 + Glue Data Catalog + Lake Formation

- The recurring architecture across this vault's Data Store Management notes: **S3** holds the actual object data; the **Glue Data Catalog** holds the technical schema/partition metadata on top of it; **Lake Formation** layers row/column/cell-level governance and access control on top of *that* - then Athena, Redshift Spectrum, and EMR all read through the same governed catalog.
- This is why Lake Formation "isn't a replacement" for Glue - it's additive governance over the exact same crawler/catalog/ETL machinery, and why a question with no access-control angle at all ("just crawl S3 and build a queryable catalog") usually wants plain Glue as the answer, not Lake Formation.

## Exam Tips / Gotchas

- Lake Formation is **Glue plus governance** - if a question's answer is just "crawl S3, build a catalog, run ETL" with no access-control angle, plain **Glue** is probably the intended answer, not Lake Formation.
- **No separate Lake Formation charge** - cost questions should point you at the underlying Glue/S3/EMR/Athena/Redshift usage instead.
- Column-level PII separation within the same table, for frequently-growing data -> **RBAC (IAM roles) + LF-Tags**, not physical duplication or encryption-as-authorization.

## Related

- [AWS Glue](../Domain-1-Data-Ingestion-and-Transformation/AWS-Glue/AWS-Glue.md)
- [AWS Glue Data Catalog](AWS-Glue-Data-Catalog.md)
- [AWS Lake Formation (Security & Governance)](../Domain-4-Data-Security-and-Governance/AWS-Lake-Formation-Security.md)
- [Amazon Athena](../Domain-3-Data-Operations-and-Support/Amazon-Athena/Amazon-Athena.md)
- [Amazon DataZone](Amazon-DataZone.md) - business catalog + subscription workflow built on top of Lake Formation
- [Amazon SageMaker Catalog and Unified Studio](Amazon-SageMaker-Catalog-and-Unified-Studio.md) - a SageMaker Unified Studio project likely relies on Lake Formation underneath for its actual column-level data permissions
