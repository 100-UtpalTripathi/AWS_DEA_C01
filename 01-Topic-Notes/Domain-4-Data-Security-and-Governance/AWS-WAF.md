# AWS WAF (Web Application Firewall)

## Overview

- Protects web applications from **common web exploits** at **Layer 7** (HTTP) - as opposed to Layer 4 (TCP/UDP), which is Shield's territory.
- Deployable on:
  - **Application Load Balancer**
  - **API Gateway**
  - **CloudFront**
  - **AppSync GraphQL API**
  - **Cognito User Pool**

## Web ACLs and Rules

- Define a **Web ACL (Web Access Control List)** made of **rules** that inspect and act on incoming requests.

| Rule Type | What It Inspects/Does |
|---|---|
| **IP Set** | Up to **10,000 IP addresses** per set (use multiple rules/sets to cover more) |
| **HTTP headers, body, or URI strings** | Protects against common attacks - **SQL injection**, **Cross-Site Scripting (XSS)** |
| **Size constraints, geo-match** | Block requests by payload size, or by **country** |
| **Rate-based rules** | Count occurrences of an event (e.g. requests from one IP) - used for **DDoS protection** at the application layer |

- A **rule group** is a reusable bundle of rules you can attach to multiple Web ACLs, instead of redefining the same rules each time.
- Web ACLs are **Regional**, **except** for **CloudFront**, where they're global (matching CloudFront's own edge-network scope).

## WAF + Load Balancer: Getting a Fixed IP

- **WAF does not support the Network Load Balancer** (Layer 4) - WAF only operates at Layer 7, so it attaches to an **Application Load Balancer**, not an NLB.
- If you need a **fixed IP** in front of an ALB with WAF attached, use **AWS Global Accelerator** - it provides static anycast IPs that route to the ALB, while the WAF Web ACL stays attached to the ALB itself.

```
Users --> Global Accelerator (Fixed IPv4) --> Application Load Balancer (WAF WebACL attached) --> EC2 Instances
```

> The WebACL must be in the **same AWS Region as the ALB**.

> **Exam tip:** "need a fixed/static IP address in front of a WAF-protected ALB" -> **Global Accelerator**, since neither the ALB nor WAF natively provides one; this pairing is a frequent exam combo.

## AWS WAF vs. AWS Shield - Layered Protection

Both defend against attacks, but at different layers and against different threat types - genuinely complementary, not competing.

| Criteria | AWS WAF | AWS Shield |
|---|---|---|
| Layer | **Layer 7** (HTTP) | **Layer 3/4** (Standard); **Layer 3/4/7** (Advanced) |
| Protects against | SQL injection, XSS, bad bots, bad geography, custom rule violations | DDoS: SYN/UDP floods, reflection attacks, volumetric attacks |
| Scope of control | You **write the rules** (or use AWS Managed Rules) | Mostly automatic detection/mitigation |
| Cost | Pay per Web ACL + per rule + per request | **Standard: free.** **Advanced: $3,000/month** + usage-based data transfer fees |
| Deploys on | ALB, API Gateway, CloudFront, AppSync, Cognito | EC2, ELB, CloudFront, Global Accelerator, Route 53 |

> **Exam tip:** a scenario describing **application-layer exploits** (SQLi, XSS, bad actors scraping/abusing an API) -> **WAF**. A scenario describing a **volumetric flood** overwhelming network capacity -> **Shield**. A sophisticated attack spanning both -> **Shield Advanced**, which automatically creates/deploys WAF rules to mitigate Layer 7 components of a DDoS attack - the two services actively cooperate rather than being alternatives to pick between.

## Exam Tips / Gotchas

- WAF = **Layer 7 only** - if a question mentions a Network Load Balancer needing WAF-style protection, that's a trap; NLB operates below Layer 7 and WAF can't attach to it directly.
- **IP Set max is 10,000** addresses - a scenario needing more requires **multiple IP sets**, not a single oversized one.
- **Rate-based rules** are WAF's DDoS-adjacent feature at the application layer - distinct from Shield's network-layer DDoS mitigation.
- Web ACLs are **Regional**, except for **CloudFront**, which is global - a classic "spot the exception" exam detail.

## Related

- [AWS Shield](AWS-Shield.md)
- [AWS IAM](AWS-IAM.md)
- [Amazon VPC Networking](Amazon-VPC-Networking/Amazon-VPC-Networking.md)
- [Amazon CloudFront](Amazon-CloudFront.md)
- [Amazon Route 53](Amazon-Route-53.md)
