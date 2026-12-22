# Amazon Managed Grafana

## Overview

- **Grafana** is a popular **open-source** platform for monitoring, visualizing, and alerting on **metrics and logs**.
- **Amazon Managed Grafana** is AWS's fully managed version - **fully managed, scales automatically**.
- **Encrypted at rest and in transit**, with optional **KMS** key support.

## Authentication & User Management

- Integrated with **IAM Identity Center** (formerly AWS SSO) and/or **SAML** for user management and permissions.
- No separate user database to maintain - identity flows through the same enterprise identity provider used elsewhere.
- This is the **native, built-in** way teams get secure, corporate-identity-based access to Grafana dashboards - no separate access layer needs to be built.

> **Exam tip:** "team members need to access Grafana dashboards using their **existing corporate identities**, securely" -> **IAM Identity Center integration** (optionally federated further via SAML to an external IdP like Okta/Azure AD) - this is Amazon Managed Grafana's purpose-built answer. Watch for distractors that solve the wrong layer of the problem:
> - **API Gateway + custom authorizers in front of AMG** - over-engineered and not how AMG is actually accessed; AMG has its own native workspace-level authentication, there's no API Gateway fronting pattern for it.
> - **A VPN connection between the corporate network and AMG** - this is **network-layer** access control (who can *reach* the service), not **identity-layer** authentication (who can *log in as whom*) - it doesn't let users authenticate with their corporate identity at all, it just restricts the network path.
> - **Storing corporate identities in an RDS database and querying it for authentication** - **not a supported authentication mechanism for AMG at all**; Grafana workspaces authenticate via IAM Identity Center/SAML, not a custom database-backed identity store.

## Compatibility

- **Compatible with Grafana plugins and alerts** - existing dashboards, plugins, and alerting rules built for open-source Grafana generally carry over.

## Data Sources

Natively integrated with many AWS data sources:

- **CloudWatch, OpenSearch, Timestream, Athena, Redshift, X-Ray.**
- **Amazon Managed Service for Prometheus (AMP)** - metrics from Prometheus-instrumented workloads.
- Plus **everything else Grafana itself integrates with**: GitHub, Google, Azure, MySQL, Redis, JSON, OpenTelemetry, and many more.

> **Exam tip:** Grafana's defining strength over QuickSight/OpenSearch Dashboards is **breadth of data sources in one pane of glass** - a single dashboard can blend CloudWatch metrics, Prometheus metrics, Athena query results, and non-AWS sources (GitHub, MySQL, etc.) together, which neither QuickSight nor OpenSearch Dashboards is built to do.

## Amazon Managed Grafana vs. QuickSight vs. OpenSearch Dashboards - Visualization Layer Options

A three-way version of the existing QuickSight-vs-OpenSearch-Dashboards comparison, now that Grafana is in the picture too.

| Criteria | Amazon Managed Grafana | Amazon QuickSight | OpenSearch Dashboards |
|---|---|---|---|
| Core strength | **Multi-source** observability dashboards - metrics + logs across many systems at once | BI/reporting over **structured, SQL-style** data | Log analytics / full-text search over **data already in OpenSearch** |
| Typical data sources | CloudWatch, Prometheus (AMP), OpenSearch, Timestream, Athena, Redshift, X-Ray, and many non-AWS sources | Redshift, RDS/Aurora, Athena, S3 files, SaaS apps | Data already indexed into an OpenSearch domain |
| Best for | **Ops/infrastructure dashboards** blending metrics from multiple systems, Prometheus-based monitoring | **Executive/BI dashboards**, KPIs, embedded reporting | Log analytics, security/clickstream analytics dashboards |
| Auth | IAM Identity Center / SAML | IAM, email, Active Directory (Enterprise) | IAM or Cognito |

> **Exam tip:** *"blend CloudWatch + Prometheus + other non-AWS metrics into one ops dashboard"* -> **Amazon Managed Grafana**. *"business KPI dashboard over Redshift/RDS/Athena data"* -> **QuickSight**. *"log analytics / full-text search dashboard, data already indexed in OpenSearch"* -> **OpenSearch Dashboards**. The tell is less "what does the data look like" and more "**how many different systems** need to show up on the same dashboard" - Grafana wins when that number is large and spans both AWS and non-AWS sources.

See also: [Amazon QuickSight vs. OpenSearch Dashboards vs. Amazon Managed Grafana](../../02-Service-Comparisons-Tradeoffs/Domain-3-Data-Operations-and-Support.md#amazon-quicksight-vs-opensearch-dashboards-vs-amazon-managed-grafana) for the full three-way table this section summarizes.

## Exam Tips / Gotchas

- Grafana is **open-source at its core** - Amazon Managed Grafana is the managed wrapper (auth, scaling, encryption), not a proprietary reimplementation; existing Grafana skills/dashboards/plugins transfer.
- **Amazon Managed Service for Prometheus (AMP)** is Grafana's most natural AWS-native metrics partner - the two are frequently mentioned together, and a scenario naming Prometheus metrics almost always implies Grafana as the visualization layer.
- Don't confuse Grafana's **observability/ops dashboard** niche with QuickSight's **BI/executive reporting** niche - overlapping in that both "visualize data," but aimed at very different audiences and source systems.

## Related

- [Amazon CloudWatch](Amazon-CloudWatch/Amazon-CloudWatch.md)
- [Amazon QuickSight](Amazon-QuickSight/Amazon-QuickSight.md)
- [Amazon OpenSearch Service](../Domain-2-Data-Store-Management/Amazon-OpenSearch-Service/Amazon-OpenSearch-Service.md)
- [Amazon Athena](Amazon-Athena/Amazon-Athena.md)
- [Amazon Timestream](../Domain-2-Data-Store-Management/Amazon-Timestream.md)
- [AWS IAM](../Domain-4-Data-Security-and-Governance/AWS-IAM.md)
