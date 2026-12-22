# Amazon VPC Networking

Amazon VPC (Virtual Private Cloud) provides **network isolation** - the foundational layer underneath nearly every other service's security story in this vault. This page covers the core building blocks; deeper dives live in their own notes:

- [Amazon VPC - Security and Monitoring](Amazon-VPC-Security-and-Monitoring.md) - NACL vs. Security Groups, VPC Flow Logs
- [Amazon VPC - Connectivity and Endpoints](Amazon-VPC-Connectivity-and-Endpoints.md) - VPC Endpoints, VPC Peering, AWS PrivateLink, Site-to-Site VPN, Direct Connect

## VPC and Subnets Primer

| Concept | Scope | Notes |
|---|---|---|
| **VPC** | **Regional** resource | Your private network - where resources get deployed |
| **Subnet** | **Availability Zone** resource | Partitions a VPC's network; each subnet lives in exactly one AZ |
| **Public subnet** | - | Accessible from the internet (has a route to an Internet Gateway) |
| **Private subnet** | - | Not accessible from the internet |
| **Route Table** | - | Defines where traffic from a subnet is allowed to go - to the internet, to another subnet, or nowhere |

```
VPC (CIDR: 10.0.0.0/16), Region
├── Availability Zone 1
│   ├── Public subnet
│   └── Private subnet
└── Availability Zone 2
    ├── Public subnet
    └── Private subnet
```

- Internet access and inter-subnet access are both controlled via **Route Tables** - a subnet is "public" purely because its route table sends `0.0.0.0/0` traffic to an Internet Gateway, not because of any inherent property of the subnet itself.

## Internet Gateway (IGW)

- A **VPC-level** resource (one per VPC) that lets VPC resources connect to the internet.
- **Public subnets** have a route to the Internet Gateway in their route table - that's the entire mechanism that makes a subnet "public."

## NAT Gateway vs. NAT Instance

Both let **private-subnet** resources initiate outbound internet connections (e.g. downloading an OS patch, calling an external API) **without** being directly reachable from the internet themselves.

| Criteria | NAT Gateway (AWS-managed) | NAT Instance (self-managed) |
|---|---|---|
| Availability | **Highly available** within an AZ by design; deploy one per AZ for zone-independence | You script your own failover between instances |
| Bandwidth | Scales **up to 100 Gbps** | Limited by the **instance type's** bandwidth |
| Maintenance | **Fully managed by AWS** - no patching | You patch/maintain the OS yourself |
| Security Groups | **Cannot** attach a Security Group to it directly (apply SGs to the resources behind it instead) | **Can** attach a Security Group directly |
| Port forwarding | Not supported | Supported, with manual configuration |
| Can double as a bastion host? | No | **Yes** |
| Cost model | Per NAT Gateway-hour + data processed | Per EC2 instance-hour (instance type/size you choose) |

> **AWS's own recommendation:** use a **NAT Gateway** - better availability and bandwidth, less effort, unless you specifically need something only a NAT Instance offers (port forwarding, acting as a bastion, or a custom AMI/SG configuration).

> **Exam tip:** "need a bastion host *and* NAT in one box" or "need port forwarding on the NAT device" -> **NAT Instance** is the only option that supports those; everything else -> **NAT Gateway**, the default recommended choice.

## VPC Cheat Sheet (Quick Reference)

| Term | One-Line Definition |
|---|---|
| **VPC** | Virtual Private Cloud - your private network, Regional |
| **Subnet** | Network partition of the VPC, tied to one AZ |
| **Internet Gateway** | VPC-level resource providing internet access |
| **NAT Gateway / Instance** | Gives private subnets outbound-only internet access |
| **NACL** | Stateless, subnet-level, inbound AND outbound rules, ALLOW + DENY |
| **Security Group** | Stateful, instance/ENI-level, ALLOW only |
| **VPC Peering** | Connects two VPCs privately; non-overlapping CIDRs; **not transitive** |
| **VPC Endpoints** | Private access to AWS services from within a VPC |
| **VPC Flow Logs** | Network traffic logs |
| **Site-to-Site VPN** | Encrypted connection over the **public** internet, on-prem <-> AWS |
| **Direct Connect** | Dedicated **private** physical connection, on-prem <-> AWS |

> This table is a deliberately compressed exam-cram reference - see the linked sub-pages for the full detail and "when to choose which" guidance behind each row.

## Exam Tips / Gotchas

- A subnet is "public" or "private" purely based on its **route table** - there's no separate flag; if its default route points at an Internet Gateway, it's public.
- **NAT Gateway is the default recommended answer** for private-subnet internet access - reach for **NAT Instance** only when the scenario explicitly needs port forwarding, a bastion host, or a Security Group directly on the NAT device.
- Subnets are **AZ-scoped**, VPCs are **Region-scoped** - a classic "which resource lives at which level" exam distinction, and the same pattern recurs for Security Groups (VPC-scoped, usable across AZs within it) vs. subnet-level constructs like NACLs and route tables.

## Related

- [Amazon VPC - Security and Monitoring](Amazon-VPC-Security-and-Monitoring.md)
- [Amazon VPC - Connectivity and Endpoints](Amazon-VPC-Connectivity-and-Endpoints.md)
- [Amazon Route 53](../Amazon-Route-53.md)
- [Amazon CloudFront](../Amazon-CloudFront.md)
- [AWS IAM](../AWS-IAM.md)
- [Amazon S3 Access Control](../Amazon-S3-Access-Control.md)
