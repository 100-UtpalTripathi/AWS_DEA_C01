# Amazon DynamoDB - Streams & Change Data Capture

> Part of the [Amazon DynamoDB](Amazon-DynamoDB.md) notes.

DynamoDB has **two distinct, separately-enabled** mechanisms for capturing item-level changes. They're commonly confused on the exam, so the differences matter.

## DynamoDB Streams

- An **ordered stream** of item-level modifications (create/update/delete) on a table.
- **Data retention: 24 hours.**
- Stream records can be:
  - Read by **AWS Lambda** (via an Event Source Mapping)
  - Read by **Kinesis Client Library (KCL)** applications
  - Forwarded on to **Kinesis Data Streams** yourself (manually, via your own consumer code)
- Streams are made of **shards**, similar to Kinesis Data Streams - but you never provision them; AWS automates shard management.
- Records are **not retroactively populated** - enabling a stream only captures changes going forward.

**Choosing what gets written to the stream:**

| View type | What's captured |
|---|---|
| `KEYS_ONLY` | Just the key attributes of the modified item |
| `NEW_IMAGE` | The entire item, as it looks *after* modification |
| `OLD_IMAGE` | The entire item, as it looked *before* modification |
| `NEW_AND_OLD_IMAGES` | Both the before and after images |

**Use cases:**

- React to changes in real time (e.g. send a welcome email on user signup)
- Analytics
- Insert into derivative/materialized tables
- Insert into Amazon OpenSearch Service for search indexing
- Implement custom cross-region replication

### DynamoDB Streams + AWS Lambda

- You define an **Event Source Mapping** to connect a Lambda function to a DynamoDB Stream.
- The Lambda function needs the appropriate IAM permissions to read the stream.
- Lambda **polls** the stream and is invoked **synchronously** with a batch of records.

## Kinesis Data Streams for DynamoDB (CDC)

A **separate, newer feature** from DynamoDB Streams - don't confuse the two.

- Captures item-level changes and replicates them directly into a **Kinesis Data Stream** - no Lambda or custom consumer code required to get the data there.
- Each record includes: the exact modification time, the item's primary key, and **both** a before and an after snapshot of the item.
- Changes are captured **asynchronously** with **no performance impact** on the source table.
- **Data retention is Kinesis's** (up to 1 year with extended retention), far longer than the 24-hour limit on native DynamoDB Streams.
- Unlocks the rest of the Kinesis ecosystem directly: **Kinesis Data Firehose**, **Managed Service for Apache Flink**, enhanced fan-out to multiple consumers at once.
- Billed using **Change Data Capture Units** (1 KB of change per item = 1 unit) - no throughput to provision, similar in spirit to on-demand mode.
- Constraints: a table can stream to only **one** Kinesis data stream, and only within the **same account and Region** as the table.

### DynamoDB Streams vs. Kinesis Data Streams for DynamoDB

| Criteria | DynamoDB Streams | Kinesis Data Streams for DynamoDB |
|---|---|---|
| Retention | 24 hours | Up to 1 year (Kinesis extended retention) |
| Consumers | Lambda, KCL applications | Any Kinesis consumer - Lambda, KCL, Firehose, Managed Flink, enhanced fan-out |
| Setup | Built-in, lighter weight | Requires enabling Kinesis streaming on the table |
| Best for | Simple, short-lived reactive processing (e.g. one Lambda trigger) | Long retention, multiple simultaneous consumers, big data / analytics pipelines |

> **Exam tip:** "Need to fan out DynamoDB changes to multiple consumers with long retention, or feed Firehose/Flink directly" -> **Kinesis Data Streams for DynamoDB**. "Need a simple Lambda trigger on item changes, short retention is fine" -> **DynamoDB Streams**.

## Integration Patterns

A DynamoDB Stream can feed a whole fan-out of downstream services:

- **SNS** - messaging/notifications
- **Another DynamoDB table** - filtering, transforming, derivative tables
- **Kinesis Data Firehose -> Redshift** - analytics
- **Kinesis Data Firehose -> S3** - archiving
- **OpenSearch Service** - indexing/search

## Common Architectural Patterns

### Large Objects Pattern

- Upload the actual file (e.g. an image) to **S3**.
- Store only the **metadata and S3 URL** as an item in DynamoDB.
- The application reads the metadata from DynamoDB, then downloads the object directly from S3.

> This is the standard answer whenever a question describes storing large binary objects "alongside" DynamoDB data - DynamoDB holds the pointer, S3 holds the bytes.

### Indexing S3 Objects' Metadata

- An **S3 upload** triggers a **Lambda function**.
- The Lambda function extracts and writes the object's metadata into a **DynamoDB table**.
- An application can then query that table to answer things like:
  - Search objects by date
  - Total storage used by a given customer
  - List all objects with certain attributes
  - Find all objects uploaded within a date range

## Related

- [Amazon S3](../Amazon-S3/Amazon-S3.md)
- [Amazon EventBridge](../../Domain-1-Data-Ingestion-and-Transformation/Amazon-EventBridge.md)
