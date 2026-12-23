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

## Macie vs. GuardDuty vs. Inspector vs. Security Hub vs. IAM Access Analyzer

Five security services that frequently get confused on the exam because they all "find security problems" - but each owns a genuinely different slice of the problem.

| Criteria | Macie | GuardDuty | Inspector | Security Hub | IAM Access Analyzer |
|---|---|---|---|---|---|
| What it watches | **S3 object contents** | Account activity: CloudTrail, VPC Flow Logs, DNS logs, S3 data events, EKS audit logs | **Software/package vulnerabilities** on EC2, ECR container images, Lambda functions | **Findings from other tools** (aggregates, doesn't generate new raw signal) | **Resource policies** (S3, KMS, IAM roles, Lambda, SQS, Secrets Manager, ...) |
| What it finds | Sensitive data (PII, credentials) sitting in buckets, plus risky bucket posture | Threats: compromised credentials, crypto-mining, malicious/anomalous API calls, unusual network traffic | Known CVEs, and network-reachability issues on scanned resources | A normalized, centralized view + automated compliance checks (CIS, PCI-DSS, etc.) across every connected service | Resources **unintentionally shared with a principal outside your account/org** |
| Mechanism | ML + pattern matching on data **content** | ML/anomaly detection on activity **logs** | Continuous vulnerability **scanning** | Aggregation + normalization, no independent detection of its own | Static policy **analysis** (also generates least-privilege policies from activity, see [AWS IAM](AWS-IAM.md)) |
| Best for | "Discover where PII already lives in S3, no detection rules to write" | "Detect an active threat/compromise in progress" | "Is this EC2 fleet/container image/Lambda running vulnerable software?" | "One dashboard for every security finding across the account/org" | "Did we accidentally expose this bucket/key/role to an external account?" |

> **Exam tip:** content-level sensitive data in S3 -> **Macie**. Active threats/anomalous behavior -> **GuardDuty**. Known vulnerabilities in running software -> **Inspector**. "Bring every finding into one place" -> **Security Hub** (it doesn't detect anything new itself). "Did we leak access to an outside account?" -> **IAM Access Analyzer**. Full five-way comparison table also lives in [Domain 4 Service Comparisons](../../02-Service-Comparisons-Tradeoffs/Domain-4-Data-Security-and-Governance.md).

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
