# AWS Lake Formation (Security & Governance)

> Related: see [AWS Lake Formation](../Domain-2-Data-Store-Management/AWS-Lake-Formation.md) for the general overview and how a data lake gets built.

## Data Permissions

- Permissions can be tied to **IAM users/roles**, **SAML** federated identities, or **external AWS accounts**.
- Can use **policy tags** applied to databases, tables, or columns, instead of naming every resource individually.
- Can grant **specific permissions** scoped down to particular **tables or columns** - finer-grained than a blanket database grant.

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
