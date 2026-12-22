# AWS Systems Manager

## Overview

- A **unified operations hub** for managing fleets of EC2 instances (and on-premises/hybrid servers) at scale - visibility, patching, automation, and secure access, all from one service.
- Works against **Managed Instances**: any EC2 instance (or on-prem/other-cloud server) running the **SSM Agent**, with an **IAM role/instance profile** granting the necessary Systems Manager permissions.
  - On-premises and other-cloud servers can be **"activated"** into Systems Manager as Managed Instances too - this is the **hybrid** story, not an EC2-only tool.
- **[SSM Parameter Store](../Domain-4-Data-Security-and-Governance/SSM-Parameter-Store.md)** is itself one capability *within* Systems Manager (config/secrets storage) - it has its own dedicated note since it's substantial on its own; this page covers the rest of the Systems Manager toolkit: operational/fleet-management capabilities.

## Core Capabilities

| Capability | What It Does |
|---|---|
| **Patch Manager** | Automates **patching** of managed instances (OS and select applications) against a patch baseline; tracks **patch compliance** across the fleet |
| **Run Command** | Executes commands/scripts **remotely** across many instances at once, **without SSH**, without a bastion host, without managing keys |
| **Inventory** | Collects **metadata** from managed instances - installed applications, OS version, network configuration, Windows updates, and custom inventory you define |
| **State Manager** | Keeps instances in a **defined configuration state** over time, via a recurring **association** - proactively enforces, not just detects drift |
| **Automation** (Automation Documents / Runbooks) | Orchestrates **multi-step operational workflows** - e.g. building an AMI, remediating a non-compliant resource (this is what **AWS Config's remediation** actions run under the hood) |
| **Session Manager** | Secure, audit-logged **interactive shell/console access** to instances - no SSH keys, no bastion host, no open inbound ports |
| **Maintenance Windows** | Schedules **when** automated tasks (patching, commands, automations) are allowed to run - e.g. only during an approved change window |
| **Parameter Store** | Config/secrets storage - see its [dedicated note](../Domain-4-Data-Security-and-Governance/SSM-Parameter-Store.md) |

```
EC2 Instance / On-Prem Server --(SSM Agent + IAM Role)--> Systems Manager
                                                               |-- Patch Manager   (patching + compliance)
                                                               |-- Run Command     (remote script execution)
                                                               |-- Inventory       (metadata collection)
                                                               |-- State Manager   (ongoing config enforcement)
                                                               |-- Automation      (multi-step runbooks)
                                                               |-- Session Manager (secure interactive access)
```

## Tradeoffs: Patch Manager vs. Golden AMI (Immutable Infrastructure)

Two fundamentally different philosophies for keeping a fleet patched.

| Criteria | Patch Manager (live patching) | Golden AMI (immutable infrastructure) |
|---|---|---|
| Approach | Patch **existing, running** instances in place | Bake patches into a **new AMI**, then replace instances entirely (e.g. via Auto Scaling instance refresh) |
| Instance lifecycle | Long-lived, mutated over time | **Disposable** - instances are never patched, only replaced |
| Drift risk | Higher - instances can still diverge between patch runs | Lower - every instance from the same AMI is identical |
| Speed to roll back | Patch Manager itself doesn't "roll back" a bad patch cleanly | Trivial - redeploy the **previous** AMI |
| Best for | Fleets that must stay running continuously, can't be easily replaced | Auto Scaling Groups / stateless workloads, teams favoring immutable infra practices |

> **Exam tip:** "patch a running fleet in place, track compliance" -> **Patch Manager**. "immutable infrastructure, instances are disposable, roll forward/back by swapping AMIs" -> **Golden AMI** pattern (built via EC2 Image Builder or a custom pipeline) - the two aren't mutually exclusive; many shops use Golden AMIs for the *base* image and Patch Manager for faster interim security patches between AMI rebuilds.

## Tradeoffs: Run Command / Session Manager vs. SSH + Bastion Host

Both let you operate on instances, but with very different exposure and audit trade-offs.

| Criteria | Run Command / Session Manager | SSH + Bastion Host |
|---|---|---|
| Inbound ports required | **None** - no open port 22, no public IP needed | Bastion needs a public IP and an open inbound port |
| Key management | **None** - uses IAM, no SSH key pairs to distribute/rotate | SSH key pairs to generate, distribute, and rotate |
| Audit trail | **Built-in** - every command/session logged to CloudTrail (and optionally S3/CloudWatch Logs) | Custom logging required (bastion access logs, shell history) |
| Network path | Agent polls Systems Manager outbound (or via VPC Interface Endpoint) - works even in fully private subnets | Requires network reachability to the bastion, then to the target |
| Setup | SSM Agent + IAM role (often pre-installed on Amazon Linux/Windows AMIs) | Bastion host to provision, patch, and secure as its own resource |

> **Exam tip:** "eliminate SSH key management and open inbound ports, fully audit-logged access" -> **Session Manager** (interactive) or **Run Command** (one-shot scripts) - this pairing is one of the most repeated "which service removes the need for a bastion host" exam answers.

## Tradeoffs: State Manager vs. AWS Config Remediation

Both keep resources "correct" over time, but one is proactive/scheduled and the other is reactive/event-driven.

| Criteria | State Manager | AWS Config Rules + Remediation |
|---|---|---|
| Trigger | **Recurring schedule** (an association, e.g. "every hour, ensure X") | **Detects drift first** (a config change or scheduled compliance check), *then* remediates |
| Scope | Instance-level configuration (packages, services, files via a document) | Any AWS resource's configuration, evaluated against a **Config Rule** |
| Model | Proactive enforcement - applies the desired state regardless of whether it drifted | Reactive - compliance must first be evaluated as `NON_COMPLIANT` before remediation fires |

> **Exam tip:** "continuously enforce a desired instance configuration on a schedule" -> **State Manager**. "detect when a resource configuration violates a compliance rule, then automatically fix it" -> **AWS Config + remediation** (which itself often runs an **SSM Automation Document** to do the actual fixing - the two services frequently work together, Config as the detector, Systems Manager Automation as the fixer). See [AWS Config - Remediation](AWS-Config.md#config-rules---remediation) for that combined pattern in detail.

## Tradeoffs: Systems Manager Automation vs. Step Functions / Lambda

| Criteria | SSM Automation (Runbooks) | AWS Step Functions | Plain Lambda |
|---|---|---|---|
| Purpose-built for | **Infrastructure/operational** tasks (patch an instance, rotate a credential, build an AMI) | **General-purpose** application/data workflow orchestration | Single-purpose custom logic |
| Pre-built library | Large catalog of **AWS-managed Automation Documents** (e.g. `AWSConfigRemediation-*`) ready to use | None - you build every state | None - you write every function |
| Typical trigger | Config remediation, Maintenance Windows, EventBridge, manual | EventBridge, API Gateway, other AWS services | Any event source |
| Can invoke the other? | A custom Automation Document step **can invoke Lambda** | Can orchestrate Lambda, and most other AWS services | N/A |

> **Exam tip:** "a scenario describing instance/infrastructure remediation, patching, or AMI-building automation with pre-built AWS runbooks" -> **SSM Automation**. "a scenario describing general application/data pipeline orchestration across arbitrary AWS services" -> **Step Functions** (see [AWS Step Functions](../Domain-1-Data-Ingestion-and-Transformation/AWS-Step-Functions.md)). The two can nest - a Step Functions workflow could invoke an SSM Automation Document as one of its steps, or vice versa via Lambda.

## Exam Tips / Gotchas

- Systems Manager requires the **SSM Agent + an IAM role** on the target - it's not automatic just because an instance exists in your account.
- **Patch Manager** = the answer for "automate patching + maintain patch compliance across a fleet" - this is Systems Manager's single most commonly tested use case.
- **Inventory** is for **visibility/discovery** (what's installed, what versions) - not remediation, and not the tool for "ensure patch compliance" even though it's in the same service family. A question that uses Inventory to answer a patching-compliance ask is testing whether you conflate "see what's there" with "fix what's wrong."
- **Run Command** executing **broad, indiscriminate actions** (e.g. "reboot every instance weekly regardless of state") is a misuse pattern the exam likes to present as a plausible-sounding wrong answer - Run Command is powerful specifically because it can be **targeted and conditional**, not because it should be used bluntly.
- **Parameter Store** has hard size limits (4 KB/8 KB) and is not an object store - it can never substitute for **S3** as general content storage (e.g. static website files), regardless of how convenient a single unified "store everything in SSM" story sounds.

## Related

- [SSM Parameter Store](../Domain-4-Data-Security-and-Governance/SSM-Parameter-Store.md)
- [AWS Config](AWS-Config.md)
- [AWS Step Functions](../Domain-1-Data-Ingestion-and-Transformation/AWS-Step-Functions.md)
- [AWS CloudFormation](AWS-CloudFormation.md)
- [Amazon EventBridge](../Domain-1-Data-Ingestion-and-Transformation/Amazon-EventBridge.md)
- [AWS IAM](../Domain-4-Data-Security-and-Governance/AWS-IAM.md)
- [EC2 in Data Engineering](../Domain-1-Data-Ingestion-and-Transformation/Compute/EC2-for-Data-Engineering.md)
