# AWS Backup

## Overview

- A fully managed, **centralized backup service** across many AWS resource types - eliminates the need for custom backup scripts per service.
- Supports (among others): EBS, EC2, RDS, Aurora, DynamoDB, EFS, FSx, Storage Gateway, Redshift, DocumentDB, Neptune, S3, and on-premises VMware workloads.
- Policy-based: define a backup plan once, apply it to resources by tag or by explicit selection.

## Core Concepts

### Backup Plan

Defines the backup policy:

- **Schedule** - how often backups run (e.g. daily, hourly).
- **Retention period** - how long backups are kept before deletion.
- **Lifecycle rules** - e.g. transition a backup to cold storage after N days.
- **Resource assignment** - which resources the plan applies to, selected by tag or explicitly.

### Backup Vault

- A logical, **encrypted (via KMS) container** that stores your backups.
- Can have an access policy controlling who may create/delete backups within it.

### On-Demand vs Scheduled Backups

- **On-demand** - a one-off, manually triggered backup.
- **Scheduled** - runs automatically per the backup plan's schedule.

## Cross-Region and Cross-Account Backup

- **Cross-Region copy** - automatically copy backups to another Region, for disaster recovery.
- **Cross-Account copy** - automatically copy backups to another AWS account (via AWS Organizations), protecting against a compromised or deleted source account.

> **Exam tip:** cross-account backup copy is the standard answer for "protect backups even if the source account is compromised or deleted."

## Monitoring & Governance

- **AWS Backup Audit Manager** - generates compliance reports, tracking whether actual backup activity matches your organization's declared backup policies.
- **Restore testing** - automatically validates that backups are actually restorable, rather than just assuming they are.
- **Amazon EventBridge / CloudWatch** integration for backup job state changes (e.g. alert on a failed backup job).
- **Tag-based backup policies via AWS Organizations** - centrally enforce consistent backup policies across every account in an organization.

## AWS Backup Vault Lock

A **WORM (Write Once, Read Many)** protection layer for a backup vault - makes backups immutable, protecting against ransomware and accidental or malicious deletion, **even by the AWS account root user**.

### Two Modes

1. **Compliance Mode**
   - Backups **cannot be deleted or altered by anyone**, including the root account, once locked.
   - Cannot shorten retention periods or remove the lock - it is **irreversible**.
   - Meets strict regulatory requirements (e.g. SEC 17a-4, FINRA) that mandate immutable record retention.
2. **Governance Mode**
   - Backups are still protected from routine deletion.
   - Users with the special `backup-storage:BypassGovernanceRetention` IAM permission **can** override and delete/modify.
   - Useful for testing a retention policy before committing to Compliance Mode.

### Retention Enforcement

- Vault Lock can enforce a **minimum** and **maximum** retention period.
- Backup plans targeting that vault can't set a retention shorter than the minimum or longer than the maximum.

> **Exam tip:** "Immutable backups for ransomware protection or regulatory compliance, not even an admin can delete them" -> **AWS Backup Vault Lock in Compliance Mode**. "Want the same protection but need an escape hatch while still validating the policy" -> **Governance Mode**.

## Exam Tips / Gotchas

- Need one **centralized** backup policy across many AWS services and accounts -> **AWS Backup**, not per-service native backup/snapshot tools.
- Need backups that survive even a compromised root account -> **cross-account backup copy**.
- Need legally-immutable backups (SEC/FINRA-style compliance) -> **Backup Vault Lock, Compliance Mode**.
- Want to test a retention policy before making it permanent -> **Backup Vault Lock, Governance Mode** first.
- **EC2 Instance Store cannot be backed up by AWS Backup** (or any snapshot mechanism) - it's ephemeral by design. Only EBS volumes attached to an instance are backed up when you back up the instance.

## Related

- [Amazon EBS](Amazon-EBS.md)
- [Amazon EFS](Amazon-EFS.md)
- [EC2 Instance Store](EC2-Instance-Store.md)
- [AWS KMS](../Domain-4-Data-Security-and-Governance/AWS-KMS.md)
- [AWS Organizations](../Domain-4-Data-Security-and-Governance/AWS-Organizations.md)
