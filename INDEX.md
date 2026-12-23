# AWS DEA Study Notes — Master Index

A single linear path for revision: read top to bottom. Core concepts first, then each exam domain in official order (services, immediately followed by that domain's comparisons), then Git Notes and Machine Learning & Generative AI. Only files with actual notes written are listed — for the full checklist including topics not yet covered, see [README.md](README.md).

**Read first:** [Exam-Tips-and-Strategy.md](Exam-Tips-and-Strategy.md) — exam mechanics, the answering technique, words to watch for, and the official ML/GenAI skill-bullet map, before diving into topic notes.

---

## Core Concepts

Cross-cutting ideas that apply across every domain — read these first.

- [Data Sampling Techniques](00-Core-Concepts/Data-Sampling-Techniques.md)
- [Data Skew and Partitioning Strategies](00-Core-Concepts/Data-Skew-and-Partitioning.md)
- [Data Validation and Profiling](00-Core-Concepts/Data-Validation-and-Profiling.md)
- [Data Masking and Anonymization](00-Core-Concepts/Data-Masking-and-Anonymization.md)
- [Data Residency and Compliance](00-Core-Concepts/Data-Residency-and-Compliance.md)
- [AWS Well-Architected Framework](00-Core-Concepts/AWS-Well-Architected-Framework.md)
- [Accessing AWS](00-Core-Concepts/Accessing-AWS.md) — Console, CLI, SDK, access keys
- [SQL Joins and Query Patterns](00-Core-Concepts/SQL-Joins-and-Query-Patterns.md)

---

## Domain 1: Data Ingestion and Transformation (34%)

- **Amazon Kinesis Data Streams** — [hub](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Amazon-Kinesis-Data-Streams/Amazon-Kinesis-Data-Streams.md)
  - [Kinesis Producers and Consumers](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Amazon-Kinesis-Data-Streams/Kinesis-Producers-and-Consumers.md)
  - [Kinesis Operations and Troubleshooting](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Amazon-Kinesis-Data-Streams/Kinesis-Operations-and-Troubleshooting.md)
- [Amazon Kinesis Data Firehose](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Amazon-Kinesis-Data-Firehose.md)
- [Amazon Kinesis Data Analytics / Managed Service for Apache Flink](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Amazon-Kinesis-Data-Analytics.md)
- [Amazon MSK (Managed Streaming for Apache Kafka)](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Amazon-MSK.md)
- **AWS Glue** — [hub](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/AWS-Glue/AWS-Glue.md)
  - [AWS Glue ETL](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/AWS-Glue/AWS-Glue-ETL.md)
  - [AWS Glue Studio and Data Quality](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/AWS-Glue/AWS-Glue-Studio-and-Data-Quality.md)
- [AWS Glue DataBrew](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/AWS-Glue-DataBrew.md)
- [Apache Spark](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Apache-Spark.md)
- [AWS Step Functions](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/AWS-Step-Functions.md)
- [Amazon EventBridge](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Amazon-EventBridge.md)
- [Amazon AppFlow](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Amazon-AppFlow.md)
- **Amazon EMR** — [hub](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Amazon-EMR/Amazon-EMR.md)
  - [Amazon EMR Storage](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Amazon-EMR/Amazon-EMR-Storage.md)
  - [Amazon EMR Scaling and Serverless](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Amazon-EMR/Amazon-EMR-Scaling-and-Serverless.md)
  - [Amazon EMR Security](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Amazon-EMR/Amazon-EMR-Security.md)
- **Compute** — [folder index / decision guide](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Compute/README.md)
  - [AWS Lambda](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Compute/AWS-Lambda.md)
  - [AWS SAM (Serverless Application Model)](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Compute/AWS-SAM.md)
  - [Amazon API Gateway](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Compute/Amazon-API-Gateway.md)
  - [AWS Batch](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Compute/AWS-Batch.md)
  - [EC2 in Data Engineering](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Compute/EC2-for-Data-Engineering.md)
  - [AWS Graviton](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Compute/AWS-Graviton.md)
- **Containers** — [folder index / decision guide](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Containers/README.md)
  - [Docker Fundamentals](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Containers/Docker-Fundamentals.md)
  - [Amazon ECS](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Containers/Amazon-ECS.md)
  - [Amazon EKS](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Containers/Amazon-EKS.md)
  - [Amazon ECR](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Containers/Amazon-ECR.md)
- **Migration & Transfer Services** — [folder index / decision guide](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Migration-and-Transfer/README.md)
  - [AWS Application Discovery Service](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Migration-and-Transfer/AWS-Application-Discovery-Service.md)
  - [AWS Application Migration Service (MGN)](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Migration-and-Transfer/AWS-Application-Migration-Service-MGN.md)
  - [AWS Database Migration Service (DMS)](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Migration-and-Transfer/AWS-DMS.md)
  - [AWS Schema Conversion Tool (SCT)](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Migration-and-Transfer/AWS-Schema-Conversion-Tool-SCT.md)
  - [AWS DataSync](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Migration-and-Transfer/AWS-DataSync.md)
  - [AWS Storage Gateway](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Migration-and-Transfer/AWS-Storage-Gateway.md)
  - [AWS Direct Connect](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Migration-and-Transfer/AWS-Direct-Connect.md)
  - [AWS Snowball Family](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Migration-and-Transfer/AWS-Snowball-Family.md)
  - [AWS Data Exchange](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Migration-and-Transfer/AWS-Data-Exchange.md)
  - [AWS Transfer Family](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Migration-and-Transfer/AWS-Transfer-Family.md)

**Domain 1 next steps:** [Comparisons & Tradeoffs](02-Service-Comparisons-Tradeoffs/Domain-1-Data-Ingestion-and-Transformation.md) (Migration services incl. DataSync vs Storage Gateway vs Direct Connect vs Snowball; ECS vs EKS vs Fargate vs Batch; Glue vs EMR; where to run Spark; Kinesis vs Firehose vs Data Analytics vs MSK; where to transform a stream in flight; Parquet/ORC conversion; AppFlow vs Glue vs Migration services)

---

## Domain 2: Data Store Management (26%)

- [AWS Backup](01-Topic-Notes/Domain-2-Data-Store-Management/AWS-Backup.md)
- [AWS Lake Formation](01-Topic-Notes/Domain-2-Data-Store-Management/AWS-Lake-Formation.md)
- [Amazon DataZone](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-DataZone.md)
- [AWS Glue Data Catalog](01-Topic-Notes/Domain-2-Data-Store-Management/AWS-Glue-Data-Catalog.md)
- [Amazon SageMaker Catalog and Unified Studio](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-SageMaker-Catalog-and-Unified-Studio.md)
- [Amazon Aurora](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-Aurora.md)
- [Amazon RDS](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-RDS.md)
- **Amazon DynamoDB** — [hub](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-DynamoDB/Amazon-DynamoDB.md)
  - [Capacity & Performance](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-DynamoDB/Amazon-DynamoDB-Capacity-and-Performance.md)
  - [Operations & Indexes](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-DynamoDB/Amazon-DynamoDB-Operations-and-Indexes.md)
  - [Streams & CDC](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-DynamoDB/Amazon-DynamoDB-Streams-and-CDC.md)
  - [Security & Advanced Features](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-DynamoDB/Amazon-DynamoDB-Security-and-Advanced-Features.md)
- **Amazon S3** — [hub](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-S3/Amazon-S3.md)
  - [Security & Encryption](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-S3/Amazon-S3-Security-and-Encryption.md)
  - [Versioning & Replication](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-S3/Amazon-S3-Versioning-and-Replication.md)
  - [Storage Classes & Lifecycle](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-S3/Amazon-S3-Storage-Classes-and-Lifecycle.md)
  - [Amazon S3 Tables](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-S3/Amazon-S3-Tables.md)
  - [Amazon S3 Storage Lens](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-S3/Amazon-S3-Storage-Lens.md)
- [Amazon EBS](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-EBS.md)
- [Amazon EFS](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-EFS.md)
- [EC2 Instance Store](01-Topic-Notes/Domain-2-Data-Store-Management/EC2-Instance-Store.md)
- **Amazon Redshift** — [hub](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-Redshift/Amazon-Redshift.md)
  - [Data Modeling & Performance](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-Redshift/Amazon-Redshift-Data-Modeling-and-Performance.md)
  - [Data Loading & Integration](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-Redshift/Amazon-Redshift-Data-Loading-and-Integration.md)
  - [Workload Management & Scaling](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-Redshift/Amazon-Redshift-Workload-Management-and-Scaling.md)
  - [Advanced Features](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-Redshift/Amazon-Redshift-Advanced-Features.md)
  - [Redshift Serverless](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-Redshift/Amazon-Redshift-Serverless.md)
  - [Security & Operations](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-Redshift/Amazon-Redshift-Security-and-Operations.md)
- **Amazon OpenSearch Service** — [hub](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-OpenSearch-Service/Amazon-OpenSearch-Service.md)
  - [Architecture and Storage](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-OpenSearch-Service/Amazon-OpenSearch-Architecture-and-Storage.md)
  - [Index Management and Security](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-OpenSearch-Service/Amazon-OpenSearch-Index-Management-and-Security.md)
- [Amazon DocumentDB](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-DocumentDB.md)
- [Amazon MemoryDB for Redis](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-MemoryDB-for-Redis.md)
- [Amazon Keyspaces (Cassandra)](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-Keyspaces.md)
- [Amazon Neptune](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-Neptune.md)
- [Amazon Timestream](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-Timestream.md)

**Domain 2 next steps:** [Comparisons & Tradeoffs](02-Service-Comparisons-Tradeoffs/Domain-2-Data-Store-Management.md) (S3 vs EBS vs EFS vs Instance Store; DynamoDB vs RDS; RDS vs Aurora; purpose-built databases; Redshift vs Athena vs EMR vs RDS/Aurora; Glue vs Lake Formation; DataZone vs Lake Formation; Iceberg vs Hudi; OpenSearch Managed vs Serverless)

---

## Domain 3: Data Operations and Support (22%)

- **Amazon CloudWatch** — [hub](01-Topic-Notes/Domain-3-Data-Operations-and-Support/Amazon-CloudWatch/Amazon-CloudWatch.md)
  - [CloudWatch Logs](01-Topic-Notes/Domain-3-Data-Operations-and-Support/Amazon-CloudWatch/Amazon-CloudWatch-Logs.md)
- [AWS CloudTrail](01-Topic-Notes/Domain-3-Data-Operations-and-Support/AWS-CloudTrail.md)
- [AWS Config](01-Topic-Notes/Domain-3-Data-Operations-and-Support/AWS-Config.md)
- [AWS Trusted Advisor](01-Topic-Notes/Domain-3-Data-Operations-and-Support/AWS-Trusted-Advisor.md)
- [AWS Budgets and Cost Explorer](01-Topic-Notes/Domain-3-Data-Operations-and-Support/AWS-Budgets-and-Cost-Explorer.md)
- [AWS CloudFormation](01-Topic-Notes/Domain-3-Data-Operations-and-Support/AWS-CloudFormation.md)
- [AWS CDK](01-Topic-Notes/Domain-3-Data-Operations-and-Support/AWS-CDK.md)
- [AWS CI/CD Developer Tools](01-Topic-Notes/Domain-3-Data-Operations-and-Support/AWS-CICD-Developer-Tools.md) — CodeCommit, CodeBuild, CodeDeploy, CodePipeline
- [AWS Systems Manager](01-Topic-Notes/Domain-3-Data-Operations-and-Support/AWS-Systems-Manager.md)
- [Amazon Managed Grafana](01-Topic-Notes/Domain-3-Data-Operations-and-Support/Amazon-Managed-Grafana.md)
- **Amazon Athena** — [hub](01-Topic-Notes/Domain-3-Data-Operations-and-Support/Amazon-Athena/Amazon-Athena.md)
  - [ACID Transactions and Iceberg](01-Topic-Notes/Domain-3-Data-Operations-and-Support/Amazon-Athena/Amazon-Athena-ACID-and-Iceberg.md)
  - [Federated Queries](01-Topic-Notes/Domain-3-Data-Operations-and-Support/Amazon-Athena/Amazon-Athena-Federated-Queries.md)
- **Amazon QuickSight (Quick Suite)** — [hub](01-Topic-Notes/Domain-3-Data-Operations-and-Support/Amazon-QuickSight/Amazon-QuickSight.md)
  - [Security and Networking](01-Topic-Notes/Domain-3-Data-Operations-and-Support/Amazon-QuickSight/Amazon-QuickSight-Security-and-Networking.md)
  - [Calculations and ML Insights](01-Topic-Notes/Domain-3-Data-Operations-and-Support/Amazon-QuickSight/Amazon-QuickSight-Calculations-and-ML.md)
- [Amazon Managed Workflows for Apache Airflow (MWAA)](01-Topic-Notes/Domain-3-Data-Operations-and-Support/Amazon-MWAA.md)
- [AWS Glue Workflows and Triggers](01-Topic-Notes/Domain-3-Data-Operations-and-Support/AWS-Glue-Workflows-and-Triggers.md)
- [Amazon SNS & SQS](01-Topic-Notes/Domain-3-Data-Operations-and-Support/Amazon-SNS-SQS.md)

**Domain 3 next steps:** [Comparisons & Tradeoffs](02-Service-Comparisons-Tradeoffs/Domain-3-Data-Operations-and-Support.md) (Athena vs QuickSight vs Glue; Partition Projection vs Glue Partition Index; OpenSearch vs Athena; QuickSight vs OpenSearch Dashboards vs Grafana; Kinesis vs SQS vs SNS; SNS vs EventBridge; orchestration options; CloudWatch vs CloudTrail vs Config; Athena vs CloudWatch Logs Insights; CDK vs SAM vs CloudFormation; Budgets vs Cost Explorer; Trusted Advisor vs Budgets vs Config)

---

## Domain 4: Data Security and Governance (18%)

- [AWS IAM](01-Topic-Notes/Domain-4-Data-Security-and-Governance/AWS-IAM.md)
- [AWS Organizations](01-Topic-Notes/Domain-4-Data-Security-and-Governance/AWS-Organizations.md)
- [AWS KMS](01-Topic-Notes/Domain-4-Data-Security-and-Governance/AWS-KMS.md)
- [AWS Lake Formation (Security & Governance)](01-Topic-Notes/Domain-4-Data-Security-and-Governance/AWS-Lake-Formation-Security.md)
- [Amazon Macie](01-Topic-Notes/Domain-4-Data-Security-and-Governance/Amazon-Macie.md)
- [AWS Secrets Manager](01-Topic-Notes/Domain-4-Data-Security-and-Governance/AWS-Secrets-Manager.md)
- [SSM Parameter Store](01-Topic-Notes/Domain-4-Data-Security-and-Governance/SSM-Parameter-Store.md)
- [Amazon S3 Access Control](01-Topic-Notes/Domain-4-Data-Security-and-Governance/Amazon-S3-Access-Control.md)
- **Amazon VPC Networking** — [hub](01-Topic-Notes/Domain-4-Data-Security-and-Governance/Amazon-VPC-Networking/Amazon-VPC-Networking.md)
  - [VPC - Security and Monitoring](01-Topic-Notes/Domain-4-Data-Security-and-Governance/Amazon-VPC-Networking/Amazon-VPC-Security-and-Monitoring.md)
  - [VPC - Connectivity and Endpoints](01-Topic-Notes/Domain-4-Data-Security-and-Governance/Amazon-VPC-Networking/Amazon-VPC-Connectivity-and-Endpoints.md)
- [Amazon Route 53](01-Topic-Notes/Domain-4-Data-Security-and-Governance/Amazon-Route-53.md)
- [Amazon CloudFront](01-Topic-Notes/Domain-4-Data-Security-and-Governance/Amazon-CloudFront.md)
- [AWS WAF](01-Topic-Notes/Domain-4-Data-Security-and-Governance/AWS-WAF.md)
- [AWS Shield](01-Topic-Notes/Domain-4-Data-Security-and-Governance/AWS-Shield.md)

**Domain 4 next steps:** [Comparisons & Tradeoffs](02-Service-Comparisons-Tradeoffs/Domain-4-Data-Security-and-Governance.md) (IAM on Glue Catalog vs Lake Formation; GuardDuty vs Inspector vs Macie vs Security Hub vs IAM Access Analyzer; PII discovery & masking across 4 services; WAF vs Shield; Secrets Manager vs IAM DB auth; SSM Parameter Store vs Secrets Manager; VPC Endpoints Gateway vs Interface; SSE options across services; NACL vs Security Groups; VPC Peering vs PrivateLink vs VPC Endpoints; Site-to-Site VPN vs Direct Connect; CloudFront vs S3 Cross-Region Replication; SCPs vs plain IAM)

---

## Git Notes

Supplementary reference, not a DEA-C01 exam domain — practical Git skills for working with CodeCommit/CI-CD pipelines and version-controlled ETL code.

- [Index](04-Git-Notes/README.md)
  - [Git Basics](04-Git-Notes/01-Git-Basics.md)
  - [Branching and Merging](04-Git-Notes/02-Branching-and-Merging.md)
  - [Remote and Collaboration](04-Git-Notes/03-Remote-and-Collaboration.md)
  - [Advanced Git](04-Git-Notes/04-Advanced-Git.md)
  - [Git Maintenance and Recovery](04-Git-Notes/05-Git-Maintenance-and-Recovery.md)
  - [Git Command Comparisons & Tradeoffs](04-Git-Notes/Git-Command-Comparisons-Tradeoffs.md)

---

## Machine Learning & Generative AI on AWS

Not a separate exam domain, but genuinely tested — woven into Domains 1-4 via 10 specific skill bullets (SageMaker Catalog, SageMaker Unified Studio domains/units/projects, ML Lineage Tracking, Data Wrangler, vector index types, Bedrock knowledge-base vectorization, LLM integration). See [Exam-Tips-and-Strategy.md](Exam-Tips-and-Strategy.md) for the full map. This folder goes deeper than the exam needs for genuine background — the mapped pieces are the priority, the rest is bonus depth.

- [Index](05-Machine-Learning-and-GenAI/README.md)
  - [Amazon SageMaker Fundamentals](05-Machine-Learning-and-GenAI/01-Amazon-SageMaker-Fundamentals.md)
  - [SageMaker Data Labeling and Preparation](05-Machine-Learning-and-GenAI/02-SageMaker-Data-Labeling-and-Preparation.md)
  - [Foundation Models and Amazon Bedrock](05-Machine-Learning-and-GenAI/03-Foundation-Models-and-Amazon-Bedrock.md)
  - [Fine-Tuning and Model Customization](05-Machine-Learning-and-GenAI/04-Fine-Tuning-and-Model-Customization.md)
  - [Retrieval Augmented Generation](05-Machine-Learning-and-GenAI/05-Retrieval-Augmented-Generation.md)
  - [Vector Stores and Search Optimization](05-Machine-Learning-and-GenAI/06-Vector-Stores-and-Search-Optimization.md)
  - [Amazon Quick and Kendra](05-Machine-Learning-and-GenAI/07-Amazon-Quick-and-Kendra.md)
  - [Machine Learning Comparisons & Tradeoffs](05-Machine-Learning-and-GenAI/Machine-Learning-Comparisons-Tradeoffs.md)
