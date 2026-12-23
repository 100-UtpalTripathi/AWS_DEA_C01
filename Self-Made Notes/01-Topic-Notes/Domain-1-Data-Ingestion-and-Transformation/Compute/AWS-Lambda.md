# AWS Lambda

## Overview

- A way to run code "in the cloud" without managing any servers - **serverless**.
- Scales continuously and automatically with incoming load.
- Commonly used to process data **as it moves** between other services - the connective tissue of many event-driven data pipelines.

## Why Not Just Run a Server?

- No patching, monitoring, or hardware-failure handling to do yourself.
- Servers *can* be cheap individually, but scaling them out gets expensive fast - you pay for idle capacity.
- With Lambda, **you don't pay for processing time you don't use** - billed per invocation/duration, not per idle hour.
- Cleanly splits front-end and back-end development - the back-end is just functions responding to events.

## Main Uses

- Real-time file processing
- Real-time stream processing
- ETL
- Cron replacement (scheduled jobs via EventBridge)
- Processing AWS events (react to things happening elsewhere in your account)

## Supported Languages

Node.js, Python, Java, C#, Go, PowerShell, Ruby (plus custom runtimes for anything else).

## Example Architectures

**Order history app:**

```
Mobile client --(logs)--> Amazon Kinesis Data Streams --> AWS Lambda --> Amazon DynamoDB
```

**Transaction rate alarm:**

```
Logs --> Kinesis Data Streams --> Kinesis Data Analytics --> Kinesis Data Streams --> AWS Lambda --> Amazon SNS
```

Both patterns follow the same shape: an event source feeds Lambda, Lambda transforms/reacts, and the result lands in a database or triggers a notification - no servers provisioned anywhere in the chain.

## Lambda Triggers (Event Sources)

Lambda can be invoked by a wide range of AWS services as "triggers" - S3 events, API Gateway requests, DynamoDB Streams, Kinesis Data Streams, SNS/SQS messages, EventBridge rules/schedules, and more. The trigger determines whether Lambda is invoked **synchronously** or **asynchronously**, which affects error handling and retry behavior.

## Lambda + Kinesis Data Streams

- Lambda receives an **event containing a batch of stream records**, not one record at a time.
- You configure a **batch size** when setting up the trigger, up to **10,000 records**.
  - Too large a batch size can cause the function to **time out** before finishing the batch.
- A batch may also get split if it exceeds **Lambda's payload limit (6 MB)**.
- Lambda **retries the batch** until it succeeds or the data expires out of the stream.
  - If you don't handle errors properly, a poison-pill record can **stall the whole shard**, since Lambda processes shard data **synchronously** (in order).
  - Mitigation: use **more shards**, so one problematic shard doesn't hold up everything else.

> **Exam tip:** "A single bad record is blocking processing of an entire Kinesis shard via Lambda" -> this is the classic batch-processing-order gotcha; the fix is proper error handling in the function (e.g. skip/quarantine the bad record) plus using enough shards to limit blast radius.

## Lambda + Amazon Redshift

- The **best-practice** way to load data into Redshift is still the **COPY command**.
- But Lambda is useful when you need to **react to new data arriving at unpredictable times**, rather than on a fixed schedule.
- Pattern: use **DynamoDB** to track which files/batches have already been loaded, have Lambda **batch up** new arriving data, and periodically issue a `COPY` to load it.

> **Exam tip:** "Load data into Redshift as soon as it lands in S3, at unpredictable times" -> **Lambda triggers COPY**, with DynamoDB tracking what's already loaded (to avoid double-loading).

## Lambda + Amazon OpenSearch Service

- A common pattern: a Lambda function subscribes to a stream of changes (e.g. DynamoDB Streams, Kinesis) and **indexes documents into OpenSearch** as they arrive, keeping a search index in near-real-time sync with the source of truth.

## Cost Model

- **"Pay for what you use."**
- Generous free tier: **1,000,000 requests/month** and **400,000 GB-seconds** of compute time, free.
- Beyond the free tier: **$0.20 per million requests**, plus **$0.0000167 per GB-second** of compute.

## Other Promises (and Their Fine Print)

- **High availability** - no scheduled downtime; failed invocations are retried automatically up to **3 times** (for asynchronous invocations).
- **"Unlimited" scalability*** - with an asterisk: a default **safety throttle of 1,000 concurrent executions per Region** (a soft limit, raisable via Service Quotas).
- **High performance** - new functions become callable within seconds of deployment; events are typically processed in milliseconds; code is cached automatically between invocations (reducing cold-start overhead on warm instances).
- **You must specify a timeout** - max **900 seconds (15 minutes)** for standard invocations. Forgetting to size this appropriately is a common source of production incidents (either timing out too early, or masking a hung process for too long).

## Current Lambda Limits (Quick Reference)

| Resource | Limit |
|---|---|
| Memory | 128 MB - 10,240 MB (1 MB increments) |
| Timeout | 900 seconds (15 min) standard |
| Ephemeral storage (`/tmp`) | 512 MB - 10,240 MB |
| Layers per function | 5 |
| Deployment package (zipped) | 50 MB |
| Deployment package (unzipped, incl. layers) | 250 MB |
| Invocation payload (synchronous) | 6 MB |
| Invocation payload (asynchronous) | 1 MB |
| Default concurrent executions (per Region) | 1,000 (soft limit, raisable) |

## CPU Scales With Memory

- Lambda doesn't let you set CPU directly - **CPU power scales proportionally with the memory setting**.
- A CPU-bound function that's slow isn't necessarily short on CPU logic - it may just be **under-provisioned on memory**. Raising memory can speed up execution enough to **lower total cost**, even though the per-GB-second rate goes up, because duration drops.
- At **1,769 MB**, a function gets the equivalent of **one full vCPU**; above that, it can be allocated more than one vCPU (up to the max at 10,240 MB).

> **Exam tip:** "a Lambda function is CPU-bound and runs slowly, and cost is also a concern" -> counterintuitively, **increase the memory allocation** - more memory means more CPU, and a faster run can cost less overall despite the higher per-second rate.

## Logging: JSON Log Format and Advanced Logging Controls

- Lambda can emit structured **JSON-formatted logs** (instead of plain text) directly to CloudWatch Logs - set via the function's **Advanced Logging Controls**.
- Advanced Logging Controls also let you set a **log level** (`TRACE`/`DEBUG`/`INFO`/`WARN`/`ERROR`/`FATAL`) and route logs to a **different log group** than the function's default - without changing any application code.
- JSON-formatted logs are directly queryable with **CloudWatch Logs Insights** field syntax, instead of needing regex/string parsing against plain-text lines.

> **Exam tip:** "need to filter/query Lambda logs by structured fields, or control verbosity, without touching the function's code" -> **Advanced Logging Controls** with JSON log format - a configuration-only change.

## Anti-Patterns

| Scenario | Why not Lambda | Use instead |
|---|---|---|
| Long-running applications | 15-minute hard timeout | **EC2**, or chain multiple Lambda functions together (e.g. via Step Functions) |
| Dynamic websites | Not what it's built for, though client-side AJAX calling Lambda *can* work for "serverless" apps | A proper web server, or Lambda-backed APIs for specific endpoints |
| Stateful applications | Lambda itself holds no state between invocations | Track state externally in **DynamoDB** or **S3** |

## Lambda - File System Mounting (EFS)

- Lambda functions can mount an **EFS** file system - but only when the function runs **inside a VPC**.
- Configure Lambda to mount the EFS file system to a local directory during initialization.
- Must use an **EFS Access Point** (not the raw file system root) as the mount target.
- **Watch the limits:** EFS connection limits apply (one function instance = one connection) and there are connection **burst limits** - a sudden fan-out of many concurrent Lambda instances can exhaust available EFS connections.

> **Exam tip:** "Lambda needs a shared, persistent file system across many concurrent invocations, larger than ephemeral storage allows" -> **EFS via an Access Point**, and remember it requires VPC networking.

## Lambda Storage Options Compared

| | Ephemeral Storage (`/tmp`) | Lambda Layers | Amazon S3 | Amazon EFS |
|---|---|---|---|---|
| Max size | 10,240 MB | 5 layers per function, up to 250 MB total | Elastic | Elastic |
| Persistence | Ephemeral (gone after the execution environment is recycled) | Durable | Durable | Durable |
| Content | Dynamic | Static | Dynamic | Dynamic |
| Storage type | File system | Archive | Object | File system |
| Operations | Any file system operation | Immutable | Atomic, with versioning | Any file system operation |
| Pricing | Included in Lambda | Included in Lambda | Storage + requests + data transfer | Storage + data transfer + throughput |
| Sharing/permissions | Function only (not shared) | IAM | IAM | IAM + NFS |
| Relative speed from Lambda | Fastest | Fastest | Fast | Very fast |
| Shared across invocations? | **No** | Yes | Yes | Yes |

> **Exam tip:** need the fastest possible scratch space, don't care if it's wiped between invocations -> **`/tmp` ephemeral storage**. Need shared, durable, POSIX file access across many concurrent invocations -> **EFS**. Need durable object storage, versioned, accessible from anywhere -> **S3**. Need to ship static dependencies/libraries with the function -> **Layers**.

## Security

- **IAM role attached to each function** - governs both the function's **sources** (what can invoke it) and **targets** (what it's allowed to call).
- **KMS** for encrypting secrets a function needs at runtime.
- **[SSM Parameter Store](../../Domain-4-Data-Security-and-Governance/SSM-Parameter-Store.md)** for externalized configuration - a lighter-weight alternative to Secrets Manager for non-secret or less-sensitive config values.
- **CloudWatch Logs** captures function output automatically - the default place to look for execution errors/debugging.
- **Deploy inside a VPC** when the function needs to reach **private resources** (an RDS instance in a private subnet, an internal API) - outside a VPC, Lambda can only reach public endpoints and other AWS services directly.

> **Exam tip:** "Lambda needs to read a database password or API key at runtime" -> store it in **Secrets Manager** or an **SSM Parameter Store SecureString** (KMS-encrypted), fetched via the function's IAM role - never hardcode it in the function code.

### Self-Referencing Security Group - Connecting Lambda to RDS

- A VPC-deployed Lambda function needs its security group to be **allowed in the RDS instance's security group's inbound rules**.
- A common, scalable pattern: set the RDS security group's inbound rule to allow traffic from **itself** (a **self-referencing security group**), and attach that *same* security group to the Lambda function. Any resource carrying that SG - the database, the Lambda function, anything else added later - can then reach the database, with no need to keep editing the rule as more resources are added.
- Avoids hardcoding IP ranges or maintaining a growing list of individual security group IDs as more Lambda functions (or other services) need DB access.

> **Exam tip:** "multiple Lambda functions (and possibly other resources) all need to reach the same RDS instance inside a VPC, and the rule set shouldn't need editing every time one more consumer is added" -> attach the **same security group** to all of them, with a **self-referencing** inbound rule on the database's SG.

## Related

- [AWS SAM](AWS-SAM.md)
- [Amazon API Gateway](Amazon-API-Gateway.md)
- [AWS Batch](AWS-Batch.md)
- [Amazon Kinesis Data Streams](../Amazon-Kinesis-Data-Streams/Amazon-Kinesis-Data-Streams.md)
- [Amazon Redshift](../../Domain-2-Data-Store-Management/Amazon-Redshift/Amazon-Redshift.md)
- [Amazon EFS](../../Domain-2-Data-Store-Management/Amazon-EFS.md)
- [AWS Secrets Manager](../../Domain-4-Data-Security-and-Governance/AWS-Secrets-Manager.md)
- [AWS KMS](../../Domain-4-Data-Security-and-Governance/AWS-KMS.md)
