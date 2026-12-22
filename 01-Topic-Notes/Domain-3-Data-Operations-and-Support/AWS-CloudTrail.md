# AWS CloudTrail

## Overview

- Provides **governance, compliance, and audit** for your AWS account.
- **Enabled by default** - every account already has a default event history, even without creating a trail.
- Gives you a **history of events/API calls** made within your account, from:
  - The **Console**
  - The **SDK**
  - The **CLI**
  - **AWS Services** (service-to-service calls)
- Can deliver logs to **CloudWatch Logs** or **S3**.
- A **trail** can cover **All Regions** (default) or a **single Region**.
- **CloudTrail is a Global service**, distinct from CloudWatch and Config, which are per-Region.

```
Console / SDK / CLI / AWS Services --> CloudTrail --> Inspect & Audit (CloudTrail Console)
                                                    --> CloudWatch Logs
                                                    --> S3 Bucket
```

> **Exam tip:** "a resource was unexpectedly deleted/modified - where do I look first?" -> **CloudTrail**, always. It's the **only** service that records *who* made the API call.

## CloudTrail Events

| Event Type | What It Covers | Logged by Default? |
|---|---|---|
| **Management Events** | Operations performed on account resources - e.g. configuring security (`iam:AttachRolePolicy`), configuring routing (`ec2:CreateSubnet`), setting up logging (`cloudtrail:CreateTrail`) | **Yes** |
| **Data Events** | High-volume, resource-level activity - e.g. S3 object-level calls (`GetObject`, `PutObject`, `DeleteObject`), Lambda function **invocations** (the `Invoke` API) | **No** - opt-in only, due to volume |
| **CloudTrail Insights Events** | Anomaly detection on your account's own management activity (see below) | No - opt-in |

- Management Events can be split into **Read Events** (don't modify resources) vs. **Write Events** (may modify resources) - useful for trimming volume/cost while still catching changes.

> **Exam tip:** Data Events are **off by default specifically because of volume/cost** - a question describing "S3 object-level access isn't showing up in CloudTrail" is testing whether you know Data Events must be explicitly enabled, unlike Management Events.

## CloudTrail Insights

- Detects **unusual activity** in your account by analyzing management events:
  - Inaccurate resource provisioning.
  - Hitting service limits.
  - Bursts of IAM actions.
  - Gaps in periodic maintenance activity.
- Mechanism: builds a **baseline** from normal management events, then **continuously analyzes write events** to detect deviations from that baseline.
- Anomalies: appear in the **CloudTrail console**, are sent to an **S3 bucket**, and generate an **EventBridge event** (for automated response).

```
Management Events --(baseline + continuous analysis)--> CloudTrail Insights --> Insights Events
                                                                              --> CloudTrail Console
                                                                              --> S3 Bucket
                                                                              --> EventBridge event
```

> **Exam tip:** "detect a sudden burst of IAM changes, or an unusual spike in resource provisioning, automatically" -> **CloudTrail Insights**, not a hand-rolled CloudWatch Alarm - it's purpose-built anomaly detection over your own account's baseline behavior.

## Events Retention

- Native CloudTrail **Event History** retains events for **90 days** only.
- To retain events **beyond 90 days**: log them to **S3**, then query with **Athena**.

```
CloudTrail --(90-day retention)--> Event History
           --(log)--> S3 Bucket --(long-term retention)--> Athena (analyze)
```

> **Exam tip:** "need to query CloudTrail events from over a year ago" -> native CloudTrail only keeps **90 days** - the answer is **S3 + Athena** for long-term, queryable retention (or CloudTrail Lake, below, for a more purpose-built option).

## AWS CloudTrail Lake

- A **managed data lake purpose-built for CloudTrail events** - integrates collection, storage, preparation, and optimization for analysis/query.
- Events are converted to **ORC format** (columnar), enabling **SQL queries** (CloudTrail Lake supports Trino `SELECT` syntax).
- Enabled via **"Create event data store"** in the console.
- **Retention**: choose a pricing option at creation time - up to **~7 years (2,557 days)** on the **Seven-year retention** option, or up to **~10 years (3,653 days)** on the **One-year extendable retention** option.

> **Correction / more current than the slides:** the slides describe CloudTrail Lake as "now in maintenance mode (but still in exam guide)." As of this writing, AWS's own documentation states something more specific: **CloudTrail Lake will no longer be open to new customers starting May 31, 2026** - existing customers can continue using it normally. This is a **closure-to-new-signups** announcement, not a vague "maintenance mode" - if you're seeing this after that date, assume new event data stores can no longer be created, but existing ones keep working. Either way, it remains fair game for the exam per the official guide.

### Controlling Cost: Event Selectors

- Specify which event types to actually track - broader selection means higher ingestion/storage cost.
- **KMS events specifically can add up fast** and blow up costs if not scoped carefully.
- **Basic event selectors**: configurable in the console UI.
- **Advanced event selectors**: finer-grained field-level selection (event category, resource type, specific API calls, resource ARN prefixes) - the main lever for controlling ingestion/storage cost.

### The "Exclude AWS KMS Events" Checkbox - the Single Biggest Cost Lever

- Both classic trails and CloudTrail Lake event data stores expose an **"Exclude AWS KMS events"** option when configuring management events.
- **Why it matters so much**: KMS generates a **`Decrypt`** or **`GenerateDataKey`** management event on nearly every operation against KMS-encrypted data - S3 reads/writes with SSE-KMS, DynamoDB with a customer-managed key, EBS volume I/O, and more. In a typical data pipeline, this means **KMS events alone can make up the large majority of total event volume** (commonly cited in the 80-99%+ range), dwarfing the "real" application events you actually care about.
- **What the checkbox does**: when **checked (enabled)**, KMS events are **excluded** - not logged, not charged. When **unchecked (the default)**, KMS events **are included**, and this is almost always the actual root cause when ingestion/storage costs unexpectedly spike right after enabling CloudTrail Lake or a new trail.

> **Correction:** a source practice question's explanation states *"'Exclude AWS KMS events' should be left un-checked unless you are required to log them."* This is backwards and contradicts the very problem it's describing. The correct guidance (confirmed against AWS's own documentation) is the opposite: **check (enable) "Exclude AWS KMS events" by default to control cost, and only leave it unchecked (i.e. include KMS events) when you have a specific compliance/audit requirement to log KMS key usage.** If a scenario describes costs blowing up right after enabling CloudTrail Lake with no other change, the fix is to **enable the KMS exclusion**, not leave it alone.

> **Exam tip:** "CloudTrail Lake/trail costs spiked unexpectedly right after enabling it, no other changes made" -> **KMS management events were included by default** - the fix is to **check "Exclude AWS KMS events."** Don't be misled by similarly plausible-sounding but wrong causes: **too many advanced event selectors configured** doesn't itself drive cost (selectors *narrow* what's logged, they don't multiply it); **a long retention period** affects how long you pay for storage, but doesn't explain a sudden spike in *ingestion*; **too many queries against the Lake** is a **query-cost** problem (billed by data scanned per query), not an ingestion/storage cost problem - the question is specifically about storage/ingestion costs exceeding expectations, which points squarely at event volume, and KMS is the classic silent volume driver.

```bash
aws cloudtrail put-event-selectors --trail-name TrailName \
--advanced-event-selectors '[
  {
    "Name": "Log readOnly and writeOnly management events",
    "FieldSelectors": [{ "Field": "eventCategory", "Equals": ["Management"] }]
  },
  {
    "Name": "Log PutObject and DeleteObject events for two S3 prefixes",
    "FieldSelectors": [
      { "Field": "eventCategory", "Equals": ["Data"] },
      { "Field": "resources.type", "Equals": ["AWS::S3::Object"] },
      { "Field": "eventName", "Equals": ["PutObject","DeleteObject"] },
      { "Field": "resources.ARN", "StartsWith": ["arn:aws:s3:::mybucket/prefix","arn:aws:s3:::mybucket2/prefix2"] }
    ]
  }
]'
```

- **Channels**: integrate non-AWS activity data into CloudTrail Lake - built-in support for partners like **Okta, LaunchDarkly, Clumio**, or custom integrations.

### Querying CloudTrail Lake

- **Lake dashboards** visualize events.
- Write your own **SQL queries**, or start from **sample queries** in the CloudTrail Lake Editor.
- **Always bound queries by `eventTime`** - unbounded queries scan more data and cost more.

> **Exam tip:** "need SQL-queryable CloudTrail history retained for years, not just 90 days" -> **CloudTrail Lake**. Watch for cost-control signals in a scenario (KMS event volume, unbounded time ranges) - the fix is always **tighter event selectors** or **bounding the query's `eventTime`**.

## Exam Tips / Gotchas

- CloudTrail is **enabled by default** and is a **Global service** - don't confuse it with CloudWatch/Config, which are per-Region.
- **Management Events are on by default; Data Events are not** (volume/cost) - this split is one of the most tested CloudTrail facts.
- **90-day native retention** is a hard limit - anything longer needs S3+Athena or CloudTrail Lake.
- **CloudTrail Insights** is anomaly detection over your **own account's baseline**, not a generic security scanner - it's specifically about deviations from normal management-event patterns.
- "If a resource disappeared, check CloudTrail first" - the fastest exam-answer heuristic for any "who did this" scenario.

## Related

- [Amazon CloudWatch](Amazon-CloudWatch/Amazon-CloudWatch.md)
- [AWS Config](AWS-Config.md)
- [Amazon Athena](Amazon-Athena/Amazon-Athena.md)
- [Amazon EventBridge](../Domain-1-Data-Ingestion-and-Transformation/Amazon-EventBridge.md)
- [AWS KMS](../Domain-4-Data-Security-and-Governance/AWS-KMS.md)
- [Data Residency and Compliance](../../00-Core-Concepts/Data-Residency-and-Compliance.md)
