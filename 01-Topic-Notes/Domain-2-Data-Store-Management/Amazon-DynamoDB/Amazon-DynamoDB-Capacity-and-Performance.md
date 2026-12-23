# Amazon DynamoDB - Capacity Modes & Performance

> Part of the [Amazon DynamoDB](Amazon-DynamoDB.md) notes.

## Read/Write Capacity Modes

Controls how you manage a table's read/write throughput.

### Provisioned Mode

- You specify the number of reads/writes per second ahead of time.
- Requires capacity planning.
- You pay for the provisioned read and write capacity units, whether you use them or not.
- Supports **auto-scaling** of throughput to meet demand.
- Throughput can temporarily exceed the provisioned amount using **Burst Capacity**.
  - If burst capacity is exhausted, you get a `ProvisionedThroughputExceededException`.
  - Recommended response: **exponential backoff retry** (already built into the AWS SDKs).

### On-Demand Mode (default for new tables)

- Reads/writes automatically scale up and down with your workload.
- No capacity planning needed.
- No throttling, effectively unlimited WCU/RCU.
- You pay per request, in **Read Request Units (RRU)** and **Write Request Units (WRU)** - equivalent in concept to RCU/WCU.
- **~2.5x more expensive** than provisioned capacity - use deliberately, not by default for predictable workloads.
- Best for: unknown workloads, unpredictable application traffic.

> **Note:** you can switch between Provisioned and On-Demand only **once every 24 hours**.

## Choosing Between Modes: Predictable vs. Unpredictable Traffic

AWS's own provisioned-capacity-mode guidance is explicit: "You can choose to use provisioned capacity if you have steady workloads with predictable growth, and if you can reliably forecast capacity requirements for your application."

- **Recurring, forecastable spike** (e.g. a predictable Friday-evening traffic jump every week) -> **Provisioned mode + DynamoDB auto-scaling**, with min/max capacity set around the known pattern and target utilization around **70%**. On-demand is AWS's general-purpose default, not specifically the cost-optimizer for a traffic shape you can already forecast a week in advance.
- **Genuinely unpredictable spike** (e.g. a flash sale with no reliable forecast) -> **On-Demand mode** - no capacity planning, scales automatically, at the ~2.5x price premium.

> **Correction:** a commonly repeated exam-prep claim is "auto-scaling is only good for gradual/predictable changes because it reacts too slowly for sudden spikes, unlike on-demand." AWS's docs actually say auto-scaling can "increase its provisioned read and write capacity to handle sudden increases in traffic, without request throttling" - the only documented responsiveness limit is a **2-consecutive-minute** CloudWatch alarm-breach window plus a short alarm delay (up to a few minutes). Don't overstate auto-scaling as purely reactive-to-gradual-trends - the real reason to prefer provisioned+auto-scaling for a *known* pattern is AWS's explicit "steady workload with predictable growth" guidance, not a claim that auto-scaling can't handle sudden jumps.

- **On-Demand's own scaling limit, worth knowing precisely:** on-demand "instantly accommodates up to double the previous peak traffic on a table," but "throttling can occur if you exceed double your previous peak within 30 minutes" - AWS recommends pre-warming or spacing bigger jumps over 30+ minutes. On-demand isn't an unconditional, unlimited-instant-burst mode either; it just expresses its ceiling differently than provisioned capacity's min/max.

> **Exam tip:** "predictable/recurring traffic spike (daily, weekly, seasonal), keep cost low, stay responsive at peak" -> **provisioned capacity + DynamoDB auto-scaling** (~70% target utilization, min/max around the known pattern) - not on-demand (the forecastable-pattern answer is auto-scaling, and on-demand has its own double-previous-peak/30-minute ceiling). "Genuinely unknown/unpredictable spike (e.g. a flash sale with no forecast)" -> **On-Demand mode**.

## Write Capacity Units (WCU)

- **1 WCU = 1 write per second, for an item up to 1 KB.**
- Larger items consume proportionally more WCUs (rounded up to the next KB).

**Worked examples:**

1. 10 writes/sec, 2 KB items -> `10 x (2KB / 1KB) = 20 WCUs`
2. 6 writes/sec, 4.5 KB items (rounds up to 5 KB) -> `6 x (5KB / 1KB) = 30 WCUs`
3. 120 writes/minute, 2 KB items -> `(120/60) x (2KB / 1KB) = 4 WCUs`

## Read Capacity Units (RCU)

- **1 RCU = 1 Strongly Consistent Read per second, OR 2 Eventually Consistent Reads per second, for an item up to 4 KB.**
- Larger items consume proportionally more RCUs (rounded up to the next 4 KB).

**Worked examples:**

1. 10 strongly consistent reads/sec, 4 KB items -> `10 x (4KB / 4KB) = 10 RCUs`
2. 16 eventually consistent reads/sec, 12 KB items -> `(16/2) x (12KB / 4KB) = 24 RCUs`
3. 10 strongly consistent reads/sec, 6 KB items (rounds up to 8 KB) -> `10 x (8KB / 4KB) = 20 RCUs`

## Strongly Consistent vs. Eventually Consistent Reads

| | Eventually Consistent (default) | Strongly Consistent |
|---|---|---|
| Behavior | May return stale data if read right after a write, due to replication lag | Always returns the latest written data |
| How to request | Default behavior | Set `ConsistentRead=True` on `GetItem`, `BatchGetItem`, `Query`, `Scan` |
| RCU cost | Standard | **2x** the RCU of an eventually consistent read |

## Partitions - How Data Is Distributed

- Data lives in **partitions**; a partition key is run through a hashing algorithm to determine which partition an item lands in.
- Partition management is fully automatic - DynamoDB allocates more partitions as a table's throughput or storage needs grow; you never manage this yourself.

**The classic exam formula** for estimating partition count:

```
partitions_by_capacity = (RCUsTotal / 3000) + (WCUsTotal / 1000)
partitions_by_size     = TotalSizeGB / 10
partitions              = ceil(max(partitions_by_capacity, partitions_by_size))
```

- WCUs and RCUs are spread **evenly** across partitions.
- **Adaptive capacity** (a newer behavior not always covered in older material) automatically shifts throughput toward a partition receiving disproportionate traffic, reducing - but not eliminating - the risk of a hot partition.

## Throttling

If you exceed your provisioned RCUs/WCUs, you get `ProvisionedThroughputExceededException`.

**Common causes:**

- **Hot keys** - one partition key is read far more than others (e.g. a viral/popular item).
- **Hot partitions** - traffic concentrated on a small subset of partitions.
- **Oversized items** - remember RCU/WCU cost scales with item size.

**Solutions:**

- Exponential backoff on exception (already built into the SDK).
- Distribute partition keys as evenly as possible - this is a data-modeling problem, not just a capacity problem.
- If the issue is specifically **read** throughput on a hot key -> add **DynamoDB Accelerator (DAX)**.

## DynamoDB Accelerator (DAX)

- Fully managed, highly available, **in-memory cache** sitting in front of DynamoDB.
- **Microsecond latency** for cached reads and queries.
- **No application code changes required** - DAX is API-compatible with the existing DynamoDB SDK calls.
- Directly solves the **"hot key"** read problem.
- Default cache TTL: **5 minutes**.
- Up to **10 nodes** per cluster.
- **Multi-AZ** - AWS recommends a minimum of **3 nodes** for production.
- Secure: encryption at rest via KMS, runs inside a VPC, integrates with IAM and CloudTrail.

### DAX vs. Amazon ElastiCache

| | DAX | ElastiCache |
|---|---|---|
| What it caches | Individual DynamoDB items, and `Query`/`Scan` results | Whatever your application explicitly stores (e.g. aggregation results, computed values) |
| API compatibility | Drop-in - no code changes needed for DynamoDB calls | Requires application logic to read/write the cache itself |
| Best for | Caching DynamoDB reads specifically, with zero code change | General-purpose caching, including data that isn't from DynamoDB at all, or results your app computed |

> **Exam tip:** "Cache DynamoDB reads with no code change" -> **DAX**. "Cache a computed aggregation result, or cache data from multiple sources" -> **ElastiCache**.

## Exam Tips / Gotchas

- On-Demand is simpler but **~2.5x** the cost of Provisioned - don't default to it for steady, predictable workloads.
- You can only switch capacity modes **once per 24 hours**.
- A hot partition key is a **data modeling** problem first - fix the key design before reaching for DAX.
- DAX fixes **read** hot-key problems; it does nothing for write throttling.
- Recurring/forecastable spike -> provisioned + auto-scaling (~70% target); genuinely unpredictable spike -> on-demand. Auto-scaling handles sudden jumps fine (2-minute alarm-breach window) - it's not purely a "gradual trend" tool.
- DAX's own cluster lives inside your VPC and listens on **port 8111** - see [Security & Advanced Features](Amazon-DynamoDB-Security-and-Advanced-Features.md) for the security-group implication.
