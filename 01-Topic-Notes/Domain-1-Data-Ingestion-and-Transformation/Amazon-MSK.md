# Amazon MSK (Managed Streaming for Apache Kafka)

## Overview

- **Fully managed Apache Kafka** on AWS - an alternative to Kinesis Data Streams for streaming ingestion.
- MSK creates and manages the **Kafka broker nodes and ZooKeeper nodes** for you; you can create/update/delete clusters.
- Deployed **inside your VPC**, across up to **3 AZs** for high availability.
- **Automatic recovery** from common Kafka failures.
- Data is stored on **EBS volumes**.
- You still **build your own producers and consumers**, same as self-managed Kafka.
- **Default message size: 1 MB**; can be raised (e.g. to 10 MB) via a **custom cluster configuration**.

```
Producers (your code: Kinesis, IoT, RDS, etc.)
      |
      v
MSK Cluster: Broker 1 --(replication)--> Broker 2, Broker 3
      |
      v
Consumers (your code: EMR, S3, SageMaker, Kinesis, RDS, etc.)
```

## Configuration

- Choose the **number of AZs** (3 recommended, or 2).
- Choose the **VPC and subnets**.
- Choose the **broker instance type** (e.g. `kafka.m5.large`).
- Choose the **number of brokers per AZ** (brokers can be added later).
- Choose **EBS volume size per broker** (1 GB - 16 TB).
- Each AZ typically runs a **ZooKeeper** node plus one or more **brokers**.

## Security

- **Encryption**:
  - In-flight **TLS** between brokers (optional).
  - In-flight **TLS** between clients and brokers (optional).
  - At-rest encryption for EBS volumes via **KMS**.
- **Network security**: authorize specific **security groups** for Kafka clients.
- **Authentication & Authorization** (the part the exam cares about most):
  - **Mutual TLS** (AuthN) + **Kafka ACLs** (AuthZ).
  - **SASL/SCRAM** (AuthN) + **Kafka ACLs** (AuthZ).
  - **IAM Access Control** (AuthN **and** AuthZ, in one mechanism).

## Monitoring

- **CloudWatch Metrics**: basic (cluster/broker), enhanced (++broker metrics), topic-level (++topic metrics) - each tier adds more granularity.
- **Prometheus** (open-source): opens a port on the broker to export cluster/broker/topic metrics; set up the **JMX Exporter** (metrics) or **Node Exporter** (CPU/disk).
- **Broker log delivery**: to CloudWatch Logs, S3, or Kinesis Data Streams.

## MSK Connect

- **Managed Kafka Connect workers** on AWS, with **auto-scaling**.
- Deploy any standard **Kafka Connect connector** as a plugin - S3, Redshift, OpenSearch, Debezium, etc.
- Example pricing: **$0.11 per worker per hour**.

```
MSK Cluster --(pull topic data)--> MSK Connect Workers (with S3 Kafka Connector) --(write)--> Amazon S3
```

### MSK Connect vs. Kinesis "Connectors"

**Kinesis Data Streams has no equivalent plugin ecosystem.** Its "connectors" are really **KCL-based consumer apps you write yourself**, a Lambda trigger on the stream, or routing through Kinesis Data Analytics/Managed Service for Apache Flink.

> **Exam tip:** migrating an existing on-prem Kafka pipeline that already uses a Kafka Connect connector (e.g. a Debezium CDC source) -> **MSK Connect** keeps that exact connector running, unmodified. A pipeline not built around Kafka Connect at all -> a Lambda trigger or KCL consumer on KDS is the natural fit instead - there's no "Kinesis Connect" to reach for.

## MSK Serverless

- Run Kafka on MSK **without managing capacity** - MSK auto-provisions and scales compute and storage.
- You just define **topics and partitions**.
- Security: **IAM Access Control** on all clusters (the only auth model - no Mutual TLS/SASL option here).
- Example pricing: **$0.75/cluster/hour** (~$558/month), **$0.0015/partition/hour** (~$1.08/month/partition), **$0.10/GB storage/month**, **$0.10/GB in**, **$0.05/GB out**.

## MSK Replicator

- **Fully managed, cross-Region (or same-Region) replication** between MSK clusters - no self-managed MirrorMaker2 infrastructure, no custom code, no cross-region networking to set up yourself.
- Replicates **topic data plus Kafka metadata**: topic configurations, ACLs, and **consumer group offsets** - so a failover target cluster can resume consumers from where they left off.
- **Same-account only** - both source and target clusters must be in the same AWS account.
- Requires Kafka **2.8.1+** on both clusters.
- Billed per-GB replicated, plus an hourly rate per Replicator, on top of normal MSK cluster charges and any cross-Region data transfer.

> **Exam tip:** "need managed Kafka disaster recovery or migration across Regions, without standing up and operating MirrorMaker2 yourself" -> **MSK Replicator**. If the scenario needs cross-**account** replication, MSK Replicator doesn't cover that - look at a self-managed MirrorMaker2 setup instead.

## Kinesis Data Streams vs. Amazon MSK

| Criteria | Kinesis Data Streams | Amazon MSK |
|---|---|---|
| Message size | **10 MB** limit | **1 MB default**, configurable higher (e.g. 10 MB) |
| Unit of scale | **Shards**, with splitting & merging | **Kafka partitions** on a topic - can only **add** partitions, not remove |
| In-flight encryption | TLS | PLAINTEXT or TLS |
| At-rest encryption | KMS | KMS |
| AuthN/AuthZ | IAM policies only | Mutual TLS + ACLs, **or** SASL/SCRAM + ACLs, **or** IAM Access Control |
| Ecosystem | AWS-native API (SDK/KPL/KCL) | **Open-source Kafka API** - portable to any Kafka-compatible tooling |
| Ops model | Fully serverless-friendly (On-Demand mode) | Cluster-based (or MSK Serverless) |

> **Exam tip:** "team already has Kafka expertise/tooling, or needs portability across clouds/on-prem" -> **MSK**. "want the simplest AWS-native streaming service, tightest IAM-only security model" -> **Kinesis Data Streams**. Partition count on MSK can only go **up**, never down - unlike Kinesis shards, which can be merged back down.

## Exam Tips / Gotchas

- MSK partitions are **one-directional** to scale - you cannot shrink a topic's partition count, only grow it.
- **MSK Replicator** is the managed answer to cross-Region Kafka DR/migration - same-account only, replicates offsets/ACLs/configs too, not just topic data.
- **MSK Serverless security is IAM-only** - if a question calls for Mutual TLS or SASL/SCRAM, that implies a **provisioned** MSK cluster, not MSK Serverless.
- Kafka's broader security option set (3 AuthN/AuthZ combinations) vs. Kinesis's single IAM-based model is a frequent differentiator in security-focused questions.

## Related

- [Amazon Kinesis Data Streams](Amazon-Kinesis-Data-Streams/Amazon-Kinesis-Data-Streams.md)
- [Amazon Kinesis Data Analytics / Managed Service for Apache Flink](Amazon-Kinesis-Data-Analytics.md)
- [Amazon EMR](Amazon-EMR/Amazon-EMR.md)
- [Containers (ECS / EKS / ECR / Docker)](Containers/README.md)
