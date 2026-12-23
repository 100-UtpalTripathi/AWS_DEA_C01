# Kinesis Operations and Troubleshooting

> Part of [Amazon Kinesis Data Streams](Amazon-Kinesis-Data-Streams.md).

## Adding Shards (Shard Splitting)

- Increases stream capacity (each shard adds **1 MB/s** of ingest).
- Also used to **divide a "hot shard"** that's taking disproportionate traffic.
- The **old shard is closed**, and deleted once its data expires out of the retention window.

```
Shard 1 | Shard 2 | Shard 3  --split Shard 2-->  Shard 1 | Shard 4 (new) | Shard 5 (new) | Shard 3
```

## Merging Shards

- **Decreases** stream capacity and saves cost.
- Used to combine **two low-traffic shards**.
- Old shards close and are deleted on data expiration, same as splitting.

```
Shard 1 | Shard 4 | Shard 5 | Shard 3  --merge Shard 1 + Shard 4-->  Shard 6 | Shard 5 | Shard 3
```

## Out-of-Order Records After Resharding

- After a reshard, you can read from the new **child shards** right away.
- But data **not yet read** can still be sitting in the **parent shard**.
- If a consumer starts reading a child before finishing the parent, records for a given hash key can arrive **out of order**.
- **Correct approach**: after a reshard, read the parent **entirely** (until no new records remain) before moving to the children.
- **KCL already implements this logic for you**, even across resharding operations - a reason to prefer KCL over hand-rolled SDK consumers for anything order-sensitive.

## Auto Scaling

- **Not a native Kinesis feature** - there's no built-in autoscaler.
- The underlying API to change shard count is **`UpdateShardCount`**.
- Implement it yourself with a **CloudWatch Alarm -> Lambda -> `UpdateShardCount`** pattern (AWS publishes a reference architecture using Application Auto Scaling + API Gateway + Lambda + Parameter Store).

> **Exam tip:** if a question implies Kinesis shards "auto-scale" on their own in **Provisioned mode**, that's a trap - provisioned-mode scaling is either manual or something *you* build with Lambda. **On-Demand mode** is the one that scales automatically, natively.

## Scaling Limitations

- **Resharding cannot happen in parallel** - only **one resharding operation at a time**, each taking a few seconds. Plan capacity ahead of need.
  - Example: doubling 1,000 shards to 2,000 takes **~30,000 seconds (8.3 hours)**, one split at a time.
- You **cannot**:
  - Scale more than **10x** in a rolling 24-hour period, per stream.
  - Scale up to **more than double** the current shard count in one operation.
  - Scale down **below half** the current shard count in one operation.
  - Scale up past **10,000 shards** in a stream.
  - Scale a stream already over 10,000 shards down, unless the result stays under 10,000.
  - Scale past your **account's shard limit**.

> **Exam tip:** "need to go from 100 shards to 10,000 shards quickly" -> not possible in one step; resharding is sequential and capped at doubling per operation, so large scale-ups must be **planned well in advance**.

## Handling Duplicate Records

### Producer-Side Duplicates

- Caused by **producer retries** after a network timeout - the ACK never arrives, the producer retries, but the original write actually succeeded.
- The two resulting records are **identical in content** but carry **different sequence numbers** - Kinesis itself can't tell they're duplicates.
- **Fix**: embed a **unique record ID** in the payload, and de-duplicate on the **consumer side**.

### Consumer-Side Duplicates

- Caused by **consumer/record-processor restarts**, which can replay already-seen records. Triggers include:
  1. A worker terminates unexpectedly.
  2. Worker instances are added or removed.
  3. Shards are merged or split.
  4. The application is redeployed.
- **Fixes**:
  - Make the **consumer application idempotent**.
  - If the **final destination** can natively handle duplicates (e.g. an upsert-friendly store), do dedup there instead of in application code.

> **Exam tip:** Kinesis gives **at-least-once** delivery, not exactly-once - both producers and consumers need their own duplicate-handling strategy; the platform won't do it for you.

## Troubleshooting Producers: Performance

- **Writing is too slow**:
  - Check for throughput exceptions - different API calls have different limits (shard-level limits for writes/reads; stream-level limits of 5-20 calls/sec for `CreateStream`/`ListStreams`/`DescribeStreams`).
  - Choose a partition key that **evenly distributes** puts across shards.
- **Large producers**: batch up - use **KPL**, `PutRecords` with multiple records, or aggregate into larger files.
- **Small producers** (e.g. mobile apps): use `PutRecords` or the **Kinesis Recorder** in the AWS Mobile SDKs.

## Other Producer Issues

| Symptom | Likely Cause / Fix |
|---|---|
| Stream returns 500/503 | `AmazonKinesisException` error rate above 1% - implement retries |
| Connection errors from Flink | Network issue, resource shortage, or **VPC misconfiguration** |
| Timeout errors from Flink | Adjust `RequestTimeout` / `#setQueueLimit` on `FlinkKinesisProducer` |
| Throttling errors | Check for **hot shards** via enhanced (shard-level) monitoring; watch for "micro spikes"; use a better/random partition key; exponential backoff; rate-limit |

## Troubleshooting Consumers

| Symptom | Likely Cause / Fix |
|---|---|
| Records skipped (KCL) | Unhandled exceptions in `processRecords` |
| Same shard processed by >1 processor | Failover among record-processor workers - adjust failover time; handle `"ZOMBIE"` shutdown reason |
| Reading too slow | Increase shard count; raise `maxRecords` per call; profile your own processing code (test against an empty processor) |
| `GetRecords` returns empty | **Normal** - just keep calling |
| Shard iterator expires unexpectedly | Need more **write capacity** on the KCL checkpoint table in DynamoDB |
| Processing falling behind | Usually insufficient resources; temporarily increase retention while troubleshooting; monitor `GetRecords.IteratorAgeMilliseconds` and `MillisBehindLatest` |
| Lambda can't be invoked | Execution-role permissions issue; function timing out; breaching concurrency limits; monitor `IteratorAge` |
| `ReadProvisionedThroughputExceeded` | Throttling - reshard, reduce `GetRecords` request size, use enhanced fan-out, retry with exponential backoff |
| High latency | Monitor `GetRecords.Latency` and `IteratorAge`; increase shards/retention; check CPU/memory |
| 500 errors | Error rate >1% - implement retries |
| Blocked/stuck KCL app | Optimize `processRecords`; increase `maxLeasesPerWorker`; enable KCL debug logs |

## Mitigating `ReadProvisionedThroughputExceeded` - Decision Guide

This exception means a consumer is exceeding a **shard's** read limits (5 `GetRecords` calls/sec, 2 MB/sec per shard, shared across all standard consumers polling that shard). Several fixes exist - which one is "MOST effective" depends on the actual bottleneck:

| Situation | Fix | Why |
|---|---|---|
| Occasional/bursty throttling; a retry-safe quick fix with no infra change | **Exponential backoff + retry** on the consumer | Spaces out retries so the consumer stops hammering a throttled shard - the default "MOST effective strategy" answer when the question doesn't call out sustained volume growth |
| Many consumers sharing one shard's 2 MB/sec read budget | **Enhanced fan-out** | Gives each registered consumer its own dedicated 2 MB/sec pipe per shard via HTTP/2 push, instead of all consumers splitting the standard 2 MB/sec |
| Genuine sustained read volume exceeds total shard capacity | **Add shards (reshard)** | Each shard adds its own read allowance - but resharding is slow and sequential (see Scaling Limitations above), so it's for planned growth, not a quick throttling fix |
| Consumer requests too much data per call | **Reduce the `Limit` passed to `GetRecords`** | Smaller per-call payload lowers the odds of any single call tripping the throttle, at the cost of needing more calls overall |

> **Exam tip:** common wrong answers and why - **increasing shard count** affects both read *and* write capacity and is a slow structural change, not the most effective *first* response to throttling; **migrating to Firehose** doesn't fix a consumer-side read problem (Firehose is push-based delivery, not a pull-based stream you read from); **increasing the consumer's EC2 instance size** doesn't help because the throttle is Kinesis-side (shard-level), not a compute bottleneck; **reducing retention period** has nothing to do with read throughput at all.

## Related

- [Amazon Kinesis Data Streams](Amazon-Kinesis-Data-Streams.md)
- [Kinesis Producers and Consumers](Kinesis-Producers-and-Consumers.md)
