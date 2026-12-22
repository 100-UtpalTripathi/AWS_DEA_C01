# Amazon Redshift - Advanced Features

> Part of the [Amazon Redshift](Amazon-Redshift.md) notes. Multi-AZ details cross-checked against current AWS documentation.

## RA3 Nodes (Managed Storage)

- Enable **independent scaling of compute and storage** - you no longer have to add compute nodes just to get more storage, or vice versa.
- SSD-based for fast local caching, with the bulk of data durably stored separately (backed by S3 under the hood).
- The modern default node type for new clusters.

## Multi-AZ Deployments

- Supported on **RA3** clusters (and newer node generations as AWS adds them).
- Compute resources are deployed across **2 Availability Zones**, accessed through a **single endpoint**.
- If an entire AZ fails, the compute resources in the surviving AZ keep serving the workload.
- **Compute cost is the same** whether Single-AZ or Multi-AZ (same hourly rate) - storage cost is also unchanged, since storage is already shared across AZs within a Region.
- Redshift already targets **RPO = 0** (no data loss) even in Single-AZ mode; Multi-AZ specifically improves **RTO** (how fast you recover), raising the effective SLA from **99.9% (Single-AZ) to 99.99% (Multi-AZ)**.

> **Exam tip:** Multi-AZ Redshift doesn't cost more for compute/storage - the value is a faster RTO and a higher SLA, not a cost tradeoff. Don't assume it's the "expensive" option.

## Redshift Data Lake Export

- `UNLOAD` a Redshift query's results to **S3 in Apache Parquet format**.
- Parquet unloads **~2x faster** and uses **up to 6x less storage** than unloading to a row-based format.
- Compatible with **Redshift Spectrum, Athena, EMR, and SageMaker** reading the exported data back.
- Output is **automatically partitioned**.

```sql
UNLOAD ($$SELECT * FROM sales$$)
TO 's3://my-bucket/exports/sales/'
IAM_ROLE 'arn:aws:iam::123456789012:role/RedshiftUnloadRole'
FORMAT AS PARQUET
PARTITION BY (sale_date);
```

## Spatial Data Types

- `GEOMETRY` and `GEOGRAPHY` types for storing and querying location/shape data directly in SQL.

## SUPER Data Type - Semi-Structured Data

- A column type that stores **schemaless, nested JSON-like data** (objects, arrays, scalars) directly in a Redshift table, instead of forcing it into a fixed relational schema up front.
- Query it with **PartiQL** - SQL extended with dot/bracket notation for navigating nested structures (`data.address.city`, `data.items[0]`).
- Populate it by `COPY`-ing JSON directly into a `SUPER` column, or by casting/converting existing data with functions like `JSON_PARSE`.

```sql
CREATE TABLE events (
  event_id BIGINT,
  payload  SUPER
);

SELECT event_id, payload.user.email, payload.items[0].sku
FROM events
WHERE payload.user.country = 'US';
```

> **Exam tip:** "ingest semi-structured/nested JSON directly into Redshift without flattening it into separate tables first" -> **`SUPER`** column + **PartiQL**. This is Redshift's native answer to "what if my data doesn't fit a flat relational schema" - no separate NoSQL store needed just for that.

## Cross-Region Data Sharing

- Share **live** data across Redshift clusters **without copying it**.
- Requires the **RA3** node type.
- Works securely **across Regions and across accounts**.

## Redshift Data Sharing (General)

Securely share live, read-only data across Redshift clusters - without ETL, without copying.

**Why use it:**

- Workload isolation (keep a noisy workload off your main cluster).
- Cross-team/cross-group collaboration on the same data.
- Sharing data between dev/test/prod without duplicating it.
- Licensing data access via AWS Data Exchange.

**What can be shared:** databases, schemas, tables, views, and/or UDFs - with **fine-grained access control** over exactly what's exposed.

**Architecture:**

- **Producer/consumer** model - the producer controls security and what's shared.
- Isolation ensures producer performance is **not affected** by consumer query load.
- Shared data is **live and transactionally consistent** - consumers always see current data, not a stale copy.
- Both producer and consumer clusters **must be encrypted** and **must use RA3** nodes.
- **Cross-Region** data sharing incurs data transfer charges.

**Types of data shares:**

- **Standard** - direct cluster-to-cluster sharing.
- **AWS Data Exchange** - monetize/license your data to external consumers.
- **AWS Lake Formation-managed** - governed sharing through Lake Formation's permission model.

> **Exam tip:** "Let another team query our live data without copying it or impacting our cluster's performance" -> **Redshift Data Sharing** (requires RA3 + encryption on both sides).

## Materialized Views

- Store the **precomputed results** of a SQL query - unlike a normal view, which just re-runs the underlying query every time.
- Speed up complex, recurring queries in a warehouse, especially over large tables.
- Query a materialized view exactly like any other table/view.
- Especially useful for predictable, recurring queries - e.g. populating an **Amazon QuickSight** dashboard.
- Can be built **on top of other materialized views** - handy for reusing expensive joins across multiple downstream views.

```sql
CREATE MATERIALIZED VIEW tickets_mv AS
SELECT catgroup, SUM(qtysold) AS sold
FROM category c, event e, sales s
WHERE c.catid = e.catid
  AND e.eventid = s.eventid
GROUP BY catgroup;

-- Manually refresh when the underlying data changes:
REFRESH MATERIALIZED VIEW tickets_mv;

-- Or set it up to refresh automatically at creation time:
CREATE MATERIALIZED VIEW tickets_mv_auto
AUTO REFRESH YES
AS
SELECT catgroup, SUM(qtysold) AS sold
FROM category c, event e, sales s
WHERE c.catid = e.catid AND e.eventid = s.eventid
GROUP BY catgroup;
```

> **Exam tip:** "A dashboard runs the same expensive aggregation query repeatedly" -> **Materialized View**, ideally with `AUTO REFRESH`.

## Redshift Lambda UDF

Call out to an **AWS Lambda function**, in any language, from inside a SQL query.

- Do essentially anything from SQL: call other AWS services, reach external systems, integrate with a location service, etc.
- Register the function with `CREATE EXTERNAL FUNCTION`.
- Requires `GRANT USAGE ON LANGUAGE EXFUNC` for permissions.

```sql
CREATE EXTERNAL FUNCTION exfunc_sum(INT, INT)
RETURNS INT VOLATILE
LAMBDA 'lambda_sum'
IAM_ROLE 'arn:aws:iam::123456789012:role/Redshift-Exfunc-Test';

SELECT a, b FROM t1 WHERE lambda_multiply(a, b) = 64;
```

**Permissions/mechanics:**

- Use the AWS-managed `AWSLambdaRole` policy (or a custom one allowing `lambda:InvokeFunction`) on the IAM role Redshift uses.
- That same IAM role is referenced in the `CREATE EXTERNAL FUNCTION` statement.
- Can invoke functions in **other accounts** in the same Region via IAM role chaining.
- Redshift and Lambda exchange **JSON** - Redshift sends a batch of argument rows, Lambda returns a matching batch of results.

> **Exam tip:** "Need custom logic (e.g. call a third-party API, run a custom ML model) from inside a SQL query" -> **Redshift Lambda UDF**.

## Amazon Redshift ML

- Lets you **create, train, and deploy ML models using SQL**, without needing to be an ML expert or leave the SQL workflow.
- Under the hood, it uses **Amazon SageMaker** to build and train the model; the trained model becomes callable as a SQL function inside Redshift.
- Fits the broader pattern of "bring ML to the data" rather than exporting data out to a separate ML pipeline.

## Exam Tips / Gotchas

- Multi-AZ requires **RA3**, doesn't cost extra for compute/storage, and primarily buys you a better **RTO** and SLA.
- Data Lake Export to Parquet is faster and smaller than other formats, and plugs directly into Spectrum/Athena/EMR/SageMaker.
- Cross-Region/Cross-Account Data Sharing and Cross-Region Data Sharing both **require RA3 + encryption**.
- Materialized views are the go-to fix for "the same expensive query runs over and over."
- `SUPER` + PartiQL lets Redshift hold **nested/semi-structured JSON** natively - no need to flatten it into separate tables, or stand up a separate document store just for that one column.
- Lambda UDFs are how Redshift SQL reaches *outside* the data warehouse for custom logic.

## Related

- [Amazon Redshift](Amazon-Redshift.md)
- [Data Loading & Integration](Amazon-Redshift-Data-Loading-and-Integration.md)
- [Amazon Athena](../../Domain-3-Data-Operations-and-Support/Amazon-Athena/Amazon-Athena.md)
