# AWS Glue

## Overview

- **Serverless** discovery and definition of table definitions and schema for data sitting in:
  - S3 "data lakes"
  - RDS, Redshift, DynamoDB
  - Most other SQL databases
- Also runs **custom ETL jobs** - trigger-driven, on a schedule, or on demand.
- **Fully managed** - no infrastructure to provision.
- Deeper dives live in their own notes:
  - [AWS Glue ETL](AWS-Glue-ETL.md) - DynamicFrames, ResolveChoice, updating the Data Catalog from scripts, Dev Endpoints, running jobs, Flex Jobs
  - [AWS Glue Studio and Data Quality](AWS-Glue-Studio-and-Data-Quality.md) - the visual ETL builder and DQDL data-quality rules
  - [AWS Glue Data Catalog](../../Domain-2-Data-Store-Management/AWS-Glue-Data-Catalog.md) - the catalog/crawler mechanics in depth
  - [AWS Glue DataBrew](../AWS-Glue-DataBrew.md) - the visual data-prep tool
  - [AWS Glue Workflows and Triggers](../../Domain-3-Data-Operations-and-Support/AWS-Glue-Workflows-and-Triggers.md) - orchestrating multi-job/multi-crawler pipelines

## Glue Crawler / Data Catalog (Quick Reference)

```
Amazon S3 --> AWS Glue (crawler) --+--> Amazon Redshift (Spectrum)
                                    +--> Amazon Athena
                                    +--> Amazon EMR
                                    +--> Amazon QuickSight
```

- A **Glue crawler** scans data in S3 (or a database) and infers its schema.
- Can run **periodically** to pick up new data/schema changes.
- Populates the **Glue Data Catalog**, which stores only the **table definition** (metadata) - the original data always stays where it is (e.g. in S3).
- Once cataloged, unstructured/semi-structured data in S3 can be queried like it's structured, from Redshift Spectrum, Athena, EMR, or QuickSight.
- **Classifier order**: custom classifiers (that you define) run first, in the order you specify - first match wins; built-in classifiers (JSON/CSV/Avro/Parquet/etc.) only run if no custom classifier matches.
- **Partition inference**: a path like `sales/year=2019/month=Jan/day=1` is inferred as one table with partition keys `year`/`month`/`day`. A path that doesn't use `key=value` style still gets partitioned, just with generic column names (`partition_0`, `partition_1`, ...).
- **Schema-change policy** on each crawler run: update the catalog to match the source (the default - can silently reshape columns downstream jobs depend on), add **new columns only** (safer for production), or **ignore** and leave the catalog untouched.
- The **Data Catalog itself is a fully managed, serverless drop-in replacement for the Apache Hive Metastore** - one per account per region, natively wired into Athena/Redshift Spectrum/EMR/Glue. A self-hosted Hive Metastore still shows up for on-prem Hadoop/Hive tooling or multi-cloud setups that expect the real Hive Metastore API instead.

> **Exam tip:** re-crawling a stable, unchanging dataset on a tight recurring schedule just burns DPU-cost and risks unwanted schema drift via the default "always sync to source" policy - prefer incremental crawls, S3-event-triggered crawls, or "add new columns only" once a dataset's shape has settled.

> Full crawler/catalog mechanics, S3 partition design, and the Hive metastore relationship are covered in depth in [AWS Glue Data Catalog](../../Domain-2-Data-Store-Management/AWS-Glue-Data-Catalog.md).

## Glue Job Types: Spark vs. Python Shell vs. Ray

| Job type | Engine | Scale | Job bookmarks | Best for |
|---|---|---|---|---|
| **Spark** (`glueetl`) | Apache Spark | Distributed, DPU-billed | Supported | Standard large-scale ETL - the default choice |
| **Python Shell** (`pythonshell`) | Plain Python | 0.0625 or 1 DPU only, ~14-20GB local disk | **Not supported** | Small scripts, API calls, light transforms - not distributed work |
| **Ray** | Distributed Python (Ray) | Distributed, DPU-billed | Supported | ML/data-processing workloads written in Python without hand-writing Spark |

> **Exam tip:** "lightweight script, just a few thousand rows, an API call" -> **Python Shell** (cheapest, but no job bookmarks and no distributed scale). "Terabytes, nightly, needs incremental processing via bookmarks" -> **Spark**.

## DPUs (Data Processing Units)

- **1 DPU = 4 vCPUs + 16GB RAM**. Billed per DPU-hour, by the second, with a 1-minute minimum per job run.
- **Standard workers**: `G.025X` (0.25 DPU, streaming jobs only) through `G.1X`/`G.2X`/`G.4X`/.../`G.16X`.
- **Memory-optimized "R" workers** (`R.1X`-`R.8X`): double the RAM per DPU vs. the equivalent `G` worker - reach for these when a job's failures point to executor memory pressure rather than raw CPU/parallelism.
- **Flex execution** only supports `G.1X`/`G.2X` worker types (see [AWS Glue ETL](AWS-Glue-ETL.md#glue-flex-jobs)).

> **Exam tip:** more/bigger DPUs = faster job, higher cost per run - right-size to actual data volume instead of over-provisioning by default. A gap between `numberAllExecutors` and `numberMaxNeededExecutors` (see the troubleshooting section in [AWS Glue ETL](AWS-Glue-ETL.md#troubleshooting-a-glue-spark-job-runtime-spikes--memory-pressure)) means the job is short on DPU capacity, not that it needs a bigger worker type.

## Glue Cost Model

- **Crawler and ETL jobs**: billed **by the second**.
- **Glue Data Catalog**: the **first million objects stored and accessed are free**.
- **Development endpoints**: billed **by the minute**.

## AWS Glue vs. Amazon EMR

The single most commonly tested "which ETL platform" question on the exam - both can run Spark ETL over S3, but they sit at opposite ends of the control/convenience spectrum.

| Criteria | AWS Glue | Amazon EMR |
|---|---|---|
| Management | **Fully serverless** - no cluster to provision, patch, or size | You manage a **cluster** (or use EMR Serverless/EMR on EKS - still more setup than Glue) |
| Engine | **Apache Spark only** (plus Python shell jobs) | **Spark, Hive, Presto, HBase, Flink, Pig**, and more - your choice |
| Code | Auto-generated Scala/PySpark via **DynamicFrames**, editable | You write and fully control your own Spark/Hive/etc. jobs |
| Persistent storage | None - stateless jobs over S3/JDBC/the Data Catalog | **HDFS** available on the cluster, plus EMRFS over S3 |
| Instance/hardware control | None - AWS picks the underlying compute (DPUs) | Full control - instance types, Spot/Reserved mix, bootstrap actions, custom AMIs |
| Catalog integration | **Populates** the Glue Data Catalog natively as part of crawling/ETL | Can **read** the Glue Data Catalog as a Hive metastore, but doesn't populate it by default |
| Cost model | Billed **by the second**, per DPU | Billed **by the hour** (EMR fee + EC2 cost); Spot/Reserved can cut cost further at scale |
| Best for | Standard ETL jobs, event-driven/scheduled pipelines, teams that don't want ops overhead | Complex custom big-data processing, non-Spark engines, ML feature engineering, workloads needing fine-grained cluster/instance control |

> **Exam tip:** "fully managed ETL, don't want to think about clusters or instance types, output should land in the Glue Data Catalog" -> **Glue**. "need Hive/Presto/Pig specifically, custom bootstrap actions, or full control over instance types/Spot mix for a big-data workload" -> **EMR**. Need HDFS as actual persistent storage during processing -> **EMR only** - Glue has no cluster-local storage at all.

## Security

- **IAM policies** govern the Glue service itself - who can create/run crawlers, jobs, and workflows.
- Configure Glue to access **JDBC sources only over SSL**.
- **Data Catalog**: encrypted by **KMS**.
- **Connection passwords**: encrypted by **KMS** separately from the catalog's general metadata encryption.
- **Security Configurations** (attached to a job) control how **data Glue writes out** is protected:
  - **S3 encryption mode**: SSE-S3 or SSE-KMS.
  - **CloudWatch encryption mode**: for job logs.
  - **Job bookmark encryption mode**: for the state Glue uses to track already-processed data between runs.

> **Exam tip:** Glue's encryption has **three separate knobs** inside a Security Configuration (S3 output, CloudWatch logs, job bookmarks) - a question that only encrypts one of them (e.g. just the S3 output) while leaving bookmarks/logs unencrypted is describing an **incomplete** security posture, a common exam gotcha.

## Glue Anti-Patterns

- **Multiple ETL engines**: Glue ETL is built on **Apache Spark**. If you need a different engine (Hive, Pig, etc.), **Data Pipeline or EMR** is a better fit than forcing it through Glue.
- **Streaming is no longer an anti-pattern**: as of April 2020, Glue ETL supports **serverless streaming ETL** - consumes from **Kinesis or Kafka**, cleans/transforms data in-flight, and writes results to S3 or another data store, running on **Apache Spark Structured Streaming**.

> **Exam tip:** a question that frames streaming ETL on Glue as impossible is testing outdated information - Glue ETL has supported streaming since April 2020.

## Exam Tips / Gotchas

- Glue populates a **catalog of metadata**, not a copy of your data - the data never leaves S3 (or its source).
- Glue ETL = **Spark** under the hood. Need Hive/Pig/a different engine -> **EMR** or **Data Pipeline**, not Glue.
- Billed **by the second** for crawlers/jobs, **by the minute** for dev endpoints - a classic "spot the odd one out" exam detail.

## Related

- [AWS Lake Formation](../../Domain-2-Data-Store-Management/AWS-Lake-Formation.md) - built on top of Glue, adds governance/security on top of the same crawlers, ETL, and catalog
- [Amazon Athena](../../Domain-3-Data-Operations-and-Support/Amazon-Athena/Amazon-Athena.md)
- [Amazon EMR](../Amazon-EMR/Amazon-EMR.md)
- [Apache Spark](../Apache-Spark.md)
- [AWS Batch](../Compute/AWS-Batch.md)
- [AWS KMS](../../Domain-4-Data-Security-and-Governance/AWS-KMS.md)
