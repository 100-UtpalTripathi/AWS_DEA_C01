# AWS SAM (Serverless Application Model)

> Part of the serverless toolchain alongside [AWS Lambda](AWS-Lambda.md).

## Overview

- **SAM = Serverless Application Model** - a framework for developing and deploying serverless applications.
- All configuration is written as **YAML**.
- SAM YAML is a shorthand that **generates full CloudFormation** behind the scenes - a few lines of SAM expand into a much larger CloudFormation template.
- Supports everything CloudFormation does: `Outputs`, `Mappings`, `Parameters`, `Resources`, etc. - SAM is a superset, not a replacement.
- Can use **CodeDeploy** to deploy Lambda functions (enabling gradual/canary rollouts).
- Can run **Lambda, API Gateway, and DynamoDB locally** for development/testing, without deploying anything to AWS first.

## The SAM Recipe

1. **Transform header** marks a template as a SAM template:
   ```yaml
   Transform: 'AWS::Serverless-2016-10-31'
   ```
2. **Write resources** using SAM's simplified resource types:
   - `AWS::Serverless::Function`
   - `AWS::Serverless::Api`
   - `AWS::Serverless::SimpleTable`
3. **Package & deploy:**
   ```bash
   sam build
   sam deploy
   ```
4. **Quickly sync local changes** to AWS during development:
   ```bash
   sam sync --watch
   ```

## Deployment Flow

```
SAM Template (YAML)
   |  sam build
   v
Build the application locally
   |  sam deploy
   v
Transform -> CloudFormation Template (YAML) + zip & upload app code to S3
   |
   v
CloudFormation creates/executes a ChangeSet
   |
   v
CloudFormation Stack -> Lambda + API Gateway + DynamoDB (etc.)
```

## SAM Accelerate (`sam sync`)

A set of features specifically aimed at **reducing deployment latency** during active development.

- `sam sync` - synchronizes your SAM-declared project to AWS.
- Can synchronize **code changes without updating infrastructure** - bypasses CloudFormation entirely and calls service APIs directly, so updates land in seconds instead of going through a full stack update.

### `sam sync` Variants

| Command | What it does |
|---|---|
| `sam sync` (no options) | Synchronize **both** code and infrastructure |
| `sam sync --code` | Synchronize **code only**, bypassing CloudFormation - updates in seconds |
| `sam sync --code --resource AWS::Serverless::Function` | Synchronize only Lambda functions and their dependencies |
| `sam sync --code --resource-id HelloWorldLambdaFunction` | Synchronize only one specific resource, by ID |
| `sam sync --watch` | Monitor for file changes and auto-synchronize - uses full `sam sync` if config changed, or the faster `sam sync --code` if only code changed |

> **Exam tip:** "Deploy a serverless app's infrastructure as code, with Lambda/API Gateway/DynamoDB defined together" -> **SAM**. "Iterate quickly on Lambda code during development without waiting on CloudFormation" -> **SAM Accelerate (`sam sync --code` / `--watch`)**.

## SAM vs. Plain CloudFormation

See [AWS CloudFormation - AWS SAM vs. CloudFormation](../../Domain-3-Data-Operations-and-Support/AWS-CloudFormation.md#aws-sam-vs-cloudformation) for the full comparison - in short, SAM is a serverless-focused shorthand that **transforms into** full CloudFormation at deploy time, not a competing IaC tool.

## Related

- [AWS Lambda](AWS-Lambda.md)
- [Amazon API Gateway](Amazon-API-Gateway.md)
- [Amazon DynamoDB](../../Domain-2-Data-Store-Management/Amazon-DynamoDB/Amazon-DynamoDB.md)
- [AWS CloudFormation](../../Domain-3-Data-Operations-and-Support/AWS-CloudFormation.md)
