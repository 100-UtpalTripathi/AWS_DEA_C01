# AWS Config

## Overview

- Helps with **auditing and recording compliance** of your AWS resources.
- Records **configurations and changes over time** - a timeline, not just a current snapshot.
- Example questions AWS Config can answer:
  - Is there unrestricted SSH access to my Security Groups?
  - Do any of my buckets have public access?
  - How has my ALB's configuration changed over time?
- Can send **alerts via SNS** for any change.
- **Per-Region service** - but can be **aggregated across Regions and accounts**.
- Configuration data can be stored in **S3**, then analyzed with **Athena**.

## Config Rules

- **AWS managed rules**: over **75** ready-made rules covering common compliance checks.
- **Custom rules**: must be defined as an **AWS Lambda function** - e.g. "every EBS volume must be type gp2," "every EC2 instance must be t2.micro."
- Rules can be evaluated/triggered:
  - **On every configuration change**, and/or
  - **On a regular time interval**.
- **AWS Config Rules do NOT prevent actions from happening** - there's no "deny." Config is **detective**, not **preventive** - it tells you something is non-compliant *after the fact*, it doesn't block the action itself.
- **Pricing**: **no free tier** - **$0.003 per continuous configuration item recorded, per Region**; a newer **periodic** recording mode exists too, priced separately (**$0.012 per periodic configuration item**); **$0.001 per Config Rule evaluation, per Region** (with the first 100,000 rule evaluations/month typically covering light usage before costs add up).

> **Exam tip:** Config Rules are **detective controls** - if a scenario needs to actually **block** a non-compliant action from ever happening (not just flag it afterward), that's an **IAM policy**, **SCP**, or a **preventive guardrail**, not a Config Rule. Config tells you *after* the fact and can trigger remediation, but the non-compliant state existed, however briefly, before Config caught it.

## AWS Config Resource View

For any tracked resource, Config lets you view, over time:

1. **Compliance** of the resource.
2. **Configuration** of the resource.
3. **CloudTrail API calls** against the resource.

> This resource view is effectively Config's own mini version of the CloudWatch/CloudTrail/Config trio, scoped to one resource - configuration history, compliance status, and the API calls that drove each change, all in one place.

## Config Rules - Remediation

- **Automate remediation** of non-compliant resources using **SSM Automation Documents**.
- Use **AWS-managed Automation Documents**, or create **custom** ones.
- A custom Automation Document can itself **invoke a Lambda function** - giving remediation arbitrary logic beyond what a pre-built document covers.
- Can set **Remediation Retries** if the resource is still non-compliant after the first auto-remediation attempt.

```
IAM Access Key (NON_COMPLIANT, expired)
         |  monitor
         v
   AWS Config
         |  trigger
         v
Auto-Remediation Action (SSM Document: AWSConfigRemediation-RevokeUnusedIAMUserCredentials)
         |  deactivate
         v
   (retries: up to 5, if still non-compliant)
```

> **Exam tip:** "automatically fix a non-compliant resource, not just alert on it" -> **Config Rules + SSM Automation Document remediation**, optionally invoking a **custom Lambda** for logic the managed documents don't cover.

### Recurring Non-Compliant Resources, Automatically Fixed - Which Approach?

A common scenario: the same kinds of non-compliant configurations **keep recurring** across the environment, and the ask is to **automate** fixing them.

- **The correct, built-in answer**: configure **managed remediation actions** directly on the Config Rule, so Config **automatically corrects** the resource the moment it's detected as non-compliant - no human in the loop, no separate pipeline to build.

> **Exam tip:** evaluate why each alternative falls short for *this specific* ask (automated, recurring remediation):
> - **CloudTrail + Lambda, triggered off captured logs** - technically possible, but **reinvents what Config's native remediation already does**, and CloudTrail records API calls, not resource *compliance state* - you'd be building a parallel compliance-detection system from scratch instead of using the one Config already provides.
> - **CloudWatch Alarms notifying admins to manually adjust** - this **isn't automation at all**; a human still has to act, which directly fails the "automate remediation" requirement.
> - **Regularly exporting compliance reports for third-party tools to analyze and apply changes** - **batch, human/tool-mediated, and not real-time** - non-compliant resources sit uncorrected for however long the export/analyze/apply cycle takes, the opposite of catching and fixing issues as they're detected.
> - **Managed remediation actions on the Config Rule** - the only option that's both **automatic** and **triggered immediately on detection**, which is exactly what "automatically address recurring issues" requires.

## Config Rules - Notifications

- Use **EventBridge** to trigger notifications/automation when a resource becomes **non-compliant** - routes to Lambda, SNS, SQS, or other targets.
- Alternatively, send **all events** (configuration changes *and* compliance state changes) directly to **SNS** - filter using **SNS filter policies**, or filter client-side.

```
AWS Resources --monitor--> AWS Config --(NON_COMPLIANT)--> EventBridge --trigger--> Lambda / SNS / SQS
AWS Resources --monitor--> AWS Config --(all events)-----> SNS --notification--> Admin
```

> **Exam tip:** need to react to **just non-compliance events**, with routing flexibility -> **EventBridge**. Need **every** Config event (including routine configuration changes, not just compliance state) -> direct **SNS**, filtered as needed.

## CloudWatch vs. CloudTrail vs. Config

See the full trio comparison, including a worked Elastic Load Balancer example, in [Amazon CloudWatch - CloudWatch vs. CloudTrail vs. AWS Config](Amazon-CloudWatch/Amazon-CloudWatch.md#cloudwatch-vs-cloudtrail-vs-aws-config).

> **Short version:** CloudWatch = performance/metrics/alerting. CloudTrail = who called which API, when. **Config = what did the resource's configuration look like, and was it compliant, at any point in time.**

## Exam Tips / Gotchas

- Config is **detective, not preventive** - it has no "deny" capability; pair it with **remediation automation** (SSM Automation Documents) to actually fix what it finds.
- **Custom Config Rules are always Lambda-backed** - there's no other way to define custom compliance logic.
- Config is **per-Region**, unlike CloudTrail which is global - but Config supports **cross-Region/cross-account aggregation** when you need a unified compliance view.
- Long-term analysis of Config history -> store to **S3**, query with **Athena** - the same pattern used for CloudTrail's long-term retention.

## Related

- [Amazon CloudWatch](Amazon-CloudWatch/Amazon-CloudWatch.md)
- [AWS CloudTrail](AWS-CloudTrail.md)
- [Amazon EventBridge](../Domain-1-Data-Ingestion-and-Transformation/Amazon-EventBridge.md)
- [Amazon SNS & SQS](Amazon-SNS-SQS.md)
- [AWS Lambda](../Domain-1-Data-Ingestion-and-Transformation/Compute/AWS-Lambda.md)
- [Amazon Athena](Amazon-Athena/Amazon-Athena.md)
- [AWS IAM](../Domain-4-Data-Security-and-Governance/AWS-IAM.md)
