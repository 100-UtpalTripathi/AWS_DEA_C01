# AWS Batch

## Overview

- Runs **batch jobs as Docker images** - you provide the container, AWS Batch handles execution.
- **Dynamically provisions** the compute instances (EC2 and/or Spot Instances) needed to run your jobs.
  - Automatically picks the optimal instance quantity and type based on job volume and resource requirements.
- **No clusters to manage** - fully serverless from the user's perspective, even though it's running on EC2 under the hood.
- You pay only for the **underlying EC2 instances** actually consumed.
- **Schedule** Batch jobs using **CloudWatch Events** (EventBridge).
- **Orchestrate** multi-step Batch job workflows using **AWS Step Functions**.

## Triggering Batch from S3 Arrivals: S3 Event Notifications -> EventBridge -> Batch

A recurring pattern: process only **new/updated** S3 files on a recurring batch cadence (e.g. hourly), cost-effectively.

- **S3 Event Notifications** can target only SNS, SQS, Lambda, or EventBridge - there is **no direct "AWS Batch" destination**. Reaching Batch from an S3 event always needs a middleman.
- **EventBridge -> AWS Batch** natively supports **"Batch job queue" as a rule target** - a rule can submit a Batch job directly, no Lambda function needed in between.
- **AWS Lambda** fits short, per-event, stateless processing (seconds, invoked once per trigger) - its max timeout is **30 minutes (1,800 seconds)**, not the commonly-misremembered 15 minutes, but it's still an awkward fit for "accumulate an hour's worth of records, then process them together."

> **Exam tip:** "process only new/changed S3 files on a recurring (e.g. hourly) batch cadence, cost-effectively" -> **S3 Event Notifications -> EventBridge -> AWS Batch job**, not Lambda (wrong cadence model - a per-object S3 trigger fires in near real time, not hourly, and needs an extra scheduling/queuing layer bolted on to batch it anyway), not DataSync (only moves/syncs files, doesn't process them), not Glue crawlers (schema discovery, not change-data processing). See [Amazon EventBridge](../Amazon-EventBridge.md) for the rule/target mechanics.

## AWS Batch vs. AWS Glue

Both can run large-scale data processing jobs on managed infrastructure, but they target different kinds of work.

| Criteria | AWS Glue | AWS Batch |
|---|---|---|
| What you provide | Apache Spark code (Scala or Python) | A **Docker image** - any language, any runtime, any tool |
| Resource management | Fully managed - you never configure or manage the underlying resources | Resources are created **in your account**, managed by Batch (you see/control the EC2 instances) |
| Focus | **ETL** specifically | **Any computing job**, ETL or not |
| Extras | Populates the **Glue Data Catalog**, making data queryable by Athena / Redshift Spectrum | No catalog integration - just job execution |
| Best for | Spark-based ETL where you don't want infrastructure concerns | Non-ETL batch workloads, or workloads needing a specific custom runtime/toolchain Glue can't offer |

> **Exam tip:** "Run Spark-based ETL without managing infrastructure, and make the output queryable via Athena/Redshift Spectrum" -> **Glue**. "Run an arbitrary computation packaged as a Docker container, not specifically an ETL/Spark job" -> **Batch** is probably the better fit.

## AWS Batch vs. ECS/EKS

Batch also runs Docker images, which gets it confused with [Amazon ECS](../Containers/Amazon-ECS.md)/[Amazon EKS](../Containers/Amazon-EKS.md) - but it targets a different workload shape.

| Criteria | AWS Batch | ECS / EKS |
|---|---|---|
| Workload shape | Finite **jobs** - start, run, exit | Long-running **services** - stay up, get load-balanced |
| Provisioning | AWS picks optimal EC2/Spot instance type and quantity automatically | You define launch type (EC2/Fargate) and scale tasks/pods yourself |
| Typical trigger | Scheduled (EventBridge) or orchestrated (Step Functions) one-off runs | Continuously running, often behind a load balancer |

> **Exam tip:** "Docker image that needs to run once and finish" -> **Batch**. "Docker image that needs to stay running and serve traffic" -> **ECS/EKS**.

## Related

- [AWS Glue](../AWS-Glue/AWS-Glue.md)
- [AWS Lambda](AWS-Lambda.md)
- [AWS Step Functions](../AWS-Step-Functions.md)
- [Containers (ECS / EKS / ECR / Docker)](../Containers/README.md)
- [Amazon EventBridge](../Amazon-EventBridge.md) - routes S3 events to Batch job queues
