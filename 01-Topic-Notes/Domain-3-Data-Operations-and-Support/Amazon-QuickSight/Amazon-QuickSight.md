# Amazon QuickSight (part of Amazon Quick Suite)

## Overview

Business analytics and visualizations in the cloud.

- **QuickSight is part of the larger Quick Suite** (QuickSight was the standalone product name before Quick Suite).
- **Naming update:** Quick Suite has since evolved further into **[Amazon Quick](../../../05-Machine-Learning-and-GenAI/07-Amazon-Quick-and-Kendra.md)** (GA April 2026), AWS's agentic AI employee assistant - inside Amazon Quick, this BI capability is now called **"Quick Sight."** The underlying engine (SPICE, row/column-level security, visualizations) is unchanged; only the surrounding product name has moved.
- Fast, cloud-powered BI service letting any employee: build **visualizations**, build **paginated reports**, perform **ad-hoc analysis**, get **alerts on detected anomalies**, and get insights **on any device**.
- **Serverless.**
- Deeper dives live in their own notes:
  - [Security and Networking](Amazon-QuickSight-Security-and-Networking.md) - VPC access, row/column-level security, cross-region/cross-account connectivity, user management
  - [Calculations and ML Insights](Amazon-QuickSight-Calculations-and-ML.md) - dashboards, ML-powered insights, calculated fields, Level-Aware Calculations, FLOAT vs FIXED

## Data Sources

Redshift, Aurora/RDS, Athena, OpenSearch, IoT Analytics, EC2-hosted databases, files (S3 or on-premises: Excel, CSV/TSV, common/extended log format), and any **SaaS app** (e.g. Salesforce) or **JDBC/ODBC** source.

- **Data preparation** allows limited ETL within QuickSight itself.

## SPICE

**S**uper-fast, **P**arallel, **I**n-memory **C**alculation **E**ngine.

- Datasets are **imported into SPICE**: columnar storage, in-memory, with machine-code generation for query execution.
- **Each user gets 10 GB of SPICE** by default.
- **Highly available/durable**, scales to **hundreds of thousands of users**.
- Accelerates interactive queries that would otherwise **time out** querying the source directly (e.g. hitting Athena directly in "Direct Query" mode).
- **Caveat**: if importing data into SPICE itself takes **more than 30 minutes**, *that* import will time out.

### SPICE (Import) vs. Direct Query Mode

| Criteria | SPICE | Direct Query |
|---|---|---|
| Data location | Imported/cached in-memory | Queried live against the source each time |
| Query speed | Very fast | Depends entirely on the source's own performance |
| Freshness | As of last import/refresh | Always current |
| Best for | Large/complex queries, many concurrent users, dashboards | Small datasets, or when absolute real-time freshness is required |

> **Exam tip:** "a large or complex Athena/Redshift query keeps timing out in QuickSight" -> import it into **SPICE** instead of querying directly. "data must always reflect the live source, no caching allowed" -> **Direct Query**.

## Use Cases

Interactive ad-hoc data exploration, dashboards and KPIs, analyzing/visualizing logs in S3, on-prem databases, AWS sources (RDS/Redshift/Athena/S3), SaaS apps, or any JDBC/ODBC source.

## Anti-Patterns

- **ETL** - QuickSight can do *some* transformation during data prep, but **use Glue** for real ETL work.

> **Exam tip:** QuickSight's anti-pattern list mirrors Athena's - visualization and light ad-hoc analysis are the job; heavy transformation belongs upstream in Glue.

## Pricing

| Plan | Annual subscription | Month-to-month |
|---|---|---|
| Standard | $9/user/month | $12/user/month |
| Enterprise | $18/user/month | $24/user/month |
| With QuickSight Q | $28/user/month | $34/user/month |
| Extra SPICE (beyond 10GB) | $0.25/GB/month (Standard), $0.38/GB/month (Enterprise) | - |

- **Enterprise edition adds**: encryption at rest, Microsoft Active Directory integration, column-level security.

## Related

- [Amazon Athena](../Amazon-Athena/Amazon-Athena.md)
- [Amazon Redshift](../../Domain-2-Data-Store-Management/Amazon-Redshift/Amazon-Redshift.md)
- [AWS Glue](../../Domain-1-Data-Ingestion-and-Transformation/AWS-Glue/AWS-Glue.md)
- [Amazon OpenSearch Service](../../Domain-2-Data-Store-Management/Amazon-OpenSearch-Service/Amazon-OpenSearch-Service.md)
- [Amazon Quick and Kendra](../../../05-Machine-Learning-and-GenAI/07-Amazon-Quick-and-Kendra.md) - QuickSight's current home inside the Amazon Quick product, plus its ML-powered insights/anomaly-detection capability
