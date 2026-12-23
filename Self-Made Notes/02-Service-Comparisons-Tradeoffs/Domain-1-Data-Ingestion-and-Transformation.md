# Domain 1: Data Ingestion and Transformation - Service Comparisons & Tradeoffs

## Migration & Transfer Services - Full Comparison

This cluster of services is one of the most commonly confused areas on the exam - they all answer "how do I get X into AWS?", but each moves a fundamentally different *kind* of X. Individual service notes live in [01-Topic-Notes/.../Migration-and-Transfer/](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Migration-and-Transfer/README.md).

| Service | What Moves | Mode | Agent Required? | Typical Use Case |
|---|---|---|---|---|
| **AWS Application Discovery Service** | Information *about* servers (not data itself) | Online (inventory/scan) | Optional - agentless connector, or per-server agent for deeper detail | Pre-migration planning, dependency mapping before anything else happens |
| **AWS Application Migration Service (MGN)** | An entire server (OS + apps + data) | Online, continuous block-level replication | Yes - AWS Replication Agent on the source | Lift-and-shift a whole application server, minimal downtime |
| **AWS DMS** | Database data (rows), with optional ongoing CDC | Online, full load + CDC | No - runs as a managed replication instance or DMS Serverless | Migrate or continuously replicate a database, possibly into Redshift/DynamoDB/Kinesis/etc. |
| **AWS SCT** | Database schema (not data) | One-time conversion, prior to DMS | No | Convert schema when source and target use *different* database engines |
| **AWS DataSync** | Files/objects | Online, scheduled sync | Yes for on-prem/other-cloud source; no for AWS-to-AWS transfers | Bulk or ongoing file transfer into S3/EFS/FSx |
| **AWS Snowball Family** | Files/objects, at petabyte scale | Offline, physical device shipped to/from AWS | No | Huge one-time transfers where network time/cost is prohibitive (**end of sale for new customers since Nov 7, 2025; discontinued entirely Dec 31, 2026**) |
| **AWS Storage Gateway** | Nothing one-time - ongoing hybrid storage access | Online, with local caching | No (software appliance, not an agent per se) | On-prem apps keep working unmodified (NFS/SMB/iSCSI/tape) while data lives durably in AWS |
| **AWS Direct Connect** | Nothing - pure network link | Dedicated private fiber connection | No | Consistent bandwidth/low latency/reliability, often paired with DataSync for large migrations |
| **AWS Data Exchange** | Third-party data (not yours) | Online, subscription + API | No | Acquiring/licensing external datasets, or selling your own |
| **AWS Transfer Family** | Files, via FTP/FTPS/SFTP | Online | No | Ongoing file exchange with external partners/legacy systems |

### AWS Storage Gateway's Four Flavors

| Gateway | Protocol | Backed By |
|---|---|---|
| **S3 File Gateway** | NFS / SMB | Amazon S3 |
| **FSx File Gateway** | SMB | Amazon FSx for Windows File Server |
| **Volume Gateway** | iSCSI (block) | S3 (cached or fully-stored architectures) |
| **Tape Gateway** | Virtual Tape Library | S3 / Glacier |

> **Exam tip:** "replace our physical backup-tape process" -> **Tape Gateway** specifically, not DataSync or S3 File Gateway. "On-prem apps need ongoing, cached, unmodified access to AWS-backed data" -> match the protocol named in the scenario to the right gateway flavor above.

## How These Fit Together in One Migration

These aren't mutually exclusive alternatives - a real migration project typically uses several of them in sequence:

1. **AWS Application Discovery Service** - inventory what you have and how it's connected.
2. **AWS SCT** - convert database schemas, if the target uses a different engine.
3. **AWS DMS** (for databases) or **AWS MGN** (for whole servers) - migrate the actual workload.
4. **AWS DataSync** or **AWS Snowball** - move bulk file data, depending on network feasibility.
5. **AWS Transfer Family** - once live, handle ongoing file exchange with external parties.

## When to Choose Which

| If... | Choose |
|---|---|
| You don't yet know what's running on-prem or how systems depend on each other | AWS Application Discovery Service |
| You need to move an entire server "as-is," unsure exactly what's on it | AWS MGN |
| You need to migrate (or continuously replicate) a database's data | AWS DMS |
| Source and target databases use different engines | AWS SCT, before DMS |
| You need to bulk-sync files from an on-prem NFS/SMB share, or between AWS storage services | AWS DataSync |
| Transferring the data over the network would take more than about a week | AWS Snowball (now end-of-sale for new customers - see **AWS Data Transfer Terminal**) |
| On-prem apps must keep working unmodified against data durably stored in AWS, ongoing | AWS Storage Gateway |
| You just need a dedicated, private, consistent-bandwidth network link | AWS Direct Connect (often paired with DataSync) |
| External partners need to push/pull files over FTP/FTPS/SFTP | AWS Transfer Family |
| You need data you don't own, from a third party | AWS Data Exchange |

> **Exam tip:** the fastest way to eliminate wrong answers on these questions is to first ask *"what is literally being moved - a whole server, a database, files, or someone else's data - or is nothing being 'moved' at all, just accessed on an ongoing basis?"* That alone usually narrows it to one service before you even look at the online/offline or agent details. "Move/migrate/sync a dataset" points to DataSync; "ongoing, unmodified access" points to Storage Gateway instead - a frequent exam conflation.

See also: [AWS DMS](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Migration-and-Transfer/AWS-DMS.md), [AWS Application Migration Service (MGN)](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Migration-and-Transfer/AWS-Application-Migration-Service-MGN.md), [AWS DataSync](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Migration-and-Transfer/AWS-DataSync.md), [AWS Snowball Family](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Migration-and-Transfer/AWS-Snowball-Family.md), [AWS Storage Gateway](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Migration-and-Transfer/AWS-Storage-Gateway.md), [AWS Direct Connect](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Migration-and-Transfer/AWS-Direct-Connect.md).

## Amazon ECS vs. Amazon EKS vs. AWS Fargate vs. AWS Batch

Containers add a third axis of confusion on top of the Batch-vs-Glue question above: which service *orchestrates* the containers, and what's actually executing them underneath. Individual service notes live in [01-Topic-Notes/.../Containers/](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Containers/README.md).

| Criteria | Amazon ECS | Amazon EKS | AWS Batch |
|---|---|---|---|
| What it orchestrates | Docker containers, via AWS-proprietary API | Docker containers, via open-source **Kubernetes** API | Docker images, run as finite **jobs** |
| Workload shape | Long-running services (should stay up, get load-balanced) | Long-running services (Kubernetes-native) | Jobs that start, run, and exit |
| Launch types | EC2, Fargate, ECS Anywhere, ECS Managed Instances | EC2 (Managed or Self-Managed Node Groups), Fargate | EC2 and Spot (AWS picks optimal instance type/quantity for you) |
| Portability | AWS-only API - not portable to other clouds | Portable - same API works on any cloud running Kubernetes | AWS-only |
| Management overhead | Low (EC2 launch type) to none (Fargate) | Higher - Kubernetes itself has a learning curve; control plane billed separately (~$0.10/hour/cluster, verified against current AWS pricing - not in the source slides) | None - fully serverless scheduling |
| Best for | AWS-native teams wanting the simplest container orchestrator | Teams already using Kubernetes on-prem/other clouds, or wanting multi-cloud portability | ETL jobs, simulations, nightly batch runs packaged as Docker images |

> **Exam tip:** the fastest filter is *"does this workload need to keep running and serve traffic, or does it run once and exit?"* Keep-running -> ECS or EKS (then pick EKS only if Kubernetes/portability is explicitly called for). Runs-and-exits -> **AWS Batch**, even when the question emphasizes "Docker image."

## EC2 Launch Type vs. Fargate Launch Type (ECS and EKS)

Both ECS and EKS offer the same underlying choice for what actually runs the containers:

| If... | Choose |
|---|---|
| You don't want to manage or patch any servers | **Fargate** |
| You need a specific instance type/GPU, or want to apply EC2 Reserved/Spot discounts directly | **EC2 launch type** (or EKS Managed/Self-Managed Node Groups) |
| You need persistent shared storage across AZs with minimal ops | **Fargate + EFS** |
| Workload is spiky/unpredictable and you don't want idle capacity | **Fargate** |

See also: [Amazon ECS](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Containers/Amazon-ECS.md), [Amazon EKS](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Containers/Amazon-EKS.md), [Amazon ECR](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Containers/Amazon-ECR.md), [Docker Fundamentals](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Containers/Docker-Fundamentals.md).

## AWS Batch vs. AWS Glue

Both run large-scale processing jobs on fully managed infrastructure, but for different kinds of work.

| Criteria | AWS Glue | AWS Batch |
|---|---|---|
| What you provide | Apache Spark code (Scala or Python) | A Docker image - any language, any runtime |
| Resource management | Fully managed - you never touch the underlying resources | Resources created in your account, managed by Batch |
| Focus | ETL specifically | Any computing job, ETL or not |
| Catalog integration | Populates the Glue Data Catalog, queryable by Athena/Redshift Spectrum | None |

> **Exam tip:** "Spark-based ETL, don't want to manage infrastructure, output should be queryable via Athena/Redshift Spectrum" -> **Glue**. "Arbitrary computation packaged as a Docker container, not specifically ETL" -> **Batch**.

## AWS Glue vs. Amazon EMR

Probably **the** most commonly tested "which ETL platform" question on the exam - both can run Spark ETL over S3, but they sit at opposite ends of the control/convenience spectrum.

| Criteria | AWS Glue | Amazon EMR |
|---|---|---|
| Management | **Fully serverless** - no cluster to provision, patch, or size | You manage a cluster (or EMR Serverless/EMR on EKS - still more setup than Glue) |
| Engine | **Apache Spark only** (plus Python shell jobs) | Spark, Hive, Presto, HBase, Flink, Pig - your choice |
| Code | Auto-generated Scala/PySpark via DynamicFrames, editable | You write and fully control your own jobs |
| Persistent storage | None - stateless jobs over S3/JDBC/the Data Catalog | **HDFS** available on the cluster, plus EMRFS over S3 |
| Instance/hardware control | None - AWS picks the underlying compute (DPUs) | Full control - instance types, Spot/Reserved mix, bootstrap actions, custom AMIs |
| Catalog integration | **Populates** the Glue Data Catalog natively as part of crawling/ETL | Can read the Glue Data Catalog as a Hive metastore, but doesn't populate it by default |
| Cost model | Billed **by the second**, per DPU | Billed **by the hour** (EMR fee + EC2 cost); Spot/Reserved can cut cost further at scale |
| Best for | Standard ETL jobs, event-driven/scheduled pipelines, teams that don't want ops overhead | Complex custom big-data processing, non-Spark engines, ML feature engineering, fine-grained cluster/instance control |

> **Exam tip:** "fully managed ETL, don't want to think about clusters or instance types, output should land in the Glue Data Catalog" -> **Glue**. "need Hive/Presto/Pig specifically, custom bootstrap actions, or full control over instance types/Spot mix" -> **EMR**. Need **HDFS** as actual persistent storage during processing -> **EMR only** - Glue has no cluster-local storage at all.

See also: [AWS Glue](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/AWS-Glue/AWS-Glue.md), [Amazon EMR](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Amazon-EMR/Amazon-EMR.md).

## AWS Glue ETL vs. Glue Studio vs. Glue DataBrew

Three different ways to transform the same kind of data, aimed at three different users.

| Criteria | Glue ETL (code) | Glue Studio | Glue DataBrew |
|---|---|---|---|
| Interface | Hand-written/generated Scala or PySpark | Visual DAG builder (still Spark-backed) | Visual, recipe-based, no-code |
| Audience | Engineers wanting full control | Engineers wanting a visual builder | Analysts profiling/cleaning data |
| PII handling | Must be coded manually | None built-in | Built-in PII transformation operations |
| Output | S3, JDBC, or Glue Data Catalog | S3 or Glue Data Catalog | S3 only |

> **Exam tip:** "analyst, no code, needs to mask/clean PII" -> **DataBrew**. "engineer, needs full Spark control" -> **Glue ETL** (code). "engineer wants a visual job builder but still Spark" -> **Glue Studio**.

## Processing Engines: Spark vs. Presto vs. Hive

A recurring source of confusion - these are the engines *underneath* several different services, not interchangeable products you pick directly.

| Engine | Lives under | What it's for |
|---|---|---|
| **Apache Spark** | EMR, Glue ETL, Athena for Apache Spark | General-purpose distributed processing - batch, streaming, ML, graph, plus SQL |
| **Presto/Trino** | Amazon Athena | Interactive SQL over S3, no cluster to manage |
| **Apache Hive** | EMR | SQL-like queries over HDFS/S3 on Hadoop; can use the Glue Data Catalog as its metastore |

> **Exam tip:** "Glue ETL is based on..." -> **Spark**. "Athena's engine is..." -> **Presto**. Need Hive/Pig specifically -> **EMR**, since Glue is Spark-only.

See also: [AWS Glue ETL](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/AWS-Glue/AWS-Glue-ETL.md), [AWS Glue Studio and Data Quality](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/AWS-Glue/AWS-Glue-Studio-and-Data-Quality.md), [AWS Glue DataBrew](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/AWS-Glue-DataBrew.md), [Apache Spark](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Apache-Spark.md).

## Where Can I Run Spark? (Five Deployment Options)

The same Spark job can plausibly run on **five different AWS services** - the exam tests whether you can pick the right one from a scenario's management/control/cost constraints, not whether you know Spark itself. Full table with the "you get / you give up" tradeoffs lives in [Apache Spark](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Apache-Spark.md#where-can-i-run-spark-five-deployment-options).

| Option | Management | Persistent Storage | Billing Unit | Pick It When... |
|---|---|---|---|---|
| **AWS Glue ETL** | Fully serverless | None | DPU-second | Scheduled/event-driven ETL, needs to populate the Glue Data Catalog |
| **Amazon EMR (cluster)** | You manage the cluster | **HDFS** | EMR fee + EC2/hour | Need Hive/Presto/Pig too, HDFS, custom instance types/bootstrap actions |
| **EMR Serverless** | AWS-managed workers | None | Compute/memory/storage consumed | Spiky Spark/Hive/Presto workload, no cluster sizing wanted |
| **EMR on EKS** | Runs on your EKS cluster | Whatever EKS offers | Shared with EKS's EC2/Fargate billing | Already on EKS, want Spark alongside other K8s apps |
| **Athena for Apache Spark** | Fully serverless, Firecracker | None | DPU-hour | Ad-hoc interactive notebook, no production pipeline |

> **Exam tip:** read the scenario for *"needs HDFS"* (EMR cluster only), *"must land in the Glue Data Catalog"* (Glue ETL), *"spiky, no cluster sizing"* (EMR Serverless), *"already on EKS"* (EMR on EKS), or *"interactive notebook, right now"* (Athena for Apache Spark) - each phrase maps to exactly one answer.

## Amazon EMR: Cluster vs. Serverless vs. on EKS

Three deployment models for running the same frameworks (Spark, Hive, Presto).

| Criteria | EMR (classic cluster) | EMR Serverless | EMR on EKS |
|---|---|---|---|
| Infrastructure | You choose/manage EC2 nodes (master/core/task) | AWS-managed workers, no cluster to provision | Runs on your **existing EKS cluster** |
| Storage | HDFS, EMRFS, EBS, local disk | EMRFS/S3-oriented | Whatever the EKS cluster offers |
| Resource sharing | Dedicated to the cluster | Dedicated to the serverless application | **Shared** with other Kubernetes workloads |
| Scaling | Managed Scaling / Automatic Scaling | Automatic, with optional pre-initialized capacity | Kubernetes-native |
| Best for | Full control, custom instances, needs HDFS | Spiky job volume, no desire to size a cluster | Already standardized on EKS, want Spark alongside other K8s apps |

### EMR Node Types - Quick Reference

| Node | Hosts data? | Spot-safe? |
|---|---|---|
| Master | No | N/A (single instance, coordinates the cluster) |
| Core | **Yes** | Risky - data loss possible |
| Task | No | **Yes** - safe, no data to lose |

> **Exam tip:** "need HDFS or fine-grained node control" -> **classic EMR cluster**. "spiky job volume, don't want to size a cluster" -> **EMR Serverless**. "already have an EKS cluster, want Spark to share it" -> **EMR on EKS**. "which node type is safe on Spot?" -> **task nodes**.

See also: [Amazon EMR](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Amazon-EMR/Amazon-EMR.md), [Amazon EMR Storage](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Amazon-EMR/Amazon-EMR-Storage.md), [Amazon EMR Scaling and Serverless](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Amazon-EMR/Amazon-EMR-Scaling-and-Serverless.md), [Amazon EKS](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Containers/Amazon-EKS.md).

## Streaming & Ingestion: Kinesis Data Streams vs. Firehose vs. Data Analytics vs. MSK

All four move data in real time or near real time, but they answer different questions - *"do I need custom consumer code?"*, *"do I need SQL/Flink processing?"*, *"do I need the open Kafka ecosystem?"*

| Service | Role | Code Required? | Storage/Replay | Best For |
|---|---|---|---|---|
| **Kinesis Data Streams** | Durable, replayable stream | Yes - producer/consumer code | 1-365 days | Custom processing, multiple independent consumers, real-time (~70-200ms) |
| **Kinesis Data Firehose** | Managed delivery pipe | No | None - delivers and forgets | Landing data into S3/Redshift/OpenSearch/Splunk with minimal setup |
| **Kinesis Data Analytics / Managed Service for Apache Flink** | Stream processing (SQL or Flink) | SQL, or a full Flink app | N/A - processes in flight | Continuous aggregation, anomaly detection, streaming ETL |
| **Amazon MSK** | Managed Apache Kafka | Yes - producer/consumer code, Kafka API | Kafka's own retention/log model | Open-source Kafka compatibility, portability, existing Kafka tooling/expertise |

> **Exam tip:** start by asking *"does this need to be read by Spark/KCL directly?"* - if yes, it can't be Firehose. Then ask *"open Kafka ecosystem, or AWS-native?"* - Kafka points to MSK, AWS-native points to Kinesis. Then ask *"am I processing/transforming the stream itself, or just delivering it?"* - processing is Kinesis Data Analytics, pure delivery is Firehose.

Full pairwise detail: [Kinesis Data Streams vs. Firehose](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Amazon-Kinesis-Data-Firehose.md#kinesis-data-streams-vs-firehose), [Kinesis Data Streams vs. MSK](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Amazon-MSK.md#kinesis-data-streams-vs-amazon-msk), [Standard vs. Enhanced Fan-Out consumers](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Amazon-Kinesis-Data-Streams/Kinesis-Producers-and-Consumers.md#standard-consumers-vs-enhanced-fan-out).

> This whole cluster also has a **queue/pub-sub** side - SQS and SNS solve the same "decouple producer from consumer" problem with different delivery models. Full five-way table in [Domain 3: Kinesis vs. SQS vs. SNS - Decoupling & Messaging Options](Domain-3-Data-Operations-and-Support.md#kinesis-data-streams-vs-kinesis-data-firehose-vs-sqs-vs-sns---decoupling--messaging-options).

See also: [Amazon Kinesis Data Streams](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Amazon-Kinesis-Data-Streams/Amazon-Kinesis-Data-Streams.md), [Amazon Kinesis Data Analytics](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Amazon-Kinesis-Data-Analytics.md), [Amazon MSK](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Amazon-MSK.md).

## Where Do I Transform a Stream In Flight? (Six Options)

Another "same job, multiple services" cluster: once data is already moving through Kinesis/Kafka, **six different services** can all legitimately transform it before it lands somewhere.

| Option | Processing Model | Latency | You Write | Pick It When... |
|---|---|---|---|---|
| **Kinesis Data Analytics (SQL)** | Continuous SQL over the stream | Real-time | SQL only | Simple streaming aggregation or anomaly detection (`RANDOM_CUT_FOREST`), no code |
| **Managed Service for Apache Flink** | Full Flink application | Real-time | Java/Python/Scala | Complex stateful processing, custom connectors/sinks SQL can't express |
| **AWS Glue Streaming ETL** | Spark Structured Streaming (micro-batch) | Near real-time | Scala/PySpark (or generated) | Result needs to flow into the **Glue Data Catalog** as part of a broader ETL pipeline |
| **AWS Lambda** (Kinesis/Firehose consumer) | Per-batch invocation | Real-time (ms) | Any Lambda-supported language | Lightweight enrichment/transform, fan-out to many destinations, 15-min ceiling is fine |
| **Amazon EMR** (Spark Streaming / Flink on cluster) | Full control, your choice of engine | Real-time or micro-batch | Scala/PySpark/Flink | Heavy custom processing needing full cluster resources, already running EMR |
| **Kinesis Data Firehose + Lambda transform** | Buffered (time/size), with an inline Lambda step | Near real-time | Lightweight Lambda transform only | Simple per-record transform, landing straight into S3/Redshift/OpenSearch, no separate pipeline |

> **Exam tip:** *"quick SQL aggregation/anomaly detection, no code"* -> **Kinesis Data Analytics SQL**. *"complex stateful logic, custom connector"* -> **Managed Service for Apache Flink**. *"must populate the Glue Data Catalog as part of ETL"* -> **Glue Streaming ETL**. *"lightweight, serverless, fan out to several destinations"* -> **Lambda**. *"heavy processing, already have/need an EMR cluster"* -> **EMR**. *"just a light transform before landing in S3/Redshift/OpenSearch, no custom pipeline"* -> **Firehose + Lambda**.

See also: [Amazon Kinesis Data Analytics](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Amazon-Kinesis-Data-Analytics.md), [AWS Glue ETL](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/AWS-Glue/AWS-Glue-ETL.md), [AWS Lambda](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Compute/AWS-Lambda.md), [Amazon Kinesis Data Firehose](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Amazon-Kinesis-Data-Firehose.md).

## Converting Data to Parquet/ORC: Three Ways

A narrower but very testable version of the same pattern - three services can all convert data into a columnar format.

| Method | Trigger | Scope | Pick It When... |
|---|---|---|---|
| **Kinesis Data Firehose** | Streaming, automatic | JSON -> Parquet/ORC, **S3 destination only** | Data is arriving continuously and should land as Parquet with no separate batch job |
| **AWS Glue ETL** | Batch/scheduled job | Any S3/JDBC source and target, any format | Converting as part of a larger, scheduled ETL pipeline, or source/target isn't S3-to-S3 |
| **Amazon Athena CTAS** | Ad-hoc SQL (`CREATE TABLE AS SELECT`) | S3 -> S3 only, on data already landed | A one-off or lightweight conversion of data already in S3, done entirely in SQL, no separate job to maintain |

> **Exam tip:** this is literally the "trick to get Athena to convert data stored in S3" referenced in the Athena notes - CTAS is the lightest-weight option when the data's already landed and you don't want a standing ETL job just to change its format.

See also: [Amazon Kinesis Data Firehose](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Amazon-Kinesis-Data-Firehose.md), [AWS Glue ETL](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/AWS-Glue/AWS-Glue-ETL.md), [Amazon Athena](../01-Topic-Notes/Domain-3-Data-Operations-and-Support/Amazon-Athena/Amazon-Athena.md#create-table-as-select-ctas).

## EC2 Pricing Models - Which to Use

| Model | Best For |
|---|---|
| On-Demand | Default/remaining workloads with no clear commitment or interruption tolerance |
| Spot | Interruption-tolerant workloads (ML training, EMR task nodes, batch jobs) - steep discount, pair with checkpointing |
| Reserved | Long-running clusters/databases, 1-3 year commitment, steady predictable load |

> **Exam tip:** "Can tolerate interruption, cost is the priority" -> **Spot**. "Runs 24/7 indefinitely" -> **Reserved**. "Unpredictable or short-term" -> **On-Demand**.

See also: [AWS Batch](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Compute/AWS-Batch.md), [AWS Glue](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/AWS-Glue/AWS-Glue.md), [EC2 in Data Engineering](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Compute/EC2-for-Data-Engineering.md).

## Amazon AppFlow vs. AWS Glue vs. Migration & Transfer Services - "How Do I Get External Data Into AWS?"

Another instance of the "same job, multiple services" pattern: all of these move data from an outside system into AWS, but each is purpose-built for a different *kind* of outside system.

| Criteria | Amazon AppFlow | AWS Glue (custom ETL) | AWS DMS | AWS DataSync | AWS Transfer Family |
|---|---|---|---|---|---|
| Source type | **SaaS applications** (Salesforce, SAP, Zendesk, Slack, ServiceNow...) | Anything scriptable - JDBC, APIs, files | **Databases**, with optional CDC | Files/objects (on-prem NFS/SMB, other clouds) | Files via **FTP/FTPS/SFTP** |
| Code required | No - no-code flow builder | Yes - Spark/Python | No - configured replication task | No - configured sync task | No - managed protocol endpoint |
| Transformation depth | Basic filtering/validation only | Full Spark ETL, arbitrarily complex | Minimal (column mapping) | None - straight copy | None - straight transfer |

> **Exam tip:** identify the source type first - a **named SaaS product** always means **AppFlow**, even when Glue could technically do it with more code; a **database engine** means **DMS**; **raw files over a network share** means **DataSync**; **FTP/SFTP** means **Transfer Family**. Reach for hand-written **Glue ETL** only when the transformation is too complex for AppFlow's built-in filtering, or the source is neither SaaS nor a supported migration-service input.

See also: [Amazon AppFlow](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Amazon-AppFlow.md), [Migration & Transfer Services](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Migration-and-Transfer/README.md), [AWS Glue](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/AWS-Glue/AWS-Glue.md).

## Orchestration: Step Functions vs. Glue Workflows & Triggers vs. MWAA vs. EventBridge

All four can "coordinate a pipeline," but at very different scopes - full four-way comparison table and decision guide lives in [Domain 3: Orchestration Options](Domain-3-Data-Operations-and-Support.md#orchestration-step-functions-vs-glue-workflows--triggers-vs-mwaa-vs-eventbridge) (two of the four - Glue Workflows and MWAA - are Domain 3 services).

See also: [AWS Step Functions](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/AWS-Step-Functions.md), [Amazon EventBridge](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Amazon-EventBridge.md).
