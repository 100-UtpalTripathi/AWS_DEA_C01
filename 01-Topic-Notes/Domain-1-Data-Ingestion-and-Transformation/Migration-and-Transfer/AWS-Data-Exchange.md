# AWS Data Exchange

> Part of the [Migration & Transfer](README.md) services.

## Overview

- A marketplace to **find, subscribe to, and use third-party data** directly within AWS.
- Example providers/datasets (illustrative of scale):
  - **Reuters** - 2.2M+ unique news stories per year, multiple languages.
  - **Change Healthcare** - 14B+ healthcare transactions and $1T+ in claims processed/anonymized annually.
  - **Dun & Bradstreet** - 330M+ global business records.
  - **Foursquare** - location data from 220M+ consumers, 60M+ global commercial venues.
- Once subscribed to a data product, use the **AWS Data Exchange API** to load the data directly into **Amazon S3**, then analyze it with any AWS analytics/ML service (Athena, SageMaker, etc.).

```
AWS Data Exchange --(subscribe + API load)--> Amazon S3 --> Amazon SageMaker / Athena / etc.
```

## Other Data Exchange Products

**AWS Data Exchange for Redshift:**

- Find and subscribe to third-party data that you can **query directly inside a Redshift data warehouse** within minutes - no separate load/ETL step.
- You can also **license your own data** to others through Redshift via Data Exchange.

**AWS Data Exchange for APIs:**

- Subscribe to third-party **APIs** with consistent access via the AWS SDKs.
- Consistent, AWS-native authentication and governance, instead of managing separate API keys/auth per provider.

## Use Cases

- Need external reference/enrichment data (financial market data, healthcare claims, business firmographics, location data) without negotiating and building a separate integration per vendor.
- Want to **sell or license** your own dataset to other AWS customers.

> **Exam tip:** "Need to bring in third-party data for analysis, licensed and billed through AWS" -> **AWS Data Exchange**. This is about *data you don't own* - distinguish it from DMS/DataSync/Snowball, which move data you already have.

## Related

- [Amazon S3](../../Domain-2-Data-Store-Management/Amazon-S3/Amazon-S3.md)
- [Amazon Redshift](../../Domain-2-Data-Store-Management/Amazon-Redshift/Amazon-Redshift.md)
