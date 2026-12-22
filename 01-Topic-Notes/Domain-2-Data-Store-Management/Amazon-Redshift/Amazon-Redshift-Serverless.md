# Amazon Redshift Serverless

> Part of the [Amazon Redshift](Amazon-Redshift.md) notes. RPU ranges and AI-driven scaling cross-checked against current AWS documentation - these numbers have changed noticeably since older course material was written.

## Overview

- **Automatic scaling and provisioning** - no cluster to size or manage.
- Optimizes for both cost and performance; you **pay only when queries are actually running**.
- Uses **machine learning** to maintain performance across variable, sporadic workloads.
- Great for: quick dev/test environments, ad-hoc business analysis, or any workload where usage is too spiky to justify a fixed provisioned cluster.
- You get back a serverless endpoint - connect via JDBC/ODBC, or query straight from the console's query editor.

## Getting Started

- Requires an IAM role with permission to manage the service:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "redshift-serverless:*",
      "Resource": "*"
    }
  ]
}
```

- At setup, you define: database name, admin user credentials, VPC, encryption settings (AWS-owned KMS key by default), and audit logging.
- After creation, you can still manage snapshots and recovery points.

## Resource Scaling - Redshift Processing Units (RPUs)

- Capacity is measured in **Redshift Processing Units (RPUs)**; **1 RPU = 16 GB of memory**.
- You pay for **RPU-hours** (billed per second) plus storage.

**Base capacity:**

- Default base capacity: **128 RPUs**.
- Adjustable from **4 RPUs up to 512 RPUs** in most Regions (scaling in steps: 4->8 in steps of 4, then 8->512 in steps of 8).
- An **expanded maximum of 1024 RPUs** is available in a subset of Regions (e.g. US East N. Virginia, US East Ohio, US West Oregon, Europe Ireland, Europe Frankfurt) - scaling from 512->1024 in steps of 32.
- The **4 RPU** entry tier is aimed at small workloads: up to 32 TB of managed storage, a recommended max of ~100 columns per table, and 64 GB of memory. Once a workload scales above 4 RPUs, it won't automatically scale back down to 4.

> **Example:** a small dev/test warehouse with under 32TB of data might run fine at the 4-RPU floor. A production warehouse with complex joins across wide tables, or over 128TB of data, needs a base capacity of 32+ RPUs just to have enough memory headroom.

**Max RPUs:**

- You can also set a **usage limit (max RPUs)** to cap costs, or raise it to allow more throughput during bursts.

## AI-Driven Scaling and Optimization

A newer capability that goes beyond simple auto-scaling:

- Automatically scales RPUs in response to **data growth and query complexity**, aiming to hit a **price-performance target** you choose - not just "scale when busy."
- Configurable via a **price-performance slider**:
  - **Optimizes for cost** - scales up only when it will likely reduce total cost; scales down aggressively.
  - **Balanced** (default) - trades off cost and performance.
  - **Optimizes for performance** - scales aggressively for speed, potentially at higher cost.
- Learns from your workload history over time - AWS recommends monitoring for **1-3 days** after changing the setting before judging its effect.
- Works within the **8-512 RPU** range; not recommended below or above that band.

> **Exam tip:** this is a genuinely newer feature - if a question describes wanting Redshift Serverless to automatically balance cost vs. performance based on a target you set (rather than a fixed capacity), that's **AI-driven scaling and optimization**, not just "auto-scaling."

## Monitoring

- **System views:** `SYS_QUERY_HISTORY`, `SYS_LOAD_HISTORY`, `SYS_SERVERLESS_USAGE`, and others.
- **CloudWatch Logs:** connection and user logs enabled by default; optional user activity logging under `/aws/redshift/serverless/`.
- **CloudWatch Metrics:** `QueriesCompletedPerSecond`, `QueryDuration`, `QueriesRunning`, etc. - with dimensions like database name, latency bucket (short/medium/long), query type, and stage.

```sql
-- Check how RPU capacity scaled during a specific query
SELECT * FROM sys_serverless_usage
WHERE end_time >= '2026-10-04 09:00:00'
  AND end_time <= '2026-10-04 09:05:00'
ORDER BY end_time ASC;
```

## Redshift Serverless vs. Provisioned

Serverless does everything a provisioned cluster can, **except**:

- Parameter Groups
- (Manual/Automatic) Workload Management
- AWS Partner integrations (some)
- Maintenance windows / version tracks (managed for you automatically instead)
- **No public endpoints** - must be accessed from within a VPC

> **Exam tip:** "Spiky/unpredictable analytics workload, want zero cluster management, pay only when querying" -> **Redshift Serverless**. "Need fine-grained WLM queue control, predictable steady-state workload, or a public endpoint" -> **Provisioned Redshift**.

## Related

- [Amazon Redshift](Amazon-Redshift.md)
- [Workload Management & Scaling](Amazon-Redshift-Workload-Management-and-Scaling.md)
