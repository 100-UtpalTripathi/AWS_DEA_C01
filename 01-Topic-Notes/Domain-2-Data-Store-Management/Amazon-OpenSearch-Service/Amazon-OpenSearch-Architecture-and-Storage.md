# Amazon OpenSearch - Architecture and Storage

> Part of [Amazon OpenSearch Service](Amazon-OpenSearch-Service.md).

## Shards

- An index is **split into shards**; documents are **hashed** to a particular shard.
- Each shard can live on a **different node** in the cluster.
- Every shard is a **self-contained Lucene index** of its own.

```
Index "Shakespeare"
  Shard 1 | Shard 2 | Shard 3 | ...
```

## Redundancy (Primary / Replica Shards)

```
Node 1: Primary 1, Replica 0       Node 2: Replica 0, Replica 1       Node 3: Primary 0, Replica 1
```

- An index with **two primary shards and two replicas** spreads data and copies across nodes.
- Applications should **round-robin requests** among nodes.
- **Write** requests are routed to the **primary** shard, then **replicated** to replicas.
- **Read** requests can be routed to the **primary or any replica**.

## Amazon OpenSearch Service (Managed)

- **Fully managed, but not serverless** by default - a separate **OpenSearch Serverless** option exists (see the Index Management & Security note).
- **Scale up/down without downtime** - but this scaling is **not automatic**.
- **Pay for what you use**: instance-hours, storage, data transfer.
- **Network isolation** via VPC.
- **AWS integration**: S3 buckets (via Lambda, fed from Kinesis), Kinesis Data Streams, DynamoDB Streams, CloudWatch/CloudTrail.
- **Zone awareness**: spreads nodes/shards across AZs.

### Options

- **Dedicated master node(s)** - choice of count and instance type, separate from data nodes.
- A cluster is called a **"Domain."**
- **Snapshots to S3** for backup/restore.
- **Zone Awareness** for multi-AZ resilience.

## Storage Tiers: Hot / UltraWarm / Cold

| Tier | Backing | Performance | Cost | Best for | Requirements |
|---|---|---|---|---|---|
| **Hot** | Instance store or EBS | Fastest | Highest | Active indexing and querying | Standard data nodes |
| **UltraWarm (warm)** | S3 + caching | Slower | Much lower | Indices with **few writes** (logs, immutable data) | Needs a **dedicated master node** |
| **Cold** | S3 | Slowest | Lowest | Periodic research / forensic analysis on old data | Needs dedicated master **and** UltraWarm enabled; **not compatible with T2/T3** data-node instances; fine-grained access control requires mapping users to the **`cold_manager`** role |

- Data can be **migrated between tiers** over time (see Index State Management).

> **Exam tip:** "huge volume of immutable log data, rarely queried, cost is the priority" -> **UltraWarm**, or **Cold** for truly dormant data. "actively indexed, latency-sensitive" -> **Hot**.

## Stability and Sizing

- **3 dedicated master nodes is best practice** - avoids a **"split brain"** scenario.
- **Don't run out of disk space** - minimum storage requirement, roughly:
  ```
  Source Data * (1 + Number of Replicas) * 1.45
  ```
  (the 1.45 factor accounts for OS reserved space, Lucene segment merge overhead, and general headroom.)
- **Choosing shard count**: `(source data + room to grow) * (1 + indexing overhead) / desired shard size`. In rare cases you may need to cap shards per node, but you usually **run out of disk space first**.
- **Choosing instance types**: at least 3 nodes; mostly driven by storage needs (e.g. `m6g.large.search`, `i3.4xlarge.search`, `i3.16xlarge.search`).

## Related

- [Amazon OpenSearch Service](Amazon-OpenSearch-Service.md)
- [Amazon OpenSearch - Index Management and Security](Amazon-OpenSearch-Index-Management-and-Security.md)
- [Amazon S3](../Amazon-S3/Amazon-S3.md)
