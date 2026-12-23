# SQL Joins and Query Patterns

> Cross-cutting concept - scenario-based SQL questions (joins, window functions, CTEs) show up against both **Amazon Athena** (Presto/Trino dialect) and **Amazon Redshift** (PostgreSQL-derived dialect) on the exam. The underlying SQL concepts are identical across both engines; only minor syntax details differ.

## Overview

Exam questions rarely ask "what does `INNER JOIN` mean" directly - they describe a scenario (missing records, duplicate rows, "latest record per group," two tables that should match on a key) and expect you to recognize which join/query pattern solves it. This note covers the patterns, not just the syntax.

## The Core Join Types

| Join | Returns | Typical use |
|---|---|---|
| **INNER JOIN** | Only rows with a match in **both** tables | "Show me orders that have a matching customer record" |
| **LEFT (OUTER) JOIN** | All rows from the left table, matched rows from the right (NULLs where there's no match) | "Show me every customer, and their orders if they have any" |
| **RIGHT (OUTER) JOIN** | All rows from the right table, matched rows from the left (NULLs where there's no match) | Same as LEFT JOIN with the tables swapped - rarely used in practice since it reads less naturally; most style guides prefer rewriting as a LEFT JOIN |
| **FULL (OUTER) JOIN** | All rows from **both** tables, matching where possible, NULLs on whichever side has no match | "Show me every customer and every order, matched where possible, even orphaned records on either side" |

```sql
-- INNER JOIN: only customers who have placed at least one order
SELECT c.customer_id, o.order_id
FROM customers c
INNER JOIN orders o ON c.customer_id = o.customer_id;

-- LEFT JOIN: every customer, including those with zero orders
SELECT c.customer_id, o.order_id
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id;

-- FULL OUTER JOIN: every customer AND every order, matched where possible
SELECT c.customer_id, o.order_id
FROM customers c
FULL OUTER JOIN orders o ON c.customer_id = o.customer_id;
```

> **Exam tip:** "list every row from table A regardless of whether it has a match in B" -> **LEFT JOIN** (A on the left). "only rows present in both" -> **INNER JOIN**. "every row from both sides, matched where possible" -> **FULL OUTER JOIN**. A scenario asking for "customers with no orders" is a LEFT JOIN **plus a filter** - see Anti-Joins below, not a plain LEFT JOIN by itself.

## Self-Joins

A table joined to itself, using table aliases to distinguish the two "copies." Common uses:

- **Finding duplicates**: join a table to itself on the business key, keep pairs where the surrogate/primary key differs.
- **Hierarchical data**: an `employees` table with a `manager_id` column that points back to another row in the same table (an employee's manager).

```sql
-- Each employee alongside their manager's name, from the same table
SELECT e.employee_name, m.employee_name AS manager_name
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.employee_id;
```

> **Exam tip:** "a table has a column that references another row in that same table" (manager_id, parent_category_id, previous_version_id) -> **self-join**, usually a LEFT JOIN so top-level rows with no parent still appear.

## Anti-Joins: "Find Rows in A With No Match in B"

This is one of the most common scenario-based traps on the exam - there are three ways to write it, and **they are not equally safe**.

| Pattern | Safe with NULLs on the right-hand column? | Notes |
|---|---|---|
| `WHERE NOT EXISTS (SELECT 1 FROM b WHERE b.key = a.key)` | **Yes** | The generally recommended pattern - correct regardless of NULLs, and most query optimizers handle it efficiently |
| `LEFT JOIN b ON a.key = b.key WHERE b.key IS NULL` | **Yes** | Equivalent to `NOT EXISTS` in result and performance characteristics; a matter of style which one you reach for |
| `WHERE a.key NOT IN (SELECT b.key FROM b)` | **No - classic trap** | If the subquery's result set contains even **one NULL**, `NOT IN` returns **zero rows**, silently, for the entire outer query - NULL makes every `<> NULL` comparison unknown rather than true, and `NOT IN` requires all comparisons to evaluate true |

```sql
-- Safe: customers with no orders
SELECT c.customer_id
FROM customers c
WHERE NOT EXISTS (
  SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id
);

-- Equivalent, same safety:
SELECT c.customer_id
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
WHERE o.customer_id IS NULL;

-- DANGEROUS if orders.customer_id can ever be NULL:
SELECT c.customer_id
FROM customers c
WHERE c.customer_id NOT IN (SELECT customer_id FROM orders);
```

> **Exam tip:** "find rows in A with no matching row in B" -> `NOT EXISTS` or `LEFT JOIN ... WHERE ... IS NULL`. If the question's correct answer is `NOT IN` on a column that could contain NULLs, treat that as a red flag in the question's own example, not a pattern to copy - the safe, exam-correct default is `NOT EXISTS`.

## Semi-Joins: "Find Rows in A That Have a Match in B, Without Duplicating A's Rows"

A plain `INNER JOIN` on a one-to-many relationship **duplicates** the left table's rows once per match on the right - not always what you want when you only care "does a match exist," not the matched values themselves.

```sql
-- WRONG for "which customers have placed any order" if you only want one row per customer:
-- duplicates each customer row once per order they have
SELECT c.customer_id FROM customers c
INNER JOIN orders o ON c.customer_id = o.customer_id;

-- Correct: EXISTS / IN as a semi-join - one row per customer, no duplication
SELECT c.customer_id FROM customers c
WHERE EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id);

SELECT c.customer_id FROM customers c
WHERE c.customer_id IN (SELECT customer_id FROM orders);
```

> **Exam tip:** "check whether a related row exists, but don't want the left table's rows duplicated per match" -> `EXISTS`/`IN` (a semi-join), not an `INNER JOIN` you then have to `DISTINCT` afterward. Unlike `NOT IN`, plain `IN` is NULL-safe for this direction (NULLs in the subquery just never match, they don't poison the whole result).

## Window Functions: "Nth / Latest / Top-Per-Group" Patterns

Window functions compute a value across a set of rows **related to the current row** (a "window"), without collapsing them into a single output row the way `GROUP BY` does - the exact tool for "scenario asks for the latest/top/Nth row per group."

| Function | Behavior on ties |
|---|---|
| **`ROW_NUMBER()`** | Assigns a unique, sequential number per partition - ties are broken arbitrarily (by whatever `ORDER BY` tiebreak exists), never repeats a number |
| **`RANK()`** | Ties get the **same** rank; the next rank **skips** (1, 1, 3, 4...) |
| **`DENSE_RANK()`** | Ties get the **same** rank; the next rank does **not** skip (1, 1, 2, 3...) |

```sql
-- The most recent order per customer
SELECT customer_id, order_id, order_date
FROM (
  SELECT
    customer_id, order_id, order_date,
    ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY order_date DESC) AS rn
  FROM orders
) ranked
WHERE rn = 1;

-- Top 3 highest-value orders per region, ties included
SELECT region, order_id, order_total
FROM (
  SELECT
    region, order_id, order_total,
    RANK() OVER (PARTITION BY region ORDER BY order_total DESC) AS rnk
  FROM orders
) ranked
WHERE rnk <= 3;
```

> **Exam tip:** "find the latest/most-recent/highest/Nth record per group" -> a window function (`ROW_NUMBER`/`RANK`/`DENSE_RANK`) with `PARTITION BY` the grouping column and `ORDER BY` the tiebreak column, wrapped in an outer query that filters the rank. A plain `GROUP BY` with `MAX()` only gets you the max **value**, not the rest of that row's columns, without an extra self-join - window functions avoid that extra join entirely.

## CTEs (`WITH ...`)

```sql
WITH recent_orders AS (
  SELECT * FROM orders WHERE order_date >= CURRENT_DATE - INTERVAL '30' DAY
)
SELECT customer_id, COUNT(*) FROM recent_orders GROUP BY customer_id;
```

- A CTE is **named, readable query scaffolding** - it does not imply the result is computed once and cached. In most engines (including Athena/Trino and Redshift), a CTE referenced multiple times in the outer query may be **re-evaluated each time it's referenced**, not materialized automatically.
- Contrast with a **temp table**: a temp table's result is computed once and physically persisted for the session - genuinely cheaper to reference repeatedly for an expensive computation, at the cost of an explicit create/drop lifecycle.

> **Exam tip:** "break a complex query into named, readable steps" -> CTE. "the same expensive subquery is referenced multiple times and recomputation cost matters" -> a **temp table** (or a materialized view, on engines that support one) is the actual performance answer - don't assume a CTE is free reuse just because it looks like a stored result.

## Exam Tips / Gotchas

- "List every row from A, matched or not" -> **LEFT JOIN** (A on the left). "Only matched rows" -> **INNER JOIN**. "Every row from both" -> **FULL OUTER JOIN**.
- "A table references another row in itself" -> **self-join**.
- "Rows in A with no match in B" -> `NOT EXISTS` or `LEFT JOIN ... IS NULL` - **never `NOT IN`** if the right-hand column can contain NULLs, since `NOT IN` silently returns zero rows in that case.
- "Does a match exist, without duplicating rows" -> `EXISTS`/`IN` (semi-join), not a plain `INNER JOIN`.
- "Latest/top/Nth row per group" -> a window function (`ROW_NUMBER`/`RANK`/`DENSE_RANK`) with `PARTITION BY` + `ORDER BY`, not a bare `GROUP BY`/`MAX()`.
- A CTE is a readability tool, not an automatic materialization/cache - re-evaluated per reference on most engines unless the engine specifically materializes it.

## Related

- [Amazon Athena](../01-Topic-Notes/Domain-3-Data-Operations-and-Support/Amazon-Athena/Amazon-Athena.md) - join-order tuning (build side vs. probe side) on Athena's Presto/Trino engine
- [Amazon Redshift - Data Modeling and Performance](../01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-Redshift/Amazon-Redshift-Data-Modeling-and-Performance.md) - distribution styles and sort keys directly affect how expensive these join patterns are at scale
- [Data Skew and Partitioning Strategies](Data-Skew-and-Partitioning.md) - a skewed join key turns any of these patterns into a performance problem regardless of which one you pick
