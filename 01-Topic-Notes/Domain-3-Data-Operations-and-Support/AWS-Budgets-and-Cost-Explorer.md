# AWS Budgets and Cost Explorer

Two complementary cost-management tools: **Budgets** alerts you when spending crosses (or is *projected* to cross) a threshold; **Cost Explorer** helps you understand *why* spending looks the way it does and forecast where it's headed over a much longer horizon.

## AWS Budgets

- **Create budgets and send alarms** when costs (or other tracked metrics) exceed the budget.
- **Four budget types**: **Usage, Cost, Reservation, Savings Plans.**
- For **Reserved Instances (RI)**: track **utilization** - supports **EC2, ElastiCache, RDS, Redshift**.
- Up to **5 SNS notifications per budget.**
- Can **filter by**: Service, Linked Account, Tag, Purchase Option, Instance Type, Region, Availability Zone, API Operation, and more - **the same filter options as Cost Explorer.**

### Budgets Has Its Own Forecasting - Alert on Actual vs. Forecasted Cost

- Each Cost Budget's alert threshold can be based on either:
  - **Actual** cost - fires once **real, confirmed** spend crosses the threshold (reactive).
  - **Forecasted** cost - fires when Budgets' own **ML-based projection** of your end-of-period spend is on track to cross the threshold, **before it actually happens** (proactive).
- This forecasting is **Budgets' own capability**, independent of Cost Explorer's forecast feature - the two services each do their own forecasting, for different purposes (Budgets: "will *this* threshold be breached," Cost Explorer: "what will total spend look like over the next 18 months").

> **Correction - fixing an earlier version of this note:** an earlier pass at this note stated Budgets has *no* forecasting capability, with Cost Explorer as the only forecasting tool between the two. That was wrong. **AWS Budgets forecasts independently**, specifically to power its own proactive "forecasted to breach" alerts - a scenario asking for a tool that **monitors current spend, forecasts potential overspends based on trends, and alerts stakeholders when thresholds are approached or exceeded** is a textbook **AWS Budgets** answer (forecasted-alert type), not Cost Explorer. Cost Explorer remains the right answer specifically for **visualizing and analyzing** a long-range (18-month) forecast - it doesn't alert anyone on its own.

> **Exam tip:** "forecast whether we're on track to exceed a specific budget, and alert us before it happens" -> **AWS Budgets**, with a **Forecasted** alert threshold. "Show me/visualize what my overall spend will look like over the next several months" -> **Cost Explorer**'s forecast view. Both forecast - they just answer different questions, at different time horizons, for different purposes (alerting vs. visualization).

### Pricing

> **Correction / more current than the slides:** the slides state "2 budgets are free, then $0.02/day/budget" for *all* budgets. Per current AWS pricing, this applies specifically to **action-enabled** budgets (budgets configured to automatically *take an action*, not just notify): the first **two action-enabled budgets per month are free** (regardless of how many actions each configures), and each additional action-enabled budget costs **$0.10/day** (not $0.02 - the price has increased since the source material was written). **Plain monitoring/notification budgets, with no automated action attached, remain free with no stated limit.** AWS Budgets **Reports** (delivered via email) cost **$0.01 per report**, on a schedule you choose (daily/weekly/monthly).

> **Exam tip:** the free-tier limit applies to **action-enabled** budgets specifically - a scenario describing many simple notify-only budgets isn't hitting any per-budget charge at all; the cost only kicks in once you go past two budgets that are wired to **automatically take action** (e.g. applying an IAM policy, stopping/terminating resources).

## Amazon Cost Explorer

- **Visualize, understand, and manage** your AWS costs and usage over time.
- **Create custom reports** analyzing cost/usage data.
- Analyze at a **high level** (total costs/usage across all accounts) or drill into **monthly, hourly, or resource-level granularity.**
- Helps you **choose an optimal Savings Plan** to lower your bill - presented as an alternative to Reserved Instances.
- **Forecast usage up to 18 months** into the future, based on historical usage.
- Keeps **up to 13 months of historical data** available for viewing.
- **Newer capability beyond the slides**: Cost Explorer now integrates **Amazon Q Developer** - you can ask cost/usage questions in natural language ("Ask question" / "Analyze with Amazon Q") and get automatic chart/filter updates plus explanations of cost trends, top drivers, and anomalies.

```
Cost Explorer: 13 months of history <-- today --> 18 months of forecast
```

> **Exam tip:** "visualize/analyze what future AWS spend will look like over many months" -> **Cost Explorer**, specifically its **18-month forecast window** - a frequently tested exact number. "Get alerted when spend crosses, or is projected to cross, a specific threshold" -> **AWS Budgets** instead - Cost Explorer visualizes and forecasts for analysis, it doesn't alert anyone.

## AWS Budgets vs. Cost Explorer - When to Use Which

| Criteria | AWS Budgets | Cost Explorer |
|---|---|---|
| Core job | **Alert** when spend crosses, or is forecast to cross, a threshold | **Visualize, analyze, and forecast** spend |
| Proactive or reactive? | **Both** - Actual alerts are reactive, Forecasted alerts are proactive | Reactive/analytical - you go **look** at it |
| Can trigger automated action? | **Yes** - action-enabled budgets | No - purely analytical |
| Forecasting? | **Yes** - its own ML-based forecast, scoped to "will this budget be breached" | **Yes** - a broader, longer-range (18-month) forecast of overall spend |
| Does it alert/notify? | **Yes** - up to 5 SNS notifications per budget | No - you have to go look |

> **Exam tip:** both services forecast - the difference is **scope and purpose**, not presence/absence of forecasting. "Notify me / automatically act when spend exceeds (or is projected to exceed) $X" -> **Budgets**. "Help me visualize and understand longer-range spend patterns and trends" -> **Cost Explorer**. They're complementary - Cost Explorer's filters and granularity options are deliberately the **same** as Budgets' filtering options, so insights discovered in one translate directly into the other.

## Exam Tips / Gotchas

- **AWS Budgets forecasts too** - via its **Forecasted** alert threshold type, distinct from Cost Explorer's longer-range forecast. Don't assume "forecasting" automatically means Cost Explorer; a scenario asking for monitoring + forecasting + **alerting** in one tool is a Budgets answer.
- **AWS Budgets' free tier is scoped to action-enabled budgets** - plain monitoring budgets aren't limited, and the per-budget overage price is **$0.10/day**, not the older $0.02/day figure.
- **Cost Explorer's 18-month forecast and 13-month history window** are specific, exam-testable numbers.
- Both tools share the **same filter dimensions** (Service, Account, Tag, Region, Instance Type, etc.) - this consistency is itself a notable design point, not a coincidence.
- Cost Explorer **suggests Savings Plans** as a Reserved-Instance alternative - know that Savings Plans and RIs are related-but-distinct cost-optimization mechanisms, both surfaced through the same tool.

## Related

- [AWS Well-Architected Framework](../../00-Core-Concepts/AWS-Well-Architected-Framework.md) - Cost Optimization pillar
- [Amazon CloudWatch](Amazon-CloudWatch/Amazon-CloudWatch.md)
- [AWS Config](AWS-Config.md)
