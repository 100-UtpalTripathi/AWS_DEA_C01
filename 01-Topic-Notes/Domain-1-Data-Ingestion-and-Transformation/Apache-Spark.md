# Apache Spark

## Overview

- A **distributed processing framework for big data** - the engine underneath [Amazon EMR](Amazon-EMR/Amazon-EMR.md) and [AWS Glue ETL](AWS-Glue/AWS-Glue-ETL.md).
- **In-memory caching** and **optimized query execution** - the headline reason it superseded plain MapReduce.
- Supports **Java, Scala, Python, and R**.
- Same code/APIs are reused across very different workloads:
  - Batch processing
  - Interactive queries (**Spark SQL**)
  - Real-time analytics (**Spark Streaming**)
  - Machine learning (**MLlib**)
  - Graph processing (**GraphX**)
- **Spark is NOT meant for OLTP** - it's an analytical/batch/streaming engine, not a transactional database.

```
MapReduce   Spark
  \           /
     YARN
      |
     HDFS
```
*Spark sits alongside (and largely replaced) MapReduce as a processing layer over YARN/HDFS on EMR.*

## How Spark Works

```
Driver Program (SparkContext) --> Cluster Manager (Spark / YARN) --> Executor (cache, tasks)
                                                                  --> Executor (cache, tasks)
                                                                  --> Executor (cache, tasks)
```

- Spark applications run as **independent processes on a cluster**.
- The **SparkContext** (the driver program) **coordinates** everything.
- SparkContext talks to a **Cluster Manager** (Spark's own, or YARN).
- **Executors** run computations and **store data** (cached, for reuse across stages).
- SparkContext **sends application code and tasks** to the executors to run.

## Spark Components

| Component | Purpose |
|---|---|
| **Spark Core** | Memory management, fault recovery, scheduling, job distribution/monitoring, storage interaction. The foundation everything else sits on. |
| **Spark SQL** | Structured queries - up to **100x faster than MapReduce**; reads JDBC, ODBC, JSON, HDFS, ORC, Parquet, HiveQL |
| **Spark Streaming** | Real-time streaming analytics, **structured streaming**; sources include Twitter, Kafka, Flume, HDFS, ZeroMQ |
| **MLlib** | Classification, regression, clustering, collaborative filtering, pattern mining; reads from HDFS, HBase, etc. |
| **GraphX** | Graph processing - ETL, analysis, iterative graph computation. **No longer widely used.** |

> **Exam tip:** GraphX shows up in older material but is called out as no longer widely used - don't expect it to be the "right" answer for a current graph-processing scenario (Neptune is the modern purpose-built answer there).

## Spark Structured Streaming

Models a streaming source as a **constantly growing, unbounded table** - new data in the stream = new rows appended to the input table.

```scala
val inputDF = spark.readStream.json("s3://logs")
inputDF.groupBy($"action", window($"time", "1 hour")).count()
  .writeStream.format("jdbc").start("jdbc:mysql://...")
```

### Spark Streaming + Kinesis

```
Kinesis Producer(s) --> Amazon Kinesis Data Streams <-- Spark Dataset (implemented via KCL)
```

- A Spark Dataset can be implemented on top of the **Kinesis Client Library (KCL)** to consume directly from Kinesis Data Streams.

## Spark + Redshift

```
Amazon S3 --> Amazon Redshift --> Amazon EMR (Spark) --> Amazon Redshift
```

- The **`spark-redshift`** package exposes Redshift as a **Spark SQL data source**, so Spark can read/write Redshift datasets directly.
- Useful for **ETL pipelines built in Spark** that need to move data into or out of a Redshift warehouse.

## Amazon Athena for Apache Spark

- Run **Jupyter notebooks backed by Spark** directly inside the Athena console - no cluster to provision.
- **Totally serverless** - uses **Firecracker** to spin up Spark resources quickly.
- Selectable as an **alternate analytics engine** in Athena, alongside the standard Athena SQL engine.
- Notebooks can be **encrypted automatically or with KMS**.
- Programmatic access via API/CLI: `create-work-group`, `create-notebook`, `start-session`, `start-calculation-execution`.
- You can adjust **DPUs** for the coordinator and executor sizes; **pricing is based on compute usage (DPU-hours)**.

> **Exam tip:** "want to run interactive Spark code against data in S3/Glue, fully serverless, no EMR cluster to manage" -> **Athena for Apache Spark**, not EMR.

## Where Can I Run Spark? (Five Deployment Options)

The exam loves scenario questions where **the same Spark job** could plausibly run on several of these - the right answer turns on management overhead, cluster control, and whether the job is scheduled/production or ad-hoc/interactive. Memorize this table as a unit, not the individual services in isolation.

| Option | Infrastructure | Billing | You Get | You Give Up |
|---|---|---|---|---|
| **AWS Glue ETL** | None - fully serverless | Per-second, by **DPU** | Auto-generated DynamicFrame code, native **Glue Data Catalog** population, event-driven/scheduled triggers | No cluster control, **no persistent storage** (no HDFS), Spark-only |
| **Amazon EMR (cluster)** | You provision EC2 nodes (master/core/task) | Hourly EMR fee **+ EC2 cost**; Spot/Reserved available | Full control - instance types, bootstrap actions, **HDFS**, the whole Hadoop ecosystem alongside Spark | You manage the cluster - sizing, patching, scaling |
| **EMR Serverless** | None - AWS provisions workers | Pay for compute/memory/storage **actually consumed**, per worker config | Spark/Hive/Presto with zero cluster management, good for spiky workloads | Still some worker-sizing/pre-initialized-capacity tuning; no HDFS |
| **EMR on EKS** | Runs on your **existing EKS cluster** | Shares the EKS cluster's existing EC2/Fargate billing | Spark coexisting with other Kubernetes workloads, shared resource pool | Requires an existing EKS cluster and Kubernetes operational knowledge |
| **Athena for Apache Spark** | None - Firecracker-backed, serverless | Per-second, by **DPU-hour** | **Interactive Jupyter notebooks**, fastest path to ad-hoc exploratory Spark, no setup at all | Built for interactive/exploratory use, not scheduled production ETL pipelines |

> **Exam tip - the decision tree:**
> - *"Scheduled/event-driven ETL job, output should populate the Glue Data Catalog, no cluster to manage"* -> **Glue ETL**.
> - *"Need HDFS, custom bootstrap actions, specific instance types, or non-Spark engines (Hive/Presto/Pig) alongside Spark"* -> **EMR (cluster)**.
> - *"Spiky/unpredictable Spark or Hive workload, want zero cluster sizing but still need production-style jobs"* -> **EMR Serverless**.
> - *"Already running other apps on an EKS cluster, want Spark jobs to share that same infrastructure"* -> **EMR on EKS**.
> - *"Just need an interactive notebook to explore data in S3/Glue right now, nothing to provision"* -> **Athena for Apache Spark**.

## Engines at a Glance: Spark vs. Presto (Athena) vs. Hive (EMR)

A classic point of confusion - three different "SQL/processing engines" show up across the exam, each the default under a different service:

| Engine | Lives under | What it's for |
|---|---|---|
| **Spark** | EMR, Glue ETL, Athena for Apache Spark | General-purpose distributed processing - batch, streaming, ML, graph, plus SQL |
| **Presto/Trino** | Amazon Athena | Interactive SQL queries over S3, no cluster to manage |
| **Hive** | EMR (Hadoop ecosystem) | SQL-like queries over HDFS/S3 on a Hadoop cluster; can use the Glue Data Catalog as its metastore |

> **Exam tip:** "Glue ETL is based on X" -> **Spark**. "Athena's query engine is X" -> **Presto**. "Need Hive/Pig specifically, not Spark" -> **EMR**, not Glue (Glue is Spark-only).

## Related

- [Amazon EMR](Amazon-EMR/Amazon-EMR.md)
- [AWS Glue ETL](AWS-Glue/AWS-Glue-ETL.md)
- [Amazon Athena](../Domain-3-Data-Operations-and-Support/Amazon-Athena/Amazon-Athena.md)
- [Amazon Kinesis Data Streams](Amazon-Kinesis-Data-Streams/Amazon-Kinesis-Data-Streams.md)
- [Amazon Redshift](../Domain-2-Data-Store-Management/Amazon-Redshift/Amazon-Redshift.md)
