# AWS Step Functions

## Overview

- A **serverless workflow orchestrator** - design multi-step workflows as a visual, auditable **state machine**.
- Coordinates **Lambda functions, other AWS services, and third-party APIs** into a single reliable process.
- Advanced **error handling and retry** logic lives in the state machine definition itself, outside your application code.
- Full **audit history** of every workflow execution.
- Can **wait** for an arbitrary amount of time between steps (not just execute-and-move-on).
- **Max execution time** of a (Standard) state machine: **1 year**.

## State Machines and States

- A workflow is called a **state machine**, defined in **Amazon States Language (ASL)**, a JSON-based DSL.
- Each step is a **state**. State types:

| State Type | Purpose |
|---|---|
| **Task** | Does work - invokes Lambda, another AWS service, or a third-party API |
| **Choice** | Conditional branching via Choice Rules (comparisons) |
| **Wait** | Delays the state machine for a specified time |
| **Parallel** | Runs separate branches of execution concurrently |
| **Map** | Runs the same set of steps for **each item in a dataset**, in parallel - **the most relevant state to data engineering**; works over JSON arrays, S3 objects, CSV rows |
| **Pass** | Passes its input to its output, optionally transforming it - no real work done |
| **Succeed** / **Fail** | Terminal states ending the execution |

> **Exam tip:** when a question describes "process each file/record in a dataset in parallel," the answer is almost always the **Map** state - it's the state type most directly tested for data engineering scenarios.

### Map State: Inline vs. Distributed

- **Inline Map** (the classic Map state): iterates over a modestly sized array already present in the state's input (default concurrency up to 40 iterations in parallel).
- **Distributed Map**: a newer mode built for **large-scale data processing** - can iterate over **millions of items**, pulling them directly from an **S3 bucket listing, a JSON/CSV manifest, or a prefix**, with concurrency up to 10,000 parallel child executions. This is the mode for "process every object under this S3 prefix" at real data-engineering scale - not in the source slides, but directly relevant and worth knowing distinct from the basic Map state.

## Example Workflows

- **Train a Machine Learning Model** - chain data prep, training job, and evaluation steps with retries.
- **Tune a Machine Learning Model** - run hyperparameter tuning jobs with branching/parallel states.
- **Manage a Batch Job** - submit, poll, and handle success/failure of an AWS Batch job.

## Standard vs. Express Workflows

The exam-critical distinction the slides don't cover at all - choosing the wrong type for a scenario is a classic trap.

| Criteria | Standard Workflows | Express Workflows |
|---|---|---|
| Max duration | **1 year** | **5 minutes** |
| Execution semantics | **Exactly-once** | Asynchronous: **at-least-once**; Synchronous: **at-most-once** |
| Pricing | Per **state transition** | Per **execution count + duration + memory consumed** |
| Execution history | Full history via API/console, retained 90 days | Not captured by Step Functions itself - must enable CloudWatch Logs |
| Best for | Long-running, auditable, **non-idempotent** actions (e.g. starting an EMR cluster, processing a payment) | High-volume, short-lived, **idempotent** actions (e.g. IoT ingestion, streaming transforms, mobile backends) |
| Distributed Map / Activities | Supported | **Not supported** |
| Service integration patterns | All patterns, incl. `.sync` (job-run) and `.waitForTaskToken` (callback) | All patterns **except** `.sync` and `.waitForTaskToken` |

> **Exam tip:** "exactly-once," "non-idempotent," "audit the full 90-day execution history," or "can run for hours/days" -> **Standard**. "Millions of short, cheap executions," "idempotent," "sub-5-minute," "IoT/streaming volume" -> **Express**. The **workflow type can't be changed after creation** - picking wrong means rebuilding the state machine.

## Service Integration Patterns

- **Request/Response** (default): call a service API and move to the next state immediately.
- **Run a Job (`.sync`)**: wait for a service's own job to finish (e.g. a Batch job, an EMR step) before continuing - **Standard only**.
- **Wait for Callback (`.waitForTaskToken`)**: pause until an external process calls back with a task token (e.g. waiting on human approval, or a long external process) - **Standard only**.

## Orchestration Options: Step Functions vs. AWS Glue Workflows & Triggers vs. Amazon MWAA vs. Amazon EventBridge

A cross-family cluster: all four can "kick off and coordinate a pipeline," but they target very different scopes.

| Criteria | Step Functions | Glue Workflows & Triggers | Amazon MWAA (Airflow) | Amazon EventBridge |
|---|---|---|---|---|
| Scope | **Any** AWS service, Lambda, third-party API | **Glue-only** - jobs and crawlers | Anything with an Airflow operator/sensor - very broad, open-source ecosystem | Event routing + scheduling (cron), not a step-by-step workflow engine |
| Authoring | Visual state machine / ASL (JSON) | Console/blueprint, trigger chains | **Python DAGs** | JSON event patterns / rules |
| Infrastructure | Fully serverless | Fully serverless (rides on Glue) | You run a managed Airflow environment (workers, scheduler) | Fully serverless |
| Max single-run duration | 1 year (Standard) / 5 min (Express) | N/A - chains job/crawler runs | Long-running, Airflow-scheduler-managed | N/A - routes/schedules, doesn't "run" a multi-step job itself |
| Best for | General-purpose, service-agnostic orchestration with strong error handling/retry/audit | Chaining Glue jobs and crawlers together, staying entirely inside Glue | Complex, dependency-heavy DAGs; teams with existing Airflow expertise/DAGs; ETL coordination spanning many non-AWS-native tools | Reacting to AWS service events or running something on a schedule, then **handing off** to one of the above for the actual multi-step logic |

> **Exam tip:** *"orchestrate only Glue jobs/crawlers, nothing else"* -> **Glue Workflows & Triggers**. *"team already has Python Airflow DAGs, or needs the open-source Airflow ecosystem/operators"* -> **MWAA**. *"general-purpose, visual, needs strong retry/audit across arbitrary AWS services"* -> **Step Functions**. *"just need to react to an event or fire something on a schedule"* -> **EventBridge** - often the **trigger** that starts one of the other three, not a replacement for them.

## Exam Tips / Gotchas

- Step Functions workflows can be triggered by **API Gateway, IoT rules, and 140+ EventBridge event sources** - it's rarely the trigger itself, more often the orchestrator a trigger kicks off.
- **Map** state = data engineering's bread and butter for this service; know **Distributed Map** specifically for "process a huge number of S3 objects in parallel."
- Workflow **type (Standard/Express) is immutable** once the state machine is created.
- Standard = exactly-once + long-running + full history. Express = at-least-once (async) or at-most-once (sync) + short + cheap at volume.

## Related

- [AWS Glue Workflows and Triggers](../Domain-3-Data-Operations-and-Support/AWS-Glue-Workflows-and-Triggers.md)
- [Amazon Managed Workflows for Apache Airflow (MWAA)](../Domain-3-Data-Operations-and-Support/Amazon-MWAA.md)
- [Amazon EventBridge](Amazon-EventBridge.md)
- [AWS Lambda](Compute/AWS-Lambda.md)
- [AWS Batch](Compute/AWS-Batch.md)
- [Amazon SNS & SQS](../Domain-3-Data-Operations-and-Support/Amazon-SNS-SQS.md)
