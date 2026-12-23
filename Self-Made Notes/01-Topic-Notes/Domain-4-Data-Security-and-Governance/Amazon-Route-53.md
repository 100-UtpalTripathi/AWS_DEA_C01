# Amazon Route 53

## What Is DNS?

- **DNS (Domain Name System)**: translates human-friendly hostnames into machine IP addresses - e.g. `www.google.com` -> `172.217.18.36`.
- The **backbone of the internet** - virtually every connection starts with a DNS lookup.
- Uses a **hierarchical naming structure**: `www.example.com` is a subdomain of `example.com`, which is a Second Level Domain under the `.com` Top Level Domain.

### DNS Terminology

| Term | Meaning |
|---|---|
| **Domain Registrar** | Where you register a domain name - Amazon Route 53, GoDaddy, etc. |
| **DNS Records** | Entries that map a name to a value - A, AAAA, CNAME, NS, and more |
| **Zone File** | Contains a domain's DNS records |
| **Name Server** | Resolves DNS queries - authoritative or non-authoritative |
| **Top Level Domain (TLD)** | `.com`, `.us`, `.in`, `.gov`, `.org`, etc. |
| **Second Level Domain (SLD)** | `amazon.com`, `google.com`, etc. |

```
http://api.www.example.com.
^^^^   ^^^ ^^^     ^^^ ^^^
Protocol Sub SLD    TLD Root
         Domain
```

### How DNS Resolution Works

1. A browser wants `example.com` and asks its **Local DNS Server** (assigned by your ISP, or managed by your company).
2. The Local DNS Server asks a **Root DNS Server** (managed by ICANN) where to find `.com`.
3. The Root server points it to a **TLD DNS Server** for `.com` (managed by IANA, a branch of ICANN).
4. The TLD server points it to the **SLD DNS Server** for `example.com` (managed by the domain registrar, e.g. Amazon Registrar).
5. The SLD server returns the actual IP (e.g. `9.10.11.12`) for the web server.
6. Each response carries a **TTL** (time to live), so the Local DNS Server can **cache** the answer and skip this whole chain on the next lookup, until the TTL expires.

> **Exam tip:** this "Root -> TLD -> SLD -> answer, cached by TTL" chain is the mental model behind **every** DNS-caching/propagation question - e.g. "why didn't my DNS change take effect immediately" -> a Local DNS Server (or client) is still serving a **cached** answer from before the TTL expired.

## Amazon Route 53

- A **highly available, scalable, fully managed, Authoritative DNS** service.
- **Authoritative** = *you* (the customer) can create/update the actual DNS records - Route 53 is the source of truth, not a cache or a relay.
- Also functions as a **Domain Registrar** - you can both register a domain *and* host its DNS in Route 53.
- Can **check the health of your resources** (health checks).
- The **only AWS service with a 100% availability SLA**.
- The name "53" references the traditional **DNS port number** (port 53).

```
Client -- "example.com?" --> Amazon Route 53 -- "54.22.33.44" --> Client -- connects --> EC2 Instance (Public IP 54.22.33.44)
```

## Route 53 Records

Each record defines **how Route 53 responds to a query** for a name, and contains:

| Field | Example |
|---|---|
| **Name** | `example.com` |
| **Type** | `A`, `AAAA`, etc. |
| **Value** | `12.34.56.78` |
| **Routing Policy** | How Route 53 responds (see below) |
| **TTL** | How long resolvers may cache the answer |

### Record Types (Must-Know)

| Type | Maps a Hostname To... |
|---|---|
| **A** | An **IPv4** address |
| **AAAA** | An **IPv6** address |
| **CNAME** | **Another hostname** (which itself must resolve via an A/AAAA record) |
| **NS** | The **Name Servers** for the Hosted Zone - controls how traffic is routed for a domain |

> **Correction / exam trap:** a **CNAME record cannot be created for the zone apex** (the top node of a DNS namespace) - you can't create one for `example.com` itself, only for a subdomain like `www.example.com`. This is a hard DNS protocol limitation, not a Route 53-specific restriction - if you need something CNAME-like at the zone apex, Route 53's proprietary **Alias record** is the workaround (not covered in the source slides, but the standard real-world and exam answer to "point my root domain at a CloudFront distribution/ALB/S3 website").

Advanced record types exist too (CAA, DS, MX, NAPTR, PTR, SOA, TXT, SPF, SRV) - lower priority for the exam than A/AAAA/CNAME/NS.

## Hosted Zones

- A **container for records** that define how traffic is routed for a domain and its subdomains.
- **$0.50/month per hosted zone.**

| Type | Routes Traffic For | Example |
|---|---|---|
| **Public Hosted Zone** | The **public internet** | `application1.mypublicdomain.com` |
| **Private Hosted Zone** | **Within one or more VPCs** | `application1.company.internal` |

> **Exam tip:** "internal service name resolution, not exposed to the internet, scoped to specific VPCs" -> **Private Hosted Zone**. This is the standard pattern for giving internal data-pipeline components (an internal API, a database endpoint) a friendly name without exposing DNS records publicly.

### Setting Up a Subdomain - You Usually Don't Need a New Hosted Zone

A very common exam trap: given `example.com` already hosted in Route 53, how do you set up `dev.example.com`?

- **You do NOT need to create a separate hosted zone for the subdomain.** A subdomain is just another **record** inside the **existing** `example.com` hosted zone - add an `A` record (or `CNAME`) named `dev.example.com` to the same zone, and you're done.
- Pick the record type based on **what you're pointing at**:
  - Pointing at a **specific IP address** -> **A** record (`dev.example.com` -> `12.34.56.78`).
  - Pointing at **another hostname** (e.g. an ALB's DNS name) -> **CNAME** record (`dev.example.com` -> `my-alb-123.us-east-1.elb.amazonaws.com`). Remember the zone-apex restriction above doesn't apply here since `dev.example.com` isn't the zone apex.
- **A separate hosted zone + NS delegation is a different, more advanced pattern** - only needed when you want the subdomain **managed independently** (e.g. by a different team, a different AWS account, or an entirely different DNS provider). That requires: create a *new* hosted zone for `dev.example.com`, then add an **NS record** for `dev.example.com` in the **parent** (`example.com`) zone, pointing at the new zone's name servers - delegating authority for that subdomain elsewhere.

> **Exam tip:** "set up a subdomain" does **not**, by default, mean "create a new hosted zone" - that's the trap. The simple, correct-by-default answer is **adding a record in the existing parent zone**. Only reach for a **new hosted zone + NS delegation** when the scenario explicitly calls for **independent/delegated management** of the subdomain. Within that, **A** (IP target) vs. **CNAME** (hostname target) is just a matter of what the record actually points to.

## Routing Policies

*(Not covered in the source slides, but essential and highly testable - Route 53 supports eight routing policies, each answering a different "how should Route 53 respond to this query" question.)*

| Policy | Use When |
|---|---|
| **Simple** | A single resource serves a function - no special logic needed |
| **Weighted** | Route a specified **proportion** of traffic to each of multiple resources (e.g. canary/A-B testing) |
| **Latency-based** | Route to whichever Region gives the **best latency** for the user |
| **Failover** | **Active-passive** - route to a secondary resource only when the primary fails a health check |
| **Geolocation** | Route based on the **user's** geographic location |
| **Geoproximity** | Route based on the **resource's** location, with the ability to shift traffic by adjusting a "bias" |
| **IP-based** | Route based on the **client IP address** the request originates from |
| **Multivalue answer** | Return **up to 8 healthy records**, chosen at random - a lightweight alternative to a load balancer |

> **Exam tip:** *"active-passive DR setup, switch only on failure"* -> **Failover**. *"split traffic 90/10 for a canary release"* -> **Weighted**. *"send EU users to the EU Region, US users to the US Region"* -> **Geolocation**. *"route each user to whichever Region is fastest for them"* -> **Latency-based**. *"lightweight DNS-level load balancing across several healthy endpoints"* -> **Multivalue answer** (note: it returns multiple IPs for the client to try, it isn't a true load balancer / doesn't replace one for anything beyond basic distribution).

## Exam Tips / Gotchas

- Route 53 is **authoritative** - you control the records directly; it's the source of truth, not a resolver relaying someone else's answers.
- It's the **only AWS service with a 100% availability SLA** - a fact the exam likes to test directly.
- **CNAME can't be used at the zone apex** - this is the single most common Route 53 record-type trap.
- **A subdomain doesn't require a new hosted zone** - add a record to the existing parent zone by default; a new hosted zone + NS delegation is only for independently-managed subdomains.
- **Public Hosted Zone** = internet-facing names. **Private Hosted Zone** = VPC-internal names, same $0.50/month cost either way.
- Memorization trick for routing policies: group them by **what they optimize for** - *performance* (Latency), *location* (Geolocation, Geoproximity, IP-based), *availability* (Failover, Multivalue), *traffic shaping* (Weighted), *default* (Simple).

## Related

- [Amazon CloudFront](Amazon-CloudFront.md)
- [Amazon VPC Networking](Amazon-VPC-Networking/Amazon-VPC-Networking.md)
- [AWS WAF](AWS-WAF.md)
- [AWS Shield](AWS-Shield.md)
