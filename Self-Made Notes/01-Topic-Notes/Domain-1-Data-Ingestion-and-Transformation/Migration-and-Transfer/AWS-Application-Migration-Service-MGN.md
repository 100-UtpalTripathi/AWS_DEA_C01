# AWS Application Migration Service (MGN)

> Part of the [Migration & Transfer](README.md) services.

## Overview

- AWS's current **lift-and-shift (rehost)** migration service.
- Built on technology from **CloudEndure** (a company AWS acquired in 2019) - MGN is the modern evolution of that tech.
- **Replaces AWS Server Migration Service (SMS)**, which was **discontinued March 31, 2022**. Don't pick SMS for anything new - it's gone.
- Converts physical, virtual, and cloud-based servers to run **natively on AWS**.
- Supports a wide range of platforms, operating systems, and databases.
- Goal: minimal downtime, reduced migration cost and complexity.

## How It Works

1. Install the **AWS Replication Agent** on the source server (on-prem, another cloud, anywhere).
2. The agent performs **continuous, block-level replication** of the server's disks to a low-cost **staging area** in AWS (cheap EC2 + EBS).
   - This is the key upgrade over the old SMS, which used scheduled, snapshot-based replication. Continuous replication means the source keeps running normally, and the data lag before cutover stays minimal.
3. When ready, you trigger a **cutover** - AWS launches full-sized **target EC2 instances and EBS volumes** from the replicated data.
4. The source server keeps running right up until cutover, so downtime is limited to the cutover window itself.

```
Corporate Data Center / Any Cloud          AWS Cloud
   Disks/OS/Apps/DB                        Staging (low-cost EC2 + EBS) --cutover--> Production (target EC2 + EBS)
         |-------- AWS Replication Agent -- continuous replication --------^
```

## Use Cases

- "Move this VM/physical server to AWS basically as-is - don't want to re-architect it first."
- Large-scale, time-boxed data center exits/evacuations.

## MGN vs. DMS

| Criteria | MGN | DMS |
|---|---|---|
| What it migrates | An entire server (OS + apps + data) | Just a database's data |
| Replication | Continuous, block-level | Full load + CDC (change data capture), at the database level |
| Use case | Lift-and-shift a whole application server | Migrate/replicate a database, possibly to a different engine |

> **Exam tip:** "migrate an entire application server, mixed/unknown workload on it" -> **MGN**. "migrate just a database" -> **DMS**.

## Related

- [AWS DMS](AWS-DMS.md)
- [AWS Application Discovery Service](AWS-Application-Discovery-Service.md)
