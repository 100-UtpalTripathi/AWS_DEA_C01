# AWS Lake Formation (Security & Governance)

> Related: see [AWS Lake Formation](../Domain-2-Data-Store-Management/AWS-Lake-Formation.md) for the general overview and how a data lake gets built.

## Data Permissions

- Permissions can be tied to **IAM users/roles**, **SAML** federated identities, or **external AWS accounts**.
- Can use **LF-Tags** applied to databases, tables, or columns, instead of naming every resource individually.
- Can grant **specific permissions** scoped down to particular **tables or columns** - finer-grained than a blanket database grant.

> **Correction:** AWS's own Lake Formation documentation calls this feature **LF-Tags** ("In Lake Formation, these attributes are called LF-Tags"). **"Policy tags" is not an AWS Lake Formation term** - it's a different product's feature name (Google BigQuery's column-level security). If a question or a practice test uses "policy tags" in a Lake Formation context, read it as **LF-Tags** - same concept, AWS's actual term.

## Data Filters - Row, Column, and Cell-Level Security

Applied when granting **SELECT** permission on a table:

| Filter combination | Result |
|---|---|
| All columns + a **row filter** | **Row-level security** |
| All rows + **specific columns** | **Column-level security** |
| Specific columns + a row filter | **Cell-level security** |

- Created via the console, or the **`CreateDataCellsFilter`** API.

> **Exam tip:** "analysts should only see rows for their own region/department" -> **row-level security** via a data filter. "analysts should never see a salary/SSN column" -> **column-level security**. Combine both -> **cell-level security**.

### Data Filters vs. LF-Tags (Tag-Based Access Control)

Both are real Lake Formation permission mechanisms (LF-Tags are the "policy tags" mentioned under Data Permissions above), but they solve different granularity problems - easy to confuse on the exam.

| Criteria | LF-Tags (Tag-Based Access Control) | Data Filters |
|---|---|---|
| Granularity | Database / table / column | **Row** / column / cell |
| Mechanism | Attach key-value tags to catalog resources, then grant permissions by tag instead of naming every resource | Define a filter expression (row predicate and/or column list) via `CreateDataCellsFilter`, then grant SELECT scoped to it |
| Good for | Managing permissions at scale across many tables/databases without naming each one individually | "This user may only see rows where department = 'Cardiology'" style per-row conditions |
| Can do row-level filtering? | **No** | **Yes** |

> **Exam tip:** a question asking for **row-level** security is **always** a Data Filters answer, never LF-Tags - tags attach to whole catalog objects (databases/tables/columns), not to individual rows. Watch for distractors that sound plausible but aren't real Lake Formation access-control mechanisms: **Blueprints** are for setting up data ingestion workflows (see [AWS Lake Formation](../Domain-2-Data-Store-Management/AWS-Lake-Formation.md)), not permissions; manually creating separate **database views** per group, or partitioning **"data lakes"** by department, aren't native Lake Formation security features at all.

## RBAC (IAM Roles) + LF-Tags Together

A pattern worth recognizing as a unit, not two separate features: one **IAM role per job function** (e.g. `ClinicalResearch`, `Compliance`) represents *who* someone is, logically - and an **LF-Tag grant** (e.g. `classification=PII` vs. `classification=non-PII`) decides *what that identity can see*, by a durable classification rule rather than a grant hard-coded to each physical table/column.

- **Why it beats per-resource grants at scale**: named resource-level grants scale as `principals x resources` - every new table/column needs a new grant per role. LF-TBAC scales as `principals + resources` - tag the new column, and every role's existing tag-based grant already covers it. This is the concrete reason it fits a data lake where tables/columns are added frequently and minimizing ongoing permission maintenance matters.
- **Column-level override**: a column inherits its table's LF-Tag by default but can be tagged differently - this is specifically what lets two roles see different columns *within the same table* (e.g. `Compliance` sees a PII column tagged differently from the rest of an otherwise-shared table) without splitting the table in two or duplicating data.
- A full worked example (healthcare data lake, `ClinicalResearch` vs. `Compliance` analysts) lives in [AWS Lake Formation](../Domain-2-Data-Store-Management/AWS-Lake-Formation.md) - this note covers the access-control pattern itself; that one covers the scenario end-to-end.

> **Exam tip:** "job-function-based access" + "PII vs. non-PII columns" + "data grows constantly, minimize ongoing permission maintenance" -> **IAM roles (RBAC) + Lake Formation LF-Tags**, not bucket/prefix-level controls, not physical data duplication, and not encryption-as-authorization (encryption protects data at rest/in transit; it says nothing about which identity is allowed to see which column).

## Cross-Account Access

- The **recipient account** must be set up as a **data lake administrator**.
- Use **AWS Resource Access Manager (RAM)** for accounts **external to your AWS Organization**.
- Standard **IAM permissions** are also required for the cross-account grant to take effect.

## The Finer Points

- Lake Formation **does not support manifests** in Athena or Redshift queries.
- **Encrypted data catalogs** require IAM permissions on the relevant **KMS key**, in addition to Lake Formation permissions.
- Creating **blueprints and workflows** requires its own separate IAM permissions.

## Lake Formation Permissions vs. Plain IAM on the Glue Catalog

Both govern access to the same underlying Glue Data Catalog, but at different granularity:

| Criteria | IAM on Glue Catalog | Lake Formation |
|---|---|---|
| Granularity | Database / table level only | Database / table / **column / row / cell** level |
| Mechanism | Standard IAM policy, `glue:*` actions | Lake Formation grants + data filters |
| Table versions | Cannot restrict by table version | Still cannot restrict by table version |
| Best for | Simple "can this principal touch this table" questions | Governed, multi-tenant data lakes needing fine-grained, auditable access |

> **Exam tip:** a question needing per-row or per-column restrictions on cataloged data is **always** a Lake Formation answer - plain IAM on the Glue Catalog tops out at table-level.

## Related

- [AWS Lake Formation](../Domain-2-Data-Store-Management/AWS-Lake-Formation.md)
- [AWS Glue Data Catalog](../Domain-2-Data-Store-Management/AWS-Glue-Data-Catalog.md)
- [AWS IAM](AWS-IAM.md)
- [AWS KMS](AWS-KMS.md)
- [Amazon DataZone](../Domain-2-Data-Store-Management/Amazon-DataZone.md) - the subscription-approval workflow that triggers these grants automatically
