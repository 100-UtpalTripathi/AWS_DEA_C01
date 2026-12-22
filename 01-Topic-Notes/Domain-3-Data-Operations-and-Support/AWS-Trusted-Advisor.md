# AWS Trusted Advisor

## Overview

- Inspects your AWS environment and makes **recommendations** across best practices learned from hundreds of thousands of AWS customers.
- Surfaces opportunities to **save money**, **improve system availability/performance**, or **close security gaps**.
- It's a **dashboard of recommendations you check**, not a continuous alerting/forecasting service on its own (though it can be wired into alerting - see below).

## Check Categories

| Category | What It Flags |
|---|---|
| **Cost Optimization** | Idle/underutilized resources, opportunities to use Reserved Instances/Savings Plans, etc. |
| **Performance** | Service limits approaching, underprovisioned resources |
| **Security** | Open Security Group ports, IAM use, MFA on root, S3 bucket permissions, exposed access keys |
| **Fault Tolerance** | Backup/redundancy gaps, Multi-AZ configuration gaps |
| **Service Limits** | Approaching an account's service quota |

## Access by Support Plan

> **Correction / important update:** classic exam-prep material (and the source slide) describes a simple **Basic/Developer vs. Business/Enterprise** split: Basic and Developer plans get only the **Service Limits** category (plus a handful of Security/Fault Tolerance checks), while Business and Enterprise plans unlock **all checks**. As of current AWS documentation, **AWS is restructuring its support plans**: **Developer Support and (classic) Business Support are both being discontinued on January 1, 2027**, replaced by a new **Business Support+** plan, and **Enterprise On-Ramp is also being discontinued** (auto-upgraded to Enterprise Support). Per current docs, **full Trusted Advisor checks now require Business Support+, Enterprise Support, or a Unified Operations plan.** The underlying exam-tested *concept* hasn't changed - **free/basic tiers get a limited subset (always including Service Limits), paid tiers unlock everything** - but the specific plan *names* are in transition right now. If you see "Basic/Developer -> Service Limits only, Business/Enterprise -> all checks" in older material, treat it as directionally correct but expect the plan names themselves to be tested against current terminology closer to 2027.

## Integration with Amazon EventBridge

- Trusted Advisor check results can be monitored via **Amazon EventBridge** (formerly CloudWatch Events) - a check changing status (e.g. a new finding appears) can **trigger** a rule.
- This is how Trusted Advisor becomes **proactive** rather than purely a dashboard you have to remember to check - route a status-change event to **Lambda, SNS, or another target** to get notified or auto-remediate.

```
Trusted Advisor (check status change) --> Amazon EventBridge --> Lambda / SNS / other target
```

> **Exam tip:** a scenario asking for *"recommendations on cost optimization, security, and fault tolerance, checked regularly by a human"* is accurately describing **Trusted Advisor's core, dashboard-driven use case** - and that's exactly why it's the **wrong** answer whenever the scenario instead demands **continuous automated monitoring, forecasting, and alerting** (that combination points to **AWS Budgets** instead - see [AWS Budgets and Cost Explorer](AWS-Budgets-and-Cost-Explorer.md)). Trusted Advisor **can** be made proactive via EventBridge, but that requires you to build the wiring - it isn't forecasting or alerting out of the box the way Budgets is.

## Trusted Advisor vs. AWS Budgets vs. AWS Config - Which "Check My Environment" Tool?

| Criteria | Trusted Advisor | AWS Budgets | AWS Config |
|---|---|---|---|
| Core question answered | "Am I following AWS best practices (cost, security, performance, fault tolerance, limits)?" | "Is my spend on track against a threshold, now or forecasted?" | "Is my resource configuration compliant, and how has it changed over time?" |
| Forecasting? | No | **Yes** - its own forecasted-alert capability | No |
| Alerting? | Only if wired to EventBridge yourself | **Yes**, natively (up to 5 SNS notifications/budget) | Yes, via EventBridge/SNS on compliance change |
| Scope | Best-practice recommendations, broad categories | Cost/usage specifically | Resource configuration/compliance specifically |

> **Exam tip:** "general best-practice recommendations across cost/security/performance, reviewed periodically" -> **Trusted Advisor**. "Specifically cost/spend, with native forecasting and alerting" -> **AWS Budgets**. "Specifically resource configuration compliance over time" -> **AWS Config**. All three can *feel* similar ("tells me something's wrong"), but each owns a different question.

## Exam Tips / Gotchas

- Trusted Advisor is fundamentally a **recommendation dashboard** - "leverage Trusted Advisor and check the dashboard regularly" describes its default, manual-review usage pattern accurately, which is precisely why it's the wrong answer when a scenario explicitly wants **automated, continuous, forecasted alerting** instead.
- Full check access requires a **paid support plan** above the free/basic tier - know the concept even as the specific plan names evolve (Developer/Business being retired for Business Support+ starting 2027).
- Trusted Advisor's five categories (**Cost Optimization, Performance, Security, Fault Tolerance, Service Limits**) are worth memorizing as a set - a question may ask which category a specific finding (e.g. "unused Elastic IP," "MFA not enabled on root") falls under.

## Related

- [AWS Budgets and Cost Explorer](AWS-Budgets-and-Cost-Explorer.md)
- [AWS Config](AWS-Config.md)
- [Amazon EventBridge](../Domain-1-Data-Ingestion-and-Transformation/Amazon-EventBridge.md)
- [AWS Organizations](../Domain-4-Data-Security-and-Governance/AWS-Organizations.md)
- [AWS IAM](../Domain-4-Data-Security-and-Governance/AWS-IAM.md)
