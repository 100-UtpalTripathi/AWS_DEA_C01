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
