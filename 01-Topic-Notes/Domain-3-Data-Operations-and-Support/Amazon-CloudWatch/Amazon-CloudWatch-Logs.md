# CloudWatch Logs

> Part of [Amazon CloudWatch](Amazon-CloudWatch.md).

## Log Groups and Log Streams

- **Log Group**: an arbitrary name, usually representing one application.
- **Log Stream**: instances within that application - individual log files, containers, etc.
- **Log expiration policies**: configurable per group, from **never expire** up to **10 years**.
- **Encrypted by default**; optionally set up **KMS-based encryption** with your own key instead.

## Log Sources

Logs reach CloudWatch Logs from a wide range of places:

- **SDK**, the **CloudWatch Logs Agent**, or the **CloudWatch Unified Agent**.
- **Elastic Beanstalk** - collects logs from the application automatically.
- **ECS** - collects logs from containers.
- **AWS Lambda** - collects function logs.
- **VPC Flow Logs** - VPC-specific network traffic logs.
- **API Gateway**.
- **CloudTrail**, based on a filter.
- **Route 53** - logs DNS queries.

## CloudWatch Logs Insights

- **Search and analyze** log data already stored in CloudWatch Logs - e.g. find a specific IP address, or count occurrences of `"ERROR"`.
- A **purpose-built query language**, with **automatic field discovery** from AWS services and JSON log events.
- Can fetch specific fields, filter by condition, calculate aggregate statistics, sort, and limit results.
- **Saved queries** can be added to CloudWatch Dashboards.
- Can query **multiple Log Groups**, including ones in **different AWS accounts**.
- **It's a query engine, not a real-time engine** - you run a query against data that's already landed, it doesn't continuously push results.

> **Exam tip:** "search/analyze logs already in CloudWatch Logs, using a purpose-built query language, across multiple accounts" -> **Logs Insights**. If the scenario instead needs continuous, **real-time** processing of logs **as they arrive**, that's **Logs Subscriptions** (below), not Logs Insights.

## Exporting to S3

- Log data can take **up to 12 hours** to become available for export.
- The API call is **`CreateExportTask`**.
- **Not near-real-time or real-time** - if that's the requirement, use **Logs Subscriptions** instead.

> **Exam tip:** "export CloudWatch Logs to S3" sounds simple but has a hidden trap - the native **S3 Export** path (`CreateExportTask`) can lag **up to 12 hours**. Any scenario requiring near-real-time delivery to S3 needs **Subscriptions** feeding a Firehose delivery stream instead, not a direct export task.

## CloudWatch Logs Subscriptions

- Get **real-time** log events from CloudWatch Logs, for processing/analysis downstream.
- Send to **Kinesis Data Streams**, **Kinesis Data Firehose**, or **Lambda**.
- A **Subscription Filter** controls **which** log events actually get delivered to the destination.

```
CloudWatch Logs --Subscription Filter--> Kinesis Data Streams (real-time)   --> EC2 / Lambda / KDA consumers
                                      --> Kinesis Data Firehose (near real-time) --> S3 / OpenSearch / etc.
                                      --> Lambda (real-time)
```

### Cross-Account Subscriptions

- Send log events to a **Kinesis Data Stream or Firehose in a different AWS account**.
- Requires, on the **recipient** side:
  - A **Destination** (pointing at the KDS/KDF stream) with a **Destination Access Policy** authorizing the sender account.
  - An **IAM Role** that can be **assumed cross-account**, allowing `PutRecord`.
- On the **sender** side: a normal Subscription Filter, pointed at the recipient's Destination.

### Multi-Account & Multi-Region Aggregation

- The same cross-account subscription mechanism, applied at scale: **multiple accounts and Regions** each run a Subscription Filter feeding a **central Kinesis Data Stream**, which feeds **Kinesis Data Firehose**, landing near-real-time in a central **S3 bucket**.

```
Account A / Region 1 --Subscription Filter--\
Account B / Region 2 --Subscription Filter---+--> Kinesis Data Streams --> Kinesis Data Firehose --> S3 (near-real-time, centralized)
Account B / Region 3 --Subscription Filter--/
```

> **Exam tip:** "centralize logs from many AWS accounts and Regions into one place, near-real-time" -> **Cross-account/cross-Region CloudWatch Logs Subscriptions**, fan-in through a central Kinesis Data Stream -> Firehose -> S3. This is the standard reference architecture for log centralization across an AWS Organization.

## CloudWatch Logs for EC2

- **By default, EC2 instances send NO logs to CloudWatch.**
- You must run the **CloudWatch Agent** on the instance to push log files you actually want collected.
- Requires correct **IAM permissions** on the instance's role.
- The agent can also be set up on **on-premises servers**, not just EC2.

### CloudWatch Logs Agent vs. Unified Agent

| Criteria | CloudWatch Logs Agent (legacy) | CloudWatch Unified Agent |
|---|---|---|
| Can collect | **Logs only** | **Logs + system-level metrics** |
| Status | Older version | Current, recommended |
| Configuration | Per-instance | **Centralized** via **SSM Parameter Store** |

#### CloudWatch Unified Agent - Metrics

Collected directly from the Linux server/EC2 instance:

- **CPU**: active, guest, idle, system, user, steal.
- **Disk metrics**: free, used, total; **Disk I/O**: writes, reads, bytes, IOPS.
- **RAM**: free, inactive, used, total, cached.
- **Netstat**: TCP/UDP connection counts, packets, bytes.
- **Processes**: total, dead, blocked, idle, running, sleeping.
- **Swap space**: free, used, used %.

> **Exam tip:** **RAM usage is not an out-of-the-box EC2 metric** - CloudWatch's default EC2 metrics cover disk, CPU, and network at a high level only. Getting **RAM, processes, swap, or netstat** data requires installing the **CloudWatch Unified Agent** and publishing it as a **custom metric**. This single fact ("EC2 doesn't report memory usage by default") is one of the most repeated exam traps in this whole deck.

## Exam Tips / Gotchas

- **Logs Insights** = query engine over data already landed, not real-time. **Subscriptions** = real-time delivery as logs arrive. **S3 Export** = batch, up to 12-hour lag. Three different latency tiers for three different needs - match the scenario's freshness requirement to the right one.
- EC2 sends **nothing** to CloudWatch Logs without an agent explicitly installed and configured with the right IAM permissions.
- **Unified Agent > legacy Logs Agent** - metrics + logs, centralized config via SSM Parameter Store, and it's the one that can finally surface **RAM usage**.
- Cross-account/cross-Region log centralization always funnels through the same shape: **Subscription Filter -> Kinesis Data Stream -> Kinesis Data Firehose -> S3** (or another Firehose destination).

## Related

- [Amazon CloudWatch](Amazon-CloudWatch.md)
- [AWS CloudTrail](../AWS-CloudTrail.md)
- [Amazon Kinesis Data Streams](../../Domain-1-Data-Ingestion-and-Transformation/Amazon-Kinesis-Data-Streams/Amazon-Kinesis-Data-Streams.md)
- [Amazon Kinesis Data Firehose](../../Domain-1-Data-Ingestion-and-Transformation/Amazon-Kinesis-Data-Firehose.md)
- [AWS Lambda](../../Domain-1-Data-Ingestion-and-Transformation/Compute/AWS-Lambda.md)
- [SSM Parameter Store](../../Domain-4-Data-Security-and-Governance/SSM-Parameter-Store.md)
- [Amazon Athena](../Amazon-Athena/Amazon-Athena.md)
