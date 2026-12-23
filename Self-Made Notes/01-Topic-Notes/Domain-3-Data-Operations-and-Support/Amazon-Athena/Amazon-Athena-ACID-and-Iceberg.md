# Amazon Athena - ACID Transactions and Iceberg

> Part of the [Amazon Athena](Amazon-Athena.md) services.

## Athena ACID Transactions

- Athena's ACID support is **powered by Apache Iceberg** - add `'table_type' = 'ICEBERG'` to a `CREATE TABLE` statement to opt in.
- **Concurrent users can safely make row-level modifications** - no custom record locking needed.
- **Compatible with EMR, Spark**, or anything else that supports the Iceberg table format.
- Supports **time travel**: recover recently deleted data with a plain `SELECT`.
- This is **another route to ACID features** besides Lake Formation's **governed tables** - both ultimately rely on the same transactional-table machinery.
- Benefits from **periodic compaction** to keep performance from degrading as small files accumulate:

```sql
OPTIMIZE table REWRITE DATA
  USING BIN_PACK
  WHERE catalog = 'c1'
```

## What Is Apache Iceberg?

- A **table format for data lakes**, built for **petabyte scale** - originally created at **Netflix**.
- **ACID compliance** - transactional consistency for adds/removals/modifications, including **row-level updates and deletes** (useful for GDPR-style "right to be forgotten" requirements).
- **Schema evolution** - update table schemas safely as data evolves, without rewriting everything.
- **Hidden partitioning** - partition schemes and volumes can evolve without breaking existing queries.
- **Time travel** - query historical table states, verify what changed between updates, roll back easily.
- **Efficient metadata management** at scale.
- Works with **Spark, Flink, Trino, Presto, Hive** - not an AWS-specific format.
- Integrated with **AWS Glue, EMR, and Athena**.

## Iceberg + AWS Glue / S3

```
         Spark / Trino / Flink
                  |
             Iceberg API
            /            \
  AWS Glue Catalog      Amazon S3
  (metadata store)     (data storage)
```

- **AWS Glue can replace Hive as Iceberg's metadata store** - Iceberg's API talks to the Glue Catalog for table metadata.
- Iceberg stores/retrieves the actual **data files from S3**, usually in **Parquet**.
- Spark/Flink/Trino sit on top of the Iceberg API to read/write.
- **This is literally how Athena's ACID support works** - Athena just leans on Iceberg's ACID compliance under the hood, through the same Glue Catalog + S3 pairing.

## Migrating Glue Data Catalogs to Iceberg

Glue Data Catalogs must be made **Iceberg-API-compatible** before Athena can use them for ACID transactions. Other reasons to migrate even without needing ACID:

- **Compliance** - expiring old table versions, audit trails.
- **Historical reporting** via time-travel queries.
- A data lake with **many active producers and consumers** that needs **consistency**.

| Migration mode | Behavior |
|---|---|
| **In-Place Migration** | Leaves data files where they are; just creates Iceberg metadata on top. Does **not** allow schema or partition changes during the migration. |
| **Shadow Migration** | **Copies** the data over to a new Iceberg table. Allows additional validation, and gives **easier rollback/recovery** if something goes wrong. |

```sql
CREATE TABLE [TARGET_DB_NAME].[TARGET_TABLE_NAME]
WITH (
  table_type = 'ICEBERG',
  format = 'PARQUET',
  location = 's3://[YOUR_S3_BUCKET]/[TARGET_FOLDER]/',
  is_external = false,
  vacuum_min_snapshots_to_keep = 10,       -- optional
  vacuum_max_snapshot_age_seconds = 604800 -- optional
)
AS SELECT * FROM [SRC_DB_NAME].[SRC_TABLE_NAME];
```

> **Exam tip:** "need schema/partition changes as part of the Iceberg migration" -> **Shadow Migration** (copies data, allows changes). "just want ACID on existing data with minimal disruption, no schema changes needed" -> **In-Place Migration** is cheaper/faster.

## Copy-on-Write vs. Merge-on-Read

Both Iceberg and Apache Hudi (below) support two different strategies for applying row-level updates/deletes - this terminology shows up across the whole open-table-format space, not just one product.

| Strategy | How it works | Write cost | Read cost |
|---|---|---|---|
| **Copy-on-Write (CoW)** | A changed row triggers a full rewrite of the data file(s) it lives in | Higher - write amplification on every update | Lower - readers always see fully-merged, ready-to-scan files |
| **Merge-on-Read (MoR)** | The change is appended to a small delta/log file; readers merge base + delta **at query time** | Lower - fast, append-only writes | Higher - every read pays a merge cost, until compaction catches up |

> **Exam tip:** "write-heavy streaming upserts, reads can tolerate a bit of merge overhead" -> **Merge-on-Read**. "read-heavy analytics, writes/updates are comparatively rare" -> **Copy-on-Write**. Iceberg defaults to CoW; Hudi was designed MoR-first - but current versions of both formats support either strategy.

## Apache Hudi - An Alternative Table Format

- Another **open table format for data lakes**, same category as Iceberg - ACID transactions, upserts/deletes, time travel, schema evolution, all on top of S3/HDFS.
- Historically the format of choice specifically for **fast, write-heavy streaming ingestion with upserts** (e.g. continuously applying CDC changes), thanks to its MoR-first design.
- Works with **EMR (Spark, Hive, Flink)**; **not** natively supported as an Athena/Glue table type the way Iceberg is - if a question needs Athena to query the table directly as a first-class `table_type`, that currently points to **Iceberg**, not Hudi.

### Apache Iceberg vs. Apache Hudi

| Criteria | Apache Iceberg | Apache Hudi |
|---|---|---|
| AWS-native fit | **Athena** (`table_type = 'ICEBERG'`), Glue Data Catalog, EMR | EMR only (Spark/Hive/Flink) - no native Athena/Glue table type |
| Default write strategy | Copy-on-Write (MoR also supported) | Merge-on-Read (CoW also supported) |
| Strongest at | Read-heavy analytics, broad multi-engine (Trino/Spark/Flink) compatibility | Write-heavy streaming upserts/CDC, fastest incremental ingestion |
| Origin | Netflix | Uber |

> **Exam tip:** "need Athena to query an ACID/updatable table directly" -> **Iceberg** - that's the format Athena actually integrates with. "heavy streaming CDC/upsert workload on EMR, write latency matters most" -> **Hudi** is the historically stronger fit, though Iceberg has closed much of that gap. Don't expect Hudi to show up as something Athena or Glue can create/query as a table type - on the exam, treat it as an EMR-side format.

## Related

- [Amazon Athena](Amazon-Athena.md)
- [AWS Glue Data Catalog](../../Domain-2-Data-Store-Management/AWS-Glue-Data-Catalog.md)
- [AWS Lake Formation (Security & Governance)](../../Domain-4-Data-Security-and-Governance/AWS-Lake-Formation-Security.md)
- [Apache Spark](../../Domain-1-Data-Ingestion-and-Transformation/Apache-Spark.md)
