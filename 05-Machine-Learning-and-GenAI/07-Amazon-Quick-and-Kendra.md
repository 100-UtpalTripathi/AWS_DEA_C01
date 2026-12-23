# Amazon Quick and Amazon Kendra

## Amazon Quick

> **Naming history:** this is the latest stop in a rebranding chain - **QuickSight Q** (preview 2020) -> **Amazon Q in QuickSight** (GA 2024) -> **Amazon Quick Suite** (Oct 2025) -> **Amazon Quick** (GA April 2026). It's positioned as the successor to **Amazon Q Business**. If older material references "Amazon Q Business" or "Amazon Quick Suite," assume it's describing an earlier stage of the same product line. See [Amazon QuickSight](../01-Topic-Notes/Domain-3-Data-Operations-and-Support/Amazon-QuickSight/Amazon-QuickSight.md) for how the BI-specific piece of this (now "Quick Sight") fits in.

- An **agentic AI assistant** for employees: **answer, research, analyze, act.**
- Connects to a company's **documents, apps, databases, and the internet.**
- **Built on Amazon Bedrock** - and importantly, **your data is never used to train the underlying models.**

```
Employee --"Research our top 3 competitors and write a report..."--> Amazon Quick --> Company's Data & Apps
Employee --"Show me last quarter's sales by region as a chart..."--> Amazon Quick --> (Quick Sight)
Employee --"Every Monday, email the latest sales dashboard..."----> Amazon Quick --> (Quick Flows)
```

### Amazon Quick - Capabilities

| Capability | What It Does |
|---|---|
| **Quick Index** | Unified, searchable knowledge base of company data - **fully managed RAG**. Sources: S3, SharePoint, OneDrive, Google Drive, Confluence, web pages |
| **Quick Research** | Deep research agent - combines internal data **and** the internet, produces **cited reports** |
| **Quick Flows** | Simple automations built with **natural language** (e.g. "email the weekly report") |
| **Quick Automate** | **Multi-step agentic workflows** across systems, with **human approval** checkpoints |
| **Quick Sight** | AI-powered BI dashboards, ask questions about your data - **formerly the standalone QuickSight product** |
| **Spaces** | A shared workspace of documents, dashboards, and agents for a team |

### Amazon Quick + IAM Identity Center

- Users authenticate through **IAM Identity Center.**
- Users receive responses generated **only from the documents they personally have access to** - access control is enforced at the retrieval layer, not just the login layer.
- IAM Identity Center can be configured with **external Identity Providers** (Google Login, Microsoft Active Directory, etc.).

```
Users --> IAM Identity Center (Authentication, optionally via external IdP) --> Authenticated User --> Amazon Quick --ask questions-->
```

> **Exam tip:** "employees should only get AI-generated answers from documents *they* are authorized to see" -> **Amazon Quick + IAM Identity Center**, which enforces per-user document access at query time - this isn't just login-gating the tool, it's filtering retrieval results per user.

### Amazon Quick - Integrations

| Integration Type | Examples |
|---|---|
| **Knowledge Bases** (fully managed RAG, feeds Quick Index) | Amazon S3, Google Drive, OneDrive, SharePoint, Confluence, web crawler |
| **Structured data sources** for Quick Sight | 30+ sources: Redshift, Athena, RDS, Snowflake, and more |
| **Actions** (agents performing tasks in 3rd-party services) | Jira, ServiceNow, Zendesk, Salesforce, Slack, Outlook - 100+ pre-built connectors |
| **MCP & OpenAPI** | Connect to your own APIs and **MCP servers** for custom connectors |

### Apps in Amazon Quick

- Build and publish **web applications without coding**, by describing them in natural language.
- Examples: project tracker, customer dashboard, training portal, data entry form.
- Apps can **embed Quick Sight visuals**, use **Actions** (e.g. Salesforce, Jira), use **Spaces** as a knowledge base, and call a foundation model for summaries/classification.
- Flow: **Describe -> Generate (code generated live) -> Preview (test in the editor) -> Iterate -> Publish (share with your team).**

## Amazon Kendra

> **Status:** per current AWS documentation, Kendra is **no longer open to new customers**. Existing customers continue as normal. This mirrors the Ground Truth and CloudTrail Lake pattern seen elsewhere in this vault - a closure to new sign-ups, not an outright shutdown, but a clear signal not to design new architecture around it.

- A **fully managed document search service** powered by machine learning.
- **Extracts answers from within documents** - text, PDF, HTML, PowerPoint, MS Word, FAQs.
- **Natural language search** capabilities.
- **Incremental Learning**: learns from user interactions/feedback to promote preferred results over time.
- **Manual relevance tuning**: adjust the importance of data, freshness, custom fields, etc.

```
Data Sources (S3, RDS, Google Drive, SharePoint, OneDrive, 3rd party/APIs, custom)
       |  indexing
       v
Knowledge Index (ML-powered)
       |
       v
Amazon Kendra --"Where is the IT support desk?"--> "1st floor"
```

## Amazon Quick vs. Amazon Kendra vs. Bedrock Knowledge Bases - Where Do I Build Search/RAG?

Three services that all answer "let users ask questions over our documents," at different layers.

| Criteria | Amazon Quick | Amazon Kendra | Bedrock Knowledge Bases |
|---|---|---|---|
| Layer | **Full agentic assistant** - search + research + automation + BI + app-building | **Document search engine** specifically | **RAG building block** - retrieval + generation, for you to integrate |
| Status | **Current, actively developed** (GA April 2026) | **Closed to new customers** | Current, actively developed |
| Auth/access control | Native **IAM Identity Center** integration, per-user document filtering | IAM-based, less agentic | Whatever you build around it |
| Best for | A **complete, turnkey** employee AI assistant across many data sources and actions | Legacy document search deployments (existing customers) | **Custom-built** GenAI applications needing fine control over retrieval/chunking/generation |

> **Exam tip:** "need a fully turnkey, multi-source employee assistant with built-in BI, automation, and access control" -> **Amazon Quick**. "building a custom RAG application and need full control over the retrieval pipeline" -> **Bedrock Knowledge Bases** (see [Retrieval Augmented Generation](05-Retrieval-Augmented-Generation.md)). "a scenario describes an existing Kendra deployment" -> know its ML-powered search/incremental-learning story, but recognize it's **not the answer for a new design**.

## Amazon Q Business vs. Amazon Q Developer vs. Amazon Q in QuickSight - a Three-Way Naming Split

Exam material (and real AWS product history) can reference "Amazon Q" under three different, **not interchangeable**, product names:

| Product | What it actually is | Current status in this vault |
|---|---|---|
| **Amazon Q Business** | The general-purpose employee assistant (search, research, automation, BI, app-building) | Renamed through this exact chain -> now **Amazon Quick**, covered throughout this note |
| **Amazon Q Developer** | A **separate**, developer/IDE-facing coding assistant (code suggestions, chat-in-IDE, troubleshooting AWS resources) - not part of the Amazon Quick rebrand lineage at all | Still its own distinct product; not covered in depth in this vault since it's a coding-assistant tool, not a data-engineering service |
| **Amazon Q in QuickSight** | The BI-specific natural-language capability that became **"Quick Sight"** inside Amazon Quick | Same lineage as Amazon Q Business/Amazon Quick - see the naming-history callout above |

> **Exam tip:** don't assume every "Amazon Q ___" name is the same product under a different label - **Amazon Q Developer** is a genuinely separate coding-assistant product, while **Amazon Q Business** and **Amazon Q in QuickSight** both collapsed into today's **Amazon Quick** / **Quick Sight**.

## Exam Tips / Gotchas

- **Amazon Quick is the current name** for what was QuickSight Q -> Amazon Q in QuickSight -> Amazon Quick Suite - older exam material or documentation may use any of those earlier names for the same lineage.
- Amazon Quick's **"Quick Sight"** capability is the same underlying BI engine as the standalone **Amazon QuickSight** product - see that note for SPICE, row/column-level security, and visualization details that still apply.
- **Kendra and Ground Truth share the same "closed to new customers, still on the exam guide" status** - a useful pattern to recognize rather than memorizing each service's deprecation story independently.
- Amazon Quick explicitly states **your data is never used to train the underlying models** - a specific, testable data-privacy fact.

## Related

- [Amazon QuickSight](../01-Topic-Notes/Domain-3-Data-Operations-and-Support/Amazon-QuickSight/Amazon-QuickSight.md)
- [Retrieval Augmented Generation](05-Retrieval-Augmented-Generation.md)
- [Foundation Models and Amazon Bedrock](03-Foundation-Models-and-Amazon-Bedrock.md)
- [AWS IAM](../01-Topic-Notes/Domain-4-Data-Security-and-Governance/AWS-IAM.md)
- [SageMaker Data Labeling and Preparation](02-SageMaker-Data-Labeling-and-Preparation.md) - Ground Truth shares Kendra's "closed to new customers" status
- [Machine Learning Comparisons & Tradeoffs](Machine-Learning-Comparisons-Tradeoffs.md)
