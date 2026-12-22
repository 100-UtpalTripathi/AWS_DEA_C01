# Amazon Athena - Federated Queries

> Part of the [Amazon Athena](Amazon-Athena.md) services.

## Overview

- Lets Athena query data from sources **other than S3**, using the same SQL interface.
- **Data source connectors** translate between the source and Athena - these connectors **run on Lambda**.

```
Amazon Athena --> Data source connectors (Lambda) --> Amazon DynamoDB
                                                    --> Amazon DocumentDB (MongoDB-compatible)
                                                    --> Amazon CloudWatch
                                                    --> ...
```

## Available Connectors

- **AWS-native**: CloudWatch, DynamoDB, DocumentDB, RDS, OpenSearch, JDBC, custom connectors.
- **Third-party**: Cloudera, HBase, Kafka, Oracle, Snowflake, Teradata, and more.

```sql
SELECT
  log_stream as ec2_instance,
  Regexp_extract(message, '.*orderId=(\d+) .*', 1) AS orderId,
  message AS order_processor_log,
  Regexp_extract(message, '(.*):.*', 1) AS log_level
FROM MyCloudwatchCatalog."/var/ecommerce-engine/orderprocessor".all_log_streams
WHERE Regexp_extract(message, '(.*):.*', 1) != 'INFO'
```
*Querying CloudWatch Logs directly through Athena via a federated connector.*

## Key Features

- **Views on federated data sources** are stored in **AWS Glue**, just like any other Athena view.
- Can integrate with **AWS Secrets Manager** for connector credentials, if you configure a **VPC private endpoint** for it.
- Some connectors **integrate with AWS Glue**, which enables **fine-grained access control via Lake Formation** on top of the federated source (e.g. Redshift, BigQuery, DynamoDB, Snowflake, MySQL).
- **Cross-account federated queries** are possible, with the right permissions.
- **Passthrough queries** let you use the **native query language of the source** instead of Athena's SQL dialect, when a connector supports it.
- Some connectors can also be used as **Spark data sources**.

> **Exam tip:** "need to join data that lives in DynamoDB/RDS/CloudWatch with data in S3, in one Athena query" -> **Federated Queries** via the appropriate data source connector - no separate ETL step needed to bring it into S3 first.

## Related

- [Amazon Athena](Amazon-Athena.md)
- [Amazon DynamoDB](../../Domain-2-Data-Store-Management/Amazon-DynamoDB/Amazon-DynamoDB.md)
- [AWS Secrets Manager](../../Domain-4-Data-Security-and-Governance/AWS-Secrets-Manager.md)
- [AWS Lake Formation (Security & Governance)](../../Domain-4-Data-Security-and-Governance/AWS-Lake-Formation-Security.md)
