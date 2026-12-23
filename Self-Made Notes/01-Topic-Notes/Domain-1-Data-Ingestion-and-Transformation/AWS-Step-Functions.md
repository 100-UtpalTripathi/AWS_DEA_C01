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

## Error Handling: Retry and Catch

Error handling is declared in the state machine definition itself (ASL), not in your Lambda/application code - two primitives:

- **`Retry`**: re-attempts a failed state automatically. Configured per state, as a list of retriers, each naming the **error type(s)** it applies to, an `IntervalSeconds` (initial wait), a `BackoffRate` (multiplier applied each retry), and a `MaxAttempts`. Different error types on the same state can have different retry policies (e.g. retry a throttling error aggressively, but fail fast on a validation error).
- **`Catch`**: when retries are exhausted (or for an error type with no retrier), routes execution to a **fallback state** instead of failing the whole execution - can scope the catch to specific error names (e.g. `States.TaskFailed`, a custom Lambda exception name, or `States.ALL` as a catch-all) and capture the error details into a chosen field via `ResultPath`, so the fallback state can inspect *why* it failed.

> **Exam tip:** "automatically re-attempt a transient failure with backoff" -> **Retry**. "If it still fails, route to a cleanup/notification/fallback state instead of failing the whole execution" -> **Catch**. Both live in the state machine's own JSON definition - no application-level try/catch or polling needed.

## Troubleshooting: A Task Isn't Executing

**Scenario:** a state machine orchestrating a pipeline (e.g. EMR -> S3/Redshift) isn't executing one of its `Task` states. Pick the two highest-probability troubleshooting actions.

**The two right moves:**

1. **Review CloudWatch Logs for the state machine's execution** - if logging is enabled, Step Functions logs detailed per-event execution data, including failure-type events like `TaskFailed`, `TaskSubmitFailed`, `TaskStartFailed`, and `ExecutionFailed` - exactly the events that show *why* a task isn't running.
2. **Inspect the IAM execution role** attached to the state machine - Step Functions must be explicitly granted permission (via the role's policies) to call the target service's APIs. A role missing the relevant permissions (e.g. `elasticmapreduce:*`, or the S3 permissions the EMR step needs) is one of the most common reasons a `Task` state silently fails to invoke its target.

**Lower-probability / wrong moves for this symptom:**

- **CloudTrail** - an account-wide audit log of API calls (who called what, success/fail at the API layer) - not a targeted view into *this workflow's* own execution/error detail. Good for "was an API call denied," bad for "why did step 4 of my pipeline not run."
- **State machine definition syntax errors** - a real failure mode, but it would typically block the execution from *starting/validating* at all, not cause one specific task to silently not execute while everything else proceeds normally.
- **VPC NACLs/security groups** - a plausible root cause for connectivity failures generally, but a secondary check *after* logs and IAM have been ruled out, not the first move for "a task just isn't executing."

> **Prerequisite gotcha:** Step Functions' own CloudWatch logging is **opt-in, not automatic**. Creating a **Standard** Workflow via the console does **not** configure it to send logs to CloudWatch - you must explicitly set a `LoggingConfiguration`. (Express Workflows created via the console are the one exception - logged by default.) If logging was never enabled, "review CloudWatch Logs" has nothing to show, and that absence is itself a diagnostic clue.

### Which CloudWatch Logs Do I Check - Lambda's, or Step Functions'?

A specific, frequently-confused version of the above: a `Task` state invoking a **Lambda function** fails. Two different, complementary log sources, and you generally want both:

| | Lambda's own CloudWatch Logs | Step Functions' CloudWatch logging |
|---|---|---|
| Log group | `/aws/lambda/<function-name>` | Whatever log group you configured in the state machine's `LoggingConfiguration` |
| Turned on by default? | **Yes** - Lambda creates this log group automatically on first invocation, as long as its execution role has the `logs:CreateLogGroup`/`CreateLogStream`/`PutLogEvents` permissions (the `AWSLambdaBasicExecutionRole` managed policy supplies these, and the console attaches it by default when you create a function) | **No** for Standard Workflows - must be explicitly enabled (see above) |
| What it shows | The function's **full execution output** - every log line, print/logger statement, and (for an unhandled exception) the exception type, message, and stack trace | A `TaskFailed` execution-history event with an `error` field (the error code/name, e.g. `Lambda.Unknown` or the exception's class name) and a `cause` field (a short description of the failure) - a **summary**, not the Lambda's full log output |
| Scope | Just that one function's invocations | The whole state machine's execution - every state, not just Lambda tasks |

> **Exam tip:** "a Lambda task inside a Step Functions workflow fails - which CloudWatch Logs do I check?" -> check **both**, but for different reasons: the **Lambda function's own log group** (`/aws/lambda/<name>`) for the detailed failure (full output, stack trace) - this needs no Step-Functions-side configuration at all - and **Step Functions' own execution history/CloudWatch log** (if enabled) to see *which state* failed and the `error`/`cause` summary in the context of the whole workflow. Don't assume enabling one gives you the other: Lambda's logging is unconditional once its execution role has the right permissions; Step Functions' is a separate opt-in setting on the state machine itself.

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
- A task silently not executing -> check **CloudWatch Logs** (if enabled) + the **IAM execution role** first, not CloudTrail or network ACLs.
- A failing **Lambda task** -> check **both** the Lambda's own log group (`/aws/lambda/<name>`, unconditional once its role has the right permissions) and Step Functions' own execution history/log (opt-in) - they show different levels of detail.

## Related

- [AWS Glue Workflows and Triggers](../Domain-3-Data-Operations-and-Support/AWS-Glue-Workflows-and-Triggers.md)
- [Amazon Managed Workflows for Apache Airflow (MWAA)](../Domain-3-Data-Operations-and-Support/Amazon-MWAA.md)
- [Amazon EventBridge](Amazon-EventBridge.md)
- [AWS Lambda](Compute/AWS-Lambda.md)
- [AWS Batch](Compute/AWS-Batch.md)
- [Amazon SNS & SQS](../Domain-3-Data-Operations-and-Support/Amazon-SNS-SQS.md)
- [Amazon CloudWatch Logs](../Domain-3-Data-Operations-and-Support/Amazon-CloudWatch/Amazon-CloudWatch-Logs.md)
- [Amazon EMR](Amazon-EMR/Amazon-EMR.md)
