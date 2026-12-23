# Domain 3: Data Operations and Support: Service Comparisons & Tradeoffs

## Amazon Athena vs. Amazon QuickSight vs. AWS Glue

All three commonly sit in the same pipeline, but each owns a different stage - a classic Athena anti-pattern question tests whether you know *which* stage.

| Criteria | Amazon Athena | Amazon QuickSight | AWS Glue |
|---|---|---|---|
| Role | Query S3 data with SQL | Visualize/report on query results | Transform/catalog data before it's queried |
| Good for | Ad-hoc interactive SQL | Dashboards, highly formatted reports | ETL, schema discovery |
| Bad fit for | Highly formatted visualization (not its job) | Running SQL over raw S3 data directly | Interactive ad-hoc querying |

> **Exam tip:** "need a highly formatted report/dashboard" -> **QuickSight**, not Athena. "need to transform/clean data before querying it" -> **Glue**, not Athena. Athena's job is strictly the SQL layer in between.

See also: [Amazon Athena](../01-Topic-Notes/Domain-3-Data-Operations-and-Support/Amazon-Athena/Amazon-Athena.md), [Amazon QuickSight](../01-Topic-Notes/Domain-3-Data-Operations-and-Support/Amazon-QuickSight/Amazon-QuickSight.md), [AWS Glue](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/AWS-Glue/AWS-Glue.md).

> Redshift vs. Athena vs. EMR vs. RDS/Aurora (choosing an analytics *engine*) lives in [Domain 2: Data Store Management](Domain-2-Data-Store-Management.md#redshift-vs-athena-vs-emr-vs-rdsaurora---big-data-analytics-engines).

## Amazon OpenSearch Service vs. Amazon Athena

Both can answer "search/query my data," but over fundamentally different shapes of problem.

| Criteria | Amazon OpenSearch Service | Amazon Athena |
|---|---|---|
| Core model | Search engine (inverted index, documents) | SQL query engine over S3 (Presto) |
| Query style | Full-text search, log/security/clickstream analytics | Structured SQL |
| Data location | Ingested/indexed into OpenSearch itself | Queried **in place** in S3 - nothing to ingest |
| Typical trigger phrase | "full-text search," "near real-time log analytics dashboard" | "ad-hoc SQL over data already in S3" |

> **Exam tip:** OpenSearch's own anti-patterns list names **Athena** directly as the better fit for ad-hoc data querying - if a scenario is pure SQL analysis over S3 with no search/log-analytics angle, prefer Athena over standing up an OpenSearch domain.

See also: [Amazon OpenSearch Service](../01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-OpenSearch-Service/Amazon-OpenSearch-Service.md), [Amazon Athena](../01-Topic-Notes/Domain-3-Data-Operations-and-Support/Amazon-Athena/Amazon-Athena.md).

## Amazon QuickSight vs. OpenSearch Dashboards vs. Amazon Managed Grafana

All three produce visual dashboards, but over different underlying data models and for different audiences - a three-way pairing the exam likes to test with "which visualization layer" scenarios.

| Criteria | Amazon QuickSight | OpenSearch Dashboards | Amazon Managed Grafana |
|---|---|---|---|
| Underlying engine | SPICE (in-memory columnar) or direct query against Redshift/RDS/Athena/S3 | Lucene-based search index (the data already lives in OpenSearch) | Multi-source connector layer - no storage of its own |
| Data model | SQL-style structured datasets | Indexed JSON documents | Whatever each connected source provides - metrics *and* logs, many sources at once |
| Best for | Executive/BI dashboards, KPIs, embedded reporting over structured data | Log analytics, full-text search, security/clickstream analytics dashboards | **Ops/infrastructure dashboards** blending CloudWatch, Prometheus, and non-AWS sources in one view |
| Typical source | Redshift, RDS/Aurora, Athena, S3 files, SaaS apps | Data already indexed into an OpenSearch domain | CloudWatch, Prometheus (AMP), OpenSearch, Timestream, Athena, Redshift, X-Ray, GitHub, MySQL, and more |

> **Exam tip:** "business KPI dashboard over Redshift/RDS/Athena data" -> **QuickSight**. "log analytics / full-text search dashboard" -> **OpenSearch Dashboards** - the data's home (structured warehouse vs. search index) is the tell. "one ops dashboard blending metrics from multiple systems, including Prometheus or non-AWS sources" -> **Amazon Managed Grafana** - the tell here is the **number of different source systems** that need to land on one screen.

See also: [Amazon QuickSight](../01-Topic-Notes/Domain-3-Data-Operations-and-Support/Amazon-QuickSight/Amazon-QuickSight.md), [Amazon OpenSearch Service](../01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-OpenSearch-Service/Amazon-OpenSearch-Service.md), [Amazon Managed Grafana](../01-Topic-Notes/Domain-3-Data-Operations-and-Support/Amazon-Managed-Grafana.md).

## Kinesis Data Streams vs. Kinesis Data Firehose vs. SQS vs. SNS - Decoupling & Messaging Options

The core "how do I move data between two decoupled components" cluster - full detail and use-case breakdown lives in [Amazon SNS & SQS](../01-Topic-Notes/Domain-3-Data-Operations-and-Support/Amazon-SNS-SQS.md#kinesis-data-streams-vs-kinesis-data-firehose-vs-sqs-vs-sns---decoupling--messaging-options).

| Criteria | Kinesis Data Streams | Kinesis Data Firehose | SQS Standard | SQS FIFO | SNS |
|---|---|---|---|---|---|
| Pattern | Replayable stream | Managed delivery pipe | Queue (1:1 per message) | Queue (1:1, ordered) | Pub/sub (1:many) |
| Consumption model | **Multiple independent consumers** can replay the same data | One destination, no replay | One application drains the queue | One application drains the queue | **Every** subscriber gets every message |
| Ordering | Preserved per shard/key, even across replays | None | Best-effort only | Strict, per Message Group ID | None (Standard) / per group (FIFO) |
| Delivery guarantee | At-least-once | At-least-once | At-least-once | Exactly-once | At-least-once (Standard) / Exactly-once (FIFO) |
| Retention / replay | 1-365 days, replayable | None | 14 days max, consumed-and-gone | 14 days max, consumed-and-gone | None - must have a live subscriber |
| Needs consumer/producer code? | Yes | No | Yes (poll + delete) | Yes (poll + delete) | No (push-based) |

> **Exam tip:** *"multiple independent applications need to replay the same ordered data"* -> **Kinesis Data Streams** only. *"One producer needs to reach many different subscriber types at once (SQS, Lambda, email, SMS)"* -> **SNS**. *"Simple one-message-one-consumer handoff needing buffering/retry/dead-letter handling"* -> **SQS**. *"Land streaming data into S3/Redshift/OpenSearch with zero consumer code"* -> **Firehose**.

See also: [Amazon SNS & SQS](../01-Topic-Notes/Domain-3-Data-Operations-and-Support/Amazon-SNS-SQS.md), [Amazon Kinesis Data Streams](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Amazon-Kinesis-Data-Streams/Amazon-Kinesis-Data-Streams.md), [Amazon Kinesis Data Firehose](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Amazon-Kinesis-Data-Firehose.md).

## Amazon SNS vs. Amazon EventBridge - Event Routing & Fan-Out

Both take "something happened" and deliver it to multiple downstream targets, but they're triggered and filtered differently.

| Criteria | Amazon SNS | Amazon EventBridge |
|---|---|---|
| How events arrive | Producer **explicitly publishes** to a topic | Native AWS service events, `PutEvents`, or a schedule/cron |
| Filtering | Filter policies on message attributes/body | Event patterns (JSON) on the full event - generally more expressive |
| Scheduling | None - purely reactive | Native cron/rate rules, plus dedicated EventBridge Scheduler |
| SaaS source integration | None built-in | Partner event buses ingest from supported SaaS partners |
| Targets include SMS/email/mobile push? | **Yes** | No |

> **Exam tip:** *"an AWS service's own state change should trigger something, possibly filtered by event content or on a schedule"* -> **EventBridge**. *"application needs to explicitly publish one message to many subscriber protocols including SMS/email"* -> **SNS**. They're often **combined** - EventBridge catches a service event and routes it to SNS, which then reaches a human by email/SMS.

Full detail: [Amazon EventBridge - SNS vs. EventBridge](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Amazon-EventBridge.md#sns-vs-eventbridge---event-routingfan-out-options).

See also: [Amazon SNS & SQS](../01-Topic-Notes/Domain-3-Data-Operations-and-Support/Amazon-SNS-SQS.md), [Amazon EventBridge](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Amazon-EventBridge.md).

## Orchestration: Step Functions vs. Glue Workflows & Triggers vs. MWAA vs. EventBridge

All four can "coordinate a pipeline," but at very different scopes - this is a cross-family cluster worth auditing proactively, since the services sit in two different exam domains (Step Functions and EventBridge in Domain 1; Glue Workflows and MWAA in Domain 3).

| Criteria | Step Functions | Glue Workflows & Triggers | Amazon MWAA (Airflow) | Amazon EventBridge |
|---|---|---|---|---|
| Scope | **Any** AWS service, Lambda, third-party API | **Glue-only** - jobs and crawlers | Anything with an Airflow operator/sensor | Event routing + scheduling, not a step-by-step engine |
| Authoring | Visual state machine / ASL (JSON) | Console/blueprint, trigger chains | **Python DAGs** | JSON event patterns / rules |
| Infrastructure | Fully serverless | Fully serverless (rides on Glue) | Managed Airflow environment (Fargate-backed) | Fully serverless |
| Max single-run duration | 1 year (Standard) / 5 min (Express) | N/A - chains job/crawler runs | Long-running, scheduler-managed | N/A - routes/schedules |
| Best for | General-purpose orchestration, strong built-in retry/error-handling/audit | Chaining Glue jobs/crawlers, staying entirely inside Glue | Teams with existing Airflow DAGs/expertise, open-source operator ecosystem | Reacting to an event or firing on a schedule - often the trigger that *starts* one of the other three |

> **Exam tip:** *"orchestrate only Glue jobs/crawlers"* -> **Glue Workflows & Triggers**. *"team already has Python Airflow DAGs"* -> **MWAA**. *"general-purpose, visual, needs strong retry/audit across arbitrary AWS services"* -> **Step Functions**. *"just need to react to an event or run on a schedule"* -> **EventBridge**, typically as the trigger for one of the other three, not a replacement for them.

See also: [AWS Step Functions](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/AWS-Step-Functions.md), [AWS Glue Workflows and Triggers](../01-Topic-Notes/Domain-3-Data-Operations-and-Support/AWS-Glue-Workflows-and-Triggers.md), [Amazon Managed Workflows for Apache Airflow (MWAA)](../01-Topic-Notes/Domain-3-Data-Operations-and-Support/Amazon-MWAA.md), [Amazon EventBridge](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Amazon-EventBridge.md).

## CloudWatch vs. CloudTrail vs. AWS Config

The exam's favorite "which observability/governance tool" trio - full detail and a worked Elastic Load Balancer example live in [Amazon CloudWatch - CloudWatch vs. CloudTrail vs. AWS Config](../01-Topic-Notes/Domain-3-Data-Operations-and-Support/Amazon-CloudWatch/Amazon-CloudWatch.md#cloudwatch-vs-cloudtrail-vs-aws-config).

| Criteria | CloudWatch | CloudTrail | AWS Config |
|---|---|---|---|
| Answers | "How is it performing?" | "Who did what, when?" | "What did it look like, and was it compliant?" |
| Core unit | Metrics, Logs, Alarms | Events (API calls) | Configuration Items, Rules |
| Scope | Regional (cross-Region aggregation possible) | **Global** | Regional (aggregatable) |

> **Exam tip:** performance/metrics -> **CloudWatch**. Who called the API -> **CloudTrail**. Configuration history + compliance -> **Config**. "A resource was unexpectedly deleted" -> check **CloudTrail** first.

See also: [Amazon CloudWatch](../01-Topic-Notes/Domain-3-Data-Operations-and-Support/Amazon-CloudWatch/Amazon-CloudWatch.md), [AWS CloudTrail](../01-Topic-Notes/Domain-3-Data-Operations-and-Support/AWS-CloudTrail.md), [AWS Config](../01-Topic-Notes/Domain-3-Data-Operations-and-Support/AWS-Config.md).

## Partition Projection vs. Glue Partition Index - Two Fixes for "Too Many Partitions"

Full detail in [Amazon Athena - Partition Projection vs. Glue Partition Indexes](../01-Topic-Notes/Domain-3-Data-Operations-and-Support/Amazon-Athena/Amazon-Athena.md#partition-projection-vs-glue-partition-indexes---two-different-fixes-for-too-many-partitions).

| Criteria | Partition Projection | Glue Partition Index |
|---|---|---|
| Partitions registered in Glue Catalog? | **No** - computed from rules at query time | Yes - index just speeds up lookup |
| Best fit | Predictable pattern (date/range/enum) | Arbitrary/legacy partitions |
| Risk | Sparse partition space makes it **slower**, not faster | None special |

> **Exam tip:** predictable partition pattern, no crawling wanted -> **Partition Projection**. Arbitrary partitions, still normally cataloged, just slow to filter -> **Glue Partition Index**.

See also: [Amazon Athena](../01-Topic-Notes/Domain-3-Data-Operations-and-Support/Amazon-Athena/Amazon-Athena.md), [AWS Glue Data Catalog](../01-Topic-Notes/Domain-2-Data-Store-Management/AWS-Glue-Data-Catalog.md).

## Amazon Athena vs. CloudWatch Logs Insights - Where Do I Query My Logs?

Full detail in [Amazon Athena - Athena vs. CloudWatch Logs Insights](../01-Topic-Notes/Domain-3-Data-Operations-and-Support/Amazon-Athena/Amazon-Athena.md#athena-vs-cloudwatch-logs-insights---where-do-i-query-my-logs).

| Criteria | Amazon Athena | CloudWatch Logs Insights |
|---|---|---|
| Log location | Already exported/landed in **S3** | Already in **CloudWatch Logs** |
| Query language | SQL (Presto/Trino) | Purpose-built Logs Insights language |

> **Exam tip:** logs in S3 -> **Athena**. Logs live in CloudWatch Logs, no export wanted -> **Logs Insights**. Both are query engines, not real-time engines.

See also: [Amazon Athena](../01-Topic-Notes/Domain-3-Data-Operations-and-Support/Amazon-Athena/Amazon-Athena.md), [CloudWatch Logs](../01-Topic-Notes/Domain-3-Data-Operations-and-Support/Amazon-CloudWatch/Amazon-CloudWatch-Logs.md).

## AWS CDK vs. AWS SAM vs. Plain CloudFormation

All three ultimately deploy via CloudFormation - full three-way table in [AWS CDK - CDK vs. SAM vs. Plain CloudFormation](../01-Topic-Notes/Domain-3-Data-Operations-and-Support/AWS-CDK.md#cdk-vs-sam-vs-plain-cloudformation).

| Criteria | CloudFormation | AWS SAM | AWS CDK |
|---|---|---|---|
| Authoring | Hand-written JSON/YAML | Simplified serverless shorthand | Full programming language (JS/TS, Python, Java, .NET) |
| Scope | Any AWS resource | Serverless-focused | Any AWS resource |
| Local testing | None native | `sam local` | `cdk synth` + `sam local` |

> **Exam tip:** most control, any resource -> **CloudFormation**. Quick, declarative, serverless-only -> **SAM**. Programming-language expressiveness across any resource -> **CDK**.

See also: [AWS CDK](../01-Topic-Notes/Domain-3-Data-Operations-and-Support/AWS-CDK.md), [AWS CloudFormation](../01-Topic-Notes/Domain-3-Data-Operations-and-Support/AWS-CloudFormation.md), [AWS SAM](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Compute/AWS-SAM.md).

## AWS Budgets vs. Cost Explorer

Full comparison in [AWS Budgets and Cost Explorer - When to Use Which](../01-Topic-Notes/Domain-3-Data-Operations-and-Support/AWS-Budgets-and-Cost-Explorer.md#aws-budgets-vs-cost-explorer---when-to-use-which).

| Criteria | AWS Budgets | Cost Explorer |
|---|---|---|
| Core job | **Alert** when spend crosses, or is forecast to cross, a threshold | **Visualize/analyze/forecast** spend |
| Can trigger automated action? | Yes (action-enabled budgets) | No |
| Forecasting | **Yes** - its own forecasted-alert type, scoped to one budget threshold | **Yes** - a broader 18-month spend forecast for analysis |
| Alerts/notifies? | **Yes** - natively (SNS) | No - purely analytical |

> **Exam tip:** both forecast - **Budgets** uses its forecast to trigger a proactive **alert** on one specific threshold; **Cost Explorer** uses its forecast for longer-range **visualization/analysis**, with no alerting of its own. "Monitor, forecast overspends, and alert stakeholders" in one tool -> **Budgets**. "Understand/visualize spend trends over many months" -> **Cost Explorer**.

See also: [AWS Budgets and Cost Explorer](../01-Topic-Notes/Domain-3-Data-Operations-and-Support/AWS-Budgets-and-Cost-Explorer.md).

## Trusted Advisor vs. AWS Budgets vs. AWS Config

Full comparison in [AWS Trusted Advisor - Which "Check My Environment" Tool?](../01-Topic-Notes/Domain-3-Data-Operations-and-Support/AWS-Trusted-Advisor.md#trusted-advisor-vs-aws-budgets-vs-aws-config---which-check-my-environment-tool).

| Criteria | Trusted Advisor | AWS Budgets | AWS Config |
|---|---|---|---|
| Core question | Am I following best practices (cost, security, performance, fault tolerance, limits)? | Is spend on track against a threshold? | Is my resource configuration compliant? |
| Forecasting? | No | Yes | No |
| Native alerting? | Only if wired to EventBridge | Yes (SNS) | Yes (EventBridge/SNS) |

> **Exam tip:** general best-practice recommendations, reviewed periodically -> **Trusted Advisor**. Cost-specific, with native forecasting/alerting -> **Budgets**. Resource-configuration compliance over time -> **Config**.

See also: [AWS Trusted Advisor](../01-Topic-Notes/Domain-3-Data-Operations-and-Support/AWS-Trusted-Advisor.md), [AWS Organizations](../01-Topic-Notes/Domain-4-Data-Security-and-Governance/AWS-Organizations.md).
