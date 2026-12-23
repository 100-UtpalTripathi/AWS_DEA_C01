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

- **Gotcha:** the moment you hand-edit a Studio-generated script, the job **permanently converts to script-only mode** - there's no going back to the visual DAG editor for that job. Hand-written Glue ETL scripts give full control from the start, with no such trapdoor.

> **Exam tip:** "analyst/less-experienced engineer needs a pipeline without learning Spark" -> Glue Studio visual. "Need custom logic the visual builder can't express" -> scripted Glue ETL - but know you can't un-ring that bell once you've edited the generated code.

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

### Common DQDL Rule Types

| Rule type | Checks | Example |
|---|---|---|
| `IsComplete` | No NULLs in a column (plain pass/fail) | `IsComplete "customer_id"` |
| `IsUnique` | No duplicate values in a column (plain pass/fail) | `IsUnique "customer_id"` |
| `Completeness` | **Ratio** of non-NULL values against a threshold | `Completeness "email" > 0.99` |
| `Uniqueness` | **Ratio** of unique values against a threshold | `Uniqueness "order_id" > 0.95` |
| `ColumnValues` | Every value in one column satisfies a comparison/range | `ColumnValues "age" between 0 and 120` |
| `ColumnCorrelation` | Statistical (Pearson) correlation between **two columns** in the *same* dataset | `ColumnCorrelation "col_a" "col_b" > 0.8` |
| `ReferentialIntegrity` | Values in this dataset exist in a **reference dataset's** column (cross-table) | `ReferentialIntegrity "customer_id" "ref_customers.{id}" = 1.0` |
| `DatasetMatch` | This dataset's rows match a **reference dataset's** rows, joined on key columns | `DatasetMatch "ref_orders" "order_id" > 0.99` |
| `CustomSQL` | Run **arbitrary SQL** against the dataset and compare the result to an expression - the escape hatch for anything the built-in rule types don't cover, including row-level comparisons between two columns in the same table | `CustomSQL "SELECT COUNT(*) FROM primary WHERE col_a != col_b" = 0` |
| `RowCount` | Total row count against a threshold | `RowCount >= 100` |

> **Exam tip - "do two fields/columns match?"**: there is no single built-in DQDL rule that checks two columns are *row-for-row equal* within one table. `ColumnCorrelation` only measures **statistical correlation**, not exact per-row equality - it can score highly even when individual rows differ. For an exact two-field match (e.g. `order_total` must equal `sum(line_items)`), reach for **`CustomSQL`**, e.g. `CustomSQL "SELECT COUNT(*) FROM primary WHERE order_total != line_item_total" = 0`. Cross-table matching is `ReferentialIntegrity` (does a key exist in a reference dataset) or `DatasetMatch` (do whole rows match a reference dataset) - neither is "two columns in the same row."

- Skim the full [DQDL rule type reference](https://docs.aws.amazon.com/glue/latest/dg/dqdl-rule-types.html) for the complete list (`Mean`, `Sum`, `StandardDeviation`, `DetectAnomalies`, `Entropy`, and more).
- **Composite rules** (`and`, `or`):
  ```
  (ColumnValues "myCol1" > 1) OR (ColumnValues "myCol2" > 2)
  ```
  - Evaluates **left to right** and **fails early** - unlike SQL's typical short-circuit-agnostic evaluation - unless you override this with `additionalOptions` for `compositeRuleEvaluation`.
- **Expressions** (`=`, `!=`, `>`, `<`, etc.), **filters** (`WHERE`-style clauses), **constants** (store common SQL snippets for reuse), and **labels** (apply every rule carrying a given label, e.g. for a specific team).

> **Exam tip:** DQDL composite rules fail **early, left-to-right** by default - don't assume full SQL-style short-circuit semantics unless the question says `additionalOptions` was set.

## Alerting When a Data Quality Ruleset Fails

A ruleset result failing doesn't notify anyone by itself - you have to wire up the alert path.

```
Glue Data Quality ruleset evaluation
        |
        v
Amazon EventBridge  (source: aws.glue-dataquality,
                      detail-type: "Data Quality Evaluation Results Available")
        |  rule filters on detail.state = "FAILED"
        v
     AWS Lambda  --publish-->  Amazon SNS  --> email/Slack/PagerDuty subscribers
```

- Every Data Quality evaluation (whether run from a Glue ETL job or directly against a **Data Catalog** table) emits an **EventBridge event** with source `aws.glue-dataquality` and detail-type `"Data Quality Evaluation Results Available"` - this requires the **"Publish metrics to Amazon CloudWatch"** option to stay enabled on the ruleset, or no event fires at all.
- An **EventBridge rule** filters that event down to `detail.state: ["FAILED"]`, so only failures trigger downstream action.
- AWS's own documented pattern routes the matched event to a **Lambda function**, which then **publishes to an SNS topic** - EventBridge doesn't publish to SNS directly in this pattern, so a failed delivery is usually a Lambda permissions/execution problem or an SNS topic-policy problem, not an EventBridge problem.
- The same ruleset can also simply **fail the Glue job** itself (stopping the pipeline) instead of, or in addition to, firing an alert - a ruleset's **action on failure** is configured per-evaluation, independent of whether you've also wired up EventBridge alerting.

> **Exam tip:** "send an alert / notify a team when a Glue Data Quality rule fails" -> **EventBridge rule on `aws.glue-dataquality` filtered to `state = FAILED`** -> **Lambda** -> **SNS**, not a CloudWatch Alarm on a numeric metric (there's no single "failure count" metric to alarm on the way there is for, say, Lambda errors) and not polling the ruleset's evaluation API.

## Related

- [AWS Glue](AWS-Glue.md)
- [AWS Glue ETL](AWS-Glue-ETL.md)
- [AWS Glue DataBrew](../AWS-Glue-DataBrew.md) - DataBrew can also define data quality rules, from a visual profiling angle, and has a broader set of PII transformations than Glue Studio's Detect PII node
- [Amazon Macie](../../Domain-4-Data-Security-and-Governance/Amazon-Macie.md) - discovers PII already sitting in S3, instead of catching it inside an ETL job
- [Amazon S3 - Security & Encryption](../../Domain-2-Data-Store-Management/Amazon-S3/Amazon-S3-Security-and-Encryption.md#s3-object-lambda) - masks PII per-consumer at read time instead of during ETL
