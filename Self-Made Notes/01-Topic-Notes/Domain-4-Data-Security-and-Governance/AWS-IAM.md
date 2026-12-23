# AWS IAM

## Overview

- **IAM = Identity and Access Management**, a **global** service (not scoped to a Region).
- The **root account** is created by default and **shouldn't be used or shared** for everyday work - reserve it for account-level tasks that genuinely require it.
- **Users** are people within your organization; they can be grouped.
- **Groups** contain only **users**, never other groups - no nested groups in IAM.
- A user **doesn't have to belong to a group**, and a user **can belong to multiple groups**.

```
Group: Developers  -- Alice, Bob
Group: Operations  -- Charles, David
Group: Audit Team  -- Edward
Fred (no group)
```

## Principle of Least Privilege

- Grant only the permissions **required to perform a task** - nothing more.
- Practical workflow: start with **broad permissions while developing**, then **lock it down** once you know the exact services/operations a workload actually needs.
- **IAM Access Analyzer** can generate a **least-privilege policy** automatically, based on observed access activity - a concrete tool for turning "we think we need X" into "we actually use X."

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowListBucket",
            "Effect": "Allow",
            "Action": "s3:ListBucket",
            "Resource": "arn:aws:s3:::my-specific-bucket",
            "Condition": {
                "StringLike": { "s3:prefix": "data/reports/*" }
            }
        },
        {
            "Sid": "AllowReadCSVFiles",
            "Effect": "Allow",
            "Action": ["s3:GetObject", "s3:GetObjectVersion"],
            "Resource": "arn:aws:s3:::my-specific-bucket/data/reports/*.csv"
        }
    ]
}
```

> **Exam tip:** least privilege doesn't mean "guess the minimal policy up front" - it means **iteratively narrowing** permissions as the real access pattern becomes clear, ideally with **IAM Access Analyzer** doing the narrowing for you based on actual usage.

## IAM Policies

- Users or Groups are assigned **JSON documents called policies**, which define what they're allowed (or denied) to do.

### Policy Structure

| Field | Purpose |
|---|---|
| **Version** | Policy language version - always `"2012-10-17"` |
| **Id** | Identifier for the policy (optional) |
| **Statement** | One or more individual statements (required) |

Each **Statement** consists of:

| Field | Purpose |
|---|---|
| **Sid** | Identifier for the statement (optional) |
| **Effect** | `Allow` or `Deny` |
| **Principal** | The account/user/role the policy applies to |
| **Action** | List of actions the policy allows or denies |
| **Resource** | List of resources the actions apply to |
| **Condition** | Conditions for when the statement is in effect (optional) |

### Policy Inheritance

- A policy attached **directly to a group** applies to every user in that group.
- A policy attached **inline to a user** applies only to that user, on top of whatever their group(s) grant.
- A user's **effective permissions** are the union of their own inline policies plus every group they belong to.

## IAM Password Policy

Configurable account-wide rules for IAM user passwords:

- **Minimum password length.**
- Required character types: **uppercase**, **lowercase**, **numbers**, **non-alphanumeric characters**.
- Allow IAM users to **change their own password**.
- **Password expiration** - require a change after N days.
- **Prevent password re-use.**

## Multi-Factor Authentication (MFA)

- **MFA = password you know + security device you own.**
- Protects **both** the root account and individual IAM users - a stolen/guessed password alone is no longer enough to log in.
- Main benefit: **if a password is compromised, the account still isn't** - the attacker is missing the second factor.

### MFA Device Options

| Type | Examples |
|---|---|
| **Virtual MFA device** (TOTP app) | Google Authenticator, Authy (phone-based) |
| **FIDO security key / passkey** (U2F) | YubiKey (3rd party); a single key can support multiple root/IAM users |
| **Hardware key fob (TOTP)** | Gemalto (3rd party); a GovCloud (US)-specific fob from SurePassID |

> **Correction / newer than the slides:** AWS now recommends **passkeys or FIDO2 security keys over TOTP-based options** (virtual apps or hardware key fobs) specifically for their **phishing resistance** - TOTP codes can still be phished in real time, a passkey/security key cannot. You can register **up to 8 MFA devices** (any combination of supported types) per root or IAM user - not mentioned in the source slides, and useful for avoiding lockout if one device is lost.

## IAM Roles for Services

- Some AWS services need to **perform actions on your behalf** - instead of embedding long-lived credentials, you assign an **IAM Role**.
- Common roles: **EC2 Instance Roles**, **Lambda Function Roles**, roles for **CloudFormation**.
- A role is assumed temporarily - the service gets short-lived credentials scoped to exactly what the role's policy allows, rather than a permanent access key.

```
EC2 Instance --(assumes)--> IAM Role --(grants)--> Access to AWS services
```

> **Exam tip:** "an EC2 instance/Lambda function needs to call other AWS APIs" -> attach an **IAM Role**, never hardcode long-lived access keys into the instance/function.

## IAM Policy Types

Four distinct policy mechanisms, each answering a different question about access - knowing which one a scenario is actually describing is the fastest way to the right answer.

| Type | Attached to | Question it answers | Can it grant access by itself? |
|---|---|---|---|
| **Identity-based policy** | User, group, or role | "What can this identity do?" | Yes |
| **Resource-based policy** | A resource itself (S3 bucket policy, KMS key policy, Kinesis stream resource policy, Lambda resource policy, ...) | "Who can access this specific resource?" | Yes - no role assumption needed, the external principal can act "as itself" |
| **Permissions boundary** | A user or role, as a second policy alongside its identity-based policies | "What's the *maximum* this identity could ever be granted?" | **No** - it only caps; an action must be allowed by *both* the identity-based policy and the permissions boundary |
| **Service Control Policy (SCP)** | An OU or account, via AWS Organizations | "What's the maximum any identity in this account/OU could ever be granted?" | **No** - same ceiling-only behavior as a permissions boundary, just at the org level. Full detail in [AWS Organizations](AWS-Organizations.md) |

> **Exam tip:** permissions boundaries and SCPs are both **ceilings, never grants** - an Allow inside either one does nothing on its own; it only clears the way for a separate identity-based (or resource-based) Allow to actually take effect. If a question describes an admin who *can't* loosen some restriction no matter what IAM policy they attach, that's the signature of a permissions boundary (account-level: one user/role) or an SCP (org-level: every account in scope).

### Trust Policy vs. Permissions Policy

A recurring two-piece pattern anywhere a role gets assumed - EKS pods via IRSA, Redshift Spectrum cross-account role chaining, API Gateway calling another AWS service directly, a cross-account producer writing to someone else's Kinesis stream (worked examples for each live in their own service notes, cross-linked below):

- **Trust policy** (lives on the role being assumed) -> defines **who is allowed to assume this role**. By itself it grants zero access to any resource.
- **Permissions policy** (also attached to the role) -> defines **what the role can actually do** once assumed.

> **Exam tip:** a trust policy alone never grants access to anything - it only controls who can *become* that identity. Don't mistake "Account B has a trust policy allowing Account A to assume this role" for "Account A can already call the API" - the permissions policy still has to allow the specific action.

## Exam Tips / Gotchas

- Groups can **only** contain users - there's no such thing as a group of groups in IAM.
- A policy's effective permissions = everything granted by the user's own policies **plus** every group they're in - there's no way to "exclude" a user from a group-wide Allow except with an explicit Deny.
- **Least privilege** is iterative, not a one-shot guess - and **IAM Access Analyzer** can generate the narrowed policy from real activity.
- MFA protects against **compromised passwords specifically** - it does nothing if the attacker has already obtained a valid session/temporary credential through some other means.
- **Roles, not long-lived access keys**, is the answer whenever a question describes a service (EC2, Lambda, CloudFormation) needing to call other AWS APIs.

## Related

- [AWS KMS](AWS-KMS.md)
- [AWS Organizations](AWS-Organizations.md) - Service Control Policies, the org-wide complement to account-level IAM
- [AWS Secrets Manager](AWS-Secrets-Manager.md)
- [AWS Lake Formation (Security & Governance)](AWS-Lake-Formation-Security.md)
- [Amazon S3 Access Control](Amazon-S3-Access-Control.md)
- [Data Residency and Compliance](../../00-Core-Concepts/Data-Residency-and-Compliance.md)
