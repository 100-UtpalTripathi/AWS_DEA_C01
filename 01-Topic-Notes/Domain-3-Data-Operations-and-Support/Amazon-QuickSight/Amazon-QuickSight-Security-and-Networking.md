# Amazon QuickSight - Security and Networking

> Part of [Amazon QuickSight](Amazon-QuickSight.md).

## Security Basics

- **Multi-factor authentication** on the account.
- **VPC connectivity**: add QuickSight's documented IP address range to your database security groups when it needs to reach a VPC-hosted database over the public path.
- **Row-level security (RLS)**: restrict which rows a user can see.
- **Column-level security (CLS)**: added 2021, **Enterprise edition only**.
- **Private VPC access**: via an **Elastic Network Interface (ENI)**, or **AWS Direct Connect**.

## Resource and Data Access

- **Resource access**: QuickSight must be explicitly **authorized** to use Athena/S3/your buckets - managed in the console under *Manage QuickSight -> Security & Permissions*.
- **Data access**: use **IAM policies** to restrict exactly which S3 data a given QuickSight user can reach.

## Cross-Region Access (QuickSight + Redshift/RDS)

- **By default, QuickSight can only access data in the SAME Region** it's running in.
- If QuickSight runs in one Region and Redshift/RDS lives in another, **a same-region VPC setup won't help** - VPCs don't span Regions.
- **Basic fix**: create a security group with an inbound rule authorizing the **IP range of QuickSight's servers in that Region** (ranges are published in AWS docs).
- **Enterprise Edition fix** (more robust): create a **private subnet** in a VPC, attach QuickSight to it via an **Elastic Network Interface** - this is the part that specifically requires Enterprise Edition.
  - This ENI-based approach **also enables cross-account access**.

## Cross-Region / Cross-Account Connectivity Options

Once QuickSight has an ENI in a private subnet, several standard VPC networking patterns connect it to the data:

| Mechanism | Scope | Notes |
|---|---|---|
| **VPC Peering** | Cross-account or cross-VPC, same or different Region | Route tables connect the QuickSight subnet to the data subnet directly |
| **AWS Transit Gateway** | Cross-account | Must be in the **same AWS Organization and Region**; peer Transit Gateways across Regions if needed |
| **AWS PrivateLink** | Cross-account | Alternative to Transit Gateway peering |
| **VPC Sharing** | Cross-account, same Organization | Share a subnet directly across accounts |

> **Exam tip:** "QuickSight needs cross-Region or cross-account access to Redshift/RDS" -> the answer almost always involves an **Elastic Network Interface in a private subnet** (Enterprise Edition), then one of **VPC Peering / Transit Gateway / PrivateLink / VPC Sharing** to actually bridge the networks - plain same-Region VPC config is not sufficient.

## User Management

- Users defined via **IAM**, or **email signup**.
- **Active Directory connector** - **Enterprise edition only**.
- **All encryption keys are AWS-managed** - **you cannot bring your own (customer-provided) keys** for QuickSight, even on Enterprise edition. This covers both data **at rest** and data cached **in SPICE** (QuickSight's in-memory engine) - there's no separate SPICE-specific key to manage.
- Fine-grained access can still be tuned via IAM policies on top of this.

> **Exam tip:** a question implying QuickSight supports customer-managed KMS keys for its own encryption is incorrect - that's AWS-managed only, which is a notable exception compared to most other AWS data services covered in this vault.

## Related

- [Amazon QuickSight](Amazon-QuickSight.md)
- [Amazon QuickSight - Calculations and ML Insights](Amazon-QuickSight-Calculations-and-ML.md)
- [Amazon VPC Networking](../../Domain-4-Data-Security-and-Governance/Amazon-VPC-Networking/Amazon-VPC-Networking.md)
- [Amazon VPC - Connectivity and Endpoints](../../Domain-4-Data-Security-and-Governance/Amazon-VPC-Networking/Amazon-VPC-Connectivity-and-Endpoints.md)
