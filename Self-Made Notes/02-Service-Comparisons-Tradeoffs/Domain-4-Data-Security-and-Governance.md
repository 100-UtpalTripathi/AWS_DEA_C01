# Domain 4: Data Security and Governance: Service Comparisons & Tradeoffs

## Plain IAM on the Glue Data Catalog vs. AWS Lake Formation

Both govern access to the same cataloged data, but at very different granularity.

| Criteria | IAM on Glue Catalog | AWS Lake Formation |
|---|---|---|
| Granularity | Database / table level only | Database / table / **column / row / cell** level |
| Mechanism | Standard IAM policy, `glue:*` actions | Lake Formation grants + data filters |
| Table versions | Cannot restrict by table version | Still cannot restrict by table version |
| Cross-account | Via resource policies/roles | Native support, including AWS RAM for external-organization accounts |
| Best for | Simple "can this principal touch this table" questions | Governed, multi-tenant data lakes needing fine-grained, auditable access |

> **Exam tip:** any scenario needing per-row or per-column restriction on cataloged data is a **Lake Formation** answer - plain IAM on the Glue Catalog tops out at whole-table access.

See also: [AWS Lake Formation (Security & Governance)](../01-Topic-Notes/Domain-4-Data-Security-and-Governance/AWS-Lake-Formation-Security.md), [AWS Lake Formation](../01-Topic-Notes/Domain-2-Data-Store-Management/AWS-Lake-Formation.md), [AWS Glue Data Catalog](../01-Topic-Notes/Domain-2-Data-Store-Management/AWS-Glue-Data-Catalog.md), [Amazon Athena](../01-Topic-Notes/Domain-3-Data-Operations-and-Support/Amazon-Athena/Amazon-Athena.md) (which uses the IAM-only layer directly).

## PII Discovery & Masking - Four Different Jobs

"Handle PII" shows up across four unrelated services, spanning three different domains in this vault - a classic cross-family cluster worth untangling, since the exam tests which *stage* of the PII lifecycle each one owns.

| Criteria | Amazon Macie | AWS Glue Studio (Detect PII) | AWS Glue DataBrew | S3 Object Lambda |
|---|---|---|---|---|
| Stage | **Discover** - finds PII already sitting in S3 | **Detect + optionally redact**, inside an ETL job | **Detect + mask/encrypt/hash**, visual no-code recipe | **Transform per-request**, at read time |
| When it runs | Continuously/on a schedule, against data at rest | During a Spark ETL job run | During a DataBrew job run | Every GET/HEAD/LIST call |
| Produces | Findings/alerts (via EventBridge) | A detected/redacted dataset (new ETL output) | A masked/transformed dataset (new ETL output) | A transformed **response**, source object never touched |
| Can serve different views to different consumers? | No - it only reports on the one copy in S3 | No - one output per job run | No - one output per job run | **Yes** - the whole point |
| Audience | Security/compliance teams | ETL engineers | Analysts (no-code) | Application developers needing per-consumer views |

> **Exam tip:** "continuously discover where PII already lives in S3, with ML, no detection rules to write" -> **Macie**. "catch/redact PII as one step inside an existing Glue Spark ETL pipeline" -> **Glue Studio's Detect PII transform**. "an analyst, no code, needs to profile and mask PII with fine control (encryption, hashing, shuffling)" -> **DataBrew**. "the *same* stored object must look different depending on who's requesting it, without maintaining multiple copies" -> **S3 Object Lambda** - the only one of the four that's per-request rather than batch.

See also: [Amazon Macie](../01-Topic-Notes/Domain-4-Data-Security-and-Governance/Amazon-Macie.md), [AWS Glue Studio and Data Quality](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/AWS-Glue/AWS-Glue-Studio-and-Data-Quality.md#detect-pii-transform), [AWS Glue DataBrew](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/AWS-Glue-DataBrew.md), [Amazon S3 - Security & Encryption](../01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-S3/Amazon-S3-Security-and-Encryption.md#s3-object-lambda).

## Macie vs. GuardDuty vs. Inspector vs. Security Hub vs. IAM Access Analyzer

Five services that all "find security problems," but each owns a different slice - full detail in [Amazon Macie](../01-Topic-Notes/Domain-4-Data-Security-and-Governance/Amazon-Macie.md#macie-vs-guardduty-vs-inspector-vs-security-hub-vs-iam-access-analyzer).

| Criteria | Macie | GuardDuty | Inspector | Security Hub | IAM Access Analyzer |
|---|---|---|---|---|---|
| Watches | S3 object **contents** | Account activity logs (CloudTrail, VPC Flow Logs, DNS, EKS audit) | Vulnerabilities on EC2 / ECR / Lambda | Findings from other tools (aggregator) | Resource policies (S3, KMS, IAM, Lambda, SQS, Secrets Manager) |
| Finds | PII / sensitive data + risky bucket posture | Active threats: compromised creds, crypto-mining, anomalous API calls | Known CVEs, network-reachability issues | Centralized, normalized view + compliance checks (CIS, PCI-DSS) | Unintended **external** access grants |
| Best for | "Discover PII already sitting in S3" | "Detect an active compromise/threat" | "Is this fleet/image running vulnerable software?" | "One dashboard for every finding" | "Did we leak access outside our account/org?" |

> **Exam tip:** content-level sensitive data -> **Macie**. Active threat/anomaly -> **GuardDuty**. Known vulnerability in running software -> **Inspector**. Central aggregation, no new detection -> **Security Hub**. Unintended external exposure via a resource policy -> **IAM Access Analyzer**.

See also: [Amazon Macie](../01-Topic-Notes/Domain-4-Data-Security-and-Governance/Amazon-Macie.md), [AWS IAM](../01-Topic-Notes/Domain-4-Data-Security-and-Governance/AWS-IAM.md).

## AWS WAF vs. AWS Shield - Layered Network/Application Protection

Genuinely complementary rather than competing - full detail lives in [AWS WAF - AWS WAF vs. AWS Shield](../01-Topic-Notes/Domain-4-Data-Security-and-Governance/AWS-WAF.md#aws-waf-vs-aws-shield---layered-protection).

| Criteria | AWS WAF | AWS Shield |
|---|---|---|
| Layer | **Layer 7** (HTTP) | **Layer 3/4** (Standard); **Layer 3/4/7** (Advanced) |
| Protects against | SQL injection, XSS, bad bots, bad geography | DDoS: SYN/UDP floods, reflection/volumetric attacks |
| Cost | Pay per Web ACL + rule + request | Standard: **free**. Advanced: **$3,000/month** + data transfer |
| Deploys on | ALB, API Gateway, CloudFront, AppSync, Cognito | EC2, ELB, CloudFront, Global Accelerator, Route 53 |

> **Exam tip:** application-layer exploits (SQLi, XSS, API abuse) -> **WAF**. Volumetric network floods -> **Shield**. Shield Advanced automatically deploys WAF rules for Layer 7 DDoS components - the two actively cooperate, so "which one do I pick" is often really "do I need the paid tier that bridges both."

See also: [AWS WAF](../01-Topic-Notes/Domain-4-Data-Security-and-Governance/AWS-WAF.md), [AWS Shield](../01-Topic-Notes/Domain-4-Data-Security-and-Governance/AWS-Shield.md).

## Avoiding a Hardcoded Database Password: Secrets Manager vs. IAM Database Authentication

Full detail lives in [AWS Secrets Manager - Secrets Manager vs. IAM Database Authentication](../01-Topic-Notes/Domain-4-Data-Security-and-Governance/AWS-Secrets-Manager.md#secrets-manager-vs-iam-database-authentication---two-ways-to-avoid-hardcoded-db-passwords).

| Criteria | Secrets Manager | IAM Database Authentication |
|---|---|---|
| What the app uses | A real, rotatable password, fetched via the API | A short-lived auth token (15 min), no password at all |
| Engine support | Any engine reachable from a rotation Lambda (or managed rotation for RDS/Redshift/DocumentDB) | PostgreSQL, MySQL, MariaDB on RDS; PostgreSQL/MySQL on Aurora (no MariaDB) |
| Best for | Any credential needing centralized storage/rotation/audit, including non-DB secrets | AWS-native apps with an IAM role, zero credential storage |

> **Exam tip:** "has an IAM role, wants zero stored credentials, RDS/Aurora only" -> **IAM DB Authentication**. "needs an engine IAM auth doesn't cover (Oracle, SQL Server), or non-database secrets like API keys" -> **Secrets Manager**.

See also: [AWS Secrets Manager](../01-Topic-Notes/Domain-4-Data-Security-and-Governance/AWS-Secrets-Manager.md), [Amazon RDS](../01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-RDS.md), [Amazon Aurora](../01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-Aurora.md).

## SSM Parameter Store vs. AWS Secrets Manager

Full detail in [SSM Parameter Store - vs. AWS Secrets Manager](../01-Topic-Notes/Domain-4-Data-Security-and-Governance/SSM-Parameter-Store.md#ssm-parameter-store-vs-aws-secrets-manager).

| Criteria | SSM Parameter Store | AWS Secrets Manager |
|---|---|---|
| Purpose | General config + secrets | Purpose-built for secrets, esp. DB credentials |
| Automatic rotation | **No** built-in rotation | **Native rotation**, incl. managed rotation (no Lambda) for RDS/Redshift/DocumentDB |
| Cost | **Free** (Standard tier) | Always charged |
| Cross-Region | No native replication | Native multi-Region secret replication |

> **Exam tip:** needs **automatic rotation**, especially for RDS/Aurora/Redshift -> **Secrets Manager**. Free, general-purpose, hierarchical config storage, rotation not required -> **Parameter Store**.

See also: [SSM Parameter Store](../01-Topic-Notes/Domain-4-Data-Security-and-Governance/SSM-Parameter-Store.md), [AWS Secrets Manager](../01-Topic-Notes/Domain-4-Data-Security-and-Governance/AWS-Secrets-Manager.md).

## VPC Endpoints: Gateway vs. Interface

Full reference table lives in [Amazon VPC - Connectivity and Endpoints](../01-Topic-Notes/Domain-4-Data-Security-and-Governance/Amazon-VPC-Networking/Amazon-VPC-Connectivity-and-Endpoints.md#vpc-endpoints-gateway-vs-interface) - the short version: **S3 and DynamoDB use Gateway** (free, route-table-based); **almost everything else (Kinesis, SQS, SNS, ...) uses Interface** (ENI-based, PrivateLink, hourly cost).

> **Exam tip:** "which VPC endpoint type for \<service\>?" - if the service is S3 or DynamoDB, the answer is **Gateway**; for any other service, the answer is **Interface**.

See also: [Amazon VPC Networking](../01-Topic-Notes/Domain-4-Data-Security-and-Governance/Amazon-VPC-Networking/Amazon-VPC-Networking.md), [Amazon VPC - Connectivity and Endpoints](../01-Topic-Notes/Domain-4-Data-Security-and-Governance/Amazon-VPC-Networking/Amazon-VPC-Connectivity-and-Endpoints.md).

## Server-Side Encryption at Rest: Options Across Services

The same handful of encryption-at-rest patterns recur across nearly every data service in this vault - consolidated here instead of re-deriving per service.

| Option | KMS Involved? | Who Manages the Key | Seen On |
|---|---|---|---|
| **SSE-S3 / AWS owned key** | Yes, internally | AWS (invisible to you, free) | S3 (default), SQS, DynamoDB default |
| **SSE-KMS / AWS managed key** (`aws/service`) | Yes | AWS-created, account-visible, free, auto-rotates yearly | S3, DynamoDB, EBS, RDS, Redshift, and most KMS-integrated services |
| **Customer managed KMS key** | Yes | You - full policy/rotation control, $1/month | Any of the above, when you need auditable per-key access control or cross-account sharing |
| **SSE-C** | No (you supply the key) | You - AWS never stores it | S3 only |
| **Client-side encryption** | Optional | You, entirely outside AWS | S3, SQS, Kinesis (manual), Athena (CSE-KMS) |
| **HSM-based** | No (dedicated hardware instead) | You, via a Hardware Security Module | Redshift only (as an alternative to KMS) |

> **Exam tip:** "simplest, no setup" -> SSE-S3/AWS owned key. "need an audit trail and per-user key access control" -> SSE-KMS with a **customer managed key**. "must own/rotate the raw key material myself, AWS never sees it" -> SSE-C (S3) or a manually-implemented client-side scheme elsewhere. "dedicated hardware, not just a managed service" -> HSM, Redshift-specific.

See also: [AWS KMS](../01-Topic-Notes/Domain-4-Data-Security-and-Governance/AWS-KMS.md), [Amazon S3 - Security & Encryption](../01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-S3/Amazon-S3-Security-and-Encryption.md).

## NACL vs. Security Groups

Both are firewalls inside a VPC, but at different scope and with different statefulness - full detail in [Amazon VPC - Security and Monitoring](../01-Topic-Notes/Domain-4-Data-Security-and-Governance/Amazon-VPC-Networking/Amazon-VPC-Security-and-Monitoring.md#nacl-vs-security-groups).

| Criteria | Network ACL (NACL) | Security Group |
|---|---|---|
| Scope | **Subnet** level - applies to everything in it | **ENI / instance** level - only what it's attached to |
| State | **Stateless** - must allow both directions explicitly | **Stateful** - return traffic auto-allowed |
| Rule types | **ALLOW and DENY** | **ALLOW only** |
| Can reference | IP addresses only | IP addresses and **other Security Groups** |

> **Exam tip:** need to explicitly **block** a specific IP at the subnet edge -> **NACL** (Security Groups can't deny). Need stateful, per-instance control, possibly referencing other Security Groups -> **Security Group**. Thorough designs layer both.

See also: [Amazon VPC - Security and Monitoring](../01-Topic-Notes/Domain-4-Data-Security-and-Governance/Amazon-VPC-Networking/Amazon-VPC-Security-and-Monitoring.md).

## VPC Peering vs. AWS PrivateLink vs. VPC Endpoints - Private Connectivity Options

Three different shapes of "connect privately," easy to conflate - full detail in [Amazon VPC - Connectivity and Endpoints](../01-Topic-Notes/Domain-4-Data-Security-and-Governance/Amazon-VPC-Networking/Amazon-VPC-Connectivity-and-Endpoints.md#vpc-peering-vs-privatelink-vs-vpc-endpoints---private-connectivity-options).

| Criteria | VPC Peering | AWS PrivateLink | VPC Endpoint |
|---|---|---|---|
| Connects | Two VPCs to each other | Many consumer VPCs to one service (NLB-fronted) | One VPC to an AWS service |
| Transitive? | **No** - never | N/A, scales to 1000s by design | N/A |
| Best for | A handful of VPCs needing full network connectivity | SaaS-style, many-consumers-one-provider at scale | Reaching a specific AWS service privately |

> **Exam tip:** "VPC A peers with B, B peers with C - can A reach C?" -> **no, peering isn't transitive**. "Expose my service to thousands of other VPCs/customers" -> **PrivateLink**, not peering. "My VPC needs to reach S3/DynamoDB/Kinesis privately" -> **VPC Endpoint** (Gateway or Interface, per the table above).

See also: [Amazon VPC - Connectivity and Endpoints](../01-Topic-Notes/Domain-4-Data-Security-and-Governance/Amazon-VPC-Networking/Amazon-VPC-Connectivity-and-Endpoints.md), [Amazon QuickSight - Security and Networking](../01-Topic-Notes/Domain-3-Data-Operations-and-Support/Amazon-QuickSight/Amazon-QuickSight-Security-and-Networking.md).

## Site-to-Site VPN vs. Direct Connect

Both connect on-premises to AWS, with opposite speed/setup/encryption trade-offs - full detail in [Amazon VPC - Connectivity and Endpoints](../01-Topic-Notes/Domain-4-Data-Security-and-Governance/Amazon-VPC-Networking/Amazon-VPC-Connectivity-and-Endpoints.md#site-to-site-vpn-vs-direct-connect).

| Criteria | Site-to-Site VPN | Direct Connect |
|---|---|---|
| Path | **Public internet** (virtual connection) | **Private**, dedicated physical link |
| Encryption | **Automatic** | Not inherent - encrypt separately if needed |
| Setup time | Minutes to hours | **At least a month** |
| Best for | Quick setup, moderate bandwidth, encryption by default | Sustained high-bandwidth, low-latency, private connectivity |

> **Exam tip:** "need it fast, encrypted, moderate bandwidth" -> **VPN**. "need consistent low-latency/high-throughput, can tolerate weeks of lead time" -> **Direct Connect**. Common combo: VPN as a **backup path** while DX is provisioned, or as DX's failover.

See also: [Amazon VPC - Connectivity and Endpoints](../01-Topic-Notes/Domain-4-Data-Security-and-Governance/Amazon-VPC-Networking/Amazon-VPC-Connectivity-and-Endpoints.md).

## CloudFront vs. S3 Cross-Region Replication

Both make content more available from more locations, but trade off freshness vs. reach differently - full detail in [Amazon CloudFront](../01-Topic-Notes/Domain-4-Data-Security-and-Governance/Amazon-CloudFront.md#cloudfront-vs-s3-cross-region-replication---two-ways-to-get-content-closer-to-users).

| Criteria | CloudFront | S3 Cross-Region Replication |
|---|---|---|
| Mechanism | Global edge cache, TTL-based | Data physically copied per target Region |
| Freshness | Can be stale until TTL expires | **Near real-time** |
| Setup | One distribution, automatically global | Configured **per target Region** |
| Best for | Static content needing to be everywhere, staleness OK | Dynamic content needing near-real-time freshness in specific Regions |

> **Exam tip:** "static assets, global, a day of staleness is fine" -> **CloudFront**. "frequently-changing data, needs near-real-time low-latency copies in a specific set of Regions" -> **S3 CRR**.

See also: [Amazon CloudFront](../01-Topic-Notes/Domain-4-Data-Security-and-Governance/Amazon-CloudFront.md), [Amazon S3 - Versioning & Replication](../01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-S3/Amazon-S3-Versioning-and-Replication.md).

## Service Control Policies (Organizations) vs. Plain IAM Policies

Full comparison in [AWS Organizations - vs. Just Using IAM Policies Per-Account](../01-Topic-Notes/Domain-4-Data-Security-and-Governance/AWS-Organizations.md#aws-organizations-vs-just-using-iam-policies-per-account).

| Criteria | IAM Policies | SCPs (AWS Organizations) |
|---|---|---|
| Scope | One account | Every account in the org/OU |
| Grants permissions? | Yes | **No - only caps the maximum available** |
| Overridable by an account admin? | N/A | **No** |
| Best for | Day-to-day access control | Org-wide guardrails, no exceptions |

> **Exam tip:** SCPs are a **ceiling, not a grant** - an SCP allowing an action does nothing without a matching IAM policy; an SCP denying an action can't be overridden by any IAM policy beneath it. "Block an action for every account in the org, even admins" -> **SCPs**, not IAM.

See also: [AWS Organizations](../01-Topic-Notes/Domain-4-Data-Security-and-Governance/AWS-Organizations.md), [AWS IAM](../01-Topic-Notes/Domain-4-Data-Security-and-Governance/AWS-IAM.md), [Data Residency and Compliance](../00-Core-Concepts/Data-Residency-and-Compliance.md).
