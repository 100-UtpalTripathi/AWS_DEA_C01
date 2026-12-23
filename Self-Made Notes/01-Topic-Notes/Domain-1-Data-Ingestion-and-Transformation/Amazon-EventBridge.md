# Amazon EventBridge

*(formerly CloudWatch Events)*

## Overview

- A **serverless event bus** - connects application components by routing **events** (not by direct API calls between services).
- Two core jobs:
  - **Schedule** - cron-style, run something on a timer (e.g. "every hour").
  - **Event Pattern** - react when a service does something (e.g. "an EC2 instance changed state").
- Typical targets: trigger a **Lambda** function, send an **SQS/SNS** message, start a **Step Functions** execution, and dozens more.

```
IAM Root User Sign-in Event -> EventBridge Rule -> SNS Topic -> Email notification
Schedule (every hour)       -> EventBridge Rule -> Lambda function
```

## Event Buses

| Bus Type | Purpose |
|---|---|
| **Default event bus** | Automatically receives events from AWS services in your account |
| **Partner event bus** | Receives events from supported SaaS partners (e.g. Zendesk, Datadog) |
| **Custom event bus** | You create it, and control exactly what publishes to it |

- Event buses can be shared **cross-account** via **resource-based policies**.
- **Archive**: capture all (or filtered) events sent to a bus, indefinitely (the default) or for a set retention period (e.g. 7 days) - a bounded window is just a normal configuration choice, not a special feature.
- **Replay**: re-send archived events through the bus again - useful for reprocessing or recovering from a downstream failure. Confirmed: archived events can only be replayed to the **same source bus** they came from, so they get re-evaluated against that bus's rules again (including the same filter rule that originally triggered a target) - **without needing the original data re-uploaded**. Confirmed limits: up to **10 concurrent replays** per account/region, replayed events carry a `replay-name` tag, and a managed rule stops them from re-entering the archive.

### Pattern: S3 -> EventBridge -> Lambda, with Filtering and Replay

A common "automate on new S3 arrivals, and be able to re-run recent processing later" design:

- **S3 -> EventBridge integration** (a bucket-level toggle) sends **all** supported event types (Object Created, Object Deleted, Object Restore, etc.) to the EventBridge default bus - you do **not** choose event types at the S3 level here, unlike direct S3 Event Notifications. Filtering happens entirely downstream, in EventBridge **rules**.
- An **event pattern** (JSON) with a **prefix-match** on `detail.object.key` routes only the relevant objects to a Lambda target - e.g. `{"detail":{"object":{"key":[{"prefix":"incoming/"}]}}}`.
- An **Archive** on the same bus (e.g. 7-day retention) captures the matched events; when the team later fixes a bug in the Lambda, they **replay** the last few days of archived events back through the bus, re-triggering the same rule -> Lambda, with zero re-upload.

> **Exam tip:** "automate on new S3 arrivals AND need to re-run recent processing later" -> S3 -> EventBridge (not direct S3 Event Notifications) + an Archive with Replay. "Just react to new objects, no replay requirement" -> a direct S3 Event Notification to Lambda is simpler and sufficient. Polling (scheduled Glue/cron jobs listing the bucket) is the wrong tool whenever an event-driven trigger is available - it adds real operational overhead and needs custom tracking logic to know what's "new" since the last poll.

## Rules

- A **rule** matches incoming events against an **event pattern** (JSON) and routes matches to one or more **targets**.
- Common **sources**: EC2 (e.g. instance start), CodeBuild (e.g. failed build), S3 (e.g. object upload), Trusted Advisor (e.g. new finding), CloudTrail (any API call), or a **schedule/cron**.
- Common **targets**, grouped by role:
  - **Compute**: Lambda, AWS Batch, ECS Task
  - **Integration**: SQS, SNS, Kinesis Data Streams
  - **Orchestration**: Step Functions
  - **Maintenance**: CodePipeline, CodeBuild, SSM, EC2 Actions
- Events arrive as **JSON** (e.g. `{"version": "0", "id": "...", "detail-type": "EC2 Instance State-change Notification", ...}`).

## Resource-Based Policies

- Manage permissions on a **specific event bus** - e.g. allow or deny events arriving from another AWS account or region.
- Classic use case: **aggregate every event from an AWS Organization** into a single central account/region's event bus, so one account can monitor everything.

## Schema Registry

- EventBridge can **analyze events on a bus and infer their schema** automatically.
- Generates **code bindings** for your application so it knows in advance how an event is structured.
- Schemas are **versioned** as the underlying event shape evolves.

## EventBridge Pipes

*(launched after the source slides - not covered there, but directly relevant)*

- Built for **point-to-point integrations**: one pipe reads from **one source**, optionally **filters/enriches/transforms** the event, and delivers to **one target**.
- Common pattern: a pipe reads from a **DynamoDB Stream** (or Kinesis stream, SQS queue, MSK topic) and delivers to an **event bus**, which then fans the event out to many targets via rules.

> **Exam tip:** **event buses** are "many sources -> many targets" (routing/fan-out via rules); **Pipes** is "one source -> one target" (with built-in filter/enrich/transform) - don't confuse the two when a question asks about a single stream-to-target integration.

## EventBridge Scheduler

*(a separate, newer capability from basic schedule rules - not covered in the source slides)*

- A dedicated serverless scheduler: create, run, and manage **millions** of one-time or recurring tasks from one central service.
- Supports **cron and rate expressions** for recurring schedules, plus true **one-time invocations**.
- Adds flexible **delivery time windows**, configurable **retry limits**, and a **maximum retention time** for failed invocations - finer control than a basic schedule-type rule on an event bus.

> **Exam tip:** a simple "run this every N hours" rule on the default bus still works fine for light use; reach for **EventBridge Scheduler** specifically when a scenario mentions **millions of schedules**, **per-invocation flexible time windows**, or **fine-grained retry/retention control** on scheduled tasks.

## SNS vs. EventBridge - Event Routing/Fan-Out Options

Both can take "something happened" and deliver it to multiple downstream targets - a cross-family overlap worth distinguishing precisely.

| Criteria | Amazon SNS | Amazon EventBridge |
|---|---|---|
| How events arrive | Producer **explicitly calls `Publish`** to a topic | Native AWS service integration (90+ sources emit events automatically) **or** explicit `PutEvents`, **or** a schedule/cron |
| Filtering | Filter policies on message attributes/body, per subscription | **Event patterns** (JSON) on the full event structure, per rule - generally more expressive |
| Targets | SQS, Lambda, Kinesis Data Firehose, HTTP(S), SMS, mobile push, email | Lambda, SQS, SNS, Step Functions, Kinesis Data Streams, Batch, ECS Task, CodePipeline, and more (no SMS/email/mobile-push natively) |
| Scheduling | None - purely reactive to a publish call | **Native** cron/rate scheduling, plus the dedicated EventBridge Scheduler |
| Archive & replay | FIFO topics only (archive/replay policy) | **Any bus** - archive events and replay them later |
| Schema awareness | None | **Schema Registry** - infers and versions event schemas, generates code bindings |
| SaaS source integration | None built-in | **Partner event buses** - ingest events natively from supported SaaS partners |

> **Exam tip:** *"an AWS service's own state change should trigger something, possibly filtered by event content, possibly on a schedule"* -> **EventBridge**. *"my application needs to explicitly publish one message to many different subscriber protocols (SMS, email, SQS, Lambda) at once"* -> **SNS**. Scenarios combining both (e.g. CloudTrail root-login event -> SNS topic -> email) use **EventBridge to catch the event** and **SNS as one of its targets** to reach a human via email/SMS - they're complementary, not purely competing.

## Exam Tips / Gotchas

- EventBridge Rules route based on **event pattern matching**, not polling - the event source pushes into the bus.
- **Archive + Replay** is the feature to reach for when a scenario needs "reprocess everything that happened last Tuesday" - no need to re-engineer the producer.
- **Resource-based policies** are the answer for "aggregate events from every account in our AWS Organization into one place."
- Don't confuse the **Schema Registry** (infers/generates code for event *shape*) with a data catalog like Glue's - it's scoped entirely to EventBridge events, not general datasets.
- **Pipes** = 1 source -> 1 target with transform. **Event buses + rules** = many sources -> many targets. **Scheduler** = dedicated, large-scale cron/one-time task execution.

## Related

- [AWS Step Functions](AWS-Step-Functions.md)
- [AWS Glue Workflows and Triggers](../Domain-3-Data-Operations-and-Support/AWS-Glue-Workflows-and-Triggers.md)
- [Amazon Managed Workflows for Apache Airflow (MWAA)](../Domain-3-Data-Operations-and-Support/Amazon-MWAA.md)
- [Amazon SNS & SQS](../Domain-3-Data-Operations-and-Support/Amazon-SNS-SQS.md)
- [Amazon AppFlow](Amazon-AppFlow.md)
- [AWS Lambda](Compute/AWS-Lambda.md)
- [AWS Batch](Compute/AWS-Batch.md) - "Batch job queue" rule target, for recurring batch-cadence processing of new S3 arrivals
- [AWS Trusted Advisor](../Domain-3-Data-Operations-and-Support/AWS-Trusted-Advisor.md) - a common EventBridge source (check status changes)
- [Amazon Kinesis Data Streams](Amazon-Kinesis-Data-Streams/Amazon-Kinesis-Data-Streams.md)
