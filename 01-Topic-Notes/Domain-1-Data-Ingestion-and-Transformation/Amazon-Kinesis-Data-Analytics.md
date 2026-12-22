# Amazon Kinesis Data Analytics / Managed Service for Apache Flink

## Overview

Querying and processing **streams of data**, with two flavors:

- **Kinesis Data Analytics for SQL Applications** - write **SQL** against a stream, no code.
- **Managed Service for Apache Flink (MSAF)** - formerly "Kinesis Data Analytics for Apache Flink/Java" - write a full **Flink application**.

```
Amazon Kinesis Data Streams --+
                               +--> Kinesis Data Analytics --> Analytics Tools
Amazon Kinesis Data Firehose --+
```

## Kinesis Data Analytics for SQL Applications

```sql
SELECT STREAM (ItemID, count(*)
FROM SourceStream
GROUP BY ItemID;
```

- Reads from **input stream(s)** (Kinesis Data Streams or Firehose), runs continuous SQL, writes to **output stream(s)**, with a separate **error stream** for rows that fail processing.
- **Reference tables**: an inexpensive way to **"join" data for quick lookups** (e.g. ZIP code -> city). The mapping lives cheaply in **S3**; a plain `JOIN` in your SQL pulls it in.
- **AWS Lambda as a destination**: opens up flexible post-processing - aggregating rows, format translation, transforming/enriching data, encryption - and by extension, any destination Lambda can reach (S3, DynamoDB, Aurora, Redshift, SNS, SQS, CloudWatch).

> **Exam tip:** "cheaply enrich a stream with slowly-changing reference data (e.g. ZIP -> city)" -> a **reference table in S3**, joined via SQL - don't reach for a full database lookup here.

### RANDOM_CUT_FOREST

- A built-in **SQL function for anomaly detection** on numeric columns in a stream.
- Identifies **outliers** so you can act on them (alert, filter, route differently).
- Example: detecting anomalous subway ridership during the NYC marathon.

## Managed Service for Apache Flink (MSAF)

- Kinesis Data Analytics has **always run on Flink** under the hood - MSAF is the branding for using Flink **directly**, instead of via the SQL layer.
- Supports **Python and Scala** in addition to Java.
- Build your own Flink application from scratch and load it via **S3**, instead of writing SQL.
- Besides the **DataStream API**, there's a **Table API** for SQL-style access within a Flink app.
- **Serverless.**

```
Flink Sources (Kinesis Data Streams, Amazon MSK) --> MSAF (Flink Application, DataStream API) --> Flink Sinks (S3, Kinesis Data Streams, Kinesis Data Firehose)
```

### Apache Flink Capabilities

- **Connectors**:
  - `flink-connector-kinesis` lets Java code consume a Kinesis stream directly.
  - Built-in **Table API connectors**: Kafka, DynamoDB, Firehose, Kinesis, MongoDB, OpenSearch, JDBC, and more.
  - **Custom sink connectors** let Flink talk to anything you have an SDK for (e.g. a custom Timestream sink).
- **Operators** transform one or more DataStreams into a new DataStream - conceptually similar to **Spark transformations**: `Map`, `FlatMap`, `Filter`, `Reduce`, `Windows`, `Join`, plus physical partitioning and task chaining.

### SQL Applications vs. MSAF

| Criteria | Kinesis Data Analytics (SQL) | Managed Service for Apache Flink |
|---|---|---|
| You write | SQL | A full Flink application (Java/Python/Scala) |
| Flexibility | Limited to SQL expressiveness + reference-table joins | Full programmatic control - custom connectors, complex operators |
| Learning curve | Low - SQL is familiar | Higher - requires Flink application development |
| Best for | Simple streaming aggregations, anomaly detection, quick wins | Complex stream processing, custom sources/sinks, advanced windowing logic |

> **Exam tip:** "need a quick SQL-based aggregation or anomaly detection on a stream" -> **Kinesis Data Analytics SQL**. "need custom processing logic beyond what SQL can express, or a specific connector" -> **Managed Service for Apache Flink**.

## Common Use Cases

Streaming ETL, continuous metric generation, responsive analytics.

## Pricing

- Pay only for resources consumed - **not cheap**.
- Billed by **Kinesis Processing Units (KPUs)** consumed per hour.
- **1 KPU = 1 vCPU + 4 GB** memory.
- **Serverless**; scales automatically.
- Uses **IAM permissions** to access streaming sources/destinations.
- Supports **schema discovery** against the source stream.

## Security

- **IAM role** attached to the application, authorizing it to **read from** its source (Kinesis Data Streams, reference tables in S3) and **write to** its output destination (e.g. Kinesis Data Firehose, another stream).
- No separate encryption configuration beyond what the underlying source/destination streams and S3 reference tables already provide - the application itself processes data in flight, without its own persistent storage to secure.

## Related

- [Amazon Kinesis Data Streams](Amazon-Kinesis-Data-Streams/Amazon-Kinesis-Data-Streams.md)
- [Amazon Kinesis Data Firehose](Amazon-Kinesis-Data-Firehose.md)
- [Amazon MSK](Amazon-MSK.md)
- [Apache Spark](Apache-Spark.md)
- [AWS Lambda](Compute/AWS-Lambda.md)
