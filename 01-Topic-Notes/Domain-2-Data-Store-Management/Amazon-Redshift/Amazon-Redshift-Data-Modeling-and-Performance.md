# Amazon Redshift - Data Modeling & Performance

> Part of the [Amazon Redshift](Amazon-Redshift.md) notes. Sort key content cross-checked against current AWS documentation - it's one of the most heavily tested Redshift topics and wasn't covered in the source slide deck at all.

## Distribution Styles

Controls **which compute node/slice** a row physically lands on. Picking the right style is the single biggest lever for avoiding expensive cross-node data movement during joins.

### AUTO (default)

- Redshift decides for you, based on the size of the table.
- Small tables get `ALL`-like behavior; larger tables get `EVEN`-like behavior, automatically, and Redshift can change its mind as the table grows (no fixed row-count threshold is documented).
- Monitor what AUTO is doing (or considering) via `SVV_ALTER_TABLE_RECOMMENDATIONS` and `SVL_AUTO_WORKER_ACTION`.

```sql
CREATE TABLE sales (
  sale_id    BIGINT,
  product_id INT,
  amount     DECIMAL(10,2)
) DISTSTYLE AUTO;
```

### EVEN

- Rows are distributed across all slices in **round-robin** fashion, regardless of data values.
- Good when a table is **not** frequently joined, or when no single column is an obvious join key.

```sql
CREATE TABLE event_log (
  event_id   BIGINT,
  event_type VARCHAR(50),
  payload    VARCHAR(MAX)
) DISTSTYLE EVEN;
```

### KEY

- Rows are distributed based on the **hashed value of one column** (the distribution key).
- Rows sharing the same key value land on the **same slice** - critical for making joins on that key fast, since matching rows don't need to be shuffled across the network at query time.

```sql
CREATE TABLE orders (
  order_id    BIGINT,
  customer_id INT,
  order_date  DATE
) DISTSTYLE KEY DISTKEY (customer_id);
```

> **Example scenario:** `orders` and `customers` are both distributed by `customer_id`. A join between them never needs to move rows between nodes - matching rows are already co-located. If `orders` were distributed by `order_id` instead, every join against `customers` would require a full network shuffle.

### ALL

- The **entire table** is copied to **every node**.
- Ideal for small, frequently-joined **dimension tables** (e.g. a `countries` lookup table) - every node already has a local copy, so no shuffling is ever needed to join against it.
- Bad for large tables - wastes storage and slows down writes (every node must be updated).

```sql
CREATE TABLE countries (
  country_code CHAR(2),
  country_name VARCHAR(100)
) DISTSTYLE ALL;
```

> **Exam tip:** small, frequently-joined dimension table -> `ALL`. Large fact table joined on a specific column -> `KEY` on that column. No clear join pattern -> `EVEN` or `AUTO`.

## Sort Keys

When you create a table, you can define one or more columns as **sort keys**. Rows are physically stored on disk in that sorted order, and Redshift tracks the min/max value per 1MB block so it can **skip blocks entirely** for range-restricted queries.

> **Example:** a table holds 5 years of data sorted by `date`, and a query filters to a 1-month range. Because the data is sorted, Redshift can skip scanning up to ~98% of the disk blocks - it only touches the blocks whose min/max date range overlaps the filter.

### Compound Sort Key (default)

- Columns are weighted in the order listed - most efficient when a query's filter uses a **prefix** (a leading subset) of the sort key columns, in order.
- **Recommended when the table is updated regularly** (INSERT/UPDATE/DELETE), since compound sort keys are cheaper to maintain.

```sql
CREATE TABLE sales (
  sale_date  DATE,
  region     VARCHAR(20),
  product_id INT,
  amount     DECIMAL(10,2)
) COMPOUND SORTKEY (sale_date, region);
```

A filter on `sale_date` alone, or on `sale_date AND region` together, benefits fully. A filter on `region` alone (skipping `sale_date`) gets little to no benefit, since `region` isn't the leading column.

### Interleaved Sort Key

- Gives **equal weight** to each column (up to **8 columns max**), so a query can filter on *any* subset of the sort key columns, in *any* order, and still benefit.
- More expensive to maintain: `VACUUM REINDEX` (required periodically for interleaved tables) takes significantly longer than a normal `VACUUM`, since it has to re-analyze the interleaved distribution.

```sql
CREATE TABLE sales (
  sale_date  DATE,
  region     VARCHAR(20),
  product_id INT,
  amount     DECIMAL(10,2)
) INTERLEAVED SORTKEY (sale_date, region, product_id);
```

Here, a filter on just `region`, or just `product_id`, or any combination, benefits roughly equally - unlike the compound version above.

### SORTKEY AUTO (current AWS recommendation)

```sql
CREATE TABLE sales (...) SORTKEY AUTO;
```

- Lets Redshift's **automatic table optimization** choose and adjust the sort key for you over time, based on actual query patterns.
- This is now AWS's recommended default - manually choosing compound vs. interleaved is still testable/useful to understand, but `AUTO` is the practical starting point for new tables.

### Compound vs. Interleaved - Comparison

| Criteria | Compound | Interleaved |
|---|---|---|
| Best for | Filters that use a **prefix** of the sort columns, in order | Filters on **any subset** of sort columns, in any order |
| Max columns | No hard limit | **8 columns max** |
| Write/maintenance cost | Lower - cheaper to keep sorted after inserts/updates/deletes | Higher - `VACUUM REINDEX` is slow |
| Default | **Yes** | No |

> **Exam tip:** "Queries always filter on the same leading column(s), table is updated frequently" -> **Compound**. "Queries filter on different columns unpredictably, table is mostly static" -> **Interleaved**. When in doubt, or for a new table -> **`SORTKEY AUTO`**.

## Compression (Encoding)

- Redshift automatically analyzes data being loaded via `COPY` and selects an optimal compression (encoding) scheme per column - you rarely need to set this manually.
- Columnar storage + compression together are a major reason Redshift scans so much less data than a row-based warehouse for the same query.

### ANALYZE COMPRESSION

- A command that examines an **existing, already-populated table** and recommends the optimal compression encoding **per column**, based on the actual data.
- Different from the automatic encoding selection above: that happens **once, at initial load time** via `COPY`; `ANALYZE COMPRESSION` is something you run **manually, later**, against a table that may already have the wrong encoding (e.g. created without `COPY`'s auto-selection, or data patterns have since changed).
- Takes an **exclusive table lock** while running - run it during a maintenance window, not against a live, heavily-queried table.

```sql
ANALYZE COMPRESSION sales;
```

> **Exam tip:** "a table's columns seem to be using suboptimal compression and it wasn't loaded via `COPY`'s auto-detection" -> run **`ANALYZE COMPRESSION`** to get per-column recommendations, then recreate the table with the suggested encodings. Don't confuse this with the plain `ANALYZE` command, which updates query-planner statistics, not compression encodings.

## ANALYZE Command

Separate from `ANALYZE COMPRESSION` above - plain `ANALYZE` updates the **table statistics** the query planner uses (join order, scan strategy), not compression encodings.

- Redshift **auto-analyzes in the background by default** - manual `ANALYZE` is mainly for forcing it right after a big bulk load, rather than waiting for the automatic threshold.
- Default auto-analyze threshold: **≥10% of rows changed** (`analyze_threshold_percent`).

```sql
ANALYZE sales;
```

> **Exam tip:** query suddenly slow after a big load, and you suspect stale planner stats -> check `SVV_TABLE_INFO` for `stats_off` (0 = fresh, 100 = stale), then run `ANALYZE` before assuming it's a distribution- or sort-key problem. For a deeper query-performance investigation (which queries ran long, which step was slow, the query plan itself), see the system-tables breakdown in [Security & Operations](Amazon-Redshift-Security-and-Operations.md#system-tables-and-views).

## VACUUM Command

Deletes in Redshift don't immediately reclaim disk space, and new inserts don't automatically maintain sort order - `VACUUM` fixes both. Redshift already **auto-vacuums in the background by default** (a background "VACUUM DELETE" runs automatically) - manual VACUUM is mostly for forcing it after a big bulk load/delete, or targeting a specific problem right now.

| Variant | What it does |
|---|---|
| `VACUUM FULL` | Reclaims space from deleted rows **and** restores sort order (the full job) |
| `VACUUM DELETE ONLY` | Reclaims space from deleted rows; **skips re-sorting** |
| `VACUUM SORT ONLY` | Restores sort order; **does NOT reclaim space** |
| `VACUUM REINDEX` | Re-analyzes the distribution of **interleaved** sort key columns, then runs a full `VACUUM` |

```sql
VACUUM FULL sales;
VACUUM DELETE ONLY sales;
VACUUM SORT ONLY sales;
VACUUM REINDEX sales;   -- only meaningful for interleaved sort keys
```

> **Exam tip:** heavy DELETE/UPDATE activity and disk space isn't being reclaimed -> run `VACUUM` (or `VACUUM DELETE ONLY` if you don't need re-sorting right now). Using an interleaved sort key and query performance has degraded -> `VACUUM REINDEX`.

## Related

- [Data Loading & Integration](Amazon-Redshift-Data-Loading-and-Integration.md)
- [Workload Management & Scaling](Amazon-Redshift-Workload-Management-and-Scaling.md)
- [Security & Operations](Amazon-Redshift-Security-and-Operations.md) - system tables/views for query-performance troubleshooting, Row-Level Security, LOCK
