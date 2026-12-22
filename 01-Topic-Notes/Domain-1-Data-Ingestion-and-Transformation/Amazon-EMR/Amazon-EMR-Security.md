# Amazon EMR Security

> Part of [Amazon EMR](Amazon-EMR.md).

## Authentication and Access

- **EC2 key pair** - used for SSH credentials into cluster nodes.
- **IAM roles attached to EC2 instances**, covering:
  - Proper **S3 access**.
  - **EMRFS** requests to S3.
  - **DynamoDB scans through Hive** (e.g. the legacy EMRFS Consistent View mechanism, or direct Hive-on-DynamoDB queries).
- **EC2 Security Groups** - EMR uses **two**, not one:
  - One for the **master node**.
  - Another shared by **cluster nodes** (core node or task node).

## Encryption at Rest

| Layer | Mechanism |
|---|---|
| **S3 (via EMRFS)** | SSE-S3, SSE-KMS, or **client-side encryption** |
| **Local disks (open-source HDFS)** | Open-source **HDFS encryption** |
| **EC2 Instance Store** | **NVMe encryption**, or **LUKS encryption** |
| **EBS volumes** | **EBS encryption (KMS)** - works with the **root volume**; **LUKS encryption** - does **not** work with the root volume |

> **Exam tip:** "need the EMR root EBS volume encrypted" -> **EBS encryption via KMS**, not LUKS - LUKS specifically **cannot** encrypt the root volume, only additional/data volumes.

## Encryption in Transit

- **Node-to-node communication** - encrypted traffic between cluster nodes.
- **EMRFS traffic** between S3 and cluster nodes.
- **TLS encryption** generally, across the cluster's internal and S3-facing traffic.

> All three of the above are configured together via an EMR **Security Configuration** - a named, reusable bundle of at-rest and in-transit encryption settings you attach at cluster launch, rather than configuring each piece separately per cluster.

## Runtime Roles for EMR Steps

- By default, **every job on a cluster shares the same EC2 instance profile role** - a Spark step and a Hive step both access S3 with identical permissions, no matter who submitted them.
- A **runtime role** lets you specify a *different* IAM role **per step/job** (Spark or Hive, EMR release **6.7.0+**) - that job assumes the runtime role instead of using the cluster's shared instance profile.
- The cluster's EC2 instance profile role must be allowed to **assume** each runtime role (standard role-chaining trust policy).
- Combine with **AWS Lake Formation** to enforce table/column-level permissions on Spark/Hive jobs submitted as EMR steps - the runtime role is what Lake Formation evaluates permissions against.

> **Exam tip:** "two teams share one long-running EMR cluster, but one team should only reach `s3://finance-data/` and the other only `s3://marketing-data/`" -> **runtime roles for EMR steps**, not separate clusters and not the shared instance profile. This is the step-level equivalent of what the cluster's instance profile does at the whole-cluster level.

## Authentication and Authorization Beyond IAM

- **Kerberos authentication** - provides authentication integration with **Active Directory**, for environments needing centralized, enterprise-grade identity rather than IAM alone.
- **Apache Ranger** - **centralized authorization** (RBAC - Role-Based Access Control), set up on an **external EC2 instance** alongside the cluster. Fills a gap IAM doesn't cover: fine-grained, table/column-level authorization **within** Hive/Spark SQL, managed centrally across clusters.

> **Exam tip:** "need enterprise Active Directory-based authentication for an EMR cluster" -> **Kerberos**. "need fine-grained, role-based authorization over Hive/Spark tables and columns, centrally managed" -> **Apache Ranger**. IAM alone handles neither of these well - it authorizes AWS API calls, not in-cluster data access at that granularity.

## Reference

- AWS best practices for securing Amazon EMR: `https://aws.amazon.com/blogs/big-data/best-practices-for-securing-amazon-emr/`
- Full data encryption options reference: `https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-data-encryption-options.html`

## Exam Tips / Gotchas

- EMR uses **two** Security Groups (master + core/task), not one - mirrors the master/core/task node-type split covered in the main EMR note.
- **EBS root volume** encryption requires **KMS**, specifically - LUKS can't touch the root volume, only secondary volumes.
- **HDFS encryption** here refers to the **open-source** Hadoop feature, separate from EMRFS's S3-side SSE options - they protect different storage layers.
- **Kerberos** = authentication (who are you), tied to Active Directory. **Apache Ranger** = authorization (what can you touch), fine-grained RBAC. Don't conflate the two when a question asks specifically about one.
- A **Security Configuration** bundles at-rest + in-transit settings for reuse across clusters - the standard way EMR encryption actually gets configured in practice, not per-setting manual configuration.
- **Runtime roles** (EMR 6.7.0+) scope IAM permissions down to the **individual Spark/Hive step**, instead of every job sharing the cluster's one instance profile - the fix for "two teams, one shared cluster, different data each should touch."

## Related

- [Amazon EMR](Amazon-EMR.md)
- [Amazon EMR Storage](Amazon-EMR-Storage.md)
- [AWS KMS](../../Domain-4-Data-Security-and-Governance/AWS-KMS.md)
- [AWS IAM](../../Domain-4-Data-Security-and-Governance/AWS-IAM.md)
- [Amazon VPC Networking](../../Domain-4-Data-Security-and-Governance/Amazon-VPC-Networking/Amazon-VPC-Networking.md)
- [Amazon EBS](../../Domain-2-Data-Store-Management/Amazon-EBS.md)
