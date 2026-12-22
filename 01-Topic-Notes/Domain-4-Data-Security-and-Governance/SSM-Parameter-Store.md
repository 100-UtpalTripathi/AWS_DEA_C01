# SSM Parameter Store

> Part of the broader [AWS Systems Manager](../Domain-3-Data-Operations-and-Support/AWS-Systems-Manager.md) toolkit - see that note for Patch Manager, Run Command, Session Manager, State Manager, Automation, and the tradeoffs between them.

## Overview

- **Secure storage for configuration and secrets** - part of AWS Systems Manager.
- **Optional, seamless encryption using KMS** - a parameter can be stored as plaintext or as an encrypted `SecureString`.
- **Serverless, scalable, durable**, with an easy SDK.
- **Version tracking** of configurations/secrets - every update creates a new version, old ones remain retrievable.
- **Security through IAM** - access is controlled the same way as any other AWS resource.
- **Notifications via Amazon EventBridge** (see Parameter Policies, below).
- **Integrates with CloudFormation** - templates can pull values directly from Parameter Store.

```
Application --GetParameter--> SSM Parameter Store --(check IAM permissions)--> Plaintext config
                                                    --(check IAM, then KMS decrypt)--> Encrypted config
```

## Parameter Hierarchy

Parameters are organized in a **path-like hierarchy**, which lets you scope access and retrieve related parameters together:

```
/my-department/
  my-app/
    dev/
      db-url
      db-password
    prod/
      db-url
      db-password
  other-app/
/other-department/
```

- Retrieve a single parameter with **`GetParameter`**, or an entire path at once with **`GetParametersByPath`** - e.g. a Dev Lambda function fetches everything under `/my-department/my-app/dev/`, while a Prod Lambda function fetches the equivalent `prod/` path, using the **same hierarchy** to naturally separate environments.
- AWS also publishes **built-in public parameters**, e.g.:
  - `/aws/reference/secretsmanager/secret_ID_in_Secrets_Manager` - reference a **Secrets Manager** secret **through** Parameter Store's API.
  - `/aws/service/ami-amazon-linux-latest/amzn2-ami-hvm-x86_64-gp2` - always-current **public AMI IDs**, so you never have to hardcode a Region-specific AMI ID again.

> **Exam tip:** "fetch every config value for one environment/app in a single call" -> **`GetParametersByPath`**, leveraging the hierarchical naming scheme - not a loop of individual `GetParameter` calls.

## Standard vs. Advanced Parameter Tiers

| Criteria | Standard | Advanced |
|---|---|---|
| Max parameters (per account, per Region) | **10,000** | **100,000** |
| Max parameter value size | **4 KB** | **8 KB** |
| Parameter Policies available | **No** | **Yes** |
| Cost | **No additional charge** | Charges apply |
| Storage pricing | Free | **$0.05 per advanced parameter, per month** |

> **Exam tip:** hitting the **10,000-parameter** ceiling, needing values **larger than 4 KB**, or needing **Parameter Policies** (TTL/expiration) -> any of these pushes you to the **Advanced** tier. Otherwise, Standard is free and sufficient for most use cases.

## Parameter Policies (Advanced Tier Only)

- Assign a **TTL (expiration)** to a parameter, forcing it to be **updated or deleted** - useful for sensitive values like passwords that shouldn't live forever unchanged.
- **Multiple policies** can be attached to the same parameter at once.

| Policy | Purpose |
|---|---|
| **Expiration** | Deletes the parameter automatically once its TTL is reached |
| **ExpirationNotification** | Sends an **EventBridge** event as expiration approaches |
| **NoChangeNotification** | Sends an **EventBridge** event if the parameter **hasn't been updated** within a specified window - useful for catching a credential that should have rotated but didn't |

> **Exam tip:** "a password/secret must be force-rotated, and we need a warning before it expires, plus an alert if nobody rotated it on schedule" -> **Advanced-tier Parameter Policies**: `Expiration` + `ExpirationNotification` + `NoChangeNotification`, all stackable on one parameter.

## SSM Parameter Store vs. AWS Secrets Manager

Both store configuration/secrets behind an IAM-gated API with optional KMS encryption - a frequently confused pair on the exam.

| Criteria | SSM Parameter Store | AWS Secrets Manager |
|---|---|---|
| Primary purpose | General config **and** secrets storage | **Purpose-built for secrets**, especially database credentials |
| Automatic rotation | **No built-in rotation** - you'd have to build it yourself (e.g. via the `Expiration`/`NoChangeNotification` policies plus your own automation) | **Native rotation**, including **managed rotation** (no Lambda needed) for RDS/Redshift/DocumentDB |
| Native DB integration | None | **Built-in** integration with RDS (MySQL, PostgreSQL, Aurora) |
| Cost | **Free** (Standard tier) | **Always charged** - per secret, per month, plus API calls |
| Max value size | 4 KB (Standard) / 8 KB (Advanced) | Much larger (secret-oriented, not size-constrained the same way) |
| Versioning | Yes | Yes |
| Cross-Region | No native replication | **Native multi-Region secret replication** (read replicas, promotable) |

> **Exam tip:** "need **automatic rotation**, especially for an RDS/Aurora/Redshift credential, with minimal setup" -> **Secrets Manager** (often **managed rotation**, no Lambda). "need **free**, general-purpose config/secrets storage, with a hierarchical namespace, and rotation isn't a requirement" -> **SSM Parameter Store**. A secret that *must* rotate automatically is close to always a Secrets Manager answer, even though Parameter Store *can* technically store it.

See also: [AWS Secrets Manager - Secrets Manager vs. IAM Database Authentication](AWS-Secrets-Manager.md#secrets-manager-vs-iam-database-authentication---two-ways-to-avoid-hardcoded-db-passwords) for the related "how do I avoid a hardcoded DB password" comparison.

## Exam Tips / Gotchas

- Parameter Store's hierarchy (`/dept/app/env/key`) plus `GetParametersByPath` is the standard way to scope dev/prod configuration **without duplicating IAM policies per key** - grant access to a path prefix, not individual parameters.
- **Advanced tier** is the answer whenever a scenario needs more than 10,000 parameters, values over 4 KB, or any Parameter Policy (TTL/expiration-based notifications).
- Don't reach for Parameter Store when a scenario explicitly needs **automatic secret rotation** - that's Secrets Manager's defining strength, and Parameter Store has no native equivalent.
- The built-in `/aws/reference/secretsmanager/...` path is a bridge, not a replacement - it lets Parameter Store-based code read a Secrets Manager secret through one consistent API, without actually duplicating Secrets Manager's rotation features.

## Related

- [AWS Systems Manager](../Domain-3-Data-Operations-and-Support/AWS-Systems-Manager.md)
- [AWS Secrets Manager](AWS-Secrets-Manager.md)
- [AWS KMS](AWS-KMS.md)
- [AWS IAM](AWS-IAM.md)
- [Amazon EventBridge](../Domain-1-Data-Ingestion-and-Transformation/Amazon-EventBridge.md)
- [AWS CloudFormation](../Domain-3-Data-Operations-and-Support/AWS-CloudFormation.md)
- [CloudWatch Logs - Unified Agent](../Domain-3-Data-Operations-and-Support/Amazon-CloudWatch/Amazon-CloudWatch-Logs.md#cloudwatch-logs-agent-vs-unified-agent) - uses Parameter Store for centralized agent configuration
