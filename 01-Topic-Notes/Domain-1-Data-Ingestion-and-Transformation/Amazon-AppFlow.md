# Amazon AppFlow

## Overview

- A **fully managed integration service** that securely transfers data between **SaaS applications** and AWS (or other SaaS apps), with **no code**.
- **Sources**: Salesforce, SAP, Zendesk, Slack, ServiceNow, Marketo, and more.
- **Destinations**: AWS services (S3, Redshift) or non-AWS (Snowflake, Salesforce as a destination too).
- **Trigger types**: on a **schedule**, in response to an **event**, or **on demand**.
- Built-in **data transformation**: filtering and validation as part of the flow, no separate ETL step needed for simple cases.
- **Encrypted** over the public internet, or **privately** over **AWS PrivateLink** - avoids traffic traversing the public internet entirely.
- Value proposition: **don't hand-write SaaS API integrations** - AppFlow gives you the connector immediately.

```
Salesforce / SAP / Zendesk / Slack / ServiceNow ...  -->  Amazon AppFlow  -->  S3 / Redshift / Snowflake / Salesforce ...
                                                         (schedule / event / on-demand trigger)
```

## Key Capabilities

- **Flows**: the core object - defines source, destination, trigger, field mappings, and transformations.
- **Keep data in sync**: run flows on a recurring schedule to continuously sync SaaS data into AWS.
- **Aggregate multiple sources**: combine Salesforce, Marketo, ServiceNow, and Zendesk data into one S3/Redshift target in a single flow run (e.g. up to 100 GB per flow, weekly).
- **Glue Data Catalog integration**: data landed in S3 can be automatically **cataloged**, making it immediately queryable via Athena/Redshift Spectrum.
- **Partitioning & file aggregation settings**: optimize how transferred data is organized in S3 for downstream query performance.
- **Custom connectors**: build your own connector (Python/Java SDK) for sources AppFlow doesn't natively support - on-prem systems, private APIs, other clouds.
- **EventBridge integration**: AppFlow can ingest **Salesforce Platform events and Change Data Capture (CDC) events**, publishing them to a partner event bus in EventBridge for downstream routing (Lambda, Step Functions, SQS, etc.).

## Security

- Data **encrypted at rest and in transit** by default.
- **AWS PrivateLink** support for private connectivity - avoids public internet exposure between AWS and the SaaS endpoint.
- **IAM** controls who can create/run/manage flows.
- Integrated with **AWS CloudTrail** for API-call auditing, and **AWS CloudFormation** for infrastructure-as-code flow definitions.

## Use Cases

- Transfer Salesforce opportunities into a Redshift table, triggered on each new record.
- Analyze Slack conversations by scheduling a flow into Redshift/Snowflake/S3.
- Pull Zendesk support tickets into S3/Redshift for analysis, triggered on demand.
- Weekly aggregate transfer of Salesforce + Marketo + ServiceNow + Zendesk data into S3 (up to 100 GB/flow).

## Amazon AppFlow vs. AWS Glue vs. Migration & Transfer Services - "How Do I Get External Data Into AWS?"

A cross-family cluster: all of these answer "bring data from somewhere else into AWS," but each is built for a different kind of "somewhere else."

| Criteria | Amazon AppFlow | AWS Glue (custom ETL) | AWS DMS | AWS DataSync | AWS Transfer Family |
|---|---|---|---|---|---|
| What it moves from | **SaaS applications** (Salesforce, SAP, Zendesk, Slack, ServiceNow...) | Anything you can write a connector/script for | **Databases**, with optional CDC | Files/objects (on-prem NFS/SMB, other clouds) | Files via **FTP/FTPS/SFTP** |
| Code required | **No** - point-and-click flow configuration | Yes - Spark/Python | No - configured replication task | No - configured sync task | No - managed protocol endpoint |
| Built-in connectors | **Purpose-built SaaS connectors** (dozens, pre-built) | Marketplace/custom JDBC connectors, more generic | Supports major relational/NoSQL engines | Generic file-system protocols | Generic FTP family protocols |
| Transformation | Basic filtering/validation inline | **Full Spark ETL** - arbitrarily complex | Minimal (mapping only) | None - straight copy | None - straight transfer |
| Best for | Recurring or event-driven SaaS data sync with zero code | Complex transformation logic, any source/sink | Migrating/replicating a database's data | Bulk/ongoing file sync into S3/EFS/FSx | Ongoing file exchange with external partners |

> **Exam tip:** the fastest filter is *"what kind of system is the data coming from?"* A **named SaaS application** (Salesforce, Slack, Zendesk, ServiceNow, SAP) -> **AppFlow**, every time, even if Glue could technically also do it with more code. A **database** -> DMS. **Raw files over a network share** -> DataSync. **Files over FTP/SFTP** -> Transfer Family. Only reach for hand-written **Glue ETL** when the transformation logic is too complex for AppFlow's built-in filtering/validation, or the source isn't a supported SaaS app at all.

## Exam Tips / Gotchas

- AppFlow is specifically for **SaaS applications** - if a scenario names a database engine (MySQL, PostgreSQL, Oracle) instead of a SaaS product, that's **DMS**, not AppFlow.
- **PrivateLink support** is the answer whenever a scenario requires AppFlow traffic to **never traverse the public internet**.
- Data landed in S3 via AppFlow can be auto-cataloged into the **Glue Data Catalog** - no separate crawler needed for that specific path.
- "No code, point-and-click, SaaS-to-AWS, on a schedule or event" is the AppFlow trigger phrase combination to watch for.

## Related

- [Migration & Transfer Services](Migration-and-Transfer/README.md)
- [AWS Data Exchange](Migration-and-Transfer/AWS-Data-Exchange.md) - another no-code way to bring external data into AWS, but from a data marketplace/provider rather than a named SaaS app
- [AWS Glue](AWS-Glue/AWS-Glue.md)
- [Amazon EventBridge](Amazon-EventBridge.md)
- [AWS Glue Data Catalog](../Domain-2-Data-Store-Management/AWS-Glue-Data-Catalog.md)
- [Amazon Redshift](../Domain-2-Data-Store-Management/Amazon-Redshift/Amazon-Redshift.md)
