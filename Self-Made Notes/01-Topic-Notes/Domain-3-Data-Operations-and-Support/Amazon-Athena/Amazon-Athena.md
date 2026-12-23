# Amazon Athena

## Overview

- **Interactive, serverless SQL query service for S3.** No need to load data anywhere - it's queried **in place**.
- **Presto** (now Trino-lineage) under the hood.
- Supports **unstructured, semi-structured, or structured** data, in many formats:
  - **CSV, TSV** - human-readable
  - **JSON** - human-readable
  - **ORC** - columnar, splittable
  - **Parquet** - columnar, splittable
  - **Avro** - splittable
  - Compression: **Snappy, Zlib, LZO, Gzip**
- Deeper dives live in their own notes:
  - [Amazon Athena - ACID Transactions and Iceberg](Amazon-Athena-ACID-and-Iceberg.md)
  - [Amazon Athena - Federated Queries](Amazon-Athena-Federated-Queries.md)

## Athena + Glue

```
Amazon S3 --> AWS Glue (catalog) --> Amazon Athena --> Amazon QuickSight
```

- Athena queries data **cataloged by AWS Glue** - the crawler builds the schema, Athena runs SQL against it, QuickSight (or any BI tool) visualizes the results.

## Example Use Cases

- Ad-hoc queries of web logs.
- Querying **staging data before loading it into Redshift**.
- Analyzing **CloudTrail / CloudFront / VPC Flow Logs / ELB** logs sitting in S3.
- Integration with **Jupyter, Zeppelin, RStudio** notebooks.
- Integration with **QuickSight**, or any tool via **ODBC/JDBC**.

## Athena Workgroups

- Organize **users / teams / apps / workloads** into separate workgroups.
- Control **query access** and **track cost** per workgroup.
- Integrates with **IAM, CloudWatch, SNS**.
- Each workgroup can have its own:
  - Query history
  - **Data limits** - cap how much data queries in that workgroup may scan
  - IAM policies
  - Encryption settings

> **Exam tip:** "stop one team's runaway queries from blowing the analytics budget" -> put them in their own **Workgroup** with a **data scan limit**.

### Provisioned Capacity for Workgroups

- A workgroup can run on **dedicated processing capacity** instead of the shared on-demand pool - you provision a fixed number of **DPUs** for predictable performance.
- Removes the "noisy neighbor" effect of sharing capacity with every other Athena customer in the Region.
- Billed **per-DPU-hour** for the capacity reservation, regardless of whether it's fully utilized - a different cost model from the default per-TB-scanned pricing.

> **Exam tip:** "need predictable, consistent query latency for a workgroup, not best-effort shared capacity" -> **provisioned capacity**. If the question is purely about controlling *cost*, not latency consistency, a data scan limit is the simpler answer.

## Cost Model

- **Pay-as-you-go: $5 per TB scanned.**
- **Successful or cancelled** queries count toward cost; **failed queries do not**.
- **No charge for DDL** (`CREATE`/`ALTER`/`DROP`, etc.).
- **Columnar formats (ORC, Parquet) save 30-90%** on cost, and improve performance, since Athena only scans the columns a query actually needs.
- **Glue and S3 have their own separate charges.**

> **Exam tip:** "reduce Athena cost with no change to query logic" -> convert the underlying data to a **columnar format** (ORC/Parquet). This is the single highest-leverage Athena cost lever tested on the exam.

## Security

- **Access control**: IAM, ACLs, S3 bucket policies; managed policies like `AmazonAthenaFullAccess` / `AWSQuicksightAthenaAccess`.
- **Encrypting query results at rest** (in the S3 staging/results directory):
  - **SSE-S3** - server-side encryption, S3-managed key
  - **SSE-KMS** - server-side encryption, KMS key
  - **CSE-KMS** - client-side encryption, KMS key
- **Cross-account access** is possible via the S3 bucket policy.
- **TLS** encrypts data in transit between Athena and S3, **and** over JDBC connections to Athena itself.

### Fine-Grained Access to the Glue Data Catalog

- **IAM-based**, at the **database and table** level - broader-grained than Lake Formation's data filters, and **cannot restrict to specific table versions**.
- At minimum, a policy must grant access to the relevant database **and** the Glue Data Catalog itself, per Region:

```json
{
  "Sid": "DatabasePermissions",
  "Effect": "Allow",
  "Action": ["glue:GetDatabase", "glue:GetDatabases", "glue:CreateDatabase"],
  "Resource": [
    "arn:aws:glue:us-east-1:123456789012:catalog",
    "arn:aws:glue:us-east-1:123456789012:database/default"
  ]
}
```

- Common operations to lock down via IAM action mapping: `ALTER`/`CREATE DATABASE`, `CREATE TABLE`, `DROP DATABASE`/`DROP TABLE`, `MSCK REPAIR TABLE`, `SHOW DATABASES`/`SHOW TABLES`.

> Need **row/column/cell-level** security instead of table-level? See [AWS Lake Formation (Security & Governance)](../../Domain-4-Data-Security-and-Governance/AWS-Lake-Formation-Security.md) - plain IAM on the catalog can't do that.

## Athena vs. CloudWatch Logs Insights - Where Do I Query My Logs?

Both are SQL-ish query engines over log data, but they target logs that live in different places.

| Criteria | Amazon Athena | CloudWatch Logs Insights |
|---|---|---|
| Log location | Logs already **exported/landed in S3** (CloudTrail, CloudFront, VPC Flow Logs, ELB logs) | Logs **already in CloudWatch Logs** |
| Query language | **SQL** (Presto/Trino) | Purpose-built **Logs Insights query language** |
| Setup | Needs the data cataloged (e.g. via Glue) first | No separate cataloging step - queries the log group directly |
| Cross-account | Via Lake Formation/cross-account S3 access | Natively supports querying **multiple Log Groups across accounts** |

> **Exam tip:** "logs are sitting in S3 (already exported, or a service writes there natively like CloudTrail/CloudFront/ELB)" -> **Athena**. "logs are live in CloudWatch Logs, want a quick search/aggregate without exporting anywhere" -> **CloudWatch Logs Insights**. Both are **query engines, not real-time engines** - neither continuously pushes new matches to you.

See also: [CloudWatch Logs - CloudWatch Logs Insights](../Amazon-CloudWatch/Amazon-CloudWatch-Logs.md#cloudwatch-logs-insights).

## Anti-Patterns

- **Highly formatted reports/visualization** - that's what **QuickSight** is for, not Athena.
- **ETL** - use **Glue** instead; Athena is a query engine, not a transformation pipeline.
- **Pulling a few columns/rows out of a single known object**, with no catalog or multi-object query needed - that's **S3 Select**'s job (see [Amazon S3](../../Domain-2-Data-Store-Management/Amazon-S3/Amazon-S3.md#s3-performance)), not worth standing up an Athena table for.

## Optimizing Performance

- Use **columnar data** (ORC, Parquet).
- **A small number of large files beats a large number of small files** - lots of tiny files means lots of overhead per-file.
- **Use partitions**, matched to your actual query patterns (see [AWS Glue Data Catalog](../../Domain-2-Data-Store-Management/AWS-Glue-Data-Catalog.md) for partition design).
- If partitions were added **after the fact** (not via a fresh crawl), run **`MSCK REPAIR TABLE`** to pick them up.

### Partition Projection vs. Glue Partition Indexes - Two Different Fixes for "Too Many Partitions"

Both speed up partition pruning on a heavily-partitioned table, but they work in opposite ways and don't mix.

| Criteria | Partition Projection | Glue Partition Index |
|---|---|---|
| Where partitions live | **Never registered in the Glue Data Catalog** - Athena computes S3 paths on the fly from rules (ranges, enums, dates) stored as table properties | Partitions **are** registered in the Catalog; the index just speeds up looking them up |
| Need `MSCK REPAIR TABLE` / crawler reruns? | **No** - nothing to discover, paths are calculated | Yes - partitions still have to exist in the Catalog first |
| Best fit | Partitions follow a **predictable pattern** (e.g. `dt=2024-01-01`, hourly/daily, sequential IDs) | Partitions are **arbitrary** - no predictable pattern, but the table still has many of them and filters need `=`, `>`, `>=`, `<` with `AND` |
| Failure mode if misused | If most of the "projected" partition space is actually **empty**, performance gets **worse** - Athena still probes paths that hold no data | None special - just doesn't help if filters don't use the indexed columns |
| Silent-failure gotcha | If the projection config's rules (range/enum/date pattern, format string) don't actually match the real S3 key layout, the query runs successfully but **silently returns zero rows** - there's no error, because as far as Athena's concerned it computed valid paths and found nothing there | N/A - a Catalog-registered partition that doesn't match a filter just isn't scanned, it doesn't masquerade as "query ran fine, zero results" |
| Mechanism | Table property rules (`projection.enabled`, `projection.<col>.type`, etc.) - Glue Data Catalog metadata for that partition column is **ignored** entirely | `CreatePartitionIndex` API / console action on an existing cataloged table |

> **Exam tip:** "partitions follow a predictable date/range/enum pattern and crawling is slow or unnecessary" -> **Partition Projection**. "partitions are legacy/arbitrary, still cataloged normally, but queries over thousands of partitions are slow" -> **Glue Partition Index**. Don't pick Partition Projection for a sparse, irregular partition space - that's the scenario where it backfires. "a Partition Projection query runs with no error but returns zero rows" -> check the projection rule's pattern/format against the actual S3 key layout - a mismatch fails silently, not loudly.

## CREATE TABLE AS SELECT (CTAS)

- Creates a **new table from query results** - not Athena-specific, but commonly used there.
- Can create a table that's a **subset** of another.
- Can also **convert the underlying storage format** - a practical trick for converting S3 data (e.g. CSV -> Parquet) entirely through SQL.

```sql
CREATE TABLE new_table
WITH (format = 'Parquet', write_compression = 'SNAPPY')
AS SELECT * FROM old_table;

CREATE TABLE my_orc_ctas_table
WITH (external_location = 's3://my_athena_results/my_orc_ctas_table/', format = 'ORC')
AS SELECT * FROM old_table;
```

> **Exam tip:** "convert existing S3 data from CSV/JSON into Parquet/ORC to cut Athena cost, without standing up a separate ETL job" -> **CTAS**.

### CTAS Gotchas (confirmed via docs.aws.amazon.com/athena/latest/ug/considerations-ctas.html)

- **100-partition limit per CTAS statement** - a single CTAS can create **at most 100 partitions** in the destination table. Need more than that from one query -> split the work into multiple CTAS statements (e.g. by a date range), or use `INSERT INTO` to add partitions incrementally after the initial CTAS.
- **The destination `external_location` must be an empty S3 prefix** - CTAS refuses to write into a prefix that already has objects in it, to avoid silently mixing old and new data.
- **`ORDER BY` in the `SELECT` is ignored** for the final output - CTAS does not guarantee any row order in the resulting table/files; don't rely on a CTAS's `ORDER BY` to produce a sorted destination table.

> **Exam tip:** a CTAS that errors out on "too many partitions," or a CTAS pointed at a non-empty `external_location`, or a question implying CTAS output is pre-sorted -> these are the three standard CTAS traps: the **100-partition cap**, the **empty-prefix requirement**, and **`ORDER BY` not being honored** in the output.

### CTAS ... WITH NO DATA

- Append `WITH NO DATA` to create a table with the **same schema** as the source, but **zero rows copied**.
- Handy for standing up an empty target table (e.g. for a future `INSERT INTO`) without paying to scan/copy the source data.

```sql
CREATE TABLE new_table
AS SELECT * FROM old_table
WITH NO DATA;
```

> **Exam tip:** "need a new table with an existing table's exact schema, but don't want to copy any rows (or pay to scan them)" -> **CTAS ... WITH NO DATA**.

## Query Result Reuse

- Athena can **reuse the results of a previous identical query** instead of re-running it - saves both cost and latency.
- Controlled per query (or per workgroup) with a **maximum result age** (default **60 minutes**, up to 7 days) - Athena only reuses a cached result if it's not older than that.
- Requires **Athena engine version 3**.
- Different from the S3 query-results cache you already get for free: this specifically **skips re-execution and re-scanning** entirely when a fresh-enough result already exists.

> **Exam tip:** "the same dashboard/report query runs repeatedly within a short window, don't want to pay to re-scan each time" -> **Query Result Reuse** with a suitable max-age setting, not a Materialized View (that's a Redshift-specific concept) and not caching built manually in the application layer.

## Join Order - a Common Trap

- Athena's Presto/Trino engine builds a **hash table from the right-hand table** in a join (the **build side**), then streams the left-hand table (the **probe side**) against it.
- **Put the larger table on the left, the smaller table on the right** - a small build-side table can be efficiently broadcast to every worker, while a large build-side table blows up memory and shuffles.
- This is the **opposite** of what many SQL authors assume by habit (writing the "main"/larger table first feels natural, but that's exactly correct here - it's getting it backwards, smaller-on-the-left, that's the trap).
- Athena's cost-based optimizer can reorder joins automatically **if table statistics are available** - but don't rely on this; explicitly order joins larger-left/smaller-right when you control the SQL.

> **Exam tip:** "a join between a huge fact table and a small lookup/dimension table is slow or running out of memory" -> check whether the **small table is on the build (right) side** - if not, that's very likely the fix the question is testing for.

## Exam Tips / Gotchas

- Athena = **query engine over S3**, powered by **Presto**. It never loads or stores your source data itself.
- Biggest cost lever: **columnar formats** (ORC/Parquet) - 30-90% savings plus faster queries.
- "Visualize/report" -> **QuickSight**. "Transform/ETL" -> **Glue**. Athena does neither on its own.
- Table-level IAM security tops out where **Lake Formation**'s row/column/cell filters begin.
- Predictable partition pattern -> **Partition Projection** (skips the Glue Catalog entirely). Arbitrary/legacy partitions, still cataloged -> **Glue Partition Index**.
- **Join order matters**: larger table on the left (probe side), smaller table on the right (build side) - backwards from what feels natural to write.
- Repeated identical queries within a short window -> **Query Result Reuse** (max age setting, up to 7 days) instead of re-scanning.

## Related

- [AWS Glue](../../Domain-1-Data-Ingestion-and-Transformation/AWS-Glue/AWS-Glue.md)
- [AWS Glue Data Catalog](../../Domain-2-Data-Store-Management/AWS-Glue-Data-Catalog.md)
- [AWS Lake Formation](../../Domain-2-Data-Store-Management/AWS-Lake-Formation.md)
- [Apache Spark](../../Domain-1-Data-Ingestion-and-Transformation/Apache-Spark.md)
- [Amazon Redshift](../../Domain-2-Data-Store-Management/Amazon-Redshift/Amazon-Redshift.md)
- [CloudWatch Logs](../Amazon-CloudWatch/Amazon-CloudWatch-Logs.md)
- [AWS CloudTrail](../AWS-CloudTrail.md)
- [Amazon SageMaker Fundamentals](../../../05-Machine-Learning-and-GenAI/01-Amazon-SageMaker-Fundamentals.md) - SageMaker Feature Store's Offline Store is S3-backed and auto-cataloged in Glue, so it's directly queryable from Athena
- [SQL Joins and Query Patterns](../../../00-Core-Concepts/SQL-Joins-and-Query-Patterns.md) - join order, anti-joins, and window-function patterns that apply directly to Athena's Presto/Trino SQL dialect
