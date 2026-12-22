# Amazon EMR Storage

> Part of [Amazon EMR](Amazon-EMR.md).

## The Four Storage Options

| Storage | Persists after cluster termination? | Best for |
|---|---|---|
| **HDFS** | **No** - ephemeral | Caching intermediate results, workloads with heavy random I/O |
| **EMRFS** (S3) | **Yes** | Persistent input/output data, decoupling storage from the cluster's lifecycle |
| **Local file system** | No | Strictly temporary data - buffers, caches |
| **EBS (for HDFS)** | No - deleted on termination | Running HDFS on EBS-only instance types (M4, C4) |

## HDFS (Hadoop Distributed File System)

- Stores **multiple copies across cluster instances** for redundancy.
- Files stored as **blocks** - **128 MB default size**.
- **Ephemeral - HDFS data is lost when the cluster terminates.**
- Still useful despite being ephemeral: good for **caching intermediate results** or workloads with **significant random I/O**, where S3's access pattern would be slower.
- Hadoop tries to **process data where it's already stored** on HDFS (data locality), to minimize network shuffling.

> **Exam tip:** "need the processed output to survive after the cluster shuts down" -> **never HDFS alone** - write to EMRFS/S3, or you'll lose it.

## EMRFS - Accessing S3 as if It Were HDFS

- Lets EMR treat **S3 as a persistent filesystem**, so output data survives cluster termination.
- **EMRFS Consistent View** - an *optional* feature historically used to guarantee S3 list/read consistency:
  - Used **DynamoDB** to track consistency metadata.
  - Sometimes required tuning **DynamoDB read/write capacity** to keep up.
  - **S3 is now strongly consistent by default** - this feature is effectively legacy; a question describing eventual-consistency problems with S3 + EMR is testing **outdated** behavior.

> **Exam tip:** if a question frames "S3 eventual consistency" as a current problem needing EMRFS Consistent View to solve, that's **outdated** - S3 has been strongly consistent for years now.

## Local File System

- Suitable **only for temporary data** - buffers, scratch space, caches. Nothing here should be relied on for durability.

## EBS for HDFS

- Lets you run **HDFS-backed EMR on EBS-only instance types** (e.g. M4, C4) that don't have local instance storage.
- EBS volumes used this way are **deleted when the cluster terminates**.
- **Can only be attached at cluster launch** - not something you bolt onto a running cluster.
- If you **manually detach** such an EBS volume, EMR treats that as a **failure** and automatically **replaces it**.

> **Exam tip:** "instance type has no local disk, but I need HDFS" -> **EBS for HDFS**, attached at launch time only.

## Related

- [Amazon EMR](Amazon-EMR.md)
- [Amazon S3](../../Domain-2-Data-Store-Management/Amazon-S3/Amazon-S3.md)
- [Amazon EBS](../../Domain-2-Data-Store-Management/Amazon-EBS.md)
- [Amazon DynamoDB](../../Domain-2-Data-Store-Management/Amazon-DynamoDB/Amazon-DynamoDB.md)
