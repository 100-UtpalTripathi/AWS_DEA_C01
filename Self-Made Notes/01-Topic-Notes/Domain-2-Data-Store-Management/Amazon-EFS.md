# Amazon EFS (Elastic File System)

## Overview

- A managed, **elastic NFS file system** (NFSv4.1) for use with EC2 and on-premises servers (via Direct Connect or VPN).
- **POSIX-compliant**, Linux-only (no native Windows support - use **Amazon FSx for Windows File Server** for Windows shared storage).
- Can be mounted by **thousands of EC2 instances concurrently**, across **multiple Availability Zones at once**.
  - This is the key structural difference from EBS, which is single-AZ and (normally) single-instance.
- Storage **automatically grows and shrinks** as you add/remove files - you only pay for what you use, no pre-provisioning.

## EFS Storage Classes

| Class | Availability | Best For |
|---|---|---|
| **EFS Standard** | Multi-AZ | Frequently accessed files, default choice |
| **EFS Standard-IA** | Multi-AZ | Infrequently accessed files, needs multi-AZ resilience; has a per-GB retrieval fee |
| **EFS One Zone** | Single AZ | Frequently accessed files, don't need multi-AZ resilience; ~cheaper than Standard |
| **EFS One Zone-IA** | Single AZ | Infrequently accessed files, don't need multi-AZ resilience; cheapest overall |

### EFS Lifecycle Management

- Automatically transitions files between storage classes based on actual access patterns.
- You configure an inactivity window (commonly 7 / 14 / 30 / 60 / 90 days) after which untouched files move to an IA class.
- Files that get accessed again can automatically move back to the Standard/frequent tier.

> **Exam tip:** think of EFS Lifecycle Management as the EFS equivalent of S3 Lifecycle rules / Intelligent-Tiering - automated, access-pattern-driven cost optimization.

## Performance Modes

- **General Purpose** (default) - lowest latency per operation; right choice for most workloads (web serving, CMS, home directories).
- **Max I/O** - scales to higher levels of aggregate throughput and IOPS, at the cost of slightly higher per-operation latency; for highly parallelized workloads (big data, media processing) spread across many clients.

## Throughput Modes

- **Bursting** (default) - throughput scales with the amount of data stored, using a baseline + burst-credit model.
- **Provisioned** - you specify a fixed throughput independent of how much data is stored; use when you need high throughput on a small amount of data.
- **Elastic** - automatically scales throughput up and down with your actual workload; you pay only for what you use. Recommended default for unpredictable or spiky workloads.

## Security

- **Mount targets** - you create one per AZ you want to mount from; each has its own IP/ENI.
- **Security groups** on the mount targets control network-level access, same as for EC2.
- **POSIX permissions** control file/directory-level access, same as any Linux filesystem.
- **EFS Access Points** - application-specific entry points into a file system, each enforcing its own user identity (POSIX UID/GID) and a root directory - simplifies giving different applications scoped access to one shared file system.
- **Encryption:**
  - At rest, via AWS KMS.
  - In transit, via TLS.

## Exam Tips / Gotchas

- Need **shared POSIX file storage across many EC2 instances and multiple AZs at once** -> **EFS**, not EBS.
- EBS is single-AZ, (normally) single-instance; EFS is multi-AZ, thousands of concurrent connections.
- Need shared file storage for **Windows** instances -> **FSx for Windows File Server**, not EFS.
- Cheapest possible storage, don't need multi-AZ resilience -> **EFS One Zone-IA**.
- Unpredictable/spiky throughput needs -> **Elastic throughput mode**.

## EFS vs. EBS vs. Instance Store (quick reference)

| | EFS | EBS | Instance Store |
|---|---|---|---|
| Storage type | File (NFS) | Block | Block (ephemeral) |
| Shareable across instances? | Yes, thousands, multi-AZ | No (except same-AZ Multi-Attach io1/io2) | No |
| Survives stop/terminate? | Yes | Yes | **No** |
| Performance | Good, scales with throughput mode | Very high (io2 Block Express) | Highest possible |
| Cost model | Pay for what you store, auto-scales | Pay per provisioned GB-month | Included in instance price |

Full breakdown of the third option: [EC2 Instance Store](EC2-Instance-Store.md).

## Related

- [Amazon EBS](Amazon-EBS.md)
- [EC2 Instance Store](EC2-Instance-Store.md)
- [AWS Backup](AWS-Backup.md)
