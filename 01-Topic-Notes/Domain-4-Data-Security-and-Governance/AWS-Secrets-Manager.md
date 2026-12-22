# AWS Secrets Manager

## Overview

- A newer service **purpose-built for storing secrets** (database credentials, API keys, tokens) - distinct from SSM Parameter Store's more general-purpose configuration storage.
- Can **force rotation of secrets every X days**.
- **Secrets are encrypted using KMS.**
- **Mostly meant for RDS integration**, with native support for MySQL, PostgreSQL, and Aurora.

## Secret Rotation

- Rotation updates the credentials in **both** the secret and the underlying database/service, so the old credential stops working the moment the new one is live.

> **Correction / newer than the slides:** the slides describe rotation as always using a **Lambda function you provide**. That's still true for custom/unsupported secret types, but AWS has since added **managed rotation**: for most common managed secrets (RDS, Redshift, DocumentDB, and Secrets Manager partner integrations), **Secrets Manager configures and runs rotation for you, with no Lambda function required**. Hand-written Lambda rotation functions remain available (and necessary) for secret types outside the managed-rotation list.

| Rotation Type | Who Writes the Rotation Logic | Typical Targets |
|---|---|---|
| **Managed rotation** | Secrets Manager itself | RDS, Redshift, DocumentDB, supported partner secrets |
| **Lambda-based rotation** | You, via a custom Lambda function | Anything not covered by managed rotation |

> **Exam tip:** "rotate an RDS database credential automatically, with minimal setup" -> **managed rotation**, no Lambda required. "rotate a credential for a custom/third-party system Secrets Manager doesn't natively understand" -> you still write the **rotation Lambda** yourself.

## Multi-Region Secrets

- **Replicate secrets across multiple AWS Regions.**
- Secrets Manager keeps **read replicas in sync** with the primary secret.
- A **read replica can be promoted** to a standalone, independent secret if needed (e.g. during a regional failover where the replica Region must operate independently).
- Use cases: **multi-region applications**, **disaster recovery strategies**, multi-region database deployments.

```
us-east-1 (Primary)   Secrets Manager: MySecret-A (primary)
        |
     replicate
        v
us-west-2 (Secondary) Secrets Manager: MySecret-A (replica)
```

## Secrets Manager vs. IAM Database Authentication - Two Ways to Avoid Hardcoded DB Passwords

A cross-family overlap worth knowing: both solve "how do I let an application authenticate to a database without a hardcoded password," but through very different mechanisms.

| Criteria | Secrets Manager | IAM Database Authentication |
|---|---|---|
| What the app uses | A real, rotatable database **password**, fetched at runtime via the Secrets Manager API | A short-lived **auth token** generated via IAM (`GenerateDBAuthToken`), no password at all |
| Credential lifetime | Lives until the next rotation (hours to days, configurable) | Token valid for **15 minutes** |
| Engine support | Any engine you can reach from a rotation Lambda (or managed rotation for RDS/Redshift/DocumentDB) | **PostgreSQL, MySQL, MariaDB on RDS**; PostgreSQL and MySQL on **Aurora** (no MariaDB on Aurora) |
| Permission model | Caller needs `secretsmanager:GetSecretValue` on the secret | Caller needs an IAM policy allowing `rds-db:connect`, **plus** the DB user must be mapped to that IAM identity inside the database |
| Best for | Any credential (not just DB passwords) that needs centralized storage, auditing, and rotation | AWS-native apps (EC2, Lambda, ECS with an IAM role) connecting to RDS/Aurora with no credential storage at all |

> **Exam tip:** "eliminate hardcoded DB passwords, works for RDS/Aurora, app already has an IAM role" -> **IAM Database Authentication** avoids storing a credential entirely. "need to store/rotate credentials for a database engine IAM auth doesn't support (Oracle, SQL Server), or non-database secrets like API keys" -> **Secrets Manager**. The two aren't mutually exclusive - a scenario might use IAM auth for app-to-DB connections while using Secrets Manager for everything else (API keys, third-party credentials).

## Exam Tips / Gotchas

- Secrets Manager is the **paid**, **rotation-capable**, secrets-specific service; [SSM Parameter Store](SSM-Parameter-Store.md) is the **free/cheap**, general-purpose configuration store with optional (more limited) secret handling - full comparison in [SSM Parameter Store vs. AWS Secrets Manager](SSM-Parameter-Store.md#ssm-parameter-store-vs-aws-secrets-manager).
- Managed rotation removes the Lambda requirement for the most common targets (RDS, Redshift, DocumentDB) - don't assume every rotation scenario on the exam needs a hand-written function.
- Multi-Region secrets use **read replicas**, same mental model as a read-replica database - synced automatically, promotable to standalone when needed.

## Related

- [AWS KMS](AWS-KMS.md)
- [AWS IAM](AWS-IAM.md)
- [SSM Parameter Store](SSM-Parameter-Store.md)
- [Amazon RDS](../Domain-2-Data-Store-Management/Amazon-RDS.md)
- [Amazon Aurora](../Domain-2-Data-Store-Management/Amazon-Aurora.md)
- [Amazon Redshift](../Domain-2-Data-Store-Management/Amazon-Redshift/Amazon-Redshift.md)
- [AWS Lambda](../Domain-1-Data-Ingestion-and-Transformation/Compute/AWS-Lambda.md)
