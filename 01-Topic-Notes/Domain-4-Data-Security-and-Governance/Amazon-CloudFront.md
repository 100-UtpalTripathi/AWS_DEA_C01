# Amazon CloudFront

## Overview

- A **Content Delivery Network (CDN)** - caches content at **edge locations** close to users, instead of serving every request from the origin.
- **Improves read performance** (lower latency) and overall **user experience**.
- **Hundreds of Points of Presence (PoPs)** globally - edge locations, acting as caches.
- Built-in **DDoS protection** (simply by virtue of being a globally distributed network), with native integration into **AWS Shield** and **AWS WAF** - see [AWS WAF - AWS WAF vs. AWS Shield](AWS-WAF.md#aws-waf-vs-aws-shield---layered-protection).

```
Client --GET /beach.jpg--> CloudFront Edge Location --(cache miss)--> Origin (S3 / Custom HTTP)
Client <--cached response-- CloudFront Edge Location  (cache hit, served without touching origin)
```

## Origins

CloudFront can pull content from three kinds of origin:

| Origin Type | Use Case |
|---|---|
| **S3 bucket** | Distributing/caching files at the edge; can also **upload** files to S3 through CloudFront. Secured via **Origin Access Control (OAC)**. |
| **VPC Origin** | Applications hosted in **VPC private subnets** - a private Application Load Balancer, Network Load Balancer, or EC2 instance |
| **Custom Origin (HTTP)** | An S3 bucket configured as a **static website** (must be enabled first), or **any public HTTP backend** (e.g. a public ALB) |

## Securing an S3 Origin: Origin Access Control (OAC)

- **OAC** lets CloudFront authenticate its requests to a private S3 bucket, so the bucket can stay fully private (no public access) while still being reachable through CloudFront.
- Set up via an **S3 bucket policy** that allows the `cloudfront.amazonaws.com` service principal, scoped to your specific distribution via a `Condition`.
- Supports **SSE-KMS** encrypted buckets and dynamic (`PUT`/`DELETE`) requests to S3 - both are required capabilities a predecessor mechanism lacked.

> **Correction / newer than the slides:** the slides mention OAC without noting there's an older mechanism, **Origin Access Identity (OAI)**. OAI still works but is now considered **legacy** - AWS recommends OAC for all new setups, since OAI doesn't support newer S3 Regions, SSE-KMS encryption, or dynamic `PUT`/`DELETE` requests. If a question describes the *older* mechanism's limitations (e.g. "can't support KMS-encrypted objects," "doesn't work in newly launched Regions"), it's describing **OAI** - the answer to "what should I use instead" is **OAC**.

## CloudFront vs. S3 Cross-Region Replication - Two Ways to Get Content Closer to Users

Both make content more available/faster to reach from multiple locations, but solve genuinely different problems.

| Criteria | CloudFront | S3 Cross-Region Replication (CRR) |
|---|---|---|
| Mechanism | **Global edge network**, content cached at hundreds of PoPs | Data physically **copied** to a bucket in each target Region |
| Freshness | Cached for a **TTL** (could be a day or more) - can go stale | Updated in **near real-time** |
| Write support | Read-only at the edge (though OAC supports proxied uploads) | **Read-only** at the replica (CRR itself is one-directional unless bidirectional replication is explicitly configured) |
| Setup | One distribution, automatically global | Must configure replication **separately for each target Region** |
| Best for | **Static content** that must be available **everywhere**, where slightly-stale-is-fine | **Dynamic content** needing **low-latency, near-real-time** availability in a **specific, limited set of Regions** |

> **Exam tip:** *"serve static assets (images, JS, CSS, downloads) fast, globally, staleness of a day is fine"* -> **CloudFront**. *"data changes frequently and a specific set of Regions needs a near-real-time, low-latency local copy"* -> **S3 Cross-Region Replication**. The TTL-staleness-vs-real-time-freshness trade-off is the crux of this comparison - don't just think "CloudFront is for static files, CRR is for buckets," think about **how fresh the data needs to be where it lands**.

See also: [Amazon S3 - Versioning & Replication](../Domain-2-Data-Store-Management/Amazon-S3/Amazon-S3-Versioning-and-Replication.md) for CRR/SRR mechanics and S3 Replication Time Control (RTC).

## CloudFront - ALB or EC2 as an Origin

Two fundamentally different ways to let CloudFront reach a compute-backed origin, with opposite security trade-offs.

### Using VPC Origins (private, no public exposure)

- Delivers content from applications in **VPC private subnets** - a private **ALB**, **NLB**, or **EC2 instance** - with **no need to expose them to the internet at all**.
- The clean, secure-by-default option: origin compute never gets a public IP or an internet-facing Security Group rule.

### Using the Public Network (origin must accept CloudFront's edge IPs)

- The **ALB must be public**; **EC2 instances can be private**, but either way the origin's **Security Group must allow inbound traffic from CloudFront's published edge-location IP ranges**.
- CloudFront publishes its current IP ranges at `http://d7uri8nf7uskq.cloudfront.net/tools/list-cloudfront-ips` - a Security Group would need to allow this list (or, more practically, allow the Load Balancer's Security Group and restrict the LB itself to CloudFront's ranges).

> **Exam tip:** *"keep the origin completely private, no public IP anywhere"* -> **VPC Origin**. *"origin already has a public ALB, want to restrict direct access so only CloudFront can reach it"* -> **Public Network pattern**, locking the origin's Security Group down to CloudFront's published IP ranges - a common "how do I stop people from bypassing my CDN" exam scenario.

## Custom Domain Names and ACM Certificates

- To serve a distribution under your own domain (instead of the default `*.cloudfront.net` name), you attach an **ACM (AWS Certificate Manager) certificate**.
- **The certificate must be requested/imported in `us-east-1` (N. Virginia) - always, regardless of which Region(s) your content actually serves.** CloudFront is a global service managed from `us-east-1`, so this is where it looks for the certificate, even though the content itself is cached at edge locations worldwide.
- This rule **propagates to anything CloudFront-backed**: [Amazon API Gateway's Edge-Optimized endpoints](../Domain-1-Data-Ingestion-and-Transformation/Compute/Amazon-API-Gateway.md#custom-domain-name-https) inherit the exact same `us-east-1`-only certificate requirement, specifically *because* an Edge-Optimized API Gateway endpoint is a CloudFront distribution under the hood.

> **Exam tip:** "custom domain + HTTPS on CloudFront (or anything CloudFront-backed, like an Edge-Optimized API Gateway endpoint) isn't working, certificate was created in the 'wrong' Region" -> the certificate **must be in `us-east-1`**, full stop, no exceptions based on where your users or origin actually are.

## Cache Invalidations

- When you update content at the origin, CloudFront **doesn't know** - it keeps serving the old cached version until the **TTL expires**.
- A **CloudFront Invalidation** forces a cache refresh **before** the TTL would naturally expire, bypassing it.
- Can invalidate **all files** (`*`) or a **specific path** (`/images/*`).
- Invalidations have a **cost at scale**: the first **1,000 invalidation paths per month are free**, pooled **across every distribution in the account** - beyond that, each additional path is billed, regardless of how many files a wildcard path actually invalidates (`/*` counts as **one** path, same price as invalidating a single file).
- A broad, frequent invalidation strategy (`*` on every deploy) gets expensive fast - **versioned file names** (e.g. `app.v2.js`) sidestep invalidation entirely and are explicitly AWS's own recommendation for frequently-updated content, since you still pay to transfer new versions to edge locations either way, but never pay the invalidation charge.

> **Exam tip:** "deployed new content but users still see the old version" -> **CloudFront hasn't invalidated/expired its cache yet** - either wait out the TTL or issue an **Invalidation**. For frequent deploys, the better long-term answer is often **cache-busting via versioned filenames**, not constant invalidation calls.

## Exam Tips / Gotchas

- CloudFront's three origin types map to three security postures: **S3 + OAC** (private bucket, CloudFront-only access), **VPC Origin** (fully private compute), **Custom/Public HTTP** (origin must be reachable, ideally restricted to CloudFront's IPs).
- **OAC is current; OAI is legacy** - default to OAC unless a question specifically describes the older mechanism's limitations.
- CloudFront vs. S3 CRR is a **staleness vs. freshness** trade-off, not a "static vs. dynamic" rule of thumb alone - re-derive it from how fresh the data needs to be at the destination.
- A **cache invalidation** doesn't happen automatically on an origin update - someone (or some deploy pipeline) has to trigger it, or wait for the TTL.
- CloudFront's DDoS resilience comes from its **global edge footprint** plus native **Shield/WAF** integration - it's a first line of defense that pairs naturally with both services, not a replacement for them.

## Related

- [Amazon Route 53](Amazon-Route-53.md)
- [AWS WAF](AWS-WAF.md)
- [AWS Shield](AWS-Shield.md)
- [Amazon VPC Networking](Amazon-VPC-Networking/Amazon-VPC-Networking.md)
- [Amazon S3 Access Control](Amazon-S3-Access-Control.md)
- [Amazon S3 - Versioning & Replication](../Domain-2-Data-Store-Management/Amazon-S3/Amazon-S3-Versioning-and-Replication.md)
- [Amazon API Gateway](../Domain-1-Data-Ingestion-and-Transformation/Compute/Amazon-API-Gateway.md) - Edge-Optimized endpoints inherit CloudFront's us-east-1 certificate rule
