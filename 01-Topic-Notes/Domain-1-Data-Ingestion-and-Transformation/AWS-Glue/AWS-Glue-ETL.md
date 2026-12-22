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
- **DynamicRecords are self-describing** - each one carries its own schema, so a DynamicFrame tolerates inconsistent/evolving schemas better than a rigid DataFrame.
- Available via **Scala and Python** APIs.
- You can **convert between a Spark DataFrame and a Glue DynamicFrame** freely, to mix plain Spark transformations with Glue-specific ones.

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
  - Work with **S3 sources** in a variety of formats.
  - Work with **relational databases via JDBC**, but only if the **primary key is in sequential order**, and only handle **new rows** - not updated rows.
- **CloudWatch Events**: fire a Lambda function or SNS notification on ETL success/failure; can also invoke an EC2 run, send an event to Kinesis, or activate a Step Function.

> **Exam tip:** job bookmarks over JDBC only catch **new** rows, never **updated** ones - if a question needs to detect row updates via CDC, bookmarks alone aren't enough (look to DMS/CDC instead).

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
