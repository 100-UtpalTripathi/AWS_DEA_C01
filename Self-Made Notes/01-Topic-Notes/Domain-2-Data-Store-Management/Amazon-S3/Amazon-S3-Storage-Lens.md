# Amazon S3 Storage Lens

> Part of the [Amazon S3](Amazon-S3.md) notes. Facts cross-checked against AWS's S3 Storage Lens documentation.

## Overview

- Organization-wide storage **analytics and visibility** tool for S3.
  - Understand, analyze, and optimize storage across an entire AWS Organization (or just your account).
- Discovers anomalies, identifies cost efficiencies, and surfaces data-protection best practices automatically.
- Aggregates metrics and lets you drill down at the:
  - Organization level
  - Account level
  - Region level
  - Storage class level
  - Bucket level
  - Prefix level
  - Storage Lens group level
- Works only on **S3 general purpose buckets** (not S3 Tables / table buckets).

## Dashboards

### Default Dashboard (`default-account-dashboard`)

- Preconfigured automatically for every account; updates daily.
- Shows account-wide data by default, summarized in the **Account snapshot** on the S3 console Buckets page.
- You **cannot modify its scope** (it's linked to the Account snapshot).
- You **can** upgrade it from free to advanced metrics.
- You **can disable** it, but you **cannot delete** it.
- If disabled: it stops updating, but historic data stays queryable until the retention window expires (14 days free / 15 months advanced) - re-enabling within that window restores access.

### Custom Dashboards

- You can create up to **50 dashboards per home Region**.
- Each can be scoped by Region, bucket, or account (for AWS Organizations).
- Can be disabled *or deleted*.
  - Deleting loses the configuration **and** the historical data.
  - Re-creating a dashboard with the same name in the same home Region restores access to its history.
- You choose a **home Region** at creation (where metrics are stored) - it **can't be changed later**.

## Metrics Export

- A daily metrics report in **CSV or Parquet** format.
- Can go to a general-purpose S3 bucket, **or directly to an AWS-managed S3 table bucket** (named `aws-s3`) for easy SQL querying via Athena, Redshift, EMR, etc.

**Two report types:**

1. **Default metrics report** - free + advanced metrics, with prefix aggregation for top prefixes (prefixes making up >=1% of the bucket's data, up to 10 levels deep).
2. **Expanded prefixes metrics report** (advanced tier only) - granular, per-prefix metrics across **billions of prefixes**, up to 50 levels deep.

## Free Tier vs. Advanced Tier

| | Free Tier | Advanced Tier |
|---|---|---|
| Cost | No additional charge | Extra charge (per-object monitoring fee) |
| Data retention for queries | **14 days** | **15 months** |
| Metric categories | Summary, Cost Optimization, Data Protection, Access Management, Event, Performance | Everything in Free, **plus**: Advanced Cost Optimization, Advanced Data Protection, Advanced Performance, Activity, Detailed Status Code |
| Prefix-level aggregation | No | Yes |
| CloudWatch publishing | No | Yes |
| Contextual recommendations | No | Yes |
| Expanded prefixes report | No | Yes (opt-in) |

## Metric Categories Explained

- **Summary** - total storage bytes, object count; general insight into your S3 footprint.
- **Cost Optimization** - e.g. buckets with incomplete multi-part uploads older than 7 days.
  - *Advanced:* S3 Lifecycle rule counts per bucket (expiration/transition rule coverage).
- **Data Protection** - e.g. which buckets lack SSE-KMS encryption or S3 Versioning.
  - *Advanced:* per-bucket replication rule counts, unsupported signature/TLS usage (security risk detection).
- **Access Management** - S3 Object Ownership settings per bucket.
- **Event** - which buckets have S3 Event Notifications configured.
- **Performance** - which buckets have S3 Transfer Acceleration enabled.
  - *Advanced:* I/O pattern insights, cross-region access patterns, unique object access counts.
- **Activity** *(advanced only)* - `AllRequests`, `GetRequests`, `PutRequests`, `ListRequests`, `BytesDownloaded`, etc.
  - Use case: find infrequently-used prefixes to transition to a cheaper storage class.
- **Detailed Status Code** *(advanced only)* - `200OKStatusCount`, `403ForbiddenErrorCount`, `404NotFoundErrorCount`, etc.
  - Use case: spot workloads hitting permission errors or throttling.

## Recommendations

Storage Lens surfaces three kinds of automated recommendations alongside the relevant metrics:

1. **Suggestions** - trends that might indicate a cost-optimization or data-protection opportunity.
2. **Call-outs** - flagged anomalies:
   - *Outlier call-outs* - statistical (z-score) outliers vs. the last 30-day trend, flagged when the score is beyond +/-2 standard deviations.
   - *Significant change call-outs* - bigger, less-frequent shifts (roughly +/-20% vs. the prior day/week/month).
3. **Reminders** - general tips about using S3 features to cut costs or improve data protection.

## AWS Organizations Integration

- Requires **trusted access** enabled (from the Organizations management account) so Storage Lens can aggregate metrics across all member accounts.
- Can be managed via the management account directly, or via a **delegated administrator** account.
- Uses an IAM **service-linked role** to collect metrics from member accounts.

## Exam Tips / Gotchas

- "Org-wide S3 visibility / cost & security posture across accounts" -> **S3 Storage Lens**.
- Default dashboard: **cannot delete, can disable**; scope is fixed but the metrics tier (free -> advanced) is upgradable.
- Free tier retains query-able data for only **14 days** - need longer trend history -> **advanced tier (15 months)**.
- Need request-level metrics (GetRequests, error counts) -> these are **advanced-tier only** (Activity / Detailed Status Code categories).
- Metrics can export straight into an **S3 table bucket**, tying Storage Lens into the S3 Tables / lakehouse story.

## Related

- [Amazon S3](Amazon-S3.md)
- [Amazon S3 Tables](Amazon-S3-Tables.md)
- [Amazon CloudWatch](../../Domain-3-Data-Operations-and-Support/Amazon-CloudWatch/Amazon-CloudWatch.md)
- [AWS Organizations](../../Domain-4-Data-Security-and-Governance/AWS-Organizations.md)
