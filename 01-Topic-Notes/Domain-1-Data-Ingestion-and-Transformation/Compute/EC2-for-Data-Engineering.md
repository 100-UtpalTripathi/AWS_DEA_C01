# EC2 in Data Engineering / Big Data

## Overview

EC2 underlies much of AWS's big-data compute - most notably, **EMR clusters are themselves fleets of EC2 instances** managed for you. Understanding EC2 pricing models and cluster node roles is foundational before diving into EMR, Batch, or any compute-heavy data pipeline.

## EC2 Pricing Models for Data Workloads

| Model | Best For | Why |
|---|---|---|
| **On-Demand** | The default/remaining workloads that don't fit the other two patterns | No commitment, pay per second/hour, full price |
| **Spot** | Workloads that can tolerate interruption - ML training, batch processing, EMR task nodes | Steep discount (up to ~90% off On-Demand), but AWS can reclaim the instance with short notice. Pair with **checkpointing** (periodically save progress) so an interruption doesn't lose all the work |
| **Reserved** | Long-running clusters, databases - commitments of a year or more | Significant discount in exchange for a 1 or 3-year commitment; only makes sense for steady, predictable, long-lived workloads |

> **Exam tip:** "ML training job, can tolerate being interrupted and restarted, cost is the priority" -> **Spot** (with checkpointing). "Database or cluster that runs 24/7 for the foreseeable future" -> **Reserved**. "Unpredictable or short-term workload" -> **On-Demand**.

## Instance Type Naming Convention

An instance type name decodes as `[family][generation][options].[size]` - recognizing it quickly is a common exam shortcut.

- **Family letter** -> `c` = compute optimized, `m` = general purpose, `r` = memory optimized, `p` = GPU accelerated.
- **Generation number** -> e.g. the `6` in `c6g` - just the version of that family.
- **Options letters (3rd position)** -> `g` = AWS Graviton (ARM), `a` = AMD (no letter = Intel, the default), `n` = network **and EBS** optimized, `d` = instance store volumes included.
- **Size** -> `large`, `xlarge`, `2xlarge`, etc.

> **Exam tip:** "compute-intensive + cost-effective data preprocessing (preparing data for ML)" -> **c6g.2xlarge** - `c` (compute-optimized, matches the CPU-bound bottleneck) + `g` (Graviton, matches the cost goal). Wrong-family distractors to rule out: `m5.large` (general purpose, not specialized for a compute-heavy bottleneck, no Graviton edge), `p3.2xlarge` (GPU-accelerated, built for training/GPU-bound work - costs far more, fails "cost-effective" for a non-GPU workload), `r5a.large` (memory-optimized, fits a RAM-bound workload not a compute-bound one; AMD, not Graviton). See [AWS Graviton](AWS-Graviton.md) for the processor-suffix tradeoff in more depth.

## Auto Scaling for Data Workloads

- Leveraged directly by **EMR** to grow/shrink a cluster with demand.
- Also automated for **DynamoDB** (table-level) and generic **Auto Scaling Groups** (EC2 fleets).
- The common thread: don't pay for idle capacity, and don't manually babysit capacity during spikes.

## EC2 Behind EMR - Node Roles

EMR clusters are built from EC2 instances filling three distinct roles:

- **Master Node** - manages the cluster, tracks task status, monitors cluster health. One per cluster.
- **Core Nodes** - run tasks **and hold data** (e.g. HDFS storage). Losing a core node risks data loss unless the underlying storage is replicated.
- **Task Nodes** - run tasks only, **hold no data**. Safe to use Spot Instances here, since losing a task node doesn't risk data - it just gets rescheduled elsewhere.

> **Exam tip:** "Which EMR node type is safe to run on Spot Instances?" -> **Task nodes** (no data loss risk). Core nodes carry more risk on Spot since they hold data.

## Related

- [Amazon EMR](../Amazon-EMR/Amazon-EMR.md)
- [AWS Graviton](AWS-Graviton.md)
- [AWS Batch](AWS-Batch.md)
