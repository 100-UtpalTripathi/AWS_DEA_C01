# AWS Cloud Development Kit (CDK)

## Overview

- Define your cloud infrastructure using a **familiar programming language**: **JavaScript/TypeScript, Python, Java, or .NET**.
- Contains **high-level components called constructs** - reusable, opinionated building blocks (e.g. "a Lambda function with sensible defaults") instead of hand-writing every low-level resource property.
- Your code is **"compiled"** (`cdk synth`) into a **CloudFormation template** (JSON/YAML) - CDK is a layer **on top of** CloudFormation, not a replacement for it.
- Lets you deploy **infrastructure and application runtime code together**, in one unit.
- Particularly well-suited to **Lambda functions** and **Docker containers in ECS/EKS**, where infrastructure and code naturally belong together.

```
CDK Application (Constructs, written in a programming language)
         |  cdk synth
         v
CDK CLI --> CloudFormation Template (JSON/YAML)
         |
         v
   CloudFormation (actually provisions the resources)
```

## AWS CDK vs. AWS SAM

Both are serverless-friendly IaC tools built on CloudFormation, but target different scopes.

| Criteria | AWS SAM | AWS CDK |
|---|---|---|
| Scope | **Serverless-focused** | **All AWS services** |
| Syntax | Declarative - JSON or YAML template | A real **programming language** (JS/TS, Python, Java, .NET) |
| Best for | Quickly getting started with Lambda | Expressing **complex infrastructure logic** (loops, conditionals, reusable abstractions) that a declarative template can't express cleanly |
| Underlying engine | **Leverages CloudFormation** | **Leverages CloudFormation** |

> **Exam tip:** both ultimately produce and deploy a CloudFormation template - the real choice is **declarative YAML/JSON for a serverless-scoped app** (SAM) vs. **a general-purpose programming language for infrastructure spanning any AWS service** (CDK). See [AWS SAM](../Domain-1-Data-Ingestion-and-Transformation/Compute/AWS-SAM.md) for SAM's own deep dive.

## CDK + SAM: Local Testing

- You can use the **SAM CLI** to **locally test your CDK apps** - this is the practical reason the two tools show up together, rather than as pure alternatives.
- You must **first run `cdk synth`** to produce the CloudFormation template, then point SAM's local invoker at it:

```
CDK Application (MyCDKApp, contains a Lambda function myFunction)
         |  cdk synth
         v
CloudFormation Template (MyCDKStack.template.json)
         |
         v
SAM CLI: sam local invoke -t MyCDKStack.template.json myFunction
```

> **Exam tip:** "write infrastructure in CDK, but test Lambda functions locally before deploying" -> **`cdk synth`, then `sam local invoke`** against the generated template - this is a real, specific exam-tested workflow, not just a passing mention.

## CDK vs. SAM vs. Plain CloudFormation

A three-way version of the IaC question, since all three ultimately deploy via CloudFormation.

| Criteria | CloudFormation (plain) | AWS SAM | AWS CDK |
|---|---|---|---|
| Authoring | Hand-written JSON/YAML | Simplified JSON/YAML shorthand | A full programming language |
| Scope | Any AWS resource | Serverless-focused | Any AWS resource |
| Abstraction level | Lowest - you specify every property | Medium - shorthand resource types (`AWS::Serverless::Function`) | **Highest** - reusable constructs, can encapsulate best practices |
| Local testing | None native | **`sam local`** | **`cdk synth` + `sam local`** |

> **Exam tip:** "need the most control and the fewest abstractions, any resource type" -> **plain CloudFormation**. "quick, declarative, serverless-only" -> **SAM**. "need programming-language expressiveness (loops, conditionals, reusable components) across arbitrary AWS resources" -> **CDK**. All three compile down to the same underlying mechanism - CloudFormation stacks. See also [AWS CloudFormation](AWS-CloudFormation.md).

## Exam Tips / Gotchas

- CDK **constructs** are the key abstraction - don't confuse them with CloudFormation resources directly; a single high-level construct can expand into many CloudFormation resources under the hood.
- `cdk synth` is the step that turns CDK code into an actual CloudFormation template - it's a **compile** step, not a deploy step (`cdk deploy` handles the actual deployment).
- CDK is the **broadest-scope** of the three IaC tools covered in this vault (CloudFormation, SAM, CDK) - it's not serverless-specific like SAM.

## Related

- [AWS CloudFormation](AWS-CloudFormation.md)
- [AWS SAM](../Domain-1-Data-Ingestion-and-Transformation/Compute/AWS-SAM.md)
- [AWS Lambda](../Domain-1-Data-Ingestion-and-Transformation/Compute/AWS-Lambda.md)
- [Containers (ECS / EKS / ECR / Docker)](../Domain-1-Data-Ingestion-and-Transformation/Containers/README.md)
