# AWS Transfer Family

> Part of the [Migration & Transfer](README.md) services.

## Overview

- A fully managed service for **file transfers into and out of Amazon S3 or Amazon EFS**, using classic file-transfer protocols.
- Managed infrastructure: scalable, reliable, highly available (**Multi-AZ**).
- Billing: pay **per provisioned endpoint per hour**, plus data transferred (GB).

## Supported Protocols

- **AWS Transfer for FTP** - plain File Transfer Protocol. **Only accessible within a VPC** - never exposed publicly, since FTP itself has no encryption.
- **AWS Transfer for FTPS** - FTP over SSL/TLS.
- **AWS Transfer for SFTP** - SSH File Transfer Protocol - the most commonly used of the three in practice, since it's encrypted and firewall-friendly.

## Authentication

- Can **store and manage users' credentials within the service** directly.
- Or **integrate with an existing identity provider**: Microsoft Active Directory, LDAP, Okta, Amazon Cognito, or a custom identity provider.
- Access is governed through an **IAM Role** mapped to the authenticated user.

```
Users (FTP/FTPS/SFTP client) --(authenticate via AD / LDAP / Cognito / custom)--> AWS Transfer Family --(IAM Role)--> Amazon S3 / Amazon EFS
```

## Use Cases

- Sharing files with external partners who only speak FTP/FTPS/SFTP (can't just use the S3 API/console).
- Publishing public datasets via a familiar file-transfer interface.
- CRM/ERP system integrations that expect to drop/pick up files via SFTP.

## Transfer Family vs. DataSync

| Criteria | Transfer Family | DataSync |
|---|---|---|
| Protocol | FTP / FTPS / SFTP | NFS / SMB / HDFS / S3 API (via agent) |
| Typical user | External partners, legacy systems that only speak FTP-family protocols | Bulk, scheduled file-share migration/sync |
| Interactivity | Individual file transfers, often user-driven | Scheduled, bulk sync jobs |

> **Exam tip:** "External vendor/customer needs to push/pull files over SFTP" -> **Transfer Family**. "We need to bulk-sync our own NFS file share into S3 on a schedule" -> **DataSync**.

## Related

- [AWS DataSync](AWS-DataSync.md)
- [Amazon S3](../../Domain-2-Data-Store-Management/Amazon-S3/Amazon-S3.md)
- [Amazon EFS](../../Domain-2-Data-Store-Management/Amazon-EFS.md)
