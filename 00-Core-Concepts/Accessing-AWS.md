# Accessing AWS

## Three Ways to Access AWS

| Method | Protected By | Typical User |
|---|---|---|
| **AWS Management Console** | Password + MFA | Humans, browser-based |
| **AWS CLI** | Access keys | Humans/scripts, command-line |
| **AWS SDK** | Access keys | Code, embedded in an application |

## Access Keys

- Generated through the **AWS Console**.
- **Users manage their own access keys.**
- Access keys are **secret, just like a password** - never share them.
- **Access Key ID** ~= username. **Secret Access Key** ~= password.

```
Access key ID:      AKIASK4E37PV4983d6C
Secret Access Key:  AZPN3zojWozWCndIjhB0Unh8239a1bzbzO5fqqkZq
```

> **Exam tip:** this vault's established best practice applies here too - prefer **IAM Roles** (temporary credentials) over long-lived access keys wherever possible, especially for EC2/Lambda/compute workloads. See [AWS IAM - IAM Roles for Services](../01-Topic-Notes/Domain-4-Data-Security-and-Governance/AWS-IAM.md#iam-roles-for-services).

## AWS CLI

- Interact with AWS services using commands in your **command-line shell**.
- **Direct access to the public APIs** of AWS services.
- Lets you **develop scripts** to manage resources.
- **Open-source**: `github.com/aws/aws-cli`.
- An **alternative** to the AWS Management Console - same underlying APIs, different interface.

## AWS SDK

- **Language-specific APIs** (a set of libraries) that let you access/manage AWS services **programmatically**, embedded directly within your application.
- Supports a wide range of languages: **JavaScript, Python, PHP, .NET, Ruby, Java, Go, Node.js, C++**, plus **Mobile SDKs** (Android, iOS) and **IoT Device SDKs** (Embedded C, Arduino).
- **The AWS CLI itself is built on the AWS SDK for Python** - the CLI isn't a separate implementation, it's a thin wrapper over the same SDK layer.

```
Your Application --embeds--> AWS SDK --calls--> AWS Services
```

> **Exam tip:** "a script/tool run from a terminal" -> **CLI**. "AWS calls embedded inside application code" -> **SDK**. Since the CLI is built on the Python SDK, conceptually they're the same underlying access layer with different interfaces, same as Console vs. CLI/SDK being different interfaces over the same public APIs.

## Exam Tips / Gotchas

- All three access methods (Console, CLI, SDK) ultimately call the **same underlying AWS APIs** - they're different interfaces, not different capabilities.
- **Access keys are long-lived credentials** - the same security tradeoffs that apply to any long-lived secret apply here (rotation, never hardcoding, preferring roles instead where possible).
- The CLI being "built on the SDK for Python" is a specific, testable fact - useful for recognizing that CLI and SDK aren't architecturally separate systems.

## Related

- [AWS IAM](../01-Topic-Notes/Domain-4-Data-Security-and-Governance/AWS-IAM.md)
- [AWS Secrets Manager](../01-Topic-Notes/Domain-4-Data-Security-and-Governance/AWS-Secrets-Manager.md)
- [SSM Parameter Store](../01-Topic-Notes/Domain-4-Data-Security-and-Governance/SSM-Parameter-Store.md)
