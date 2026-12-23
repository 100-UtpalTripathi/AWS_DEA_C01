# Amazon S3 - Security & Encryption

> Part of the [Amazon S3](Amazon-S3.md) notes.

## Security Model

S3 has two families of access control, and both can apply at once.

**User-Based**

- **IAM Policies**
  - Attached to an IAM user/group/role.
  - Defines which S3 API calls that identity is allowed to make.

**Resource-Based**

- **Bucket Policy**
  - Attached to the bucket itself.
  - Bucket-wide JSON rules.
  - The **only** way to grant cross-account or public access.
- **Object ACL**
  - Attached to an individual object.
  - Finer grain than a bucket policy.
  - Legacy mechanism; can be disabled.
- **Bucket ACL**
  - Attached to the bucket.
  - Less common; can be disabled.

### Access Decision Rule

An IAM principal can access an S3 object **if**:

1. The user's IAM permissions **ALLOW** it, **OR** the resource/bucket policy **ALLOWS** it.
2. **AND** there is **no explicit DENY** anywhere (IAM policy, bucket policy, SCP, etc.)

> This is standard AWS policy evaluation logic: an explicit deny always wins; otherwise an allow from *either* side is sufficient.

## S3 Bucket Policies

A JSON-based resource policy made of:

- **Version** - policy language version, always `"2012-10-17"`
- **Statement** - list of individual permission statements
- **Sid** - optional statement identifier
- **Effect** - `Allow` or `Deny`
- **Principal** - who the statement applies to
  - `"*"` = everyone
  - An account ARN
  - A specific user ARN
- **Action** - set of S3 API calls to allow/deny (e.g. `s3:GetObject`)
- **Resource** - which bucket/object ARNs the statement applies to

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicRead",
      "Effect": "Allow",
      "Principal": "*",
      "Action": ["s3:GetObject"],
      "Resource": ["arn:aws:s3:::examplebucket/*"]
    }
  ]
}
```

Typical uses for a bucket policy:

- Grant public read access to a bucket.
- Force objects to be encrypted at upload.
- Grant cross-account access.

## Common Access Scenarios - Which Mechanism to Use

| Scenario | Mechanism | Why |
|---|---|---|
| Anonymous website visitor reads objects | **Bucket Policy** (`Principal: "*"`) | Only a resource-based policy can grant access to non-IAM principals |
| IAM user in the same account | **IAM Policy** on the user/group/role | Standard user-based permission |
| EC2 instance reads/writes a bucket | **IAM Role** on the instance profile | Never hardcode credentials on an instance |
| User/account in a **different** AWS account | **Bucket Policy** granting cross-account access | The resource owner must explicitly allow external accounts via a resource-based policy |

> **Exam tip:** "Cross-account S3 access" -> almost always a **bucket policy**, not an IAM policy alone.

## S3 Object Encryption

- **SSE-S3**
  - Amazon S3-managed keys.
  - **Enabled by default** on every bucket/object.
- **SSE-KMS**
  - AWS KMS-managed keys.
  - Adds an audit trail (CloudTrail) and per-user key access control.
  - Can hit **KMS API throttling** at very high request rates.
- **DSSE-KMS**
  - Dual-Layer Server-Side Encryption with KMS keys.
  - Two independent layers of KMS encryption, for strict compliance needs.
- **SSE-C**
  - Customer-provided keys.
  - AWS never stores your key; you supply it on every GET/PUT over HTTPS.
- **Client-Side Encryption**
  - You encrypt data *before* sending it to S3.
  - S3 never sees unencrypted data at all.

> **Exam tip - know which one for which situation:**
> - Simplest option, AWS manages everything -> **SSE-S3**
> - Need an audit trail / fine-grained key permissions -> **SSE-KMS**
> - Need two independent layers of encryption for strict compliance -> **DSSE-KMS**
> - Must control/rotate your own key material, never let AWS store it -> **SSE-C**
> - Must guarantee data is encrypted before it ever leaves your application/premises -> **Client-Side Encryption**

### Force Encryption in Transit (`aws:SecureTransport`)

A bucket policy can **Deny** any request where `aws:SecureTransport` is `false` - i.e. reject plain HTTP and force HTTPS for every request.

```json
{
  "Effect": "Deny",
  "Principal": "*",
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::my-bucket/*",
  "Condition": { "Bool": { "aws:SecureTransport": "false" } }
}
```

### Default Encryption vs. Bucket Policies

- SSE-S3 default encryption is applied automatically to new objects.
- A bucket policy can also force a specific encryption type (e.g. deny `s3:PutObject` unless `s3:x-amz-server-side-encryption` equals `aws:kms`).

> **Critical fact (common exam trap):** **bucket policies are evaluated BEFORE "Default Encryption."** A Deny in the policy rejects the upload outright - default encryption never gets a chance to "save" it by auto-applying SSE-S3.

## S3 Access Points

- Simplify security management for buckets serving many different user groups/use cases.
- Each Access Point has:
  - Its own **DNS name**.
  - Its own **access point policy** (shaped like a bucket policy).
- Lets you manage fine-grained permissions at scale without one giant, unwieldy bucket policy.

**Example:**

- A `/finance` prefix gets a Finance Access Point (R/W to `/finance/*` only).
- A `/sales` prefix gets a Sales Access Point (R/W to `/sales/*` only).
- An Analytics Access Point gets read-only to the whole bucket.

### Access Points - VPC Origin

- An Access Point can be restricted to be accessible **only from within a specific VPC**.
- Requires a **VPC Endpoint** (Gateway or Interface) to reach the Access Point.
- **All three** policy layers must agree:
  1. The VPC Endpoint Policy
  2. The Access Point Policy
  3. The underlying Bucket Policy

## S3 Object Lambda

- Inserts an **AWS Lambda function between a GET request and the S3 object it returns** - the caller gets a transformed view, while the underlying object in S3 is never modified.
- Built on top of an **S3 Access Point**: you create an **Object Lambda Access Point** that wraps a regular Access Point, attach a Lambda function to it, and point consumers at the Object Lambda Access Point instead of the bucket.
- Lets **different consumers of the same stored object see different transformed results** - no need to maintain multiple derivative copies of the data.

```
Consumer A --> Object Lambda Access Point --> Lambda (redact SSN)      --> S3 object (unchanged)
Consumer B --> Object Lambda Access Point --> Lambda (redact nothing)  --> S3 object (unchanged)
```

- Common use case: **redact or mask PII** on the fly for consumers who shouldn't see it (e.g. invoking **Amazon Comprehend's PII detection** inside the Lambda), while other consumers with proper authorization get the unredacted object.
- Other use cases beyond PII: resizing images, converting file formats, enriching responses with data from another source, A/B-testing content transformations, or augmenting responses with data from a separate store - all without touching the stored original.
- Works with **GET, HEAD, and LIST** requests only.

> **Exam tip:** "the same S3 object needs to look different depending on who's requesting it - e.g. one application needs full records, another needs PII redacted - without storing multiple copies" -> **S3 Object Lambda**. Compare against the other PII tools: [Amazon Macie](../../Domain-4-Data-Security-and-Governance/Amazon-Macie.md) *discovers* PII already resting in S3 (no transformation); [AWS Glue DataBrew](../../Domain-1-Data-Ingestion-and-Transformation/AWS-Glue-DataBrew.md) and [Glue Studio's Detect PII transform](../../Domain-1-Data-Ingestion-and-Transformation/AWS-Glue/AWS-Glue-Studio-and-Data-Quality.md#detect-pii-transform) mask PII as a **batch ETL step**, producing a new static dataset; **S3 Object Lambda** is the one that transforms **per-request, at read time**, so the same object can serve a redacted view to one caller and the full view to another.

## CloudFront Origin Access Control (OAC)

- When S3 sits behind a **CloudFront** distribution, the bucket itself can stay **fully private** (no public access, no public bucket policy) while still being reachable - CloudFront authenticates to S3 on the viewer's behalf via **Origin Access Control (OAC)**, configured through a bucket policy that trusts the `cloudfront.amazonaws.com` service principal scoped to a specific distribution.
- This is a **different mechanism** from everything else on this page (IAM/bucket policy/ACL for direct access) - it specifically secures the **CloudFront-to-S3** hop, not direct client access to the bucket.
- Full detail: [Amazon CloudFront - Securing an S3 Origin](../../Domain-4-Data-Security-and-Governance/Amazon-CloudFront.md#securing-an-s3-origin-origin-access-control-oac).

> **Exam tip:** "S3 bucket must stay private, but still be served through a CDN" -> **CloudFront + OAC**, not a public bucket policy.

## Exam Tips / Gotchas

- Cross-account access -> bucket policy, not an IAM policy alone.
- EC2 needs S3 access -> IAM Role (instance profile), never embedded credentials.
- Simplest encryption, no setup -> SSE-S3 (already the default). Need audit/control over the key -> SSE-KMS. Must supply/own the raw key yourself -> SSE-C.
- Bucket policy is evaluated **before** default encryption.
- Many teams/use cases need different scoped permissions on one bucket -> S3 Access Points, not one giant bucket policy.
- A bucket served through CloudFront should stay **private**, secured via **OAC** - not made public just to let the CDN reach it.
