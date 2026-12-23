# AWS Shield

## Overview

- Protects against **DDoS (Distributed Denial of Service)** attacks - many requests hitting a target simultaneously, intended to overwhelm it.
- Two tiers: **Shield Standard** (free, automatic) and **Shield Advanced** (paid, more sophisticated).

## Shield Standard

- **Free**, automatically active for **every AWS customer** - no opt-in needed.
- Protects against common, high-frequency **Layer 3/Layer 4** attacks: **SYN/UDP floods**, **reflection attacks**, and similar network/transport-layer DDoS patterns.

## Shield Advanced

- **Optional, paid**: **$3,000/month per organization**, plus usage-based data transfer fees (roughly **$0.025-$0.050 per GB**, varying by protected resource type - CloudFront costs less than ELB/EC2).
- Protects more sophisticated attacks on: **EC2**, **Elastic Load Balancing (ELB)**, **CloudFront**, **AWS Global Accelerator**, and **Route 53**.
- **24/7 access to the AWS DDoS Response Team (DRT)** for active attack support.
- **Cost protection**: guards against the **higher usage fees** that can result from a DDoS-driven traffic spike (e.g. being billed extra for traffic that was actually an attack, not real usage).
- **Automatic application-layer DDoS mitigation**: Shield Advanced can automatically **create, evaluate, and deploy AWS WAF rules** to mitigate Layer 7 attack patterns - extending its protection up into WAF's territory without you manually authoring the rules.

## Shield Only Covers Its Named Resource List - What About Everything Else?

- Shield (Standard or Advanced) protects **exactly** the resource types named above: **EC2, ELB, CloudFront, Global Accelerator, Route 53**. It does **not** attach to arbitrary AWS services - there is no "enable Shield on this resource" option for most of the catalog.
- **Amazon Kinesis Data Streams** is a concrete example: it is **not** one of Shield's protected resource types, and Shield cannot be "integrated directly" with it (no such integration exists at all, regardless of Shield tier).
- The standard pattern for protecting a *non-covered* service: put a **Shield-covered resource in front of it**. For an ingestion pipeline, that typically means routing traffic through an **Application Load Balancer**, then protecting the **ALB** itself with **Shield Advanced + AWS WAF** - the ALB becomes the DDoS-hardened edge, even though the thing it ultimately feeds (Kinesis) was never directly protected by Shield at all.

```
Clients --DDoS-hardened--> Application Load Balancer (Shield Advanced + WAF) --> Kinesis Data Streams
                            (Kinesis itself is never a Shield target)
```

> **Exam tip:** a scenario asking "how do I protect my Kinesis/DynamoDB/S3/[non-Shield-resource] pipeline from DDoS using Shield" is testing whether you know Shield **cannot attach to that resource directly** - the correct answer always introduces a **Shield-protected resource (usually an ALB, sometimes CloudFront)** in front of it, combined with **WAF** for the application-layer filtering. Any answer claiming "Shield integrates directly with \<non-covered service\>" or "enable Shield on the IoT devices/data itself" is a distractor - Shield has no such capability on either end.

## Exam Tips / Gotchas

- Shield Standard is **always on, free, Layer 3/4 only** - don't overthink scenarios describing basic network-layer flood protection; it's already covered by default.
- Shield Advanced's **$3,000/month** price point, its **named resource list** (EC2, ELB, CloudFront, Global Accelerator, Route 53), and the **DRT** access are the specific facts the exam tends to probe.
- Shield has **no direct integration with Kinesis, DynamoDB, S3, or most other data services** - protecting them means fronting them with a **Shield-covered resource (ALB/CloudFront)** plus **WAF**, not attaching Shield to the service itself.
- Shield Advanced's **automatic WAF rule deployment** for Layer 7 mitigation is the detail that most clearly distinguishes it from "just Shield Standard plus a manually-configured WAF" - it's an integrated response, not two separately-managed services.
- **Cost protection** against DDoS-driven billing spikes is a Shield Advanced-specific benefit, not something Shield Standard or WAF alone provides.

## Related

- [AWS WAF](AWS-WAF.md) - see [AWS WAF vs. AWS Shield](AWS-WAF.md#aws-waf-vs-aws-shield---layered-protection) for the full layered-protection comparison
- [Amazon VPC Networking](Amazon-VPC-Networking/Amazon-VPC-Networking.md)
- [Amazon CloudFront](Amazon-CloudFront.md)
- [Amazon Route 53](Amazon-Route-53.md)
- [Amazon Kinesis Data Streams](../Domain-1-Data-Ingestion-and-Transformation/Amazon-Kinesis-Data-Streams/Amazon-Kinesis-Data-Streams.md) - a worked example of protecting a non-covered service via a fronting ALB
