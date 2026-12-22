# AWS Glue Studio and Data Quality

> Part of the [AWS Glue](AWS-Glue.md) services.

## AWS Glue Studio

A **visual interface** for building and monitoring ETL workflows, without hand-writing Spark code.

- **Visual job editor** - build a **DAG** for complex, multi-step workflows by dragging and connecting nodes.
- **Sources**: S3, Kinesis, Kafka, JDBC.
- **Transform / sample / join** data visually.
- **Target**: S3 or the Glue Data Catalog; supports **partitioning** on write.
- **Visual job dashboard** - overviews, run status, run times, without digging through logs.

> **Exam tip:** "build ETL visually, without writing Spark/PySpark code by hand" -> **Glue Studio**.

### Detect PII Transform

- A built-in Glue Studio **transform node** that scans columns and **identifies/flags PII** (names, SSNs, emails, credit card numbers, etc.) directly inside a visual ETL job.
- Can **detect only** (tag which columns/rows contain PII) or go further and **redact/mask** the detected values as part of the same job run.
- Runs as a Spark transform step in the DAG, same as any other Glue Studio node - no separate service call needed.

> **Exam tip:** PII handling shows up across several services with different jobs: **Glue Studio's Detect PII transform** flags/masks PII **inside a Spark ETL job** as data moves through the pipeline; **Glue DataBrew** gives an analyst a no-code, profile-first way to find and mask PII (see [AWS Glue DataBrew](../AWS-Glue-DataBrew.md)); **Amazon Macie** continuously **scans data already sitting in S3** for sensitive data, without transforming it (see [Amazon Macie](../../Domain-4-Data-Security-and-Governance/Amazon-Macie.md)). "catch PII as part of an existing Glue ETL job" -> **Detect PII transform**. "an analyst, no code, needs to find/mask PII" -> **DataBrew**. "continuously discover where sensitive data already lives in S3" -> **Macie**.

## AWS Glue Data Quality

- Data quality **rules** can be **created manually** or **recommended automatically** from a profile of your data.
- **Integrates directly into Glue jobs** - a rule evaluation runs as part of the ETL pipeline.
- Rules are written in the **Data Quality Definition Language (DQDL)**.
- Results can **fail the job**, or simply be **reported to CloudWatch** without stopping anything.

```
Data Catalog table --> Evaluate Data Quality (DQDL ruleset) --> S3 bucket (target)
```

## DQDL Syntax (the exam expects you to read it)

A DQDL document is a **ruleset** - a list of `Rules`:

```
Rules = [
  -- Dataset must have at least 100 rows
  RowCount >= 100,

  -- Every customer_id must be present (no NULLs)
  IsComplete "customer_id",

  -- Every customer_id must be unique
  IsUnique "customer_id",

  -- At least 99% of emails must be non-NULL
  Completeness "email" > 0.99,

  -- Age must be between 0 and 120
  ColumnValues "age" between 0 and 120,

  -- Signup date must be within the last 3 years
  ColumnValues "signup_date" > (now() - 3 years)
]
```

- **Lots of built-in rule types**: `Mean`, `Sum`, `CustomSQL`, `Uniqueness`, `DetectAnomalies`, and more - worth skimming the [DQDL reference](https://docs.aws.amazon.com/glue/latest/dg/dqdl.html).
- **Composite rules** (`and`, `or`):
  ```
  (ColumnValues "myCol1" > 1) OR (ColumnValues "myCol2" > 2)
  ```
  - Evaluates **left to right** and **fails early** - unlike SQL's typical short-circuit-agnostic evaluation - unless you override this with `additionalOptions` for `compositeRuleEvaluation`.
- **Expressions** (`=`, `!=`, `>`, `<`, etc.), **filters** (`WHERE`-style clauses), **constants** (store common SQL snippets for reuse), and **labels** (apply every rule carrying a given label, e.g. for a specific team).

> **Exam tip:** DQDL composite rules fail **early, left-to-right** by default - don't assume full SQL-style short-circuit semantics unless the question says `additionalOptions` was set.

## Related

- [AWS Glue](AWS-Glue.md)
- [AWS Glue ETL](AWS-Glue-ETL.md)
- [AWS Glue DataBrew](../AWS-Glue-DataBrew.md) - DataBrew can also define data quality rules, from a visual profiling angle, and has a broader set of PII transformations than Glue Studio's Detect PII node
- [Amazon Macie](../../Domain-4-Data-Security-and-Governance/Amazon-Macie.md) - discovers PII already sitting in S3, instead of catching it inside an ETL job
- [Amazon S3 - Security & Encryption](../../Domain-2-Data-Store-Management/Amazon-S3/Amazon-S3-Security-and-Encryption.md#s3-object-lambda) - masks PII per-consumer at read time instead of during ETL
