# Amazon DynamoDB - Security & Advanced Features

> Part of the [Amazon DynamoDB](Amazon-DynamoDB.md) notes. Cross-checked against current AWS documentation - a few features here (Kinesis CDC, S3 import/export, Global Tables consistency modes) are newer than typical exam-prep slide decks and worth knowing.

## Time To Live (TTL)

- Automatically deletes items after an expiry timestamp - no manual cleanup job needed.
- **Doesn't consume any WCUs** - the deletion is free.
- The TTL attribute must be a **Number** type holding a **Unix epoch timestamp**.
- Expired items are deleted within a few days of expiration - not instantly.
- Until actually deleted, expired items can still show up in reads/queries/scans - filter them out yourself if that matters.
- Expired items are removed from **both LSIs and GSIs**.
- Each TTL deletion also generates a **DynamoDB Streams** delete record, so you can still react to or recover expired items.
- **Use cases:** keep only current/active data to control storage cost; meet regulatory data-retention obligations.

## Security

- **VPC Endpoints** (**Gateway** type, like S3) - access DynamoDB without going over the public internet, at no extra hourly cost.
- **IAM** fully controls access (who can call which API, on which table), and also gates access to **DAX**.
- **Encryption in transit** via TLS (HTTPS).
- **Encryption at rest** via AWS KMS, covering both **base tables and secondary indexes**, with three key tiers (same model as the rest of the vault's KMS-integrated services):

| Tier | Example |
|---|---|
| **AWS owned key** (default) | No visible key in your account |
| **AWS managed key** | `aws/dynamodb` |
| **Customer managed key** | Your own key, full policy/rotation control |

- **DynamoDB Streams are encrypted** as well - a change stream doesn't bypass the table's encryption-at-rest posture.

### Networking: DynamoDB vs. DAX Security Groups

- **DynamoDB itself** is a public, managed API endpoint - an EC2 instance calls it outbound over HTTPS (443), which needs no explicit security-group rule under default settings (default egress is open, and return traffic on an initiated connection is automatically allowed back by a stateful security group).
- **DAX is different** - it's a cluster living *inside your own VPC*, with its own node/cluster endpoints, e.g. `myDAXcluster-a.2cmrwl.clustercfg.dax.use1.cache.amazonaws.com:8111`. Reaching it is an ordinary "EC2 instance talks to another VPC resource" problem.
- The DAX cluster's own security group needs an **ingress rule for TCP port 8111**, allowing the calling EC2 instance's security group as the source - that's the actual gap to close, not a rule on the EC2 instance itself.

> **Exam tip:** "EC2 + DynamoDB + DAX, which port(s) to open in the security group" -> **8111** on the **DAX cluster's** security group - not 80 (irrelevant), not 443 (that's DynamoDB's own HTTPS traffic, already covered by default outbound rules), not 22 (SSH, unrelated to app traffic). The tell: DAX is a VPC-resident cluster you must open a path to; DynamoDB is a public API your instance already reaches by default.

## Backup, Restore & Point-in-Time Recovery (PITR)

- Native backup and restore, with **no performance impact** on the live table.
- **PITR** (like RDS) lets you restore a table to any point within the retention window.

### Export to S3

- Export table data to an S3 bucket for analytics, using **Athena, Glue, SageMaker, EMR, or Lake Formation**.
- **Requires PITR to be enabled** on the source table.
- Supports both **full exports** and **incremental exports** (just the changes within a time window), and both can be **filtered** to a subset of the table.
- **Does not consume RCUs** and has no impact on table performance/availability - it reads from the PITR backup, not the live table.
- Export formats: **DynamoDB JSON** or **Amazon Ion**.
- Can export cross-account and cross-Region.

### Import from S3

- Bulk-loads data from an S3 bucket (CSV, DynamoDB JSON, or Amazon Ion; optionally gzip/zstd-compressed) into DynamoDB.
- **Always creates a brand-new table** - you cannot import into an existing table.
- Can create GSIs as part of the import (LSIs are **not** supported this way).
- **Does not consume WCUs** on the new table - no need to provision extra capacity just to load data.
- Source bucket can belong to a different account, and the new table can live in a different Region than the source data.

> **Exam tip:** moving data *into* DynamoDB at scale -> **Import from S3** (new table only). Getting data *out* of DynamoDB for analytics -> **Export to S3** (requires PITR).

## Global Tables

- **Multi-Region, multi-active** replication - every replica can serve both reads and writes.
- Fully managed - no need to build your own cross-region replication pipeline.
- Enables applications to achieve a very low (or zero) **Recovery Point Objective (RPO)** by failing traffic over to another Region.
- Conflict resolution: **last-writer-wins**, based on timestamp.

**Consistency modes** (chosen at creation, cannot be changed later):

- **Multi-Region eventual consistency (MREC)** - the default.
- **Multi-Region strong consistency (MRSC)** - available, but only for same-account global tables.

**Account configurations:**

| | Same-Account Global Tables | Multi-Account Global Tables |
|---|---|---|
| Replicas live in | One AWS account | Multiple AWS accounts, in a shared replication group |
| Best fit | Centralized ownership of the table | Federated teams / separate business units / strict account-level security boundaries |
| Security boundary | Single IAM + KMS boundary | Separate IAM, KMS, billing, and CloudTrail per account |

> Both models support multi-Region writes, asynchronous replication, and last-writer-wins conflict resolution.

## DynamoDB Table Classes

| Class | Optimized For |
|---|---|
| **DynamoDB Standard** (default) | General-purpose workloads - the right choice for most tables |
| **DynamoDB Standard-IA** | Tables where **storage cost dominates** - infrequently accessed data (old logs, historical order data, past achievements) |

- Every secondary index on a table uses the **same table class** as the base table.
- The table class can be **changed at any time** - it's not a permanent decision.

## DynamoDB Local

- Run and test DynamoDB applications **locally**, without hitting the real AWS service or needing internet access.
- Useful for development/testing loops before deploying against the real table.

## Migrating to DynamoDB

- **AWS Database Migration Service (AWS DMS)** can migrate data into DynamoDB from sources like MongoDB, Oracle, MySQL, or S3.

## Fine-Grained Access Control (Direct Client Access)

For architectures where mobile/web clients talk to DynamoDB **directly** (no backend API in between):

1. The client authenticates with an identity provider - **Amazon Cognito User Pools**, Google, Facebook, or any OpenID Connect provider.
2. The client obtains **temporary AWS credentials** via an assumed **IAM Role**.
3. That IAM Role's policy can use **Condition** keys to restrict exactly what the client can touch:
   - **`dynamodb:LeadingKeys`** - restricts row-level access based on the Primary Key (e.g. a user can only access items whose partition key matches their own user ID).
   - **Attribute-level conditions** - restrict which specific attributes the caller is allowed to see.

> **Exam tip:** "Let mobile users read/write only their own rows in a shared table, without a backend" -> IAM Role + Cognito + a `LeadingKeys` condition.

## Exam Tips / Gotchas

- TTL deletions are **free** (no WCU) but **not instant** - don't rely on exact-second expiry.
- Export to S3 needs **PITR enabled first**; Import from S3 **always creates a new table**.
- Global Tables use **last-writer-wins** - if two Regions write to the same item near-simultaneously, one write silently overwrites the other.
- MRSC (strong consistency) is **same-account only** - multi-account Global Tables are always eventually consistent.
- Large binary objects never belong directly in a DynamoDB item - store them in S3, reference them from DynamoDB.
- Direct client access to DynamoDB (no backend) -> Cognito/Web Identity Federation + an IAM Role with `LeadingKeys` conditions for row-level security.

## Related

- [Amazon S3](../Amazon-S3/Amazon-S3.md)
- [AWS KMS](../../Domain-4-Data-Security-and-Governance/AWS-KMS.md)
- [AWS IAM](../../Domain-4-Data-Security-and-Governance/AWS-IAM.md)
