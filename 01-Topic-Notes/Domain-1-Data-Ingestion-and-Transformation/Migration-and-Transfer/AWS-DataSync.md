# AWS DataSync

> Part of the [Migration & Transfer](README.md) services.

## Overview

Moves **large amounts of file/object data** to and from AWS storage, at scale, over the network. Two connectivity scenarios:

- **On-premises / other cloud -> AWS**: needs the **DataSync Agent** deployed near the source (speaks NFS, SMB, HDFS, or the S3 API).
- **AWS -> AWS** (between different AWS storage services): **no agent needed**.

## Supported Destinations

- **Amazon S3** - any storage class, including the Glacier tiers.
- **Amazon EFS**.
- **Amazon FSx** - Windows File Server, Lustre, NetApp ONTAP, OpenZFS.

## Key Features

- Replication tasks can be **scheduled**: hourly, daily, or weekly.
- **File permissions and metadata are preserved** (NFS POSIX permissions, SMB ACLs, etc.) - important when migrating file shares where permissions actually matter.
- A single agent task can use up to **10 Gbps**, and you can configure a bandwidth limit to avoid saturating a shared network link.

## Architecture Examples

**On-prem NFS/SMB into AWS:**

```
On-Prem NFS/SMB Server --(NFS/SMB)--> DataSync Agent --(TLS)--> AWS Region --> S3 / EFS / FSx
```

**Between AWS storage services (no agent):**

```
Amazon S3 <--DataSync (copies data + metadata)--> Amazon EFS / Amazon FSx
```

## Use Cases

- One-time or recurring bulk migration of **file shares** (NFS/SMB) into S3/EFS/FSx.
- Keeping an on-prem file share in **ongoing sync** with an AWS copy, on a schedule.
- Moving data between AWS storage services (e.g. S3 -> FSx) without writing custom copy scripts.

## DataSync vs. Snowball vs. Transfer Family vs. DMS

| Criteria | DataSync | Snowball | Transfer Family | DMS |
|---|---|---|---|---|
| What moves | Files/folders | Files/folders (bulk, offline) | Files (via FTP/FTPS/SFTP) | Database rows |
| Connectivity | Over the network (online) | Physical device, shipped (offline) | Over the network (online) | Over the network (online) |
| Best for | Large-scale, ongoing or one-time file transfer where network bandwidth is adequate | Huge datasets where network transfer would take too long/cost too much | External partners/users pushing/pulling files via a familiar FTP-family protocol | Migrating/replicating a database |

> **Exam tip:** "Move petabytes but the network would take weeks" -> **Snowball**, not DataSync. "Sync an NFS share to S3 on a recurring schedule" -> **DataSync**. "External vendor needs to SFTP files to us" -> **Transfer Family**.

## Related

- [AWS Snowball Family](AWS-Snowball-Family.md)
- [AWS Transfer Family](AWS-Transfer-Family.md)
- [Amazon S3](../../Domain-2-Data-Store-Management/Amazon-S3/Amazon-S3.md)
- [Amazon EFS](../../Domain-2-Data-Store-Management/Amazon-EFS.md)
