# Data Residency and Compliance

## Overview

- Many compliance regimes (GDPR, data sovereignty laws, industry regulations) **prohibit data from being transferred into certain AWS Regions**.
- The risk isn't usually a deliberate violation - it's **backups or replication quietly sending data somewhere it shouldn't go**: a cross-region read replica, a cross-region snapshot copy, or a replication job configured without a region constraint.
- This is a **governance** problem that spans IAM, Organizations, and per-service backup/replication settings - no single switch solves it.

## Enforcement Layers

| Layer | Mechanism |
|---|---|
| **Account/Org-wide** | **AWS Organizations Service Control Policies (SCPs)** - deny actions in disallowed Regions, enforced across every account in the Org, even against admins |
| **Identity-level** | Restrict **IAM policies** to allowed Regions via the `aws:RequestedRegion` condition key |
| **Resource-level** | Restrict **S3 bucket policies** (and similar resource policies) to allowed Regions |
| **Service-specific care** | Carefully configure **backups and replication for RDS, Aurora, Redshift** - cross-region snapshot copy and read replicas are the most common accidental-residency-violation source |
| **Detective control** | **CloudTrail** (who did what, where) + **CloudWatch** alarms, to catch a violation that slips past the preventive layers |

> **Exam tip:** SCPs are the **broadest, hardest-to-bypass** control - they apply org-wide and can't be overridden by an account admin's own IAM policy. A question asking for the *strongest* enforcement of region restrictions across many accounts points to **SCPs**, not individual IAM policies.

## Example: Restrict an IAM Policy to Specific Regions

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowRDSActionsInSpecificRegions",
      "Effect": "Allow",
      "Action": ["rds:CreateDBSnapshot", "rds:CopyDBSnapshot"],
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "aws:RequestedRegion": ["us-west-1", "us-east-1"]
        }
      }
    },
    {
      "Sid": "AllowOtherRDSActions",
      "Effect": "Allow",
      "Action": "rds:*",
      "Resource": "*",
      "NotAction": ["rds:CreateDBSnapshot", "rds:CopyDBSnapshot"]
    }
  ]
}
```

This pattern locks down **only** the actions capable of moving data cross-region (snapshot creation/copy), while leaving every other RDS action unrestricted - precise enough to stop an accidental cross-region backup without blocking normal RDS usage.

## Exam Tips / Gotchas

- The most common exam scenario is phrased as "compliance requires data to stay in Region X, but a backup/replica ended up in Region Y" - the **root cause** is almost always an under-constrained backup/replication configuration, not a malicious action.
- **SCPs > IAM policies** for org-wide, un-bypassable enforcement. IAM policies and bucket policies are the resource/identity-level backstop for a single account.
- Pair **preventive** controls (SCPs, IAM/bucket policy conditions) with a **detective** control (CloudTrail + CloudWatch alarms) - prevention can still have gaps (e.g. a resource created before the policy existed).
- `aws:RequestedRegion` is the condition key to recognize for "restrict this action to specific Regions" - a frequent building block in exam policy snippets.

## Related

- [AWS IAM](../01-Topic-Notes/Domain-4-Data-Security-and-Governance/AWS-IAM.md)
- [AWS Organizations](../01-Topic-Notes/Domain-4-Data-Security-and-Governance/AWS-Organizations.md)
- [AWS KMS](../01-Topic-Notes/Domain-4-Data-Security-and-Governance/AWS-KMS.md)
- [Amazon RDS](../01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-RDS.md)
- [Amazon Aurora](../01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-Aurora.md)
- [Amazon Redshift](../01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-Redshift/Amazon-Redshift.md)
- [AWS CloudTrail](../01-Topic-Notes/Domain-3-Data-Operations-and-Support/AWS-CloudTrail.md)
