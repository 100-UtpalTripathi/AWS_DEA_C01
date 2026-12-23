# AWS Glue ETL

> Part of the [AWS Glue](AWS-Glue.md) services.

## Overview

- **Transforms, cleans, and enriches** data before analysis.
- **Automatic code generation** in **Scala or Python** - generated code can be edited, or you can bring your own **Spark/PySpark scripts** entirely.
- Target can be **S3**, **JDBC** (RDS, Redshift), or directly into the **Glue Data Catalog**.
- **Fully managed, serverless Spark platform** - pay only for resources consumed.
- Encryption: **server-side at rest**, **SSL in transit**.
- Can be **event-driven**, not just scheduled.

## The DynamicFrame

- A **DynamicFrame** is a collection of **DynamicRecords** - very much like a Spark **DataFrame**, but with extra ETL-oriented capabilities.
- **DynamicRecords are self-describing** - each one carries its own schema, computed on the fly, so a DynamicFrame tolerates inconsistent/evolving schemas better than a rigid DataFrame. A plain Spark DataFrame needs a schema upfront - on messy semi-structured data, Spark's own inference often just calls every ambiguous field a string; a DynamicFrame instead tags the column with an explicit **choice (union) type** and lets you resolve it deliberately via `resolveChoice()`.
- Available via **Scala and Python** APIs.
- **Convert freely** between the two: `.toDF()` turns a DynamicFrame into a Spark DataFrame; `DynamicFrame.fromDF()` goes the other way - so you can mix plain Spark transformations with Glue-specific ones in the same script.

```scala
val pushdownEvents = glueContext.getCatalogSource(
  database = "githubarchive_month", tableName = "data")

val projectedEvents = pushdownEvents.applyMapping(Seq(
  ("id", "string", "id", "long"),
  ("type", "string", "type", "string"),
  ("actor.login", "string", "actor", "string"),
  ("repo.name", "string", "repo", "string") ))
```

## ResolveChoice

Deals with **ambiguities** in a DynamicFrame (e.g. two fields that map to the same name, or a field with inconsistent types across records) and returns a new, resolved DynamicFrame.

| Option | Behavior |
|---|---|
| `make_cols` | Creates a **separate column per type** encountered (e.g. `price_double`, `price_string`) |
| `cast` | **Casts all values** to a specified type |
| `make_struct` | Creates a **structure** containing each data type found |
| `project` | **Projects every value to a given type** (e.g. `project:string`), dropping the rest |

```python
df1 = df.resolveChoice(choice = "make_cols")
df2 = df.resolveChoice(specs = [
  ("myList[].price", "make_struct"),
  ("columnA", "cast:double")
])
```

## Bundled and ML Transformations

- **Bundled transformations**: `DropFields`/`DropNullFields` (remove null fields), `Filter` (specify a function to filter records), `Join` (enrich data), `Map` (add/delete fields, external lookups).
- **Machine Learning transformation - FindMatches ML**: identifies **duplicate or matching records**, even when there's no common unique identifier and no fields match exactly.
- **Format conversions**: CSV, JSON, Avro, Parquet, ORC, XML.
- Supports arbitrary **Apache Spark transformations** too (e.g. K-Means), since it's Spark underneath.

## Modifying the Data Catalog from a Script

ETL scripts can update schema/partitions directly, as an alternative to re-running the crawler:

- **Adding new partitions**: re-run the crawler, *or* use `enableUpdateCatalog` + `partitionKeys` in the script.
- **Updating table schema**: re-run the crawler, *or* use `enableUpdateCatalog`/`updateBehavior` from the script.
- **Creating new tables**: `enableUpdateCatalog`/`updateBehavior` combined with `setCatalogInfo`.

**Restrictions:** S3 only; JSON/CSV/Avro/Parquet only (Parquet needs special handling); **nested schemas are not supported**.

## Development Endpoints

- Develop ETL scripts interactively using a **notebook**, then create an ETL job that runs the finished script (on Spark + Glue).
- The endpoint sits inside a **VPC**, controlled by security groups. Connect via:
  - Apache Zeppelin (locally, or a Zeppelin server on EC2 provisioned via the Glue console)
  - A SageMaker notebook
  - A terminal window
  - PyCharm Professional
- Use an **Elastic IP** to reach a private endpoint address from outside the VPC.

## Running Glue Jobs

- **Time-based schedules** (cron-style).
- **Job bookmarks**:
  - Persist state across job runs, so **re-running on a schedule only processes new data** - prevents reprocessing old data.
  - Work with **S3 sources**, tracked by object **last-modified time**, in a variety of formats.
  - Work with **relational databases via JDBC**: the bookmark key defaults to the primary key **if it's sequential with no gaps**; otherwise you must specify your own key column(s) yourself. Only handles **new rows** - not updated rows.
  - **Not supported** for **Python Shell jobs** or for **Lake Formation tables with cell-level filters**.
- **CloudWatch Events**: fire a Lambda function or SNS notification on ETL success/failure; can also invoke an EC2 run, send an event to Kinesis, or activate a Step Function.

### Job Bookmark States: Enable vs. Disable vs. Pause

A job's bookmark behavior is a per-run parameter (`--job-bookmark-option`), separate from resetting the stored state:

| State | CLI value | Behavior |
|---|---|---|
| **Enable** | `job-bookmark-enable` | Updates the stored bookmark after each successful run - later runs process only data added since the last checkpoint |
| **Disable** (default) | `job-bookmark-disable` | Bookmarks are ignored entirely - every run reprocesses the **full** dataset; you're on your own for not double-writing output |
| **Pause** | `job-bookmark-pause` | Processes data **since the last successful run** (or a specific range via sub-options), but does **not** advance the stored checkpoint - useful for re-running the same incremental window (e.g. to test a fix) without losing your place |

- **Resetting a bookmark** is a separate operation entirely: `aws glue reset-job-bookmark --job-name <name>` rewinds the stored state back to the beginning (or to a specific prior run ID, via the `ResetJobBookmark` API). Resetting does **not** delete or clean up data the job already wrote to the target - it only affects what the *next* run considers "new."
- **Gotcha**: changing the **source path** of an S3-backed job while bookmarks stay enabled can cause files to be silently **skipped** - the bookmark's notion of "already processed" is tied to the path/last-modified state it already tracked, not to the new path's contents.

> **Exam tip:** job bookmarks over JDBC only catch **new** rows, never **updated** ones - if a question needs to detect row updates via CDC, bookmarks alone aren't enough (look to DMS/CDC instead). "Re-run the same recent window without moving the checkpoint forward" -> **Pause**, not Disable (which reprocesses everything) and not Enable (which would advance the bookmark again).

## Partitioning Strategy: Cost and Performance

- Partitioning data (commonly by date) in the S3 folder structure lets Glue **skip irrelevant partitions entirely** at read time - less data pulled from S3 means fewer DPU-hours and a faster job.
- Two predicate mechanisms: **`push_down_predicate`** (catalog-level, Spark SQL syntax, evaluated by the job) and **`catalogPartitionPredicate`** (evaluated server-side in the Data Catalog - faster once you're dealing with millions of partitions).
- Read via **`from_catalog`** (not `from_options`) to get partition columns populated on the DynamicFrame; write via the **`partitionKeys`** option on the sink to lay output out partitioned.

> **Exam tip:** too few/wrong partitions means full-table scans on every run; too many tiny partitions creates the **small-file problem** (see [Amazon Athena](../../Domain-3-Data-Operations-and-Support/Amazon-Athena/Amazon-Athena.md) for the same issue from the query side) - partition on the column your queries/jobs actually filter by, usually date, and compact small files periodically.

## Troubleshooting a Glue Spark Job: Runtime Spikes & Memory Pressure

Glue publishes its own **CloudWatch job metrics every 30 seconds** (console shows 1-minute values) - this is observability native to the job run, nothing extra to bolt on besides enabling it. Two settings must be turned on: **Job metrics** and **AWS Glue Observability metrics**.

| Metric | What it tells you |
|---|---|
| `glue.driver.ExecutorAllocationManager.executors.numberAllExecutors` vs. `numberMaxNeededExecutors` | A persistent gap = tasks are backlogged waiting for executors/DPU capacity - a **capacity/parallelism** shortage, fix by adding workers/DPUs |
| `glue.ALL.jvm.heap.usage` (and the per-executor `glue.<executorId>.jvm.heap.usage` variant) | Climbing toward 1.0 flags **executor OOM** risk - AWS calls this out explicitly for identifying OOM; the per-executor-ID version points you straight at which executor's log to pull |
| `glue.driver.aggregate.numKilledTasks` | Rising count flags **data skew** causing OOM-driven task kills |
| `glue.driver.aggregate.elapsedTime` | The metric that actually surfaces "this run took way longer than usual" in the first place |

- **CloudWatch Logs**: continuous logging writes driver + executor logs to the log group **`/aws-glue/jobs/logs-v2`** (streams prefixed by job run ID) - this is where the actual stack trace for the failing stage (a specific join, aggregation, etc.) lands, found via the executor ID the heap metric pointed to.
- **Correct troubleshooting order**: check the native job metrics first to classify the problem as capacity (executor-count gap) vs. memory pressure (climbing heap + killed tasks), then go straight to `/aws-glue/jobs/logs-v2` for that run's exact stack trace using the executor ID identified.
- **Job Run Insights** (Glue 2.0+, opt-in via `--enable-job-insights=true` or a Studio checkbox): analyzes a **failed** run specifically and narrates a root cause + recommended action (failing script line, last Spark action before failure). Only triggers on failure - nothing is generated for a successful run. Treat it as a complementary plain-language failure summary, not a replacement for watching the heap/executor metrics over time (which catches a *gradual* regression, not just one hard failure).
- **DPU shortage vs. memory pressure need different fixes**: an executor-count gap is fixed by adding more workers/DPUs; OOM from data skew often ISN'T fixed by adding more DPUs - it needs addressing the skew itself (salting a key, repartitioning, adjusting broadcast-join thresholds) or moving to a memory-optimized **R** worker type (see [AWS Glue](AWS-Glue.md#dpus-data-processing-units)).

**What this is not:**

- **Exporting logs elsewhere before analysis** - pure added delay; the logs already sit in CloudWatch Logs the moment the job runs.
- **Migrating the workload to EMR to get more visibility** - massive operational overhead as a troubleshooting step, for observability Glue already gives natively on the job you already have.
- **CloudTrail-based anomaly detection** - wrong signal: CloudTrail tracks API calls, not a Spark job's internal task/executor resource behavior.

> **Exam tip:** "sudden runtime increase + failures" on a Glue job -> Glue's own CloudWatch job metrics (executor count vs. needed, JVM heap usage, killed tasks) first, then CloudWatch Logs for the exact stack trace. Exporting logs elsewhere, migrating to EMR, or reaching for CloudTrail are the wrong tool, overkill, and the wrong signal, respectively.

## Glue Flex Jobs

- An execution class (**`FLEX`**) for **non-urgent** ETL workloads - uses **spare compute capacity** instead of dedicated workers.
- May have to **wait for capacity** to become available; may end up with **fewer workers than requested** if capacity is tight.
- Usually **30-35% cheaper** than standard execution; billed only for workers actually running and how long they ran.
- **Appropriate for**: time-insensitive work - testing, one-time loads.
- **Not supported for**: Python shell jobs, streaming jobs, Glue ML jobs.

| | Standard | Flex |
|---|---|---|
| Resources | Dedicated | Spare capacity |
| Start time / performance | Predictable | Variable |
| SLA | Can meet hard SLAs | No hard SLA |
| Cost | Higher | ~30-35% lower |

> **Exam tip:** "non-urgent batch ETL job, cost is the priority, some delay is acceptable" -> **Glue Flex**. "predictable start time, hard SLA" -> **Standard** execution class.

## Related

- [AWS Glue](AWS-Glue.md)
- [AWS Glue Studio and Data Quality](AWS-Glue-Studio-and-Data-Quality.md)
- [Apache Spark](../Apache-Spark.md)
- [AWS Glue Workflows and Triggers](../../Domain-3-Data-Operations-and-Support/AWS-Glue-Workflows-and-Triggers.md)
- [Amazon Athena](../../Domain-3-Data-Operations-and-Support/Amazon-Athena/Amazon-Athena.md) - the small-file problem shows up on the query side too
- [Amazon CloudWatch](../../Domain-3-Data-Operations-and-Support/Amazon-CloudWatch/Amazon-CloudWatch.md)
