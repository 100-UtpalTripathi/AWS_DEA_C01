# AWS Glue Data Catalog

> The metadata store behind [AWS Glue](../Domain-1-Data-Ingestion-and-Transformation/AWS-Glue/AWS-Glue.md) - covered here from a data-store-management angle since it's the central metadata layer shared by Glue, Athena, EMR, and Redshift Spectrum.

## Overview

- A persistent, fully managed **metadata store** - holds **table definitions and schema**, never the underlying data itself.
- Populated by a **Glue crawler**, which scans a source (S3, RDS, Redshift, DynamoDB, most SQL databases), infers schema, and writes table definitions into the catalog.
- Crawlers can run **periodically** to pick up new partitions or schema drift.
- Once cataloged, data that's otherwise unstructured in S3 can be queried **as if it were structured**, by Redshift Spectrum, Athena, EMR, and QuickSight.

## S3 Partition Design

- A Glue crawler **extracts partitions from how your S3 keys are already organized** - partition design isn't something Glue imposes; it's something *you* design into your bucket layout up front.
- **Think ahead about your dominant query pattern** before choosing a key layout:

| Dominant query pattern | Organize keys as |
|---|---|
| Primarily by **time range** | `yyyy/mm/dd/device/...` |
| Primarily by **device/entity** | `device/yyyy/mm/dd/...` |

> **Exam tip:** a scenario describing devices sending hourly sensor data, then asking "how should S3 keys be organized" -> match the key prefix order to the **most common query filter**, time-first or entity-first.

## Glue + Hive

- **Hive** lets you run SQL-like queries from **EMR**.
- The **Glue Data Catalog can serve as a Hive metastore** directly - EMR/Hive can point at it instead of running its own metastore.
- You can also **import an existing Hive metastore into Glue**, to consolidate metadata in one place.

> **Exam tip:** "want one shared metadata store across Hive-on-EMR, Athena, and Redshift Spectrum, instead of a separate Hive metastore per cluster" -> point them all at the **Glue Data Catalog**.

## Keeping the Catalog in Sync With New Partitions

New Hive-style partitions (`year=2023/month=01/day=01`) landing in S3 need to be registered in the catalog before Athena/Redshift Spectrum/EMR can see them. Three mechanisms, with very different latency characteristics:

- **Glue crawler, on a schedule** - confirmed: "You can run an AWS Glue crawler on demand or on a regular schedule... in cron format." A crawler finds new/changed files/partitions *since its previous run* - meaning a partition is only discovered at the **next scheduled run**, not the instant data lands. The default, most common mechanism ("the primary method used by most AWS Glue users"), and usually the *reasonable* answer - but structurally the wrong family of answer the moment a question emphasizes **least latency** or **immediate** sync, no matter how short you make the interval.
- **`MSCK REPAIR TABLE`** - confirmed: "scans a file system such as Amazon S3 for Hive compatible partitions that were added to the file system after the table was created," comparing S3 against the catalog's metadata and adding whatever's missing. It's a **broad scan**, not a targeted single-partition update - it "scans both a folder and its subfolders to find a matching partition scheme." AWS's own guidance: "It is possible it will take some time to add all partitions... If you use `MSCK REPAIR TABLE` to add new partitions frequently (for example, on a daily basis) and are experiencing query timeouts, consider using `ALTER TABLE ADD PARTITION`." Best for first-time table creation or when parity between S3 and the catalog is genuinely uncertain - not for frequent/low-latency sync.
- **`create_partition` / `batch_create_partition`** (Glue API, e.g. via Boto3) - or its SQL-level equivalent, `ALTER TABLE ADD PARTITION` - registers one specific partition directly in the catalog, called programmatically **at the moment new data is written**. No scan, no wait for a scheduled job - the only option where catalog-sync latency is driven by the write itself rather than some separate process's run interval.

**Doesn't work for "least latency":**
- Scheduling a crawler to run every morning (or any fixed interval) - any partition written after that run sits undiscovered until the *next* run.
- Manually running `CreatePartition`/`MSCK REPAIR TABLE` on a fixed cadence (e.g. twice a day) - same scheduling-gap problem, just manual instead of automated.

> **Exam tip:** "sync the Glue Data Catalog with new partitions, LEAST latency" -> call **`create_partition`/`batch_create_partition` directly from the write path**, the instant new data lands - not a crawler (schedule-driven, discovers partitions only at its next run), not manual/periodic API calls (same scheduling gap), not `MSCK REPAIR TABLE` (a broad scan-and-reconcile operation; AWS's own docs steer frequent use away from it toward `ALTER TABLE ADD PARTITION`).

## Fine-Grained Access Control

Two layers exist, and they're not interchangeable:

- **IAM-based access** (used by Athena, Glue APIs directly) - database- and table-level permissions, granted via standard IAM policies against `glue:*` actions (`GetDatabase`, `GetTable`, `CreateTable`, `DeleteTable`, `MSCK REPAIR TABLE`, etc.). Cannot restrict to specific **table versions**.
- **AWS Lake Formation permissions** - a governance layer on top, adding **row-, column-, and cell-level** security via data filters, not just table-level IAM. See [AWS Lake Formation (Security & Governance)](../Domain-4-Data-Security-and-Governance/AWS-Lake-Formation-Security.md).

```json
{
  "Effect": "Allow",
  "Action": [
    "glue:GetDatabase", "glue:GetTable", "glue:DeleteTable",
    "glue:GetPartitions", "glue:GetPartition", "glue:DeletePartition"
  ],
  "Resource": [
    "arn:aws:glue:us-east-1:123456789012:catalog",
    "arn:aws:glue:us-east-1:123456789012:database/example_db",
    "arn:aws:glue:us-east-1:123456789012:table/example_db/test"
  ]
}
```
*Example: an IAM policy scoped to allow dropping one specific table.*

> **Exam tip:** "need row- or column-level security on a cataloged table" -> plain IAM on the catalog **can't do that** - you need **Lake Formation**. "need table-level access control only, nothing fancier" -> catalog IAM policies alone are enough.

## Related

- [AWS Glue](../Domain-1-Data-Ingestion-and-Transformation/AWS-Glue/AWS-Glue.md)
- [AWS Lake Formation](AWS-Lake-Formation.md)
- [Amazon Athena](../Domain-3-Data-Operations-and-Support/Amazon-Athena/Amazon-Athena.md)
- [Amazon Redshift](Amazon-Redshift/Amazon-Redshift.md)
- [Amazon DataZone](Amazon-DataZone.md) - business catalog layer built on top of this technical catalog
