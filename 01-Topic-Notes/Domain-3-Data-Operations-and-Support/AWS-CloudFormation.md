# AWS CloudFormation

## Overview

- A **declarative** way to outline your AWS infrastructure, for almost any resource type.
- In a CloudFormation **template**, you describe *what you want* - "I want a Security Group," "I want two EC2 instances using this Security Group," "I want an S3 bucket," "I want a Load Balancer in front of these machines" - and CloudFormation creates it all, **in the right order**, with the **exact configuration specified**.
- You never figure out dependency ordering yourself - CloudFormation resolves it from the template.

## Benefits

### Infrastructure as Code

- **No resources are created manually** - excellent for control and consistency.
- **Changes to infrastructure are reviewed through code** (e.g. a pull request), not made ad hoc in the console.

### Cost

- Every resource in a stack is **tagged with an identifier**, so you can see exactly how much a given stack costs.
- You can **estimate costs** directly from a CloudFormation template, before deploying.
- **Savings strategy**: in a Dev environment, automate **deleting a stack at 5 PM and recreating it at 8 AM** - safe, repeatable, and avoids paying for idle Dev infrastructure overnight.

### Productivity

- **Destroy and recreate** infrastructure on the cloud on the fly - a whole environment is reproducible from its template.
- **Automated diagram generation** for a template's resources and their relationships (see Infrastructure Composer, below).
- **Declarative programming** - no need to work out ordering/orchestration yourself; CloudFormation does it.
- **Don't reinvent the wheel**: leverage existing templates published on the web, and the service's own documentation.
- Supports **almost all AWS resources** natively; for anything not yet supported, use **custom resources** (backed by a Lambda function) to fill the gap.

## Controlling Resource Ordering: `DependsOn`

- CloudFormation **automatically infers most dependencies** from the template itself - if Resource B references Resource A via `Ref` or `Fn::GetAtt`, CloudFormation already knows A must be created first.
- The **`DependsOn`** attribute is for the remaining case: two resources have **no direct reference** between them in the template, but one still **must** be fully created (or updated) before the other - e.g. an application tier that needs a database to be genuinely ready, even though nothing in the app resource's own properties references the database by `Ref`/`GetAtt`.
- Without an implicit reference or an explicit `DependsOn`, CloudFormation may attempt to create/update resources **in parallel**, which can fail (or silently race) if one actually needs the other to exist first.

```yaml
Resources:
  MyDatabase:
    Type: AWS::RDS::DBInstance
    Properties: ...
  MyApplication:
    Type: AWS::EC2::Instance
    DependsOn: MyDatabase   # explicit ordering - no Ref/GetAtt ties these together otherwise
    Properties: ...
```

> **Exam tip:** "resources in a data pipeline must be created/updated in a specific order, based on their dependencies, but the template has no natural `Ref`/`GetAtt` link forcing that order" -> **`DependsOn`**. This is specifically for ordering **within a single stack/template** - it has nothing to do with multi-account or multi-Region deployment (that's StackSets, below), and it's not the tool for supporting resource types CloudFormation doesn't natively understand (that's custom resources, above).

## CloudFormation StackSets

- Deploys and manages the **same CloudFormation template across multiple AWS accounts and/or Regions**, from a single **administrator** account/template.
- Solves a **completely different problem** than `DependsOn`: StackSets is about **reach** (the same infrastructure, replicated everywhere it's needed), not about **ordering** resources within one deployment.
- Useful for rolling out a standard resource (e.g. a security baseline, a logging configuration, a data pipeline template) consistently across an entire AWS Organization.

> **Exam tip:** don't confuse **"deploy this pipeline's resources in the right order"** (a single-stack ordering problem -> **`DependsOn`**) with **"deploy this same pipeline everywhere across our accounts/Regions"** (a multi-target reach problem -> **StackSets**). A scenario explicitly about dependency/creation order within one pipeline is never a StackSets answer, even though StackSets is a real and powerful CloudFormation capability for a different kind of problem.

## CloudFormation + Infrastructure Composer

- A **visual tool** paired with CloudFormation templates - e.g. point it at a WordPress CloudFormation stack and see:
  - **Every resource** in the stack.
  - The **relationships** between components.
- Useful for understanding (or building) a complex template visually, instead of reading raw YAML/JSON top to bottom.

## AWS SAM vs. CloudFormation

**AWS SAM** (Serverless Application Model) is a **shorthand layer on top of CloudFormation**, specifically for serverless applications.

| Criteria | CloudFormation | AWS SAM |
|---|---|---|
| Scope | **Any** AWS resource | Serverless-focused: Lambda, API Gateway, DynamoDB |
| Syntax | Full, verbose resource definitions | Simplified shorthand (`AWS::Serverless::Function`, etc.) - **transforms into** full CloudFormation at deploy time |
| Local dev | No native local run/test | **`sam local`**: run Lambda, API Gateway, DynamoDB locally before deploying |
| Fast iteration | Standard stack update cycle | **SAM Accelerate** (`sam sync --code`) bypasses CloudFormation for code-only changes, deploying in seconds |

> **Exam tip:** "define arbitrary AWS infrastructure as code" -> **CloudFormation**. "specifically a serverless app (Lambda/API Gateway/DynamoDB), want shorthand syntax and fast local iteration" -> **SAM**, which still generates and deploys through CloudFormation underneath. See [AWS SAM](../Domain-1-Data-Ingestion-and-Transformation/Compute/AWS-SAM.md) for the full SAM-specific detail.

## Exam Tips / Gotchas

- CloudFormation is **declarative** - you describe the end state, not the steps to get there; ordering/dependency resolution is automatic.
- **Custom resources** (Lambda-backed) are the escape hatch for anything CloudFormation doesn't natively support - don't assume a gap means "CloudFormation can't do this," it usually means "needs a custom resource." They solve **missing resource types**, not **ordering** - don't reach for them when the actual ask is sequencing (that's `DependsOn`).
- **Splitting a pipeline into separate stacks with manually-coordinated deployment order** is an anti-pattern that throws away CloudFormation's core value proposition - automatic dependency resolution within (and via nested/cross-stack references, across) stacks exists specifically so nobody has to manually sequence deployments.
- **`DependsOn`** = explicit ordering within one template, for resources with no implicit reference. **StackSets** = the same template, replicated across many accounts/Regions. These solve different axes of the problem (ordering vs. reach) and are not interchangeable answers.
- The **Dev stack teardown/recreate** cost-savings pattern (destroy nightly, recreate each morning) is a recurring exam scenario for "how do we cut Dev environment costs."
- **SAM is not a CloudFormation alternative** - it's a thin, serverless-focused shorthand that compiles down to CloudFormation; don't treat the two as competing IaC tools.

## Related

- [AWS SAM](../Domain-1-Data-Ingestion-and-Transformation/Compute/AWS-SAM.md)
- [AWS Config](AWS-Config.md)
- [AWS Lambda](../Domain-1-Data-Ingestion-and-Transformation/Compute/AWS-Lambda.md)
- [SSM Parameter Store](../Domain-4-Data-Security-and-Governance/SSM-Parameter-Store.md)
