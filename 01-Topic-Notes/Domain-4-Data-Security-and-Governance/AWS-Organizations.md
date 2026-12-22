# AWS Organizations

## Overview

- **Centrally manage and govern** your environment as you grow to multiple AWS accounts.
- Lets you: **create accounts** and allocate resources, **group accounts** (Organizational Units) to organize workflows, **apply policies** for governance, and **enable AWS services** across the organization.
- A **multi-account structure is a recommended best practice** at scale - accounts are natural boundaries for permissions, security, cost, and workloads, and Organizations is what ties a fleet of them together.

```
Management Account
    |-- Organizational Unit: Production
    |       |-- Account A
    |       |-- Account B
    |-- Organizational Unit: Development
            |-- Account C
```

## Core Features

| Feature | What It Does |
|---|---|
| **Consolidated billing** | A **single bill** across every account in the organization - plus org-wide visibility via Cost Explorer and AWS Compute Optimizer |
| **Organizational Units (OUs)** | Group accounts that share a purpose (e.g. all Production accounts) for policy application |
| **Service Control Policies (SCPs)** | Set the **maximum available permissions** for accounts/OUs - see below |
| **Resource Control Policies (RCPs)** | Centrally prevent **unintended use of your resources** from outside the org (newer than SCPs, resource-focused rather than principal-focused) |
| **Tag policies** | Standardize resource tagging across the org |
| **Chat application policies** | Control access to org accounts from Slack/Microsoft Teams |
| **AWS RAM integration** | Share resources (e.g. VPC subnets) across accounts without duplicating them |
| **CloudFormation StackSets** | Provision the same resources/permissions across many accounts/OUs at once |

## Service Control Policies (SCPs)

- SCPs **do not grant permissions** - they define the **maximum** permissions available to accounts/users/roles within their scope. An identity still needs an **actual IAM policy granting** the permission; the SCP only ever **narrows**, never grants.
- Can be applied at the **Organization root**, an **OU**, or an **individual account** level.
- The **broadest, hardest-to-bypass** preventive control available - enforced even against an account's own administrators, since no IAM policy inside the account can override an SCP set above it.

> **Exam tip:** "deny a specific action/Region organization-wide, even against account admins" -> **SCPs**, not IAM policies - IAM policies are scoped to a single account and can't restrict what a *different* account's admin can do. SCPs are the one mechanism that reaches across every account in the org uniformly. See [Data Residency and Compliance - Enforcement Layers](../../00-Core-Concepts/Data-Residency-and-Compliance.md#enforcement-layers) for SCPs used specifically to enforce Region restrictions.

## Centrally Managed Security and Audit

- **Organization-wide CloudTrail**: a trail that **cannot be turned off or modified by member accounts** - a central, tamper-resistant audit log.
- **AWS Config** org-wide: define and enforce standard resource configurations across every account and Region.
- **AWS Backup** org-wide: enforce a consistent backup cadence/policy across every account.
- Delegate a **security team** read-only access across all accounts, plus management of **Amazon GuardDuty** and **IAM Access Analyzer** org-wide.

## AWS Organizations vs. Just Using IAM Policies Per-Account

| Criteria | Per-Account IAM Policies | AWS Organizations (SCPs) |
|---|---|---|
| Scope | One account | **Every account** in the org/OU, uniformly |
| Can be overridden by that account's admin? | N/A - it's their own policy | **No** - SCPs sit above any in-account IAM policy |
| Grants permissions? | Yes | **No** - only caps the maximum available |
| Best for | Day-to-day access control within one account | Org-wide guardrails (e.g. "never allow Region X," "never allow leaving the org") |

> **Exam tip:** "prevent **every** account in the organization from doing X, no exceptions, not even for account admins" -> **SCPs** via Organizations. "Control what a specific user/role can do within one account" -> ordinary **IAM policies** - the two layers are complementary, not competing; an action needs **both** an IAM policy allowing it **and** no SCP denying it.

## Exam Tips / Gotchas

- SCPs are a **ceiling, not a grant** - this is the single most commonly tested SCP fact. An SCP allowing an action does nothing by itself; an IAM policy must still separately grant it.
- **Consolidated billing** is just one feature of Organizations among many (OUs, SCPs, RCPs, org-wide CloudTrail/Config/Backup, resource sharing via RAM) - a scenario mentioning only "a single bill across accounts, reviewed manually" is describing Organizations used at its most minimal, which is why it's the wrong answer whenever a scenario actually wants **automated monitoring, forecasting, or alerting** on spend (that's [AWS Budgets](../Domain-3-Data-Operations-and-Support/AWS-Budgets-and-Cost-Explorer.md) instead).
- The **management account** is where Organizations itself is administered and billing is consolidated - member accounts operate under its policies but don't control the organization structure themselves.
- **RCPs are newer and resource-focused** (restrict how your resources can be used/accessed from outside), while **SCPs are principal-focused** (restrict what identities inside the org can do) - don't conflate the two if a question distinguishes them.

## Related

- [AWS IAM](AWS-IAM.md)
- [Data Residency and Compliance](../../00-Core-Concepts/Data-Residency-and-Compliance.md)
- [AWS Trusted Advisor](../Domain-3-Data-Operations-and-Support/AWS-Trusted-Advisor.md)
- [AWS Budgets and Cost Explorer](../Domain-3-Data-Operations-and-Support/AWS-Budgets-and-Cost-Explorer.md)
- [AWS Config](../Domain-3-Data-Operations-and-Support/AWS-Config.md)
- [AWS CloudTrail](../Domain-3-Data-Operations-and-Support/AWS-CloudTrail.md)
- [AWS Backup](../Domain-2-Data-Store-Management/AWS-Backup.md)
- [AWS CloudFormation](../Domain-3-Data-Operations-and-Support/AWS-CloudFormation.md) - StackSets for org-wide provisioning
