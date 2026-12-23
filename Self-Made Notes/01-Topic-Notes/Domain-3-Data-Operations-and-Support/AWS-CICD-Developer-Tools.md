# AWS CI/CD Developer Tools

Four services that together form AWS's CI/CD (Continuous Integration/Continuous Delivery) pipeline - each owns one stage.

```
AWS CodeCommit --> AWS CodeBuild --> AWS CodeDeploy --> (production)
(store code)       (build/test)       (deploy)
       \_____________________________________/
                AWS CodePipeline: orchestration layer across all of the above
```

## AWS CodeCommit

> **Correction / important update:** the source slides present CodeCommit as a normal, available Git-hosting option with no caveats. As of **June 2024, AWS closed CodeCommit to new customers** (publicly acknowledged by AWS in July 2024) - only accounts with an **existing** CodeCommit repository can create additional ones. Existing customers can continue using it (security/availability maintenance continues), but **no new features are planned**, and **AWS's own recommendation for new projects is GitHub, GitLab, or another third-party Git provider.** This is the same lifecycle pattern as SageMaker Ground Truth, Amazon Kendra, and CloudTrail Lake elsewhere in this vault: closed to new sign-ups, not shut down for existing users.

- A **source-control service** that hosts **Git-based repositories**.
- Makes it easy to **collaborate** on code; changes are **automatically versioned**.
- Benefits (as a managed Git host, for existing users): **fully managed, scalable, highly available, private, secured, integrated with AWS** (IAM, CloudTrail, EventBridge, CodeBuild/CodePipeline).

> **Exam tip:** a scenario describing a **brand-new** project choosing a source-control system should **not** land on CodeCommit - that's now effectively a legacy/existing-customer-only option. A scenario describing an **existing** CodeCommit-based pipeline is still valid exam territory; know its managed-Git benefits for that case.

## AWS CodeBuild

- A **code building service in the cloud** - compiles source code, runs tests, and produces **packages ready to be deployed** (e.g. by CodeDeploy).
- Benefits: **fully managed, serverless**, **continuously scalable and highly available**, **secure**, **pay-as-you-go** (only pay for actual build time).

```
CodeCommit --retrieve code--> CodeBuild --build code--> Ready-to-deploy artifact
```

## AWS CodeDeploy

- Automates **application deployment** to running infrastructure.
- Works with **EC2 instances** and **on-premises servers** - a **hybrid** service.
- Servers/instances must be **provisioned and configured ahead of time with the CodeDeploy Agent** installed - CodeDeploy doesn't provision compute itself, it deploys *onto* already-existing, agent-equipped targets.

```
v1, v1, v1 (EC2 instances / on-prem servers) --CodeDeploy--> v2, v2, v2 (upgraded in place)
```

> **Exam tip:** "automatically roll out a new application version to a fleet of EC2 instances or on-prem servers" -> **CodeDeploy** - but remember the **prerequisite**: the CodeDeploy Agent must already be running on every target.

## AWS CodePipeline

- **Orchestrates** the different steps to get code automatically pushed to production: **Code -> Build -> Test -> Provision -> Deploy.**
- The **basis for CI/CD** (Continuous Integration & Continuous Delivery) on AWS.
- Benefits: **fully managed**; compatible with **CodeCommit, CodeBuild, CodeDeploy, Elastic Beanstalk, CloudFormation, GitHub, other 3rd-party services, and custom plugins**; enables **fast delivery and rapid updates**.

```
CodePipeline (orchestration layer)
    |-- Source: CodeCommit / GitHub / 3rd-party
    |-- Build: CodeBuild
    |-- Deploy: CodeDeploy / Elastic Beanstalk / CloudFormation
```

> **Exam tip:** CodePipeline is the **orchestrator**, not a build or deploy engine itself - it calls out to CodeBuild for building and CodeDeploy (or Elastic Beanstalk/CloudFormation) for deploying. A question describing "the end-to-end automated pipeline" is almost always asking about **CodePipeline**, even if the actual build/deploy work happens in a different named service.

## Exam Tips / Gotchas

- **CodeCommit's "closed to new customers" status is the single most important update in this cluster** - don't recommend it for a new design; GitHub/GitLab/third-party is AWS's own stated recommendation now, and CodePipeline natively supports GitHub as a source anyway.
- **CodeBuild produces an artifact; CodeDeploy ships that artifact to running infrastructure.** Don't conflate "building" with "deploying" - they're distinct stages with distinct services.
- **CodeDeploy requires the CodeDeploy Agent pre-installed** on every target - this is a common "why isn't my deployment working" root cause in exam scenarios.
- **CodePipeline is pure orchestration** - the actual work (build, test, deploy) happens in the services it calls, not in CodePipeline itself.

## Related

- [AWS CDK](AWS-CDK.md)
- [AWS CloudFormation](AWS-CloudFormation.md)
- [AWS SAM](../Domain-1-Data-Ingestion-and-Transformation/Compute/AWS-SAM.md)
- [AWS IAM](../Domain-4-Data-Security-and-Governance/AWS-IAM.md)
- [Amazon EventBridge](../Domain-1-Data-Ingestion-and-Transformation/Amazon-EventBridge.md)
