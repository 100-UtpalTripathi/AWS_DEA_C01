# AWS Snowball Family

> Part of the [Migration & Transfer](README.md) services.

> **Service discontinuation notice (verified against AWS's current announcement):** AWS will **discontinue support for AWS Snowball devices in all commercial Regions on December 31, 2026** (GovCloud and ADC Region customers with active jobs are excluded). After that date, the Snow Console and Snowball resources become inaccessible. This is directly relevant *right now* - the service may still appear on current exam versions, but treat it as being actively sunset for any real-world "what should we design going forward" discussion.

> **Correction - end of sale for new customers, confirmed 2026-12-22:** effective **November 7, 2025**, Snowball Edge devices are **end of sale** - "AWS will no longer offer any AWS Snow Family devices for new customers to order." AWS's current guidance: **AWS DataSync** for online transfers, the new **AWS Data Transfer Terminal** for secure physical transfers, or **AWS Partner solutions** (AWS Marketplace) for other offline needs; **AWS Outposts** for edge compute. Existing Snowball customers are unaffected for now. The underlying exam reasoning about *when* physical transport beats an online transfer is still valid - "configure a Snowball device" is just no longer something a new customer could actually do; AWS's current answer for that same need is **AWS Data Transfer Terminal**.

## Overview

- Highly secure, portable, **physical devices** used to collect and process data at the edge, and physically ship data into (or out of) AWS.
- Designed for **offline** bulk data migration - moves up to petabytes of data without touching your network at all.

## Devices

| Device | vCPUs | Memory | Storage (SSD) | Best For |
|---|---|---|---|---|
| **Snowball Edge Storage Optimized** | 104 | 416 GB | 210 TB | Large-scale data migration, storage-heavy workloads |
| **Snowball Edge Compute Optimized** | 104 | 416 GB | 28 TB | Edge compute workloads (less storage, same compute) |

## When to Use Snowball Instead of the Network

The deciding question: **"If it takes more than about a week to transfer over the network, use Snowball instead."**

| Data Size | 100 Mbps | 1 Gbps | 10 Gbps |
|---|---|---|---|
| 10 TB | 12 days | 30 hours | 3 hours |
| 100 TB | 124 days | 12 days | 30 hours |
| 1 PB | 3 years | 124 days | 12 days |

**Why the network alone often isn't enough:**

- Limited connectivity / limited bandwidth
- High network cost at scale
- Shared bandwidth - you can't actually max out the "rated" line speed in practice
- Connection stability over very long transfer windows

```
Direct upload to S3:   client --(internet)--------------------------> S3 bucket
With Snowball:         client --(10 Gbit/s LAN)--> Snowball --(ship)--> S3 bucket
```

## Edge Computing with Snowball Edge

- **Edge computing** = processing data *where it's created*, when that location has limited/no reliable internet and no local compute (a truck, a ship, an underground mining station).
- Deploy a **Snowball Edge** device (Compute Optimized is purpose-built for this; Storage Optimized can also do it) to run **EC2 instances or Lambda functions** locally, at the edge.
- Use cases: preprocessing data before shipping/uploading it, running ML inference locally, transcoding media on-site.

## Exam Tips / Gotchas

- Snowball is **offline, physical** transfer; DataSync is **online, network** transfer. If bandwidth/time is the blocker, Snowball; if the network is adequate, DataSync.
- "More than a week over the network" is the classic exam heuristic for reaching for Snowball.
- Remember the **discontinuation date (Dec 31, 2026)** - new, long-term architecture decisions should favor DataSync or direct network transfer where feasible.

## Related

- [AWS DataSync](AWS-DataSync.md)
- [AWS Storage Gateway](AWS-Storage-Gateway.md)
- [AWS Direct Connect](AWS-Direct-Connect.md)
- [Amazon S3](../../Domain-2-Data-Store-Management/Amazon-S3/Amazon-S3.md)
