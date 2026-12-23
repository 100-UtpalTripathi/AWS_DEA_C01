# Amazon S3 Access Control

> The full depth of S3's permission model (IAM vs. bucket policy vs. ACL, the access decision rule, SSE-S3/SSE-KMS/DSSE-KMS/SSE-C, Access Points) already lives in [Amazon S3 - Security & Encryption](../Domain-2-Data-Store-Management/Amazon-S3/Amazon-S3-Security-and-Encryption.md) - this note covers the **governance-adjacent** pieces that weren't already captured there: CORS, Versioning + MFA Delete, VPC Gateway Endpoints, and Glacier Vault Lock.

## Access Control - Quick Summary

- **IAM policies** (user-based) and **S3 bucket policies / ACLs** (resource-based) can both grant access, and an explicit **Deny anywhere wins** - see the full decision rule and policy examples in [Amazon S3 - Security & Encryption](../Domain-2-Data-Store-Management/Amazon-S3/Amazon-S3-Security-and-Encryption.md#security-model).
- **Encryption in flight**: HTTPS.
- **Encryption at rest**: SSE-S3, SSE-KMS, SSE-C, or client-side - full comparison and "which one for which situation" table in the same Domain 2 note.

## CORS (Cross-Origin Resource Sharing)

- Protects **web applications** hosted in one origin (domain) from being blocked when their browser-side JavaScript needs to call an S3 bucket in a different origin.
- Without a CORS configuration on the bucket, a browser will **block** the cross-origin request by default (standard browser security behavior), even if the IAM/bucket policy would otherwise allow it.
- Configured via a **CORS rule** on the bucket specifying allowed origins, methods (GET/PUT/etc.), and headers.

> **Exam tip:** "a website's JavaScript calling S3 directly from the browser is getting blocked, even though the bucket policy allows the request" -> missing **CORS configuration**, not a permissions problem.

## Versioning + MFA Delete

- **MFA Delete** requires a second authentication factor (beyond normal credentials) to:
  - **Permanently delete** an object version, or
  - **Suspend versioning** on a bucket.
- Exists specifically to prevent an accidental or malicious permanent deletion by someone who merely has valid API credentials.
- Requires **versioning to already be enabled** - see [Amazon S3 - Versioning & Replication](../Domain-2-Data-Store-Management/Amazon-S3/Amazon-S3-Versioning-and-Replication.md) for the full versioning/replication mechanics.

> **Exam tip:** "prevent even an authenticated user from permanently deleting objects or turning off versioning without a second factor" -> **MFA Delete**.

## VPC Endpoint - Gateway Type

- S3 (and DynamoDB) use a **Gateway VPC Endpoint** - added as a route in the VPC route table, no ENI, no additional hourly charge.
- Lets EC2 instances in a private subnet reach S3 **without traversing the public internet** and without a NAT Gateway.
- Contrast with most other services (Kinesis, SQS, etc.), which use the **Interface** endpoint type instead - see [Amazon VPC - Connectivity and Endpoints](Amazon-VPC-Networking/Amazon-VPC-Connectivity-and-Endpoints.md#vpc-endpoints-gateway-vs-interface) for the full Gateway vs. Interface comparison.
- When an **S3 Access Point** sits in front of the bucket, routing through a VPC **Interface** endpoint instead (PrivateLink, for a VPC-origin access point) introduces an extra policy layer that must separately permit the access point's own resources, not just the bucket - see [Amazon VPC - Connectivity and Endpoints](Amazon-VPC-Networking/Amazon-VPC-Connectivity-and-Endpoints.md#s3-access-points--vpc-endpoint-policies-every-layer-must-independently-allow) for the full four-gate breakdown.

## Glacier Vault Lock

- A **vault lock policy** on an S3 Glacier vault enforces compliance controls that **even the account root user cannot override** once locked.
- Enables **WORM (Write Once, Read Many)** storage - data can be written once and never modified or deleted before a retention period expires.
- Typical use: regulatory/compliance retention requirements (financial records, legal holds) where the policy itself must be provably immutable.

> **Exam tip:** "data must be provably immutable/un-deletable for a compliance retention period, even against our own admins" -> **Glacier Vault Lock (WORM)**, not just a Lifecycle rule or a regular bucket policy (both of which a sufficiently privileged admin could still change).

## Exam Tips / Gotchas

- A browser-side cross-origin failure against S3 is a **CORS** problem, not an IAM/bucket-policy problem - check CORS first if the policy already looks correct.
- **MFA Delete** guards the two most destructive version-related actions specifically: permanent version deletion and versioning suspension.
- S3 (like DynamoDB) uses a **Gateway** endpoint - most other AWS services use an **Interface** endpoint instead.
- **Vault Lock** is the only mechanism in this cluster that's immutable **even to the root user** once applied - the strongest compliance guarantee available here.

## Related

- [Amazon S3](../Domain-2-Data-Store-Management/Amazon-S3/Amazon-S3.md)
- [Amazon S3 - Security & Encryption](../Domain-2-Data-Store-Management/Amazon-S3/Amazon-S3-Security-and-Encryption.md)
- [Amazon S3 - Versioning & Replication](../Domain-2-Data-Store-Management/Amazon-S3/Amazon-S3-Versioning-and-Replication.md)
- [Amazon S3 - Storage Classes & Lifecycle](../Domain-2-Data-Store-Management/Amazon-S3/Amazon-S3-Storage-Classes-and-Lifecycle.md)
- [Amazon VPC Networking](Amazon-VPC-Networking/Amazon-VPC-Networking.md)
- [AWS KMS](AWS-KMS.md)
