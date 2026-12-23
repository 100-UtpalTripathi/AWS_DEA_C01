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

## Subscriptions, Entitlements, and Revisions

- A **product** is the unit you subscribe to; each product is made of **data sets**, and each data set is made of **revisions** (immutable, timestamped snapshots of that data set's assets/files).
- Subscribing to a product grants an **entitlement** - the right to access that product's current and future revisions for the subscription's duration.
- When a provider **publishes a new revision** (or adds a new data set to a product you're subscribed to), AWS Data Exchange emits an **EventBridge event** - `Revision Published To Data Set` - to every subscriber with an active entitlement. This is how a subscriber finds out new data has landed, without polling.
- **Auto-export to S3**: configure a subscription to automatically copy every newly published revision's assets straight into an **S3 bucket of your choice**, no manual export step and no custom polling/download logic needed.
  - Requires the target bucket to have a **bucket policy permitting AWS Data Exchange to write to it**, and **Requester Pays must be disabled** on the bucket.
  - If the bucket uses **SSE-KMS**, the principal configuring the auto-export job needs `kms:CreateGrant` on the key.
  - Default S3 object key pattern: `{Revision.CreatedAt}/{Asset.Name}`.
  - Emits its own EventBridge events - `Auto-export Job Completed` / `Auto-export Job Failed` - published on a best-effort basis, so pair them with a periodic reconciliation check rather than treating "no failure event" as a hard guarantee of success.

```
Provider publishes a new revision
        |
        v
EventBridge: "Revision Published To Data Set"  -->  (optional) auto-export job --> S3 bucket
                                                            |
                                                            v
                                            EventBridge: "Auto-export Job Completed/Failed"
```

> **Exam tip:** "automatically land new third-party data in S3 the moment a provider publishes it, no manual subscribe-and-download" -> **AWS Data Exchange auto-export**, triggered off `Revision Published To Data Set`. If a scenario instead needs your own code to react to a new revision (e.g. kick off a Glue job), subscribe to the **EventBridge event directly** rather than relying on auto-export's S3-only delivery.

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
- [Amazon EventBridge](../Amazon-EventBridge.md)
- [Amazon AppFlow](../Amazon-AppFlow.md) - another no-code way to land external data in AWS, but from named SaaS apps rather than a data marketplace
