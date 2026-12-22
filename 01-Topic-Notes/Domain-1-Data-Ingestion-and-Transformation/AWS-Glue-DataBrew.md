# AWS Glue DataBrew

## Overview

- A **visual data preparation tool** - a UI for pre-processing large datasets without writing code.
- **Input**: S3, a data warehouse, or a database. **Output**: S3.
- **Over 250 ready-made transformations**.
- You build a **"recipe"** - a saved, reusable sequence of transformations - which can be run as a **job** inside a larger project.
- Can **define data quality rules** directly in DataBrew.
- Can create datasets using **custom SQL** against **Redshift and Snowflake**.

```json
{
  "RecipeAction": {
    "Operation": "NEST_TO_MAP",
    "Parameters": {
      "sourceColumns": "[\"age\",\"weight_kg\",\"height_cm\"]",
      "targetColumn": "columnName",
      "removeSourceColumns": "true"
    }
  }
}
```
*Example recipe step: convert selected columns into key-value pairs.*

## Security

- Integrates with **KMS** - but **customer master keys only** (no AWS-managed keys).
- **SSL in transit**.
- **IAM** restricts who can do what.
- **CloudWatch & CloudTrail** for monitoring/auditing.

## Handling PII in DataBrew Transformations

Enable **PII statistics** in a DataBrew **profile job** to identify PII columns first, then apply one of these transformation categories:

| Category | Operations |
|---|---|
| Substitution | `REPLACE_WITH_RANDOM...` |
| Shuffling | `SHUFFLE_ROWS` |
| Deterministic encryption | `DETERMINISTIC_ENCRYPT` |
| Probabilistic encryption | `ENCRYPT` |
| Decryption | `DECRYPT` |
| Nulling out / deletion | `DELETE` |
| Masking | `MASK_CUSTOM`, `MASK_DATE`, `MASK_DELIMITER`, `MASK_RANGE` |
| Hashing | `CRYPTOGRAPHIC_HASH` |

> **Exam tip:** deterministic encryption (`DETERMINISTIC_ENCRYPT`) produces the **same ciphertext for the same input** every time - useful when you still need to join/group on the encrypted value. Probabilistic encryption (`ENCRYPT`) does not, and is more secure for values that don't need that property.

> **Exam tip - don't confuse profiling with transforming:** a DataBrew **profile job** (with PII statistics enabled) only **detects/identifies** PII columns - it's read-only and changes nothing. Actually masking, hashing, encrypting, or deleting PII requires a **transformation** (a recipe step run as a job), per the table above. "Which feature masks PII" is always a **Transformations** answer, never "Profiling." Also watch for made-up distractor feature names on exam questions - **DataBrew does not have** a "Data Partitioning" feature, a standalone "Column Encryption" feature, or a "Data Compression" feature; encrypting a column is just one of the transformation operations (`DETERMINISTIC_ENCRYPT`/`ENCRYPT`) listed above, not a separate named capability.

## DataBrew vs. Glue ETL vs. Glue Studio

All three transform data, but target different users and workflows.

| Criteria | DataBrew | Glue Studio | Glue ETL (code) |
|---|---|---|---|
| Interface | Visual, recipe-based, no-code | Visual DAG builder | Scala/Python/PySpark scripts |
| Audience | Analysts/non-engineers profiling & cleaning data | Engineers who want a visual job builder, still Spark-backed | Engineers who want full control over Spark logic |
| Output | S3 only | S3 or Glue Data Catalog | S3, JDBC, or Glue Data Catalog |
| PII handling | Built-in PII transformations (detect **and** mask/encrypt/hash) | Built-in **Detect PII** transform node (detect, and optionally redact) | Must be coded manually |

> **Exam tip:** "analyst needs to visually clean/profile data, including masking PII, with no code" -> **DataBrew**. "engineer wants a visual *and* code-capable ETL pipeline targeting the Data Catalog" -> **Glue Studio** or hand-written **Glue ETL**. Glue Studio's **Detect PII** transform (see [AWS Glue Studio and Data Quality](AWS-Glue/AWS-Glue-Studio-and-Data-Quality.md#detect-pii-transform)) narrows this gap somewhat, but DataBrew's PII transformation set (encryption, hashing, shuffling, deterministic encryption) is still far broader than Glue Studio's detect/redact-only node.

## Related

- [AWS Glue](AWS-Glue/AWS-Glue.md)
- [AWS Glue ETL](AWS-Glue/AWS-Glue-ETL.md)
- [AWS Glue Studio and Data Quality](AWS-Glue/AWS-Glue-Studio-and-Data-Quality.md) - also has a built-in Detect PII transform
- [Amazon Redshift](../Domain-2-Data-Store-Management/Amazon-Redshift/Amazon-Redshift.md)
- [Data Masking and Anonymization](../../00-Core-Concepts/Data-Masking-and-Anonymization.md)
- [Amazon Macie](../Domain-4-Data-Security-and-Governance/Amazon-Macie.md) - discovers the PII that DataBrew then masks
- [Amazon S3 - Security & Encryption](../Domain-2-Data-Store-Management/Amazon-S3/Amazon-S3-Security-and-Encryption.md#s3-object-lambda) - a fourth PII angle: transforming/redacting data per-consumer at GET time, without touching the source object
