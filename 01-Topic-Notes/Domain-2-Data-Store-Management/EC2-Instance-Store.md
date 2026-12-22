# EC2 Instance Store

## Overview

- Physical storage disks attached directly to the EC2 host hardware - also called **ephemeral storage**.
- Not network-attached like EBS - data travels over the host's local disk bus, giving the **lowest possible latency and highest IOPS/throughput** of any EC2 storage option.
- Only available on specific instance types/families (generally ones with a "d" in the name - e.g. i3, i4i, i3en, d2, d3, m5d, c5d, r5d).
  - Not every instance type has it.
- Size and type of instance store is **fixed per instance type** - you can't resize it, and you can't attach an instance store volume the way you attach an EBS volume.

## Key Characteristics

**Ephemeral - data loss risk:**

- Data is **lost** if the instance is **stopped**.
- Data is **lost** if the instance is **terminated**.
- Data is **lost** if the underlying host hardware fails.
- Data **survives** a simple operating-system-level **reboot** (not a stop).

**Other characteristics:**

- No native snapshot feature, unlike EBS - you're responsible for backing up or replicating anything you care about.
- Cannot be detached and reattached to another instance - it's physically tied to that one host.
- **Cost:** included in the instance's hourly price - no separate storage charge (unlike EBS, which is billed per GB-month).

## Use Cases

- Temporary/scratch storage - buffers, caches, temporary processing files.
- Replicated/distributed storage layers that handle redundancy themselves, so losing one node's local disk isn't catastrophic:
  - Hadoop/HDFS on EMR core and task nodes
  - Kafka brokers (replication handles durability)
  - NoSQL databases with built-in multi-node replication
- High-performance workloads needing the absolute lowest storage latency (e.g. high-frequency trading buffers).

> **Exam tip:** "Temporary, very high IOPS, don't care if the data disappears on stop/terminate" -> **Instance Store**. "Data must survive a stop/terminate, or needs to move between instances" -> **EBS or EFS**, never Instance Store.

## Exam Tips / Gotchas

- Instance store data does **NOT** survive **stop** or **terminate** - but **DOES** survive a **reboot**. This exact distinction is a favorite exam trap.
- No cost beyond the instance price - attractive purely for cost, but only when data loss is acceptable.
- Can't resize, can't detach/move, can't snapshot natively - tied to the hardware for the instance's lifetime.
- Classic EMR scenario: core/task nodes often use instance store for HDFS/shuffle data, since HDFS replication already provides durability across nodes - losing one node's instance store isn't fatal.

## Related

- [Amazon EBS](Amazon-EBS.md)
- [Amazon EFS](Amazon-EFS.md)
