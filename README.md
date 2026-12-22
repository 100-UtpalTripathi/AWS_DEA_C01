# AWS Certified Data Engineer – Associate (DEA-C01) — Study Progress Tracker

Progress tracker for certification prep notes. Check items off as each service is studied. For pure navigation — every note, nested exactly as the folders are, no checkboxes — see [INDEX.md](INDEX.md). For a running log of concepts/tradeoffs missed while solving test series — see [Test-Series-Review.md](Test-Series-Review.md).

## Core Data Engineering Concepts

Cross-cutting concepts that aren't tied to one AWS service but show up across domains (ETL performance, data quality).

- [ ] [Data Sampling Techniques](00-Core-Concepts/Data-Sampling-Techniques.md)
- [ ] [Data Skew and Partitioning Strategies](00-Core-Concepts/Data-Skew-and-Partitioning.md)
- [ ] [Data Validation and Profiling](00-Core-Concepts/Data-Validation-and-Profiling.md)
- [ ] [Data Masking and Anonymization](00-Core-Concepts/Data-Masking-and-Anonymization.md)
- [ ] [Data Residency and Compliance](00-Core-Concepts/Data-Residency-and-Compliance.md)
- [ ] [AWS Well-Architected Framework](00-Core-Concepts/AWS-Well-Architected-Framework.md)
- [ ] [Accessing AWS](00-Core-Concepts/Accessing-AWS.md)

## Domain 1: Data Ingestion and Transformation (34%)

- [x] [Amazon Kinesis Data Streams](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Amazon-Kinesis-Data-Streams/Amazon-Kinesis-Data-Streams.md) - overview + decision guide
  - [x] [Kinesis Producers and Consumers](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Amazon-Kinesis-Data-Streams/Kinesis-Producers-and-Consumers.md)
  - [x] [Kinesis Operations and Troubleshooting](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Amazon-Kinesis-Data-Streams/Kinesis-Operations-and-Troubleshooting.md)
- [x] [Amazon Kinesis Data Firehose](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Amazon-Kinesis-Data-Firehose.md)
- [x] [Amazon Kinesis Data Analytics / Managed Service for Apache Flink](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Amazon-Kinesis-Data-Analytics.md)
- [x] [Amazon MSK (Managed Streaming for Apache Kafka)](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Amazon-MSK.md)
- [x] [AWS Glue](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/AWS-Glue/AWS-Glue.md) - overview + decision guide
  - [x] [AWS Glue ETL](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/AWS-Glue/AWS-Glue-ETL.md)
  - [x] [AWS Glue Studio and Data Quality](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/AWS-Glue/AWS-Glue-Studio-and-Data-Quality.md)
- [x] [AWS Glue DataBrew](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/AWS-Glue-DataBrew.md)
- [x] [Apache Spark](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Apache-Spark.md)
- [ ] [AWS Step Functions](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/AWS-Step-Functions.md)
- [ ] [Amazon EventBridge](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Amazon-EventBridge.md)
- [ ] [Migration & Transfer Services](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Migration-and-Transfer/README.md) - overview + decision guide
  - [ ] [AWS Application Discovery Service](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Migration-and-Transfer/AWS-Application-Discovery-Service.md)
  - [ ] [AWS Application Migration Service (MGN)](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Migration-and-Transfer/AWS-Application-Migration-Service-MGN.md)
  - [ ] [AWS Database Migration Service (DMS)](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Migration-and-Transfer/AWS-DMS.md)
  - [ ] [AWS Schema Conversion Tool (SCT)](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Migration-and-Transfer/AWS-Schema-Conversion-Tool-SCT.md)
  - [ ] [AWS DataSync](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Migration-and-Transfer/AWS-DataSync.md)
  - [ ] [AWS Snowball Family](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Migration-and-Transfer/AWS-Snowball-Family.md)
  - [ ] [AWS Data Exchange](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Migration-and-Transfer/AWS-Data-Exchange.md)
  - [ ] [AWS Transfer Family](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Migration-and-Transfer/AWS-Transfer-Family.md)
- [ ] [Amazon AppFlow](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Amazon-AppFlow.md)
- [x] [Amazon EMR](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Amazon-EMR/Amazon-EMR.md) - overview + decision guide
  - [x] [Amazon EMR Storage](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Amazon-EMR/Amazon-EMR-Storage.md)
  - [x] [Amazon EMR Scaling and Serverless](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Amazon-EMR/Amazon-EMR-Scaling-and-Serverless.md)
  - [ ] [Amazon EMR Security](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Amazon-EMR/Amazon-EMR-Security.md)
- [x] [Compute](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Compute/README.md) - overview + decision guide
  - [x] [AWS Lambda](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Compute/AWS-Lambda.md)
  - [x] [AWS SAM](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Compute/AWS-SAM.md)
  - [ ] [Amazon API Gateway](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Compute/Amazon-API-Gateway.md)
  - [x] [AWS Batch](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Compute/AWS-Batch.md)
  - [x] [EC2 in Data Engineering](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Compute/EC2-for-Data-Engineering.md)
  - [x] [AWS Graviton](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Compute/AWS-Graviton.md)
- [x] [Containers](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Containers/README.md) - overview + decision guide
  - [x] [Docker Fundamentals](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Containers/Docker-Fundamentals.md)
  - [x] [Amazon ECS](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Containers/Amazon-ECS.md)
  - [x] [Amazon EKS](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Containers/Amazon-EKS.md)
  - [x] [Amazon ECR](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Containers/Amazon-ECR.md)

**Comparisons & Tradeoffs:** [Domain-1-Data-Ingestion-and-Transformation.md](02-Service-Comparisons-Tradeoffs/Domain-1-Data-Ingestion-and-Transformation.md)  
**Practice Questions:** [questions.md](03-Practice-Questions-and-Doubts/Domain-1-Data-Ingestion-and-Transformation/questions.md) | **Doubts:** [doubts.md](03-Practice-Questions-and-Doubts/Domain-1-Data-Ingestion-and-Transformation/doubts.md)

## Domain 2: Data Store Management (26%)

- [ ] [Amazon S3](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-S3/Amazon-S3.md) - see also: [Security & Encryption](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-S3/Amazon-S3-Security-and-Encryption.md), [Versioning & Replication](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-S3/Amazon-S3-Versioning-and-Replication.md), [Storage Classes & Lifecycle](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-S3/Amazon-S3-Storage-Classes-and-Lifecycle.md)
  - [ ] [Amazon S3 Tables](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-S3/Amazon-S3-Tables.md)
  - [ ] [Amazon S3 Storage Lens](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-S3/Amazon-S3-Storage-Lens.md)
- [ ] [Amazon Redshift](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-Redshift/Amazon-Redshift.md) - see also: [Data Modeling & Performance](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-Redshift/Amazon-Redshift-Data-Modeling-and-Performance.md), [Data Loading & Integration](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-Redshift/Amazon-Redshift-Data-Loading-and-Integration.md), [Workload Management & Scaling](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-Redshift/Amazon-Redshift-Workload-Management-and-Scaling.md), [Advanced Features](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-Redshift/Amazon-Redshift-Advanced-Features.md)
  - [ ] [Redshift Serverless](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-Redshift/Amazon-Redshift-Serverless.md)
  - [ ] [Redshift Security & Operations](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-Redshift/Amazon-Redshift-Security-and-Operations.md)
- [ ] [Amazon RDS](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-RDS.md)
- [ ] [Amazon Aurora](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-Aurora.md)
- [ ] [Amazon DynamoDB](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-DynamoDB/Amazon-DynamoDB.md) - see also: [Capacity & Performance](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-DynamoDB/Amazon-DynamoDB-Capacity-and-Performance.md), [Operations & Indexes](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-DynamoDB/Amazon-DynamoDB-Operations-and-Indexes.md), [Streams & CDC](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-DynamoDB/Amazon-DynamoDB-Streams-and-CDC.md), [Security & Advanced Features](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-DynamoDB/Amazon-DynamoDB-Security-and-Advanced-Features.md)
- [x] [AWS Lake Formation](01-Topic-Notes/Domain-2-Data-Store-Management/AWS-Lake-Formation.md)
- [ ] [Amazon DataZone](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-DataZone.md)
- [x] [AWS Glue Data Catalog](01-Topic-Notes/Domain-2-Data-Store-Management/AWS-Glue-Data-Catalog.md)
- [x] [Amazon OpenSearch Service](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-OpenSearch-Service/Amazon-OpenSearch-Service.md) - overview + decision guide
  - [x] [Architecture and Storage](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-OpenSearch-Service/Amazon-OpenSearch-Architecture-and-Storage.md)
  - [x] [Index Management and Security](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-OpenSearch-Service/Amazon-OpenSearch-Index-Management-and-Security.md)
- [ ] [Amazon Timestream](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-Timestream.md)
- [ ] [Amazon DocumentDB](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-DocumentDB.md)
- [ ] [Amazon MemoryDB for Redis](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-MemoryDB-for-Redis.md)
- [ ] [Amazon Keyspaces](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-Keyspaces.md)
- [ ] [Amazon Neptune](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-Neptune.md)
- [ ] [Amazon EBS](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-EBS.md)
- [ ] [Amazon EFS](01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-EFS.md)
- [ ] [EC2 Instance Store](01-Topic-Notes/Domain-2-Data-Store-Management/EC2-Instance-Store.md)
- [ ] [AWS Backup](01-Topic-Notes/Domain-2-Data-Store-Management/AWS-Backup.md) (incl. Backup Vault Lock)

**Comparisons & Tradeoffs:** [Domain-2-Data-Store-Management.md](02-Service-Comparisons-Tradeoffs/Domain-2-Data-Store-Management.md)  
**Practice Questions:** [questions.md](03-Practice-Questions-and-Doubts/Domain-2-Data-Store-Management/questions.md) | **Doubts:** [doubts.md](03-Practice-Questions-and-Doubts/Domain-2-Data-Store-Management/doubts.md)

## Domain 3: Data Operations and Support (22%)

- [ ] [Amazon CloudWatch](01-Topic-Notes/Domain-3-Data-Operations-and-Support/Amazon-CloudWatch/Amazon-CloudWatch.md) - overview + decision guide
  - [ ] [CloudWatch Logs](01-Topic-Notes/Domain-3-Data-Operations-and-Support/Amazon-CloudWatch/Amazon-CloudWatch-Logs.md)
- [ ] [AWS CloudTrail](01-Topic-Notes/Domain-3-Data-Operations-and-Support/AWS-CloudTrail.md)
- [ ] [AWS Config](01-Topic-Notes/Domain-3-Data-Operations-and-Support/AWS-Config.md)
- [ ] [AWS CloudFormation](01-Topic-Notes/Domain-3-Data-Operations-and-Support/AWS-CloudFormation.md)
- [ ] [AWS CDK](01-Topic-Notes/Domain-3-Data-Operations-and-Support/AWS-CDK.md)
- [ ] [AWS CI/CD Developer Tools](01-Topic-Notes/Domain-3-Data-Operations-and-Support/AWS-CICD-Developer-Tools.md) (CodeCommit, CodeBuild, CodeDeploy, CodePipeline)
- [ ] [AWS Budgets and Cost Explorer](01-Topic-Notes/Domain-3-Data-Operations-and-Support/AWS-Budgets-and-Cost-Explorer.md)
- [ ] [AWS Systems Manager](01-Topic-Notes/Domain-3-Data-Operations-and-Support/AWS-Systems-Manager.md)
- [ ] [Amazon Managed Grafana](01-Topic-Notes/Domain-3-Data-Operations-and-Support/Amazon-Managed-Grafana.md)
- [ ] [AWS Trusted Advisor](01-Topic-Notes/Domain-3-Data-Operations-and-Support/AWS-Trusted-Advisor.md)
- [x] [Amazon Athena](01-Topic-Notes/Domain-3-Data-Operations-and-Support/Amazon-Athena/Amazon-Athena.md) - overview + decision guide
  - [x] [ACID Transactions and Iceberg](01-Topic-Notes/Domain-3-Data-Operations-and-Support/Amazon-Athena/Amazon-Athena-ACID-and-Iceberg.md)
  - [x] [Federated Queries](01-Topic-Notes/Domain-3-Data-Operations-and-Support/Amazon-Athena/Amazon-Athena-Federated-Queries.md)
- [x] [Amazon QuickSight (Quick Suite)](01-Topic-Notes/Domain-3-Data-Operations-and-Support/Amazon-QuickSight/Amazon-QuickSight.md) - overview + decision guide
  - [x] [Security and Networking](01-Topic-Notes/Domain-3-Data-Operations-and-Support/Amazon-QuickSight/Amazon-QuickSight-Security-and-Networking.md)
  - [x] [Calculations and ML Insights](01-Topic-Notes/Domain-3-Data-Operations-and-Support/Amazon-QuickSight/Amazon-QuickSight-Calculations-and-ML.md)
- [ ] [Amazon Managed Workflows for Apache Airflow (MWAA)](01-Topic-Notes/Domain-3-Data-Operations-and-Support/Amazon-MWAA.md)
- [x] [AWS Glue Workflows and Triggers](01-Topic-Notes/Domain-3-Data-Operations-and-Support/AWS-Glue-Workflows-and-Triggers.md)
- [ ] [Amazon SNS & SQS](01-Topic-Notes/Domain-3-Data-Operations-and-Support/Amazon-SNS-SQS.md)

**Comparisons & Tradeoffs:** [Domain-3-Data-Operations-and-Support.md](02-Service-Comparisons-Tradeoffs/Domain-3-Data-Operations-and-Support.md)  
**Practice Questions:** [questions.md](03-Practice-Questions-and-Doubts/Domain-3-Data-Operations-and-Support/questions.md) | **Doubts:** [doubts.md](03-Practice-Questions-and-Doubts/Domain-3-Data-Operations-and-Support/doubts.md)

## Domain 4: Data Security and Governance (18%)

- [ ] [AWS IAM](01-Topic-Notes/Domain-4-Data-Security-and-Governance/AWS-IAM.md)
- [ ] [AWS Organizations](01-Topic-Notes/Domain-4-Data-Security-and-Governance/AWS-Organizations.md)
- [ ] [AWS KMS](01-Topic-Notes/Domain-4-Data-Security-and-Governance/AWS-KMS.md)
- [x] [AWS Lake Formation (Security & Governance)](01-Topic-Notes/Domain-4-Data-Security-and-Governance/AWS-Lake-Formation-Security.md)
- [ ] [Amazon Macie](01-Topic-Notes/Domain-4-Data-Security-and-Governance/Amazon-Macie.md)
- [ ] [AWS Secrets Manager](01-Topic-Notes/Domain-4-Data-Security-and-Governance/AWS-Secrets-Manager.md)
- [ ] [SSM Parameter Store](01-Topic-Notes/Domain-4-Data-Security-and-Governance/SSM-Parameter-Store.md)
- [ ] [Amazon VPC Networking](01-Topic-Notes/Domain-4-Data-Security-and-Governance/Amazon-VPC-Networking/Amazon-VPC-Networking.md) - overview + decision guide
  - [ ] [VPC - Security and Monitoring](01-Topic-Notes/Domain-4-Data-Security-and-Governance/Amazon-VPC-Networking/Amazon-VPC-Security-and-Monitoring.md)
  - [ ] [VPC - Connectivity and Endpoints](01-Topic-Notes/Domain-4-Data-Security-and-Governance/Amazon-VPC-Networking/Amazon-VPC-Connectivity-and-Endpoints.md)
- [ ] [Amazon S3 Access Control](01-Topic-Notes/Domain-4-Data-Security-and-Governance/Amazon-S3-Access-Control.md)
- [ ] [AWS WAF](01-Topic-Notes/Domain-4-Data-Security-and-Governance/AWS-WAF.md)
- [ ] [AWS Shield](01-Topic-Notes/Domain-4-Data-Security-and-Governance/AWS-Shield.md)
- [ ] [Amazon Route 53](01-Topic-Notes/Domain-4-Data-Security-and-Governance/Amazon-Route-53.md)
- [ ] [Amazon CloudFront](01-Topic-Notes/Domain-4-Data-Security-and-Governance/Amazon-CloudFront.md)

**Comparisons & Tradeoffs:** [Domain-4-Data-Security-and-Governance.md](02-Service-Comparisons-Tradeoffs/Domain-4-Data-Security-and-Governance.md)  
**Practice Questions:** [questions.md](03-Practice-Questions-and-Doubts/Domain-4-Data-Security-and-Governance/questions.md) | **Doubts:** [doubts.md](03-Practice-Questions-and-Doubts/Domain-4-Data-Security-and-Governance/doubts.md)

## Git Notes (Basic to Advanced)

Supplementary reference, not an exam domain — practical Git skills for working with CodeCommit/CI-CD pipelines and version-controlled ETL code.

- [ ] [Git Basics](04-Git-Notes/01-Git-Basics.md)
- [ ] [Branching and Merging](04-Git-Notes/02-Branching-and-Merging.md)
- [ ] [Remote and Collaboration](04-Git-Notes/03-Remote-and-Collaboration.md) (`diff`, `blame`, `fetch`)
- [ ] [Advanced Git](04-Git-Notes/04-Advanced-Git.md) (`stash`, `rebase`, `cherry-pick`)
- [ ] [Git Maintenance and Recovery](04-Git-Notes/05-Git-Maintenance-and-Recovery.md) (`fsck`, `gc`, `reflog`)
- [ ] [Git Command Comparisons & Tradeoffs](04-Git-Notes/Git-Command-Comparisons-Tradeoffs.md)

## Machine Learning & Generative AI on AWS

Supplementary reference, not a DEA-C01 exam domain — SageMaker's ML lifecycle, foundation models, Amazon Bedrock, fine-tuning, RAG/vector search, and Amazon Quick/Kendra. Some pieces (Feature Store, Ground Truth, Data Wrangler) are genuinely DEA-relevant; most of this deck goes well beyond the official blueprint.

- [ ] [Amazon SageMaker Fundamentals](05-Machine-Learning-and-GenAI/01-Amazon-SageMaker-Fundamentals.md)
- [ ] [SageMaker Data Labeling and Preparation](05-Machine-Learning-and-GenAI/02-SageMaker-Data-Labeling-and-Preparation.md)
- [ ] [Foundation Models and Amazon Bedrock](05-Machine-Learning-and-GenAI/03-Foundation-Models-and-Amazon-Bedrock.md)
- [ ] [Fine-Tuning and Model Customization](05-Machine-Learning-and-GenAI/04-Fine-Tuning-and-Model-Customization.md)
- [ ] [Retrieval Augmented Generation](05-Machine-Learning-and-GenAI/05-Retrieval-Augmented-Generation.md)
- [ ] [Vector Stores and Search Optimization](05-Machine-Learning-and-GenAI/06-Vector-Stores-and-Search-Optimization.md)
- [ ] [Amazon Quick and Kendra](05-Machine-Learning-and-GenAI/07-Amazon-Quick-and-Kendra.md)
- [ ] [Machine Learning Comparisons & Tradeoffs](05-Machine-Learning-and-GenAI/Machine-Learning-Comparisons-Tradeoffs.md)

