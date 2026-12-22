# Amazon Kinesis Data Streams

## Overview

```
Producers --(Record: Partition Key + Data Blob, up to 1MB)--> Kinesis Data Streams (Shard 1..N) --(Record + Sequence No.)--> Consumers
                                                                                                        Apps (KCL, SDK), Lambda, Firehose, Data Analytics
```

- A **stream is made of shards**; you can scale the number of shards.
- Each shard: **1 MB/s or 1,000 msg/s in**; **2 MB/s out**, either **shared across all consumers** (classic) or **2 MB/s per consumer** (enhanced fan-out).
- **Retention: 1 to 365 days** - this is what enables **replay** of data, unlike a typical queue.
- **Immutable**: once a record is inserted, it **cannot be deleted**.
- **Ordering**: records sharing the same **partition key** always land on the **same shard**, preserving order within that key.
- Deeper dives live in their own notes:
  - [Kinesis Producers and Consumers](Kinesis-Producers-and-Consumers.md) - SDK, KPL, Kinesis Agent, KCL, Connector Library, Lambda, Enhanced Fan-Out
  - [Kinesis Operations and Troubleshooting](Kinesis-Operations-and-Troubleshooting.md) - shard splitting/merging, scaling limits, duplicate handling, troubleshooting producers/consumers

## Capacity Modes

| Criteria | Provisioned Mode | On-Demand Mode |
|---|---|---|
| Shard count | You choose it, scale manually or via API | No need to provision/manage capacity |
| Default throughput | Per shard: 1 MB/s in, 2 MB/s out | 4 MB/s in or 4,000 records/s, stream-wide default |
| Scaling | Manual (or scripted - see Auto Scaling) | **Automatic**, based on observed peak throughput over the **last 30 days** |
| Billing | Per **shard provisioned, per hour** | Per **stream, per hour**, plus **data in/out per GB** |

> **Exam tip:** "unpredictable or spiky throughput, don't want to manage shard count" -> **On-Demand**. "steady, well-understood throughput, want tightest cost control" -> **Provisioned**.

## Security

- **IAM policies** control access/authorization.
- **Encryption in flight**: HTTPS endpoints.
- **Encryption at rest**: KMS.
- **Client-side encryption/decryption** can be implemented manually (harder - Kinesis doesn't do this for you).
- **VPC Endpoints** (Interface type) available, so EC2 instances in a private subnet can reach Kinesis without leaving the VPC.
- **CloudTrail** monitors API calls made against the service.
- **KCL consumers** need their own **read/write access to a DynamoDB table** - KCL uses DynamoDB to track shard checkpoints/leases, so the consumer's IAM role must grant that access in addition to Kinesis permissions.
- **DDoS protection**: Kinesis is **not** one of AWS Shield's protected resource types (Shield only covers EC2, ELB, CloudFront, Global Accelerator, Route 53) - there's no way to attach Shield to a Kinesis stream directly. To DDoS-harden an ingestion pipeline, front it with a **Shield Advanced + WAF-protected Application Load Balancer**, which then forwards into Kinesis. See [AWS Shield - Shield Only Covers Its Named Resource List](../../Domain-4-Data-Security-and-Governance/AWS-Shield.md#shield-only-covers-its-named-resource-list---what-about-everything-else) for the full pattern.

```
EC2 Instance (private subnet) --HTTPS--> VPC Endpoint --HTTPS--> Kinesis Data Stream (encrypted at rest)
```

## Exam Tips / Gotchas

- Retention tops out at **365 days** - long enough for real replay/reprocessing scenarios, but Kinesis is not meant as permanent storage.
- Data is **immutable** - there's no "delete a record" operation; expiry is retention-based only.
- Partition key choice directly determines **both ordering and shard distribution** - a bad key creates a "hot shard."

## Related

- [Kinesis Producers and Consumers](Kinesis-Producers-and-Consumers.md)
- [Kinesis Operations and Troubleshooting](Kinesis-Operations-and-Troubleshooting.md)
- [Amazon Kinesis Data Firehose](../Amazon-Kinesis-Data-Firehose.md)
- [Amazon Kinesis Data Analytics / Managed Service for Apache Flink](../Amazon-Kinesis-Data-Analytics.md)
- [Amazon MSK](../Amazon-MSK.md)
- [AWS Lambda](../Compute/AWS-Lambda.md)
- [Amazon SNS & SQS](../../Domain-3-Data-Operations-and-Support/Amazon-SNS-SQS.md) - queue/pub-sub alternatives when replay across independent consumers isn't needed
