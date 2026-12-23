# Data Sampling Techniques

> Cross-cutting data engineering concept - applies across Domain 1 (Data Ingestion and Transformation) and Domain 3 (Data Operations and Support). See also [Data Validation and Profiling](Data-Validation-and-Profiling.md) and [Data Skew and Partitioning](Data-Skew-and-Partitioning.md).

## Overview

Sampling means selecting a subset of data from a larger population to analyze, test, or process - without touching every record.

**Why it matters in data engineering:**

- Profiling huge datasets cheaply (run data quality checks on a sample instead of billions of rows)
- Testing ETL/transformation logic before running on full data
- Reducing cost/time on exploratory queries (Athena, Redshift)
- Training ML models on a representative subset

## 1. Random Sampling

- **Definition:** every record in the population has an equal chance of being selected.
- **Example:** population of 12 users numbered 1-12; pick 4 at random (e.g. users 2, 5, 8, 10) - no grouping logic, pure chance.
- **Use case:** quick sanity check of a dataset's shape/distribution before running a full Glue job, e.g. `SELECT * FROM table TABLESAMPLE BERNOULLI(5)` in Athena to preview ~5% of rows.

**Pros / Cons:**

- Pros: simple, unbiased if the population is homogeneous.
- Cons: can miss small but important subgroups (e.g. a rare error category) if the population is skewed.

## 2. Stratified Sampling

- **Definition:** divide the population into homogeneous subgroups ("strata") first, then take a random sample **within each stratum**. Guarantees every subgroup is represented proportionally.
- **Example:** 12 users split into 3 strata of 4 (by some shared characteristic, e.g. account tier). One user is randomly picked from each stratum into the final sample - so the sample always contains a mix from every group, not just whichever group got lucky in a pure random draw.
- **Use case:** validating a fraud-detection pipeline where fraudulent transactions are rare (~1% of data) - stratified sampling ensures the sample still contains enough fraud examples to test against, instead of a random sample that might pull zero.

**Pros / Cons:**

- Pros: ensures representation of every subgroup, reduces sampling error for skewed populations.
- Cons: requires knowing the strata/groups upfront; more setup than random sampling.

## 3. Other Techniques

Lower exam emphasis, but know the names:

| Technique | Definition | Example |
|---|---|---|
| Systematic Sampling | Pick every nth record from an ordered list | Sample every 10th row from a sorted transaction log |
| Cluster Sampling | Divide population into clusters, randomly select whole clusters, use all members within chosen clusters | Randomly pick 3 of 50 warehouses, then use all records from those 3 warehouses |
| Convenience Sampling | Use whatever data is easiest to access | Grabbing the most recent 1,000 rows because they're already cached |
| Judgmental (Purposive) Sampling | An expert manually selects records believed to be representative | A data analyst manually picks "typical" customer records based on domain knowledge |

## Comparison Table

| Criteria | Random | Stratified | Cluster | Systematic |
|---|---|---|---|---|
| Representation of subgroups | Not guaranteed | Guaranteed | Partial (whole clusters only) | Not guaranteed |
| Setup complexity | Low | Medium (strata must be defined) | Medium (clusters must be defined) | Low |
| Best for | Homogeneous data | Skewed/imbalanced data | Geographically/logically grouped data | Ordered/sequential data |
| Risk | Misses rare subgroups | Requires correct stratification | Clusters may not be internally representative | Hidden periodicity bias |

## AWS Services & Exam Tips

- **Amazon Athena:** `TABLESAMPLE BERNOULLI(n)` / `TABLESAMPLE SYSTEM(n)` for quick random sampling without scanning (and paying for) the full dataset.
- **AWS Glue DataBrew:** built-in sampling when profiling a dataset (first N rows, random rows) before building full transformation recipes.
- **Amazon Redshift:** `ORDER BY RANDOM() LIMIT n` pattern for ad-hoc random sampling (expensive on large tables - use sparingly).
- **Amazon EMR / Spark:** `.sample(withReplacement, fraction, seed)` DataFrame method for random/stratified sampling at scale.

> **Exam tip:** if a question emphasizes needing every subgroup/category represented in a sample (especially rare classes), the answer is **stratified sampling**, not plain random sampling.
