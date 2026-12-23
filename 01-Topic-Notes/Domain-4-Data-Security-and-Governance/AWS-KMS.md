# AWS KMS (Key Management Service)

## Why Encryption?

Three distinct places encryption can happen in a data pipeline - knowing which one a scenario describes is the fastest way to pick the right answer.

### Encryption In Flight (TLS/SSL)

- Data is **encrypted before sending**, **decrypted after receiving**.
- TLS certificates enable this (HTTPS).
- Prevents a **man-in-the-middle (MITM)** attack from reading data as it crosses the network.

### Server-Side Encryption at Rest

- Data arrives at the server **in plaintext**, then is **encrypted after being received**, using a key (usually a **data key**).
- Decrypted again before being sent back out.
- The encryption/decryption **key must be managed somewhere**, and the server needs access to it - this is exactly the job **KMS** does.

### Client-Side Encryption

- The **client** encrypts the data before it ever leaves, and the **server never sees it decrypted**.
- Only a **receiving client** can decrypt it.
- Can leverage **envelope encryption** (a data key encrypts the payload; a KMS key encrypts the data key).

> **Exam tip:** "the server/AWS should never be able to see my plaintext data" -> **client-side encryption**, not server-side (SSE) - this is the single distinguishing exam phrase between the two.

## Overview

- Anytime an AWS service mentions "encryption," it's **most likely KMS** underneath.
- AWS manages the encryption keys for you, **fully integrated with IAM** for authorization.
- Audit **KMS key usage via CloudTrail**.
- Seamlessly integrated into most AWS services: **EBS, S3, RDS, SSM**, and many more.
- **Never store secrets in plaintext**, especially in code - encrypt via the KMS API (SDK/CLI) and store the **encrypted** secret in code/environment variables.

## KMS Key Types

- "KMS Keys" is the current name for what used to be called "Customer Master Keys" (CMKs) - the exam may still use either term.

| Type | Behavior |
|---|---|
| **Symmetric** (AES-256) | A **single key** used to both encrypt and decrypt. AWS services integrated with KMS use symmetric keys. You **never get the raw key material** - every use goes through a KMS API call. |
| **Asymmetric** (RSA & ECC key pairs) | A **public** key (encrypt) and **private** key (decrypt), or used for sign/verify. The **public key is downloadable**; the private key is never exposed unencrypted. Use case: **encryption outside of AWS**, by users who can't call the KMS API directly. |

## Types of KMS Keys (Ownership Tiers)

| Tier | Cost | Example |
|---|---|---|
| **AWS owned keys** | Free | SSE-S3, SSE-SQS, SSE-DDB default key |
| **AWS managed key** | Free | `aws/service-name`, e.g. `aws/rds`, `aws/ebs` |
| **Customer managed key** (created in KMS) | $1/month | Your own key, full control over policy/rotation |
| **Customer managed key** (imported) | $1/month | Bring your own key material into KMS |

- Plus: **$0.03 per 10,000 API calls** to KMS, on top of the monthly key fee.

### Key Rotation

| Key Type | Rotation |
|---|---|
| **AWS managed KMS key** | Automatic, **every 1 year** |
| **Customer managed KMS key** | Must be **enabled**; supports both automatic and on-demand rotation |
| **Imported KMS key** | **Manual rotation only**, via alias reassignment |

> **Exam tip:** "which key type rotates automatically with zero setup?" -> **AWS managed keys**, every year. "I imported my own key material and need rotation" -> you're on your own, manual rotation via alias only.

## KMS Key Policies

- Control access to a KMS key, **similar to S3 bucket policies** - but with a key difference: **you cannot control access to a KMS key without a key policy**, unlike IAM policies which can stand alone for most other resources.
- **Default key policy**: created automatically if you don't supply one - grants **complete access to the root user** (the entire AWS account).
- **Custom key policy**: define exactly which users/roles can **use** the key, and who can **administer** it.
- Essential for **cross-account access** to your KMS key.

### The Key Policy Is an Independent Gate

- A KMS key policy isn't just "one more place to grant access" - it's a **second, independent check** that sits alongside IAM. An identity needs **both**: an IAM identity-based policy allowing `kms:Decrypt`/`kms:Encrypt`/etc., **and** the key's own key policy allowing that identity to use it. Either one missing blocks the call, even if the other looks fully permissive.
- This is the same "every layer must independently allow the request" shape as an S3 Access Point sitting behind a VPC interface endpoint (see [Amazon VPC - Connectivity and Endpoints](Amazon-VPC-Networking/Amazon-VPC-Connectivity-and-Endpoints.md#s3-access-points--vpc-endpoint-policies-every-layer-must-independently-allow)) - a resource with its own policy layer doesn't let a correct IAM policy substitute for it, or vice versa.

## Copying Encrypted Resources Across Regions and Accounts

### Across Regions (e.g. EBS Snapshots)

- KMS keys are **Region-scoped** - a key in `eu-west-2` can't directly encrypt something in `ap-southeast-2`.
- Copying an encrypted EBS snapshot to another Region requires a **`ReEncrypt`** operation using a **KMS key that exists in the destination Region**.

```
eu-west-2: EBS Volume (KMS Key A) -> Snapshot (KMS Key A)
      --KMS ReEncrypt with Key B-->
ap-southeast-2: Snapshot (KMS Key B) -> EBS Volume (KMS Key B)
```

### Across Accounts

1. Create a snapshot, encrypted with your own **customer managed key**.
2. Attach a **KMS key policy** authorizing cross-account access.
3. **Share** the encrypted snapshot with the target account.
4. In the target account, **create a copy** of the snapshot, re-encrypted with a **CMK in that account**.
5. Create a volume from the copied snapshot.

> **Exam tip:** cross-account sharing of KMS-encrypted resources is a **two-part** problem - the resource must be shared (e.g. snapshot permissions), **and** the KMS key policy must separately authorize the target account/principal. Sharing the resource alone isn't enough if the recipient can't also use the key.

## Exam Tips / Gotchas

- **Symmetric** keys never leave KMS unencrypted and are what nearly every AWS-service integration uses. **Asymmetric** keys exist specifically for outside-of-AWS use cases, or sign/verify workflows.
- **AWS owned** keys are invisible to you (no key management, no cost); **AWS managed** keys show up in your account as `aws/service` (free, auto-rotate yearly); **customer managed** keys cost $1/month and give you full policy/rotation control.
- A KMS key is **unusable across accounts or Regions** without explicit action - cross-Region needs `ReEncrypt`, cross-account needs an explicit key policy grant.
- The key policy is **not optional background plumbing** - it's a second, independently-enforced gate. An IAM policy granting `kms:Decrypt` with no matching key-policy grant still fails, and a permissive key policy with no IAM grant still fails.
- **In-flight** (TLS), **at-rest server-side** (SSE, via KMS), and **client-side** encryption are three different problems - a scenario naming "MITM" points to in-flight; "AWS shouldn't see my plaintext" points to client-side.

## Related

- [AWS IAM](AWS-IAM.md)
- [AWS Secrets Manager](AWS-Secrets-Manager.md)
- [Amazon S3 Access Control](Amazon-S3-Access-Control.md)
- [Data Masking and Anonymization](../../00-Core-Concepts/Data-Masking-and-Anonymization.md)
- [Amazon EBS](../Domain-2-Data-Store-Management/Amazon-EBS.md)
