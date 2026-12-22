# Amazon EBS (Elastic Block Store)

## Overview

- Network-attached **block storage** for EC2 instances - behaves like a virtual hard drive.
- An EBS volume is **locked to a single Availability Zone**.
  - To use it in a different AZ, take a snapshot and restore a new volume in the target AZ.
- A volume attaches to **one EC2 instance at a time** by default.
  - Exception: **Multi-Attach** (see below).
- Persists independently of the instance lifecycle - you can detach and reattach it to a different instance.

## EBS Volume Types

Two families: **SSD-backed** (good for small, random I/O - databases, boot volumes) and **HDD-backed** (good for large, sequential throughput - cannot be used as a boot volume).

### SSD-Backed

| Type | Size Range | Max IOPS | Use Case |
|---|---|---|---|
| **gp3** (General Purpose SSD, latest gen) | 1 GiB - 16 TiB | Up to 16,000 | Default recommendation for most workloads; baseline 3,000 IOPS + 125 MiB/s included free, both scalable independently of size |
| **gp2** (General Purpose SSD, previous gen) | 1 GiB - 16 TiB | Up to 16,000 | Legacy default; IOPS tied to volume size (3 IOPS/GiB), with burst credits for small volumes |
| **io2 Block Express** | 4 GiB - 64 TiB | Up to 256,000 | Highest-performance tier - large, sub-millisecond-latency, mission-critical databases (SAP HANA, Oracle) |
| **io2** | 4 GiB - 16 TiB | Up to 64,000 | Mission-critical, needs **99.999% durability** (higher than other types) |
| **io1** | 4 GiB - 16 TiB | Up to 64,000 | Sustained, high-IOPS workloads needing fine IOPS control independent of size |

### HDD-Backed (cannot be a boot volume)

| Type | Size Range | Max Throughput | Use Case |
|---|---|---|---|
| **st1** (Throughput Optimized HDD) | 125 GiB - 16 TiB | 500 MiB/s | Big data, data warehouses, log processing - frequent, large sequential reads |
| **sc1** (Cold HDD) | 125 GiB - 16 TiB | 250 MiB/s | Lowest-cost option, infrequently accessed data |

> **Exam tip:** **gp3** is now the go-to default - it decouples IOPS/throughput from volume size, unlike gp2, and is cheaper per GB. Need the absolute highest IOPS/lowest latency -> **io2 Block Express**. Need cheap, large sequential throughput (not random I/O, not bootable) -> **st1**. Cheapest possible, rarely touched, not bootable -> **sc1**.

## EBS Multi-Attach

- Available only on **io1 / io2** volumes.
- Attaches the same volume to **multiple EC2 instances within the same AZ** simultaneously.
- Each attached instance gets full read/write access.
- Requires a **cluster-aware file system** (standard EXT4/XFS are NOT cluster-aware and will corrupt data under concurrent writes).
- Use case: clustered Linux applications designed for shared-disk access (e.g. Teradata clusters).

## EBS Snapshots

- Point-in-time backups of a volume, stored in S3 (not directly browsable/accessible as an S3 object).
- **Incremental** - only the blocks changed since the last snapshot are saved, which keeps cost and time down.
- Can be copied across **Regions** and **accounts**.
- Can be used to create an **AMI** (Amazon Machine Image).

**Related features:**

- **Fast Snapshot Restore (FSR)** - eliminates the latency normally seen on a volume's *first* access after a restore; costs extra.
- **EBS Snapshots Archive tier** - ~75% cheaper storage for snapshots you rarely need (recommended for >90-day retention); restoring from Archive takes **24-72 hours**.
- **Recycle Bin for EBS Snapshots** - retains deleted snapshots for a configurable window, protecting against accidental/malicious deletion.

## EBS Encryption

- Encrypted volumes provide:
  1. Data at rest encryption (the volume itself)
  2. Data in transit encryption (between the instance and the volume)
  3. Automatically encrypted snapshots and any volume created from them
- To encrypt an **existing unencrypted** volume:
  1. Snapshot the unencrypted volume.
  2. Copy the snapshot with encryption enabled.
  3. Create a new volume from the encrypted snapshot copy.
- You can turn on **encryption by default** for all new EBS volumes/snapshots per Region.

## EBS vs. EC2 Instance Store

Both are block storage attached to an EC2 instance, but they differ in persistence, performance, and cost. Full writeup: [EC2 Instance Store](EC2-Instance-Store.md).

| Criteria | EBS | Instance Store |
|---|---|---|
| Attachment | Network-attached | Physically attached to the host |
| Survives instance **stop**? | Yes | **No - data is lost** |
| Survives instance **terminate**? | Yes, unless "delete on termination" is set | **No - data is lost** |
| Survives instance **reboot**? | Yes | Yes |
| Performance | Very high (io2 Block Express), but still network-bound | Highest possible - lowest latency, no network hop |
| Snapshots | Native, built-in | None - you manage backups yourself |
| Can move to another instance? | Yes (detach/reattach) | No - tied to the physical host |
| Cost | Billed separately, per GB-month | Included in the instance price |

> **Exam tip:** need data to survive a stop/terminate, or need to move the volume between instances -> **EBS**. Need the absolute highest IOPS for temporary/replicated data and don't mind losing it on stop/terminate -> **Instance Store**.

## Exam Tips / Gotchas

- EBS volumes are **AZ-locked** - moving one to another AZ always goes through a snapshot-and-restore.
- Root/boot volumes **must** be SSD-backed (gp2/gp3/io1/io2) - **st1 and sc1 can never be a boot volume**.
- "Shared block storage across multiple instances" -> **Multi-Attach (io1/io2)**, same AZ only, and only with a cluster-aware filesystem.
- "Protect snapshots from accidental deletion" -> **Recycle Bin for EBS Snapshots**.
- Rarely-accessed old snapshots you still must retain -> **EBS Snapshots Archive** (slow restore: 24-72 hrs).
- Need the highest possible IOPS and don't care about data loss on stop/terminate -> **EC2 Instance Store**, not EBS.

## Related

- [Amazon EFS](Amazon-EFS.md)
- [EC2 Instance Store](EC2-Instance-Store.md)
- [AWS Backup](AWS-Backup.md)
