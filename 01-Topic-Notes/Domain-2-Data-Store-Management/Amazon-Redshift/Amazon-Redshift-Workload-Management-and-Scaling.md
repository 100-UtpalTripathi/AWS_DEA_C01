# Amazon Redshift - Workload Management & Scaling

> Part of the [Amazon Redshift](Amazon-Redshift.md) notes.

## Workload Management (WLM)

Lets you prioritize **short, fast queries** over **long, slow queries**, instead of a first-come-first-served free-for-all. Configured via query **queues**, managed through the console, CLI, or API.

### Automatic WLM

- Redshift creates up to **8 queues** automatically.
- Default: **5 queues** with even memory allocation.
- Redshift dynamically adjusts concurrency based on query shape:
  - **Large queries** (e.g. big hash joins) -> concurrency is **lowered**, giving each query more resources.
  - **Small queries** (e.g. inserts, scans, aggregations) -> concurrency is **raised**, letting more run simultaneously.
- You can still configure, per queue: priority, concurrency scaling mode, user groups, query groups, and query monitoring rules.

### Manual WLM

- One **default queue**, concurrency level **5** (5 queries running at once).
- One **superuser queue**, concurrency level **1**.
- You can define up to **8 queues**, each up to concurrency level **50**.
- Each queue can set its own: concurrency scaling mode, concurrency level, user groups, query groups, memory allocation, timeout, and query monitoring rules.
- **Query queue hopping** - a query that times out in one queue automatically "hops" to the next queue to try again, instead of just failing.

> **Example scenario:** route your BI dashboard's `SELECT` queries into a high-concurrency, low-memory queue, and route your nightly ETL `INSERT`/`COPY` jobs into a separate, low-concurrency, high-memory queue - so a runaway ETL job can't starve dashboard users of query slots.

> **Exam tip:** "Let Redshift dynamically rebalance concurrency based on query size, minimal manual tuning" -> **Automatic WLM**. "Need precise, fixed control over queue count/concurrency/memory per workload" -> **Manual WLM**.

## Concurrency Scaling

- Automatically **adds cluster capacity** (a separate, transient cluster) to absorb a spike in concurrent **read** queries.
- Supports virtually **unlimited concurrent users and queries**.
- WLM queues decide which queries get routed to the concurrency-scaling cluster vs. the main cluster.

> **Example:** your dashboard normally serves 20 analysts, but at 9am on Monday, 300 people open it at once. Concurrency Scaling spins up extra capacity automatically to absorb that burst, then scales back down - without you provisioning for peak load year-round.

## Short Query Acceleration (SQA)

- Prioritizes **short-running queries** over longer-running ones, letting them run in a **dedicated space** instead of waiting in a queue behind long queries.
- Can be used in place of WLM queues specifically for handling short queries.
- Works with:
  - `CREATE TABLE AS` (CTAS)
  - Read-only queries (`SELECT` statements)
- Uses **machine learning** to predict how long a query will take.
- You can configure what counts as "short" (in seconds).

> **Exam tip:** "Fast ad-hoc SELECT queries keep getting stuck behind a long-running report query" -> **SQA**.

## Resizing Redshift Clusters

### Elastic Resize

- Quickly **adds or removes nodes of the same type**.
- *Can* change node types too, but that drops connections - it effectively builds a new cluster behind the scenes.
- Cluster is **down for a few minutes** during the resize; Redshift tries to keep connections open across that downtime where possible.
- For some `dc2` and `ra3` node types, limited to **doubling or halving** the node count in one operation.

### Classic Resize

- Changes **node type and/or node count**, with no "same type only" restriction.
- Cluster becomes **read-only for hours to days** while data is reshuffled onto the new configuration - much slower than Elastic Resize.
- **Snapshot, restore, resize** pattern - used to keep a cluster *available* during what would otherwise be a disruptive classic resize: take a snapshot, restore it into a new cluster, resize the new cluster, then cut over.

> **Exam tip:** "Need to quickly scale node count with minimal downtime" -> **Elastic Resize**. "Need to change node type (e.g. DC2 -> RA3) or the resize is large/structural" -> **Classic Resize** (consider snapshot-restore-resize to minimize user impact).

## Related

- [Data Modeling & Performance](Amazon-Redshift-Data-Modeling-and-Performance.md)
- [Amazon Redshift Serverless](Amazon-Redshift-Serverless.md)
