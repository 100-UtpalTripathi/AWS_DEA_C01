# Kinesis Producers and Consumers

> Part of [Amazon Kinesis Data Streams](Amazon-Kinesis-Data-Streams.md).

## Producers

| Producer | What it is |
|---|---|
| **AWS SDK** | Direct `PutRecord` (one record) / `PutRecords` (batch) calls |
| **Kinesis Producer Library (KPL)** | C++/Java library for high-performance, long-running producers |
| **Kinesis Agent** | Java-based, built on top of KPL - monitors log files and ships them |
| 3rd-party | Spark, Log4J Appenders, Flume, Kafka Connect, NiFi |
| Managed AWS sources | CloudWatch Logs, AWS IoT, Kinesis Data Analytics |

### SDK - `PutRecord` / `PutRecords`

- `PutRecords` **batches** multiple records into one HTTP call - fewer requests, higher throughput.
- Going over shard limits raises **`ProvisionedThroughputExceeded`**.
- Also available via the **AWS Mobile SDK** (Android, iOS).
- Best for: **low throughput, latency-tolerant, simple API** use cases, or calling from **Lambda**.

### Kinesis Producer Library (KPL)

- Easy-to-use, highly configurable **C++/Java** library for **high-performance, long-running** producers.
- **Automated, configurable retry** mechanism.
- **Synchronous or asynchronous API** - async gives better performance.
- Submits metrics to **CloudWatch**.
- **Batching** (both on by default) - increases throughput, decreases cost:
  - **Collect**: write to multiple shards within one `PutRecords` call.
  - **Aggregate**: pack multiple logical records into **one** Kinesis record - lets you exceed the 1,000 records/s limit and better fill the 1 MB/s payload limit. **Increases latency** as a tradeoff.
  - **Compression must be implemented by you** - KPL doesn't compress automatically.
  - Aggregated records must be **de-aggregated** by KCL or a special helper library on the consumer side - a plain SDK consumer can't read them natively.
- Batching efficiency is tunable via **`RecordMaxBufferedTime`** (default 100ms) - larger values mean better packing but more added latency.

> **When NOT to use KPL:** it can add up to `RecordMaxBufferedTime` of processing delay inside the library itself. If an application **can't tolerate that delay** (e.g. needs the absolute latest sensor reading immediately), use the **AWS SDK directly** instead - skip the buffering layer.

### Kinesis Agent

- Monitors **log files** and ships them to Kinesis Data Streams.
- Java-based, **built on top of KPL**. Installed on **Linux-based** servers.
- Features: write from multiple directories to multiple streams; **routing** by directory/log file; **pre-processing** (single-line, CSV-to-JSON, log-to-JSON); handles **file rotation, checkpointing, and retries**; emits metrics to CloudWatch.

## Consumers

| Consumer | What it is |
|---|---|
| **AWS SDK** | Direct `GetRecords` polling |
| **Kinesis Client Library (KCL)** | Handles sharding, checkpointing, de-aggregation for you |
| **Kinesis Connector Library** | Older (2016) Java library built on KCL, writes to S3/DynamoDB/Redshift/OpenSearch |
| 3rd-party | Spark, Log4J Appenders, Flume, Kafka Connect |
| **Kinesis Data Firehose** | Managed consumer/delivery |
| **AWS Lambda** | Managed, event-driven consumer |

### SDK - `GetRecords` (Classic/Standard Consumers)

- Records are **polled** by consumers from a shard.
- Each shard has **2 MB/s total aggregate throughput** - shared across however many consumer applications are polling it.
- `GetRecords` returns up to **10 MB** of data (then throttles for 5 seconds) or up to **10,000 records**.
- Max **5 `GetRecords` calls per shard per second** -> a floor of **~200ms latency**.
- If **5 consumer applications** poll the same shard, each can poll roughly once a second and gets **under 400 KB/s** - the 2 MB/s is split across them.

> **Exam tip:** classic/standard polling throughput is **shared across all consumers reading the same shard** - adding more consumer apps doesn't add more throughput, it divides the existing 2 MB/s further.

### Kinesis Client Library (KCL)

- **Java-first**, but available for Go, Python, Ruby, Node, .NET.
- **De-aggregates** records produced via KPL automatically.
- Lets multiple consumer instances **share multiple shards** as one coordinated "group" - handles **shard discovery**.
- **Checkpointing** to resume progress after a restart.
- Leverages **DynamoDB** for coordination/checkpointing - **one row per shard**.
  - Under-provisioned DynamoDB capacity (WCU/RCU) **slows KCL down**; use **On-Demand** DynamoDB to avoid tuning this.
  - **`ExpiredIteratorException`** -> increase DynamoDB **WCU**.

```
Kinesis Data Streams (Shard 1..4) <--> KCL app on EC2 <--> DynamoDB (checkpoint table, one row per shard)
```

### Kinesis Connector Library

- Older (2016) Java library, built **on top of KCL**.
- Writes data to: **S3, DynamoDB, Redshift, OpenSearch**.
- Largely **superseded**: **Kinesis Data Firehose** now covers most of these targets, and **Lambda** covers the rest - new designs should reach for those first.

### AWS Lambda as a Consumer

- Lambda can **source records directly** from Kinesis Data Streams.
- Has a library to **de-aggregate KPL records**.
- Used for **lightweight ETL** into S3, DynamoDB, Redshift, OpenSearch, or anywhere else.
- Can trigger **real-time notifications/emails**.
- Has a **configurable batch size** (see [AWS Lambda](../Compute/AWS-Lambda.md)).

## Cross-Account Access

- Kinesis Data Streams has **no resource-based (stream) policy** of its own - unlike S3 or SQS, you can't attach a policy directly to the stream to grant another account access.
- Cross-account access instead works via **IAM role chaining**: the consuming account's Lambda/application **assumes an IAM role in the stream's own account**, and that role is the one granted `kinesis:GetRecords`/`SubscribeToShard` permissions on the stream.
- The stream owner's account creates the role and its trust policy (allowing the consumer account to assume it); the consumer's Lambda execution role is granted `sts:AssumeRole` on that cross-account role.

> **Exam tip:** "a Lambda function in Account B needs to read from a Kinesis stream in Account A" -> **cross-account IAM role assumption** (`sts:AssumeRole` into a role defined in Account A), **not** a resource-based policy on the stream - Kinesis Data Streams doesn't support one.

## Enhanced Fan-Out

- Introduced **August 2018**; works with **KCL 2.0** and **Lambda** (Nov 2018).
- Each consumer gets its **own dedicated 2 MB/s** of throughput **per shard** - no longer shared.
  - 20 consumers -> up to **40 MB/s aggregate** on that shard.
- Mechanism: Kinesis **pushes** data to consumers over **HTTP/2** via `SubscribeToShard()`, instead of consumers polling.
- Reduces latency to **~70ms**, versus ~200ms for classic polling.
- **Default limit: 20 consumers per stream** using enhanced fan-out.

### Standard Consumers vs. Enhanced Fan-Out

| Criteria | Standard Consumers | Enhanced Fan-Out |
|---|---|---|
| Model | Poll (`GetRecords`) | Push (`SubscribeToShard`, HTTP/2) |
| Throughput per consumer | **Shared** 2 MB/s across all consumers on a shard | **Dedicated** 2 MB/s per consumer per shard |
| Latency | ~200ms | ~70ms |
| Best for | 1-3 consuming applications, cost-sensitive, latency-tolerant | Many consumer apps on the same stream, low-latency requirement |
| Cost | Lower | Higher |

> **Exam tip:** "multiple independent consumer applications on the same stream, each needs low latency" -> **Enhanced Fan-Out**. "one or two consumers, latency isn't critical, minimize cost" -> **Standard consumers**.

## Related

- [Amazon Kinesis Data Streams](Amazon-Kinesis-Data-Streams.md)
- [Kinesis Operations and Troubleshooting](Kinesis-Operations-and-Troubleshooting.md)
- [AWS Lambda](../Compute/AWS-Lambda.md)
- [Apache Spark](../Apache-Spark.md)
