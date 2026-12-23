# Amazon Kinesis Data Firehose

## Overview

- **Fully managed** delivery service - **no administration**, no consumer code to write.
- **Near real-time**, not real-time: data is buffered (by time and/or size) before delivery; buffering can optionally be disabled.
- **Automatic scaling.**
- **Spark and KCL do NOT read from Firehose** - Firehose is a one-way delivery pipe to a destination, not a stream you can attach custom consumers to.

```
Producers (apps, Kinesis Data Streams, CloudWatch Logs/Events, AWS IoT, SDK, Kinesis Agent)
      |
      v
Kinesis Data Firehose --(optional Lambda transform)--> AWS: S3, Redshift (via COPY through S3), OpenSearch
                                                     --> 3rd-party: Datadog, Splunk, New Relic, MongoDB
                                                     --> Custom: HTTP Endpoint
      |
      v
S3 backup bucket (all records, or just failed ones)
```

## Key Features

- **Data transformation** via an **AWS Lambda** function (e.g. CSV -> JSON); several blueprint templates are provided to start from.
- **Format conversion**: JSON -> **Parquet / ORC**, but **only when the destination is S3**.
- **Compression** (when the destination is S3): **GZIP, ZIP, SNAPPY**. If the data is *further* loaded into Redshift, **only GZIP** is supported.
- **Source records, transformation failures, and delivery failures** can all be routed to a separate S3 bucket for inspection/replay.
- **Billing**: pay for the volume of data that flows **through** Firehose.

## Buffer Sizing

- Firehose accumulates records in a **buffer**, flushed on whichever of two rules triggers first:
  - **Buffer size** (e.g. 32 MB) - flush once reached.
  - **Buffer time** (e.g. 2 minutes) - flush once reached, regardless of size.
- Firehose can **automatically increase buffer size** to keep up with higher throughput.
  - **High throughput** -> the **size** rule tends to trigger the flush.
  - **Low throughput** -> the **time** rule tends to trigger the flush.

> **Exam tip:** a low-volume stream will still get delivered within the buffer-time window even if it never hits the size threshold - Firehose never waits indefinitely for the buffer to fill.

## Kinesis Data Streams vs. Firehose

| Criteria | Kinesis Data Streams | Kinesis Data Firehose |
|---|---|---|
| Code required | Yes - you write producer/consumer code | No - fully managed delivery |
| Latency | Real-time: ~200ms (classic), ~70ms (enhanced fan-out) | **Near** real-time (buffer-based) |
| Capacity | On-Demand or Provisioned | Automatic scaling, no capacity to manage |
| Storage | **1 to 365 days**, replayable, supports multiple independent consumers | **No data storage** - it's a delivery pipe, not a store |
| Destinations | Custom (via your consumer code), or Lambda/Firehose/Data Analytics as managed consumers | S3, Redshift, OpenSearch, Splunk, and other built-in destinations |
| Typical use | Need custom processing logic, replay, or multiple consumer apps reading the same data | Just need data delivered to S3/Redshift/OpenSearch/Splunk, transformed in flight if needed |

> **Exam tip:** "need to replay data, or have multiple independent applications consume the same stream" -> **Kinesis Data Streams**. "just need data landed in S3/Redshift/OpenSearch with minimal setup, no custom consumer code" -> **Firehose**. A classic combo: use Lambda on a Kinesis Data Streams consumer to push into OpenSearch in real time, where latency truly matters; use Firehose when "near" real-time is good enough.

## Security

- **IAM roles** attached to the delivery stream, so Firehose can deliver to its destinations - **S3, OpenSearch, Redshift, Splunk**, etc.
- **Server-side encryption** of the delivery stream itself via **KMS**.
- **VPC Endpoints** (Interface type) available for private access, without traversing the public internet.

## Exam Tips / Gotchas

- Firehose **cannot be read by Spark or KCL** - if a question needs a Spark/KCL consumer, the source must be Kinesis Data Streams, not Firehose.
- Parquet/ORC conversion only applies when the **target is S3**.
- Redshift loading via Firehose actually goes **through an S3 staging step** (`COPY` command), not a direct write.

## Related

- [Amazon Kinesis Data Streams](Amazon-Kinesis-Data-Streams/Amazon-Kinesis-Data-Streams.md)
- [Amazon Kinesis Data Analytics / Managed Service for Apache Flink](Amazon-Kinesis-Data-Analytics.md)
- [Amazon Redshift](../Domain-2-Data-Store-Management/Amazon-Redshift/Amazon-Redshift.md)
- [Amazon OpenSearch Service](../Domain-2-Data-Store-Management/Amazon-OpenSearch-Service/Amazon-OpenSearch-Service.md)
- [AWS Lambda](Compute/AWS-Lambda.md)
- [Amazon SNS & SQS](../Domain-3-Data-Operations-and-Support/Amazon-SNS-SQS.md) - SNS can publish directly into a Firehose delivery stream
