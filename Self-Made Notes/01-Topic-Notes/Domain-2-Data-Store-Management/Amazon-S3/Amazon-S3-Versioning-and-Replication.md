# Amazon S3 - Versioning & Replication

> Part of the [Amazon S3](Amazon-S3.md) notes.

## S3 Versioning

- Enabled at the **bucket level** (not per object).
- Overwriting the same key creates a new version (1, 2, 3...) instead of destroying the old one.
- Best practice: protects against unintended deletes and enables easy rollback.

**Notes:**

- Any object that existed **before** versioning was enabled gets version ID `null`.
- Suspending versioning does **not** delete previously created versions - it only stops creating new ones going forward.

> **Exam tip:** versioning is a prerequisite for both **Replication** and for safely using **Lifecycle rules that expire old versions**.

## S3 Replication (CRR & SRR)

**Requirements:**

1. Versioning must be **enabled** on both source and destination buckets.
2. Source and destination buckets **can be in different AWS accounts**.
3. Copying is **asynchronous**.
4. Must grant proper **IAM permissions to S3** to perform the replication.

**Types and typical use cases:**

- **CRR (Cross-Region Replication)**
  - Compliance (data residency/DR in another region)
  - Lower-latency access for geographically distributed users
  - Replication across different AWS accounts
- **SRR (Same-Region Replication)**
  - Log aggregation into one bucket
  - Live replication between production and test accounts/environments

### Replication Behavior - Common Exam Traps

- After enabling replication, **only new objects** are replicated going forward.
- To replicate **pre-existing objects** (or retry ones that failed), use **S3 Batch Replication**.
- You can optionally **replicate delete markers** from source to destination.
- A delete **with a specific version ID is never replicated** - a deliberate safeguard against malicious/accidental mass deletes propagating.
- **No "chaining":** if Bucket 1 replicates into Bucket 2, and Bucket 2 replicates into Bucket 3, objects originally created in Bucket 1 are **NOT** automatically replicated into Bucket 3.

## S3 Replication Time Control (RTC)

Standard S3 Replication is "best effort" - most objects replicate within minutes, but there's no speed guarantee and no built-in alerting if something falls behind. RTC exists to close that gap.

**What RTC adds:**

- Guarantees **99.99% of new objects replicated within 15 minutes**.
- Publishes **CloudWatch metrics** for replication (e.g. bytes/objects pending, replication latency).
- **Alerts you automatically** if replication falls behind the SLA.
- Works for **same-region or cross-region** replication.
- Costs **extra per GB** replicated, on top of standard replication charges.

**Why it matters:** without RTC, replication quietly has no SLA - fine for routine backups, but risky if a downstream process (a compliance report, a DR failover test, a cross-region analytics job) *depends* on the replica being current within a known time window.

**Use case scenario:** a financial services company must prove to an auditor that their DR region's data is never more than 15 minutes behind production. Standard CRR alone gives no such guarantee or audit trail. Enabling **S3 RTC** adds the SLA, the CloudWatch metrics to prove it, and alarms if it's ever violated.

> **Exam tip:** if a question mentions a **guaranteed/SLA-backed replication time**, or needing to be **alerted when replication falls behind**, the answer is **S3 RTC** - not plain CRR/SRR.

## Exam Tips / Gotchas

- Replication requires **versioning on both** source and destination.
- Replication is **not retroactive** and **doesn't chain** across more than one hop.
- Deletes with a version ID are **never replicated** (prevents malicious mass-delete propagation).
- Need a guaranteed replication speed/SLA -> **S3 RTC**.
