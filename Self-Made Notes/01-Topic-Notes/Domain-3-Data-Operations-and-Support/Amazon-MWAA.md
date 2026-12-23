# Amazon Managed Workflows for Apache Airflow (MWAA)

## Overview

- **Apache Airflow** is an open-source, **batch-oriented workflow tool** - develop, schedule, and monitor workflows.
- Workflows are **Python code** that defines a **Directed Acyclic Graph (DAG)** of tasks and their dependencies.
- **Amazon MWAA** is a managed service for Apache Airflow - no installing, patching, or scaling the Airflow infrastructure yourself.
- Use cases: **complex workflows**, **ETL coordination**, **preparing ML training data**.

```python
from datetime import datetime
from airflow import DAG
from airflow.operators.bash import BashOperator

with DAG(dag_id="demo", start_date=datetime(2022, 1, 1), schedule="0 0 * * *") as dag:
    hello = BashOperator(task_id="hello", bash_command="echo hello")

    @task()
    def airflow():
        print("airflow")

    hello >> airflow()   # dependency: hello runs before airflow()
```

## Architecture

- Your **DAGs (Python code)** are uploaded to an **S3 bucket** - optionally zipped with required plugins/`requirements.txt`.
- MWAA picks the DAGs up from S3 and **schedules/orchestrates** them.
- Runs inside a **VPC**, across **at least 2 Availability Zones**.
- Webserver access mode: **public** (internet-accessible VPC endpoint) or **private** (VPC-internal endpoint only) - both still gated by IAM for user access.
- **Schedulers and workers run as AWS Fargate containers** - no EC2 instances to manage directly.
- **Automatic scaling**: MWAA **dynamically adjusts the number of Airflow workers based on the task queue backlog** - more queued tasks triggers more workers, up to a maximum you define; fewer tasks scales workers back down. No manual intervention needed.
- Data **encrypted automatically via AWS KMS**.

## Integration

MWAA leverages the **open-source Airflow ecosystem** of operators/sensors, with first-class support for AWS services including:

- **Athena, AWS Batch, CloudWatch, DynamoDB, DataSync**
- **EMR, Fargate, EKS, Kinesis, Glue, Lambda**
- **Redshift, SQS, SNS, SageMaker, S3**
- Security services (e.g. **AWS Secrets Manager**) for storing connection credentials
- Hundreds of additional built-in and community-created operators/sensors (Hadoop, Presto, Hive, Spark, and non-AWS clouds too)

## Step Functions vs. Glue Workflows & Triggers vs. MWAA vs. EventBridge - Orchestration Options

The same cross-family orchestration cluster, viewed from MWAA's side.

| Criteria | Amazon MWAA | AWS Step Functions | Glue Workflows & Triggers | Amazon EventBridge |
|---|---|---|---|---|
| Authoring | **Python DAGs** | Visual state machine (ASL/JSON) | Console/blueprint trigger chains | JSON event patterns / rules |
| Scope | Anything with an Airflow operator/sensor - very broad, cross-cloud even | Any AWS service, Lambda, third-party API | **Glue-only** (jobs, crawlers) | Event routing + scheduling, not step-by-step logic |
| Infrastructure | You run a managed Airflow **environment** (Fargate-backed schedulers/workers you size) | Fully serverless, no environment to manage | Fully serverless, rides on Glue | Fully serverless |
| Best for | Teams with **existing Airflow DAGs/expertise**, complex cross-tool dependency graphs, open-source operator reuse | General-purpose orchestration needing strong built-in retry/error-handling/audit | Staying entirely inside Glue (jobs + crawlers only) | Reacting to events or firing on a schedule - often the thing that *starts* one of the others |

> **Exam tip:** *"team already writes Airflow DAGs in Python,"* *"need community/open-source operators,"* or *"portable workflow logic that isn't AWS-specific"* -> **MWAA**. *"Visual, serverless, strong native AWS service integration with minimal setup"* -> **Step Functions**. See [AWS Step Functions](../Domain-1-Data-Ingestion-and-Transformation/AWS-Step-Functions.md#orchestration-options-step-functions-vs-aws-glue-workflows--triggers-vs-amazon-mwaa-vs-amazon-eventbridge) for the full four-way table.

## Exam Tips / Gotchas

- MWAA workflows are defined as **Python DAGs**, not a visual builder or JSON config - this is the single fastest "is this MWAA or Step Functions" tell.
- DAGs live in **S3**, not uploaded directly to MWAA - a question describing "upload your pipeline code to an S3 bucket for a managed Airflow service to pick up" is describing MWAA.
- MWAA **schedulers and workers are Fargate containers** - no patching or scaling of underlying EC2 instances yourself; this is what "managed" buys you over self-hosting Airflow.
- "ETL coordination," "preparing ML training data," and "complex dependency-heavy workflows" are MWAA's named use cases on the exam - distinct from Step Functions' broader "any AWS service, visual, strong retry" framing.
- "How does MWAA handle auto-scaling for fluctuating workload?" -> workers scale based on **queue backlog**, automatically. Wrong-answer traps to recognize: MWAA does **not** require **manual** worker adjustment; it does **not** use **Elastic Load Balancing** to distribute tasks (ELB balances network traffic to compute, not Airflow task scheduling); and it does **not** rely on **Lambda** for scaling - scaling is a built-in Fargate-backed capability of the MWAA environment itself.

## Related

- [AWS Step Functions](../Domain-1-Data-Ingestion-and-Transformation/AWS-Step-Functions.md)
- [AWS Glue Workflows and Triggers](AWS-Glue-Workflows-and-Triggers.md)
- [Amazon EventBridge](../Domain-1-Data-Ingestion-and-Transformation/Amazon-EventBridge.md)
- [AWS Glue](../Domain-1-Data-Ingestion-and-Transformation/AWS-Glue/AWS-Glue.md)
- [Amazon EMR](../Domain-1-Data-Ingestion-and-Transformation/Amazon-EMR/Amazon-EMR.md)
- [AWS Secrets Manager](../Domain-4-Data-Security-and-Governance/AWS-Secrets-Manager.md)
