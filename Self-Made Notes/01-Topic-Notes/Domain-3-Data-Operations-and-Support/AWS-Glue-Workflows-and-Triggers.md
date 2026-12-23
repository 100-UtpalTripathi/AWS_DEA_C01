# AWS Glue Workflows and Triggers

## Overview

- A **Glue Workflow** designs **multi-job, multi-crawler ETL processes** that run together as one orchestrated unit.
- Created from an **AWS Glue blueprint**, from the console, or via the API.
- Scope: **only for orchestrating Glue operations** - crawlers and jobs within Glue itself, not a general-purpose orchestrator (for that, see Step Functions or MWAA).

```
Trigger (schedule/on-demand/event) --> Job/Crawler --> Condition (ALL succeeded) --> Job/Crawler --> ...
```

## Workflow Triggers

Triggers **start** jobs or crawlers within a workflow, or **fire when** a job/crawler completes - the mechanism that chains workflow steps together.

| Trigger Type | Behavior |
|---|---|
| **Schedule** | Based on a **cron expression** |
| **On demand** | Manually started |
| **EventBridge events** | Starts on a **single event** or a **batch of events** (e.g. arrival of a new object in S3) |

**EventBridge batch conditions** (optional, for batching multiple events into one trigger):

- **Batch size** - number of events to accumulate before triggering.
- **Batch window** - trigger within X seconds regardless of batch size; **default 15 minutes**.

> **Exam tip:** "new files land in S3 sporadically, want to batch several arrivals together before kicking off an ETL run" -> **EventBridge trigger with batch size/batch window conditions**, not a tight cron schedule.

## Exam Tips / Gotchas

- Glue Workflows orchestrate **Glue jobs and crawlers only** - if the pipeline spans non-Glue services too, reach for Step Functions or MWAA instead.
- A trigger can be chained off **job/crawler completion**, not just a clock or an event - this is how multi-step workflows (crawl -> transform -> crawl again) get built.

## Orchestration Options: Where This Fits

Glue Workflows is the narrowest of four overlapping orchestration services - see the full [Step Functions vs. Glue Workflows & Triggers vs. MWAA vs. EventBridge](../Domain-1-Data-Ingestion-and-Transformation/AWS-Step-Functions.md#orchestration-options-step-functions-vs-aws-glue-workflows--triggers-vs-amazon-mwaa-vs-amazon-eventbridge) comparison for the full decision guide.

## Related

- [AWS Glue](../Domain-1-Data-Ingestion-and-Transformation/AWS-Glue/AWS-Glue.md)
- [AWS Glue ETL](../Domain-1-Data-Ingestion-and-Transformation/AWS-Glue/AWS-Glue-ETL.md)
- [Amazon EventBridge](../Domain-1-Data-Ingestion-and-Transformation/Amazon-EventBridge.md)
- [AWS Step Functions](../Domain-1-Data-Ingestion-and-Transformation/AWS-Step-Functions.md)
- [Amazon Managed Workflows for Apache Airflow (MWAA)](Amazon-MWAA.md)
