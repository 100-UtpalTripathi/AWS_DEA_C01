# Amazon EMR (Elastic MapReduce)

## Overview

- A **managed Hadoop framework running on EC2 instances** (or serverless/EKS - see below).
- Bundles **Spark, HBase, Presto, Flink, Hive, and more** - you pick which frameworks/applications to install at cluster launch.
- Includes **EMR Notebooks** for interactive development.
- Deep integration across AWS - see below.
- Deeper dives live in their own notes:
  - [Amazon EMR Storage](Amazon-EMR-Storage.md) - HDFS, EMRFS, local disk, EBS
  - [Amazon EMR Scaling and Serverless](Amazon-EMR-Scaling-and-Serverless.md) - Managed Scaling, EMR Serverless, EMR on EKS
  - [Amazon EMR Security](Amazon-EMR-Security.md) - IAM roles, Security Groups, at-rest/in-transit encryption, Kerberos, Apache Ranger

## An EMR Cluster - Node Types

```
         Core node
            |
Master node-+-Task node
            |
         Core node
```

| Node | Role | Hosts data? | Notes |
|---|---|---|---|
| **Master node** (a.k.a. "leader node") | Manages the cluster - tracks task status, monitors cluster health | No | A single EC2 instance; a cluster can even be **just** a master node |
| **Core node** | Hosts **HDFS data** and runs tasks | **Yes** | Multi-node clusters need **at least one**; can be scaled up/down, but with **some risk** since it holds data |
| **Task node** | Runs tasks only | No | **Optional**; **no risk of data loss** when removed - a good fit for **Spot Instances** |

> **Exam tip:** "which EMR node type is safe to run on Spot?" -> **Task nodes** - they hold no data, so losing one just means the task gets rescheduled. Core nodes carry real data-loss risk on Spot.

## EMR Usage

### Transient vs. Long-Running Clusters

| Criteria | Transient | Long-Running |
|---|---|---|
| Lifecycle | Terminates automatically once all **steps** complete | Must be **manually terminated** |
| Shape | Load -> process -> store -> shut down | Basically a standing data warehouse with periodic processing |
| Cost | Saves money - nothing runs idle | Can use **Reserved Instances** to save money on the steady-state portion |
| Typical capacity trick | N/A | Spin up **task nodes on Spot** for temporary extra capacity |
| Termination protection | - | **On by default**; auto-termination is **off** by default |

> **Exam tip:** "one-off batch job, don't want to pay for idle capacity afterward" -> **transient cluster**. "cluster needs to be queried/used continuously" -> **long-running cluster**, consider Reserved Instances for the core fleet and Spot for task nodes.

### Running Jobs

- **Frameworks and applications are specified at cluster launch** - not something you bolt on afterward without reconfiguring.
- Two ways to run work:
  - **Connect directly to the master node** and run jobs interactively.
  - **Submit ordered steps** via the console (or API) - process data from S3 or HDFS, output back to S3 or elsewhere. Steps, once defined, can be re-invoked via the console.

## EMR / AWS Integration

| AWS Service | Role |
|---|---|
| **EC2** | The actual instances comprising cluster nodes |
| **VPC** | The virtual network the cluster launches into |
| **S3** | Input and output data storage |
| **CloudWatch** | Monitor cluster performance, configure alarms |
| **IAM** | Configure permissions |
| **CloudTrail** | Audit requests made to the EMR service |

## EMR "Promises" - Resize Behavior

- Billed **by the hour**, **plus EC2 charges** for the underlying instances.
- **Automatically provisions a replacement node** if a core node fails.
- **Task nodes** can be added/removed on the fly - this changes **processing capacity only**, not HDFS capacity (since task nodes hold no data).
- **Core nodes** can be resized on a running cluster - this changes **both processing and HDFS capacity**.
- Core nodes can also be added or removed outright, but **removing one risks data loss** (it's hosting HDFS blocks).

> **Exam tip:** "need more processing power without touching HDFS capacity" -> add **task nodes**. "need more HDFS storage, not just compute" -> resize/add **core nodes** - and know that shrinking core nodes is the risky operation here.

## Amazon EMR vs. AWS Glue

The single most commonly tested "which ETL platform" question on the exam - both can run Spark ETL over S3, but they sit at opposite ends of the control/convenience spectrum.

| Criteria | Amazon EMR | AWS Glue |
|---|---|---|
| Management | You manage a **cluster** (or use EMR Serverless/EMR on EKS - still more setup than Glue) | **Fully serverless** - no cluster to provision, patch, or size |
| Engine | **Spark, Hive, Presto, HBase, Flink, Pig**, and more - your choice | **Apache Spark only** (plus Python shell jobs) |
| Code | You write and fully control your own Spark/Hive/etc. jobs | Auto-generated Scala/PySpark via DynamicFrames, editable |
| Persistent storage | **HDFS** available on the cluster, plus EMRFS over S3 | None - stateless jobs over S3/JDBC/the Data Catalog |
| Instance/hardware control | Full control - instance types, Spot/Reserved mix, bootstrap actions, custom AMIs | None - AWS picks the underlying compute (DPUs) |
| Catalog integration | Can **read** the Glue Data Catalog as a Hive metastore, but doesn't populate it by default | **Populates** the Glue Data Catalog natively as part of crawling/ETL |
| Cost model | Billed **by the hour** (EMR fee + EC2 cost); Spot/Reserved can cut cost further at scale | Billed **by the second**, per DPU |
| Best for | Complex custom big-data processing, non-Spark engines, ML feature engineering, workloads needing fine-grained cluster/instance control | Standard ETL jobs, event-driven/scheduled pipelines, teams that don't want ops overhead |

> **Exam tip:** "need Hive/Presto/Pig specifically, custom bootstrap actions, or full control over instance types/Spot mix" -> **EMR**. "fully managed ETL, don't want to think about clusters, output should land in the Glue Data Catalog" -> **Glue**. Need **HDFS** as actual persistent storage during processing -> **EMR only** - Glue has no cluster-local storage at all.

## Exam Tips / Gotchas

- **Master = coordinates. Core = holds data + computes. Task = computes only, disposable.**
- Spot-friendly: **task nodes**. Risky on Spot: **core nodes** (data loss).
- Transient clusters are the default cost-conscious choice for one-off jobs; long-running clusters pair naturally with Reserved Instances.
- EMR bills **by the hour** for the service itself, **separately** from the underlying EC2 instance cost.

## Related

- [Apache Spark](../Apache-Spark.md)
- [AWS Glue](../AWS-Glue/AWS-Glue.md)
- [AWS Glue Data Catalog](../../Domain-2-Data-Store-Management/AWS-Glue-Data-Catalog.md)
- [Amazon Athena](../../Domain-3-Data-Operations-and-Support/Amazon-Athena/Amazon-Athena.md)
- [Containers (ECS / EKS / ECR / Docker)](../Containers/README.md)
- [Amazon EMR Security](Amazon-EMR-Security.md)
