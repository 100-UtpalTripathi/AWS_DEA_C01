# Amazon DataZone

## Overview

- A **business-facing data catalog and governance service** for discovering, cataloging, sharing, and governing data across an organization - built for **data mesh**-style architectures where different business units own their own data.
- Sits **on top of** AWS Glue Data Catalog and AWS Lake Formation - it doesn't replace either; it adds a **business glossary, search/discovery portal, and subscription workflow** in front of the technical catalog those two already manage.
- Primary audience: **business users/analysts**, not just engineers - the goal is letting someone who doesn't know Glue/Lake Formation exist still find, understand, and request access to the right dataset.

## Core Concepts

- **Domain** - the top-level container: one business data catalog, a set of metadata/glossary definitions, and the projects/users inside it. Most organizations run one or a small handful of domains.
- **Domain Units** - subdivide a domain by **business unit or team** (e.g. Finance, Marketing), each with its own catalog scope and authorization policies - lets a large org avoid one flat, unmanageable catalog.
- **Projects** - a collaborative workspace grouping **people, data assets, and analytics tools** around a specific business use case. Producers publish assets from a project; consumers subscribe from theirs.
- **Business Data Catalog** - the searchable catalog of assets, enriched with a **business glossary** (plain-language terms and definitions) so assets are findable by business meaning, not just technical table/column names.

## The Producer/Consumer Subscription Workflow

```
Producer project --(publish asset)--> Business Data Catalog --(search/discover)--> Consumer project
                                                                      |
                                                              (subscribe request)
                                                                      |
                                                          Producer approves/rejects
                                                                      |
                                                 DataZone calls Lake Formation APIs
                                                   (grants/revokes the actual permission)
```

1. A **producer** publishes a Glue-cataloged data asset into the Business Data Catalog, with business-glossary metadata attached.
2. A **consumer** searches the catalog, finds the asset, and submits a **subscription request**.
3. The producer **approves** (or rejects) the request - this is a human-in-the-loop governance step, not an automatic grant.
4. On approval, DataZone **automatically calls Lake Formation** to provision the actual column-level read permission (typically within 30-60 seconds) - and calls Lake Formation again to **revoke** it if the subscription is later cancelled.

> **Exam tip:** DataZone **never bypasses Lake Formation** - it's the governed front door that generates Lake Formation grants on approval, rather than an alternative enforcement mechanism. If a question asks what's actually *enforcing* row/column/cell-level access underneath a DataZone subscription, the answer is still **Lake Formation**.

## Pricing

- No separate DataZone license fee for the core service; you pay for the **underlying resources** it touches (Glue, Lake Formation-governed storage, any compute consumers spin up) - the same "free governance layer over paid underlying services" pattern as Lake Formation itself.

## Amazon DataZone vs. AWS Lake Formation

Both show up in "how do I govern a data lake" scenarios, but they solve different halves of the problem.

| Criteria | AWS Lake Formation | Amazon DataZone |
|---|---|---|
| Primary audience | Engineers/data platform teams | Business users/analysts, plus engineers |
| What it is | The **permission enforcement engine** - row/column/cell-level grants on the Glue Catalog | A **catalog + workflow layer** for discovery, business glossary, and subscription-based access requests |
| Discovery experience | None built-in - assumes you already know what table you want | **Searchable business catalog**, glossary terms, asset descriptions |
| Access model | Direct grants (`CreateDataCellsFilter`, `GrantPermissions`) made by an admin | **Self-service subscribe + producer-approves** workflow, which then triggers Lake Formation grants under the hood |
| Relationship | The enforcement layer DataZone relies on | **Built on top of** Lake Formation (and Glue) - not a replacement |

> **Exam tip:** "analysts need to *discover* what data exists across teams, understand it in business terms, and self-service request access, with an approval step" -> **Amazon DataZone**. "need to actually *define and enforce* row/column/cell-level permissions once a request is approved" -> **Lake Formation**, which is what DataZone calls behind the scenes. A scenario emphasizing business glossary, subscriptions, or cross-team data mesh discovery is a DataZone signal; a scenario emphasizing row-level filters or data cell filters directly is a Lake Formation signal.

## Exam Tips / Gotchas

- DataZone is the **governed data mesh / catalog-and-workflow** answer; Lake Formation is the **permission-enforcement** answer underneath it - they're complementary, not competing.
- The subscription **approval step is a real governance control** - don't assume DataZone auto-grants access the moment someone searches and finds an asset.
- Business glossary and Domain Units are what differentiate DataZone's catalog from the raw Glue Data Catalog - Glue's catalog is technical metadata only, with no business-term search layer.

## Related

- [AWS Lake Formation](AWS-Lake-Formation.md)
- [AWS Lake Formation (Security & Governance)](../Domain-4-Data-Security-and-Governance/AWS-Lake-Formation-Security.md)
- [AWS Glue Data Catalog](AWS-Glue-Data-Catalog.md)
- [AWS Glue](../Domain-1-Data-Ingestion-and-Transformation/AWS-Glue/AWS-Glue.md)
- [Amazon SageMaker Catalog and Unified Studio](Amazon-SageMaker-Catalog-and-Unified-Studio.md) - Unified Studio's console and API run on DataZone underneath
