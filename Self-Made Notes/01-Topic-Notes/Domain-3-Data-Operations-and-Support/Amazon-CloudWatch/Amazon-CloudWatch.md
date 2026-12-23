# Amazon CloudWatch

## Overview

- **CloudWatch provides metrics for every AWS service** - the default, built-in monitoring layer underneath almost everything else in this vault.
- **Metric**: a variable to monitor (`CPUUtilization`, `NetworkIn`, etc.).
- Metrics belong to **Namespaces** (one per service, e.g. `AWS/EC2`).
- **Dimension**: an attribute of a metric (instance ID, environment, etc.) - up to **30 dimensions per metric**.
- Metrics carry **timestamps**.
- Can build **CloudWatch Dashboards** to visualize metrics.
- Can create **Custom Metrics** for anything not published by default - e.g. **RAM usage**, which is **not** one of EC2's out-of-the-box metrics (see [CloudWatch Logs - Unified Agent](Amazon-CloudWatch-Logs.md#cloudwatch-unified-agent---metrics) for how to actually collect it).

Deeper dive: [CloudWatch Logs](Amazon-CloudWatch-Logs.md) - log groups/streams, Logs Insights, subscriptions, agents.

## CloudWatch Metric Streams

- Continually streams CloudWatch metrics to a destination, with **near-real-time delivery and low latency**.
- Destination: **Kinesis Data Firehose** (then on to Firehose's own destinations - S3, Redshift, OpenSearch, or queryable via Athena), or directly to a **3rd-party provider** (Datadog, Dynatrace, New Relic, Splunk, Sumo Logic).
- Can **filter** to stream only a subset of metrics, instead of everything.

```
CloudWatch Metrics --(near-real-time stream)--> Kinesis Data Firehose --> S3 / Redshift / OpenSearch / Athena
                                              --> 3rd-party (Datadog, Dynatrace, New Relic, Splunk, Sumo Logic)
```

> **Exam tip:** "continuously stream metrics into a 3rd-party observability platform, near-real-time" -> **CloudWatch Metric Streams**, not a scheduled export - this is the push-based, low-latency option, distinct from pulling metrics via the API on a schedule.

## CloudWatch Alarms

- Trigger **notifications** based on a metric crossing a threshold - supports sampling, percentage, max, min, and more.
- **Alarm States**: `OK`, `INSUFFICIENT_DATA`, `ALARM`.
- **Period**: length of time (in seconds) over which the metric is evaluated.
  - **High-resolution custom metrics** support periods of **10 seconds, 30 seconds, or multiples of 60 seconds**.

### Alarm Targets

| Target | What Happens |
|---|---|
| **EC2 Instance action** | Stop, Terminate, Reboot, or **Recover** the instance |
| **Auto Scaling action** | Trigger a scaling policy |
| **Amazon SNS** | Send a notification - from there, fan out to virtually anything (email, Lambda, SQS, etc.) |

### Composite Alarms

- A regular CloudWatch Alarm watches **one metric**. A **Composite Alarm** watches the **states of multiple other alarms**, combined with **AND/OR** logic.
- Reduces **"alarm noise"** - e.g. only page someone when **both** high CPU **and** high IOPS alarms are simultaneously in `ALARM`, instead of firing twice for what's really one incident.

```
CW Alarm A (monitor CPU)  --ALARM--\
                                     +--> Composite Alarm (AND) --> Amazon SNS --> trigger
CW Alarm B (monitor IOPS) --ALARM--/
```

> **Exam tip:** "too many separate alarms firing for what's really one underlying problem" -> **Composite Alarms**, combining the root alarms with AND/OR to produce one meaningful signal.

### EC2 Instance Recovery

- Triggered by a **`StatusCheckFailed_System`** alarm.
- Three distinct status checks:
  - **Instance status** - checks the EC2 VM itself.
  - **System status** - checks the **underlying hardware**.
  - **Attached EBS status** - checks attached EBS volumes.
- On recovery, the instance keeps its **Private IP, Public IP, Elastic IP, metadata, and placement group** - it's restored to equivalent (not identical) underlying hardware, with everything the application depends on preserved.

> **Exam tip:** "underlying hardware failed, need the instance automatically restored with the same IPs and metadata" -> a CloudWatch Alarm on **`StatusCheckFailed_System`**, targeting **EC2 Instance Recovery** - this is specifically a **system**-level failure response, not something triggered by an instance-level OS issue.

### Alarms from Logs, and Testing

- Alarms can be created based on **CloudWatch Logs Metric Filters** (see [CloudWatch Logs](Amazon-CloudWatch-Logs.md)) - turning a pattern match inside log data into a first-class metric you can alarm on.
- To test an alarm/notification pipeline without waiting for a real threshold breach, force the state via CLI:

```bash
aws cloudwatch set-alarm-state --alarm-name "myalarm" \
  --state-value ALARM --state-reason "testing purposes"
```

## CloudWatch vs. CloudTrail vs. AWS Config

The exam's favorite "which observability/governance tool" trio - each answers a fundamentally different question about your AWS environment.

| Criteria | CloudWatch | CloudTrail | AWS Config |
|---|---|---|---|
| Answers | **"How is it performing?"** - metrics, logs, dashboards, alerting | **"Who did what, when?"** - a record of API calls | **"What does it look like now, and how did it get that way?"** - configuration + compliance over time |
| Core unit | Metrics, Logs, Alarms | Events (API calls) | Configuration Items, Rules |
| Scope | Per-Region (dashboards/alarms), though cross-Region aggregation is possible | **Global service** (a trail can cover all Regions) | **Per-Region** (aggregatable across Regions/accounts) |
| Typical question it answers | "Is CPU utilization spiking?" | "Who deleted this resource, and when?" | "Is this Security Group compliant? How did its rules change over time?" |

### Worked Example: An Elastic Load Balancer

- **CloudWatch**: monitor the "incoming connections" metric; visualize error codes as a % over time; build a dashboard for overall LB performance.
- **Config**: track Security Group rule changes for the LB; track configuration drift; ensure an SSL certificate is **always** attached (a compliance rule).
- **CloudTrail**: track **who** made API calls that changed the LB's configuration.

> **Exam tip:** this trio shows up constantly as "a resource changed/broke/was deleted - which service tells you X?" - **performance/metrics** -> CloudWatch. **Who made the API call** -> CloudTrail. **What the configuration looked like at a point in time, and whether it's compliant** -> Config. If a resource is unexpectedly deleted, **investigate CloudTrail first** to find out who/what did it.

Full detail on CloudTrail and Config: [AWS CloudTrail](../AWS-CloudTrail.md), [AWS Config](../AWS-Config.md).

## Exam Tips / Gotchas

- **Custom Metrics** are required for anything not published by default - **RAM is the classic example**, since EC2's out-of-the-box metrics only cover disk, CPU, and network at a high level.
- **Metric Streams** = continuous, near-real-time, push-based delivery to Firehose/3rd parties - don't confuse with a one-time or scheduled export.
- **Composite Alarms** exist specifically to cut down on alarm noise from correlated root causes - a strong signal when a question describes "too many pages for one real incident."
- **EC2 Instance Recovery** preserves IP addresses, metadata, and placement group - it's a like-for-like replacement at the hardware level, not a fresh instance.

## Related

- [CloudWatch Logs](Amazon-CloudWatch-Logs.md)
- [AWS CloudTrail](../AWS-CloudTrail.md)
- [AWS Config](../AWS-Config.md)
- [Amazon Managed Grafana](../Amazon-Managed-Grafana.md)
- [Amazon Kinesis Data Firehose](../../Domain-1-Data-Ingestion-and-Transformation/Amazon-Kinesis-Data-Firehose.md)
- [Amazon SNS & SQS](../Amazon-SNS-SQS.md)
