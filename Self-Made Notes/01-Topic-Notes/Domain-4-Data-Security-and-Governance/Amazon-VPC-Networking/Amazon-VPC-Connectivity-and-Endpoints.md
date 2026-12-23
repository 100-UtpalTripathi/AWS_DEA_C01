# Amazon VPC - Connectivity and Endpoints

> Part of [Amazon VPC Networking](Amazon-VPC-Networking.md).

## VPC Endpoints: Gateway vs. Interface

Both let VPC-resident resources reach an AWS service privately, but they work differently - and the exam expects you to know which services use which type.

| Criteria | Gateway Endpoint | Interface Endpoint |
|---|---|---|
| Mechanism | A **route table entry** pointing at the service | An **Elastic Network Interface (ENI)** with a private IP, backed by AWS PrivateLink |
| Cost | **Free** | Hourly charge + data processing charge |
| Services supported | Only **S3** and **DynamoDB** | Most other AWS services (Kinesis, SQS, SNS, CloudWatch, and many more) |
| Reachable from | Only within the **VPC** the route table belongs to | VPC, and optionally **on-premises** via VPN/Direct Connect, since it's just a private IP |
| DNS | Public service DNS still resolves, routed privately via the route table | Private DNS resolves to the ENI's private IP |

> **Exam tip:** **"S3 or DynamoDB" -> Gateway Endpoint** (free, route-table-based). **Everything else (Kinesis, SQS, SNS, CloudWatch, most services)** -> **Interface Endpoint** (ENI-based, PrivateLink, has an hourly cost). If a question asks "which endpoint type for Kinesis/SQS," the fact that it's Interface - not Gateway - is specifically what's being tested, since S3/DynamoDB's Gateway-only status is the exception, not the rule.

### Per-Service VPC Endpoint Reference

Quick lookup of which type each data service in this vault actually uses, pulled from each service's own Security section:

| Service | Endpoint Type |
|---|---|
| Amazon S3 | Gateway |
| Amazon DynamoDB | Gateway |
| Amazon Kinesis Data Streams / Firehose | Interface |
| Amazon SQS | Interface |
| Amazon CloudWatch | Interface |
| Most other services (SNS, Glue, etc.) | Interface (where supported) |

## S3 Access Points + VPC Endpoint Policies: Every Layer Must Independently Allow

A specific, exam-tested gotcha: a request routed through an **S3 Access Point** (optionally VPC-origin, restricted to a specific VPC) has to clear **every** policy layer in its path - none of them substitute for another, and a request can fail even when the layers you'd normally check are already correct.

- Confirmed (AWS S3 docs): "For an application or user to be able to access objects through an access point, both the access point and the underlying bucket... must permit the request" - accessing via an access point is always a **dual check** against the access point's own policy and the bucket policy, never a single bucket-policy check alone.
- When an **Interface VPC endpoint** (PrivateLink) sits in the path too, its own endpoint policy adds a third independent filter: "Requests from your VPC to Amazon S3 only succeed through an access point if the VPC endpoint policy grants access to both the access point and the underlying bucket."
- Net result: a request through an access point **and** a VPC interface endpoint must clear at least **four** gates - the caller's IAM identity policy, the access point policy, the bucket policy (if present), and the VPC endpoint policy - and every one of them has to say yes.
- **The specific trap**: the same S3 objects have two different "ARN faces" - a bucket ARN and an access-point ARN. A VPC endpoint policy written to allow the **bucket's** ARN (e.g. `arn:aws:s3:::my-bucket/*`) does **not** cover a request arriving via the **access point's** ARN - the endpoint policy has to separately list the access point's own resources. A Glue job (or any client) whose IAM role and access point policy are both already correctly scoped can still fail here, because the endpoint policy is the one layer that only mentioned the bucket, not the access point.

> **Exam tip:** "a request through an S3 Access Point fails even though the IAM role and access point policy are already correct" -> check the **VPC interface endpoint policy** next - it must separately allow the **access point's own resources**, not just the underlying bucket. The general lesson generalizes beyond S3: whenever a request passes through an indirection layer (an access point, PrivateLink, a CDN), verify that *every* policy in the path references the resource the request actually arrives as, not just the resource it ultimately reads from. KMS key policies enforce the same "independent gate" idea - see [AWS KMS](../AWS-KMS.md#the-key-policy-is-an-independent-gate).

## VPC Peering

- Connects **two VPCs privately**, using AWS's own network - they behave as if on the same network.
- **CIDR ranges must not overlap** between the two VPCs being peered.
- **Not transitive**: a peering connection only connects the two VPCs it was explicitly created between - a separate peering connection must be established for every pair that needs to talk.

```
VPC A <--peering A-B--> VPC B <--peering B-C--> VPC C

VPC A and VPC C CANNOT communicate unless a separate
peering connection A<->C is also created.
```

> **Exam tip:** "VPC A can reach VPC B, and VPC B can reach VPC C - can A reach C?" -> **No**, peering is not transitive. This is one of the most reliably tested VPC facts on the exam.

## AWS PrivateLink (VPC Endpoint Services)

- The **most secure and scalable** way to expose a service to **thousands of VPCs**, without exposing it to the public internet.
- Does **not** require VPC peering, an Internet Gateway, NAT, or route table changes on either side - fundamentally different mechanism from peering.
- Architecture:
  - **Service provider side**: a **Network Load Balancer** fronting the service, inside the provider's VPC.
  - **Service consumer side**: an **Elastic Network Interface (ENI)**, created when the consumer sets up an Interface VPC Endpoint to the service.

```
Service Provider VPC                          Consumer VPC
Application <- Network Load Balancer <--AWS PrivateLink--> ENI <- Consumer Application
```

> **Exam tip:** "expose a service to many other VPCs/accounts/customers, privately, at scale, without the complexity of peering" -> **AWS PrivateLink**. The giveaway phrase is "many VPCs" or "SaaS-style, multi-tenant access" - peering doesn't scale that way (every pair needs its own connection), PrivateLink does.

## VPC Peering vs. PrivateLink vs. VPC Endpoints - Private Connectivity Options

All three provide private connectivity, but solve different shapes of problem.

| Criteria | VPC Peering | AWS PrivateLink | VPC Endpoint (Gateway/Interface) |
|---|---|---|---|
| Connects | **Two VPCs** to each other | **Many consumer VPCs** to **one service** | **One VPC** to an **AWS service** |
| Transitive? | **No** | N/A - hub-and-spoke by design, scales to 1000s | N/A |
| Requires | Non-overlapping CIDRs, a peering connection per pair | An NLB (provider side), an ENI (consumer side) | A route table entry (Gateway) or an ENI (Interface) |
| Best for | A handful of VPCs needing **full network-level** connectivity to each other | **SaaS-style** access - one provider, many consumers, at scale | A single VPC reaching a **specific AWS service** privately |

> See also [Amazon QuickSight - Cross-Region/Cross-Account Connectivity Options](../../Domain-3-Data-Operations-and-Support/Amazon-QuickSight/Amazon-QuickSight-Security-and-Networking.md#cross-region--cross-account-connectivity-options) for a worked example choosing between VPC Peering, Transit Gateway, PrivateLink, and VPC Sharing for a real cross-account/cross-Region scenario.

## Site-to-Site VPN vs. Direct Connect

Both connect an on-premises data center to AWS - but with very different speed, cost, and security trade-offs.

| Criteria | Site-to-Site VPN | Direct Connect (DX) |
|---|---|---|
| Connection type | Virtual, over the **public internet** | **Physical**, dedicated private network link |
| Encryption | **Automatic** - always encrypted | Not inherently encrypted (private network, not public - encrypt separately if needed) |
| Setup time | Minutes to hours | **At least a month** to establish |
| Cost | Lower, pay for the VPN connection/data | Higher - dedicated physical circuit |
| Best for | Quick setup, lower-throughput, encryption-by-default needs | Sustained **high-bandwidth, low-latency, private** connectivity |

```
On-Prem DC --Site-to-Site VPN (encrypted, over public www)--> VPC
On-Prem DC --Direct Connect (private, dedicated physical link)--> VPC
```

> **Exam tip:** "need it set up quickly, encryption required, moderate bandwidth" -> **Site-to-Site VPN**. "need consistent low-latency, high-throughput, and can tolerate a multi-week setup lead time" -> **Direct Connect**. A common combo: use **Site-to-Site VPN as a backup path** while a Direct Connect circuit is being provisioned (or as a failover if DX ever goes down).

## Exam Tips / Gotchas

- **Gateway Endpoints**: free, S3/DynamoDB only. **Interface Endpoints**: cost money, cover most other services, usable from on-premises too.
- **VPC Peering is never transitive** - this is tested constantly; don't assume connectivity propagates through a chain of peered VPCs.
- **PrivateLink** needs a **Network Load Balancer** on the provider side - if a question's provider-side setup mentions an ALB instead, that's describing something else (or an error in the scenario).
- **VPN = fast setup, encrypted, over the internet. Direct Connect = slow setup (a month+), private physical link, no inherent encryption.** Memorize this pairing - it's one of the most repeated exam facts in networking.

## Related

- [Amazon VPC Networking](Amazon-VPC-Networking.md)
- [Amazon VPC - Security and Monitoring](Amazon-VPC-Security-and-Monitoring.md)
- [Amazon QuickSight - Security and Networking](../../Domain-3-Data-Operations-and-Support/Amazon-QuickSight/Amazon-QuickSight-Security-and-Networking.md)
- [Amazon S3 Access Control](../Amazon-S3-Access-Control.md)
