# Data Validation and Profiling

> Cross-cutting concept - central to Domain 3 (Data Operations and Support: data quality) and Domain 1 (building quality checks into ETL). See also [Data Sampling Techniques](Data-Sampling-Techniques.md).

## Overview

- **Data profiling** = examining a dataset to understand its structure, content, and quality (distributions, null rates, data types, cardinality) - usually the *first* step before building transformations.
- **Data validation** = checking data against rules/expectations to catch problems automatically, often as an ongoing pipeline step (not just a one-time exploration).

Four core data quality dimensions (others exist too - validity, uniqueness, timeliness - but these four are the core set to know):

## 1. Completeness

- **Definition:** all required data is present; no essential fields/records are missing.
- **Checks:** missing values, null counts, % of populated fields.
- **Importance:** missing data silently skews aggregates and breaks downstream joins.
- **Example:** a `Rating` column has a blank value for one user/movie pair. Instead of leaving it null (which would break an average calculation), it's **imputed** using a formula like `=IF(C6="", LOOKUP(A6,F3:G4), C6)` - if the rating is missing, substitute that user's average rating computed from their other ratings; otherwise keep the actual value. This is a completeness-handling technique: impute rather than drop.
- **AWS relevance:** AWS Glue Data Quality (DQDL rule `IsComplete "column"`), Glue DataBrew missing-value profile view.

## 2. Consistency

- **Definition:** data values agree across datasets/sources and don't contradict each other.
- **Checks:** cross-field validation, comparing the same entity across different sources or time periods.
- **Importance:** inconsistent data (e.g. a customer's address differing between two systems) causes confusion and wrong conclusions when joined.
- **Example:** a movie title should refer to the same movie everywhere in the dataset - if one source calls it "Forrest Gump" and another "Forrest Gump (1994)", joins silently fail to match.
- **AWS relevance:** Glue Data Quality rule `ColumnValues "col" in ["set of valid values"]`; cross-referencing against a Glue Data Catalog "golden" reference table.

## 3. Accuracy

- **Definition:** data is correct, reliable, and represents what it's supposed to represent in the real world.
- **Checks:** comparing against trusted/authoritative sources, validating against known business rules.
- **Importance:** inaccurate data leads to false insights and bad decisions, even if the data is "complete" and "consistent".
- **Example:** a `Rating` of 11 on a 1-5 scale is complete and doesn't necessarily conflict with other fields, but it's **not accurate** - it violates the valid range for the field.
- **AWS relevance:** Glue Data Quality rule `ColumnValues "rating" between 1 and 5`.

## 4. Integrity

- **Definition:** data maintains its correctness and relationships over its lifecycle and across systems.
- **Checks:** referential integrity (e.g. foreign key checks - does every `MovieID` in the ratings table exist in the movies table?), relationship validations.
- **Importance:** ensures relationships between data elements are preserved so joins and lookups remain trustworthy over time.
- **Example:** if a movie is rated but later deleted from the master `Movies` table, the rating row becomes an orphaned foreign key - an integrity violation.
- **AWS relevance:** Glue Data Quality referential rules; RDS/Redshift foreign key constraints; Lake Formation governed tables.

## Comparison Table

| Dimension | Answers the question | Typical check | Example failure |
|---|---|---|---|
| Completeness | Is anything missing? | Null / blank counts | Rating left blank |
| Consistency | Does it agree across sources? | Cross-source/cross-field comparison | Same movie named differently in two systems |
| Accuracy | Is it actually correct? | Compare to trusted source / business rule | Rating of 11 on a 1-5 scale |
| Integrity | Are relationships preserved? | Referential/foreign-key checks | Rating points to a deleted movie |

## AWS Services for Profiling & Validation

- **AWS Glue DataBrew:** visual data profiling (column statistics, distributions, correlations, missing-value %) without writing code; good for the *profiling* half.
- **AWS Glue Data Quality:** define rules in **DQDL (Data Quality Definition Language)**, e.g. `Rules = [ IsComplete "rating", ColumnValues "rating" between 1 and 5 ]`; runs as a step inside a Glue ETL job or on a Data Catalog table; built on the open-source **Deequ** library. This is the *validation* half.

> **Exam tip:** "Profiling" (understanding the data) -> **Glue DataBrew**. "Automated rule-based quality checks in a pipeline" -> **Glue Data Quality**.
