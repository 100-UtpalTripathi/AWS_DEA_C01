# Amazon SNS & SQS

## Overview

- Both **decouple** producers from consumers, but in different shapes:
  - **SQS** = a **queue** - one message is delivered to (and consumed by) **one** consumer. Pull-based.
  - **SNS** = **pub/sub** - one message is pushed to **every** subscriber of a topic. Push-based, fan-out.
- They're frequently used **together**: SNS fans a message out to multiple SQS queues (and other subscriber types) at once.

## Amazon SQS

### Producing Messages

- Define the **message body** (up to the size limit).
- Optionally add **message attributes** (metadata - up to 10 per message).
- Optionally set a **delay delivery** (0 seconds to 15 minutes).
- Get back a **message ID** and an **MD5 hash of the body**.

### Consuming Messages

1. Consumer **polls** SQS (can receive up to **10 messages per call**).
2. Processes the message within the **visibility timeout** (default 30s, 0s-12h range).
3. **Deletes** the message using its **message ID + receipt handle**.

### Standard vs. FIFO Queues

| Criteria | Standard Queue | FIFO Queue |
|---|---|---|
| Ordering | Best-effort only | Strict, by **Message Group ID** |
| Delivery | At-least-once (occasional duplicates) | Exactly-once (within the dedup window) |
| Throughput | Nearly unlimited API calls/sec | 300 msg/s per action without batching, 3,000 msg/s with batching (**high throughput mode** raises this well beyond 3,000 - see Correction below) |
| Deduplication | None - app must handle it | 5-minute dedup window, via `MessageDeduplicationId` or content-based dedup |
| Queue name | Any | Must end in **`.fifo`** |
| Regional availability | All regions | Not available in every region |

> **Correction:** the source slide states FIFO high-throughput mode tops out at "30,000 msg/s." Per current AWS docs, high-throughput FIFO limits are **region-dependent and much higher**: up to 70,000 TPS per API action (700,000 msg/s batched) in US East (N. Virginia), US West (Oregon), and Europe (Ireland); lower in other regions, down to a default of 2,400 TPS (24,000 msg/s batched) elsewhere. The exam-safe takeaway: standard FIFO is 300/3,000 msg/s; **enabling high throughput mode** raises this substantially, with the exact ceiling varying by region - don't memorize "30,000" as a hard cap.

### SQS Extended Client

- Message body is capped at **1,048,576 bytes (1 MiB)**.
- To send larger payloads: the **SQS Extended Client Library** (Java/Python) sends a small pointer message through SQS while the actual payload lands in **S3** - consumer retrieves it from S3 transparently. Max payload via this pattern: **2 GB**.

### Dead Letter Queue (DLQ) & Redrive

- If a consumer fails to process a message within its visibility timeout, the message goes **back to the queue**.
- After a configured **`maxReceiveCount`** threshold, the message moves to a **Dead Letter Queue** instead - useful for isolating poison-pill messages for debugging.
- A FIFO queue's DLQ must also be FIFO; a Standard queue's DLQ must also be Standard.
- **Redrive to source**: once the bug is fixed, replay messages from the DLQ back into the original (or any) queue in batches, without custom code.
- Set a generous retention (e.g. 14 days) on the DLQ so messages don't expire before you get to them.

### SQS Limits & Quotas

| Limit | Value |
|---|---|
| Max message size | 1,048,576 bytes (1 MiB); larger via Extended Client (2 GB) |
| Message retention | 60 seconds min, **4 days default**, 14 days max |
| Batch request size | 10 messages max |
| In-flight (unacknowledged) messages | 120,000 for standard queues |
| Message content | XML, JSON, or unformatted text |
| Pricing | Pay per API request + data transfer - no charge for idle queues |

### SQS Security

- **In transit**: HTTPS endpoint.
- **At rest**: optional **SSE** via **KMS** (default AWS-managed key or a customer-managed key); SSE only encrypts the **body**, not metadata (message ID, timestamp, attributes).
- **Access control**: IAM policy for the caller, plus an **SQS queue access policy** for finer-grained control (source IP, time window, cross-account access).
- **Client-side encryption** is **not built in** - if you need it, you implement and manage it yourself (unlike SSE, which SQS handles for you).
- **VPC Endpoint**: provided through an **Interface** endpoint (same type as Kinesis) - see [Amazon VPC - Connectivity and Endpoints](../Domain-4-Data-Security-and-Governance/Amazon-VPC-Networking/Amazon-VPC-Connectivity-and-Endpoints.md#vpc-endpoints-gateway-vs-interface) for the Gateway-vs-Interface distinction across services.

## Amazon SNS

### How SNS Works

- A producer publishes **once** to an **SNS topic**; every **subscription** on that topic receives a copy.
- Subscriber types: **SQS**, **Lambda**, **Kinesis Data Firehose**, **HTTP(S) endpoints**, **SMS**, **mobile push notifications**, **email**.
- Works with mobile push platforms: Google GCM/FCM, Apple APNS, Amazon ADM.

### Publishing to SNS

- **Topic publish** (standard SDK flow): create a topic -> create one or more subscriptions -> publish to the topic.
- **Direct publish** (mobile apps): create a platform application -> create a platform endpoint -> publish directly to that endpoint.

### SNS Integrates Natively With Many AWS Services

Many AWS services can publish straight to an SNS topic without any glue code: **CloudWatch Alarms**, **S3 Bucket Events**, **Auto Scaling Group notifications**, **CloudFormation state changes**, **AWS Budgets**, **Lambda**, **AWS DMS** (new replication events), **DynamoDB**, **RDS Events**, and more.

### SNS Security

- **Encryption**: in-flight (HTTPS API), at-rest (KMS keys), or client-side (caller encrypts/decrypts itself).
- **Access control**: IAM policies regulate who can call the SNS API; **SNS access policies** (similar to S3 bucket policies) handle cross-account access and let other services (e.g. S3) publish to a topic.

### SNS Message Filtering

- A subscriber without a **filter policy** receives **every** message published to the topic.
- A **filter policy** is a JSON document that narrows which messages a specific subscription receives.
- **Filter policy scope** determines what gets matched: **`MessageAttributes`** (the default - filters on message metadata) or **`MessageBody`** (filters directly on the JSON payload, if the body is well-formed JSON) - a detail worth knowing beyond "filtering exists."

### SNS FIFO Topics

- FIFO = ordering of messages in the topic, mirroring SQS FIFO semantics.
- **Ordering**: by **Message Group ID** - all messages in the same group stay ordered.
- **Deduplication**: via `MessageDeduplicationId` or content-based dedup, same 5-minute window as SQS FIFO.
- **Throughput**: same ceiling as SQS FIFO (300/3,000 msg/s baseline, higher with high throughput mode).

> **Correction:** the source slide states an SNS FIFO topic "can have SQS Standard and FIFO queues as subscribers." Per current AWS docs, this is wrong - **an SNS FIFO topic only supports FIFO SQS queues as subscribers**. A standard queue can't preserve the ordering/dedup guarantees SNS FIFO provides, so AWS doesn't allow that pairing at all.

### SNS Quotas Worth Knowing

| Resource | Standard | FIFO |
|---|---|---|
| Topics per account | 100,000 | 1,000 |
| Subscriptions per topic | 12,500,000 | 100 |
| Max message size | 256 KiB by default (raisable to 1 MiB via the topic's `MaximumMessageSize` attribute); 2 GB via the SNS Extended Client Library |

> **Exam tip:** FIFO topics are dramatically more constrained than Standard on subscription count (100 vs. 12.5M) - a scenario needing massive fan-out (thousands of subscribers) with ordering requirements is a contradiction worth spotting; FIFO trades fan-out scale for strict ordering.

## Architecture Patterns

### SNS + SQS Fan-Out

- Publish **once** to an SNS topic; **every** subscribed SQS queue receives its own copy.
- Fully decoupled, no data loss - each queue gets data persistence, delayed processing, and independent retries.
- New subscribers (more SQS queues) can be added over time without touching the producer.
- The SQS **queue access policy** must explicitly allow the SNS topic to write to it.

> **Exam tip:** "need the same event delivered to several independent downstream systems, each processing at its own pace, with retry/durability" -> **SNS + SQS fan-out**, not multiple direct SNS->Lambda subscriptions (which lack SQS's buffering/retry semantics).

### S3 Events to Multiple Queues (Fan-Out)

- S3 event notifications support only **one rule** per (event type, prefix) combination natively.
- To deliver the same S3 event to **multiple** SQS queues, insert an **SNS topic** between S3 and the queues (S3 -> SNS -> multiple SQS queues) - the standard fan-out workaround.

### SNS -> Kinesis Data Firehose -> S3

- SNS can publish directly to a **Kinesis Data Firehose** delivery stream, which then lands the data in **any Firehose-supported destination** (S3, Redshift, OpenSearch, etc.) - useful for archiving/batching SNS traffic without writing a dedicated consumer.

### SNS FIFO + SQS FIFO Fan-Out

- Same fan-out pattern as above, but when you need **ordering and deduplication preserved all the way through** to multiple consumers - requires FIFO on both the topic and every subscribing queue (see Correction above).

## Kinesis Data Streams vs. Kinesis Data Firehose vs. SQS vs. SNS - Decoupling & Messaging Options

The core "how do I move data between two decoupled components" cluster - picking wrong here is one of the most common exam traps.

| Criteria | Kinesis Data Streams | Kinesis Data Firehose | SQS Standard | SQS FIFO | SNS |
|---|---|---|---|---|---|
| Pattern | Replayable stream | Managed delivery pipe | Queue (1:1 per message) | Queue (1:1, ordered) | Pub/sub (1:many) |
| Consumption model | **Multiple independent consumers** can replay the same data | One destination, no replay | One application drains the queue | One application drains the queue | **Every** subscriber gets every message |
| Ordering | Preserved **per shard/key**, even across replays | None | Best-effort only | **Strict**, per Message Group ID | None (Standard) / per group (FIFO) |
| Delivery guarantee | At-least-once | At-least-once | At-least-once | Exactly-once | At-least-once (Standard) / Exactly-once (FIFO) |
| Data retention / replay | 1-365 days, replayable | None - delivers and forgets | 14 days max, consumed-and-gone | 14 days max, consumed-and-gone | No retention - must have a subscriber to receive it |
| Scaling | Provisioned (1 MB/s producer, 2 MB/s consumer **per shard**) or On-Demand | No limit | Nearly unlimited | 300/3,000 msg/s baseline (higher with high throughput mode) | Region-dependent (1,500-30,000 msg/s per account) |
| Max record/message size | 1 MB | 128 MB at destination | 1,024 KB (more via Extended Client) | 1,024 KB (more via Extended Client) | 256 KB default (1 MB raised, 2 GB via Extended Client) |
| Needs consumer/producer code? | Yes | No | Yes (poll + delete) | Yes (poll + delete) | No (push-based) |

> **Exam tip:** ask these questions in order - *"does more than one application need to independently re-read the same data?"* -> only **Kinesis Data Streams** supports true replay for multiple independent consumers. *"Is this one producer needing to reach many different subscriber types (SQS, Lambda, email, SMS) at once?"* -> **SNS**. *"Is this a simple one-message-one-consumer handoff that needs buffering/retry?"* -> **SQS**. *"Just need to land streaming data into S3/Redshift/OpenSearch with zero consumer code?"* -> **Firehose**.

### Use Cases

| Service | Typical Use Cases |
|---|---|
| **SQS** | Order processing, image processing, buffering/batching for later processing, request offloading, auto-scaling consumer fleets off queue depth |
| **Kinesis Data Streams** | Fast log/event collection, real-time metrics/reports, mobile data capture, real-time analytics, gaming data feeds, IoT data feeds, complex stream processing |

> **Exam tip:** SQS can drive **Auto Scaling** directly through a CloudWatch alarm on queue depth (`ApproximateNumberOfMessagesVisible`) - a classic "scale consumers based on backlog" pattern.

## Exam Tips / Gotchas

- "One message, one consumer, needs durability/retry/buffering" -> **SQS**. "One message, many independent subscribers of different types" -> **SNS**. "Many independent consumers need to replay the same ordered data" -> **Kinesis Data Streams**.
- SQS is **pull-based** (consumers poll); SNS is **push-based** (SNS delivers to subscribers). This is the single fastest way to eliminate wrong answers on "which decouples X from Y" scenarios.
- FIFO (both SQS and SNS) trades throughput and scale (SNS: 100 subscribers vs. 12.5M) for strict ordering and exactly-once delivery - only reach for it when the scenario explicitly needs ordering or no duplicates.
- SQS SSE only encrypts the **message body** - metadata (ID, timestamp, attributes) stays unencrypted regardless.
- An SNS FIFO topic can **only** fan out to FIFO SQS queues, never Standard queues.

## Related

- [Amazon Kinesis Data Streams](../Domain-1-Data-Ingestion-and-Transformation/Amazon-Kinesis-Data-Streams/Amazon-Kinesis-Data-Streams.md)
- [Kinesis Operations and Troubleshooting](../Domain-1-Data-Ingestion-and-Transformation/Amazon-Kinesis-Data-Streams/Kinesis-Operations-and-Troubleshooting.md)
- [Amazon Kinesis Data Firehose](../Domain-1-Data-Ingestion-and-Transformation/Amazon-Kinesis-Data-Firehose.md)
- [Amazon EventBridge](../Domain-1-Data-Ingestion-and-Transformation/Amazon-EventBridge.md)
- [AWS Step Functions](../Domain-1-Data-Ingestion-and-Transformation/AWS-Step-Functions.md)
- [AWS KMS](../Domain-4-Data-Security-and-Governance/AWS-KMS.md)
