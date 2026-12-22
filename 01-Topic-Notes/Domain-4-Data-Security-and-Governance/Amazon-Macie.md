# Amazon Macie

## Overview

- A **fully managed data security and data privacy service** that uses **machine learning and pattern matching** to discover and protect sensitive data in AWS.
- Helps identify and alert on sensitive data, especially **PII** (personally identifiable information).
- Primary target: data sitting in **S3 buckets**.

```
S3 Buckets --(analyze)--> Macie --(discover sensitive data / PII)--> notify --> Amazon EventBridge --> integrations (SNS, Lambda, Security Hub, ...)
```

## Key Features

- Scans S3 bucket contents and **discovers PII** (names, addresses, credit card numbers, credentials, and more) automatically, without you writing detection rules yourself.
- Also surfaces **bucket-level security posture** findings (e.g. publicly accessible buckets, unencrypted buckets) alongside the content-level PII findings.
- Findings are published to **Amazon EventBridge**, so they can trigger downstream automation - a notification, a remediation Lambda, or an entry in AWS Security Hub.
- **Managed data identifiers** cover common PII patterns out of the box; **custom data identifiers** let you define your own regex-based patterns for organization-specific sensitive data.

## Common Use Cases

- Continuously auditing a data lake for **accidentally-ingested PII** before it's used downstream.
- Satisfying **compliance requirements** that call for demonstrable, automated sensitive-data discovery (GDPR, HIPAA, PCI-DSS-adjacent obligations).
- Feeding **Amazon EventBridge** to automatically alert a security team, or kick off a remediation workflow, the moment PII is discovered somewhere it shouldn't be.

## Pricing Notes

- Pay for **S3 bucket evaluation** (inventory/monitoring) plus **sensitive data discovery jobs**, which scale with the amount of data actually scanned - running it continuously across a very large data lake can get expensive, so scoping jobs (specific buckets/prefixes, sampling) matters in practice.

## Exam Tips / Gotchas

- Macie's job is **discovery and alerting**, not masking/remediation itself - once it finds PII, you still need a separate mechanism (Glue DataBrew, Redshift masking, a Lambda remediation triggered via EventBridge) to actually act on it.
- Macie is **S3-focused** - if a question describes scanning a relational database or DynamoDB table directly for PII, Macie isn't the native fit (though data could be exported to S3 first).
- "Automatically discover PII at scale across S3, using ML, with no custom detection rules required" is Macie's signature exam phrase.

## Related

- [Amazon S3 Access Control](Amazon-S3-Access-Control.md)
- [Data Masking and Anonymization](../../00-Core-Concepts/Data-Masking-and-Anonymization.md)
- [Amazon EventBridge](../Domain-1-Data-Ingestion-and-Transformation/Amazon-EventBridge.md)
- [AWS Glue DataBrew](../Domain-1-Data-Ingestion-and-Transformation/AWS-Glue-DataBrew.md)
- [AWS Glue Studio and Data Quality](../Domain-1-Data-Ingestion-and-Transformation/AWS-Glue/AWS-Glue-Studio-and-Data-Quality.md#detect-pii-transform) - Detect PII transform catches PII inside a Glue ETL job, instead of scanning data already at rest
- [Amazon S3 - Security & Encryption](../Domain-2-Data-Store-Management/Amazon-S3/Amazon-S3-Security-and-Encryption.md#s3-object-lambda) - S3 Object Lambda masks PII per-consumer at read time, without changing the stored object
