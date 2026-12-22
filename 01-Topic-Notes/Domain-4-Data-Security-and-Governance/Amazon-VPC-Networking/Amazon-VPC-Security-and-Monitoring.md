# Amazon VPC - Security and Monitoring

> Part of [Amazon VPC Networking](Amazon-VPC-Networking.md).

## Security Groups

- Act as a **virtual firewall** attached to resources (EC2 instances, RDS/Aurora/Redshift clusters, EMR nodes, an ENI, etc.) - control inbound/outbound traffic by port, protocol, and source/destination.
- **Stateful**: a response to an allowed inbound request is automatically allowed back out, and vice versa - you don't need a matching outbound rule for the reply.
- Rules are **ALLOW-only** - there's no explicit "deny" rule in a Security Group.
- Operate at the **ENI / EC2 instance level**, not the subnet.
- Rules can reference **IP addresses or other Security Groups** - letting you say "allow traffic from anything in Security Group X" instead of hardcoding IPs.
- Many data services in this vault attach **multiple** Security Groups for different node roles - e.g. EMR uses one for the **master node** and another for **core/task nodes**, and RDS/Redshift/OpenSearch each use their own cluster/instance Security Group to gate DB-port access.

## Network ACLs (NACLs)

- A **firewall at the subnet level** - controls traffic entering and leaving an entire subnet, not a single instance.
- Supports **both ALLOW and DENY** rules.
- Rules are evaluated **in number order**, and only match on **IP addresses** (no Security-Group-style references).
- **Stateless**: an allowed inbound request does **not** automatically allow the matching outbound response - you must explicitly permit both directions.

## NACL vs. Security Groups

The single most commonly tested "which firewall layer" question in VPC networking.

| Criteria | Network ACL (NACL) | Security Group |
|---|---|---|
| Operates at | **Subnet** level | **ENI / EC2 instance** level |
| State | **Stateless** - return traffic must be explicitly allowed | **Stateful** - return traffic is automatically allowed |
| Rule types | **ALLOW and DENY** | **ALLOW only** |
| Rule evaluation | **In order**, by rule number - first match wins | **All rules evaluated**, most permissive wins |
| Can reference | IP addresses only | IP addresses **and other Security Groups** |
| Applies to | **Every** resource in the subnet | Only resources it's explicitly attached to |

> **Exam tip:** need to explicitly **block** a specific malicious IP at the network edge, for an entire subnet -> **NACL** (Security Groups can't deny). Need traffic rules scoped to a specific instance, with automatic return-traffic handling -> **Security Group**. A thorough design uses **both**: NACLs as a coarse subnet-wide filter, Security Groups as fine-grained per-resource control.

**Official reference:** `https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Security.html#VPC_Security_Comparison`

## VPC Flow Logs

- Capture information about **IP traffic** going into your network interfaces, at three levels:
  - **VPC Flow Logs** - every ENI in the VPC.
  - **Subnet Flow Logs** - every ENI in one subnet.
  - **Elastic Network Interface Flow Logs** - a single ENI.
- Helps **monitor and troubleshoot connectivity issues**, e.g.:
  - Subnet-to-internet traffic.
  - Subnet-to-subnet traffic.
  - Internet-to-subnet traffic.
- Also captures traffic from **AWS-managed interfaces** - Elastic Load Balancers, ElastiCache, RDS, Aurora, and more - not just your own EC2 instances.
- Destinations for Flow Log data: **S3**, **CloudWatch Logs**, or **Kinesis Data Firehose**.

> **Exam tip:** "why is traffic from subnet A to subnet B being rejected?" -> **VPC Flow Logs** is the diagnostic tool, showing ACCEPT/REJECT per connection at whichever scope (VPC/subnet/ENI) you enable it. It's a logging/diagnostic feature - it doesn't block or allow traffic itself, unlike NACLs/Security Groups.

## VPC Isolation for Managed Databases/Clusters

A recurring pattern across RDS, Aurora, Redshift, EMR, and OpenSearch: the service itself provides **network isolation via VPC**, with a **Security Group** gating access to the actual database/cluster port, and (for the most sensitive deployments) **private subnets** with no direct route to the internet.

> **Exam tip:** when a service-specific security section just says "VPC provides network isolation, Security Groups control access" - that's this same underlying Security Group pattern, not a special feature unique to that service.

## Exam Tips / Gotchas

- **NACL = stateless, subnet-level, ALLOW+DENY. Security Group = stateful, instance-level, ALLOW-only.** This single sentence resolves most NACL-vs-SG exam questions.
- Flow Logs are purely **observational** - they record traffic decisions, they don't make them. Don't confuse them with NACLs/Security Groups, which actually enforce rules.
- Flow Logs cover **AWS-managed interfaces** too (ELB, ElastiCache, RDS, Aurora) - not just instances you directly manage.

## Related

- [Amazon VPC Networking](Amazon-VPC-Networking.md)
- [Amazon VPC - Connectivity and Endpoints](Amazon-VPC-Connectivity-and-Endpoints.md)
- [AWS CloudTrail](../../Domain-3-Data-Operations-and-Support/AWS-CloudTrail.md)
- [Amazon CloudWatch](../../Domain-3-Data-Operations-and-Support/Amazon-CloudWatch/Amazon-CloudWatch.md)
