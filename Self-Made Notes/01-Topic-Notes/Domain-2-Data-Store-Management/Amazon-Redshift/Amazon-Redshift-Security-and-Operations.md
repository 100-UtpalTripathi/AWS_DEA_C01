# Amazon Redshift - Security & Operations

> Part of the [Amazon Redshift](Amazon-Redshift.md) notes.

## Security

### Security Basics

- **VPC** provides network isolation; **cluster security groups** control network access to the cluster, same pattern as RDS/Aurora - see [Amazon VPC Networking](../../Domain-4-Data-Security-and-Governance/Amazon-VPC-Networking/Amazon-VPC-Networking.md).
- **Encryption in flight**: the **JDBC driver**, enabled with **SSL**.
- **Encryption at rest**: **KMS**, or an **HSM device** (see below) you establish a trusted connection to.
- **S3 SSE support**: Redshift can read/write S3 objects encrypted with S3's **default managed key**.
- **IAM Roles for Redshift**: used to access other AWS resources (e.g. S3, KMS) - must be **referenced directly in the `COPY` or `UNLOAD` command** (the alternative is pasting raw access key/secret key credentials into the command, which is both less secure and not the preferred pattern).

> **Exam tip:** `COPY`/`UNLOAD` needing to reach S3 -> attach an **IAM Role to the Redshift cluster** and reference it in the command - avoid embedding access keys in SQL whenever a role is available.

### Hardware Security Module (HSM)

- Lets you manage your own encryption keys on dedicated hardware, instead of relying solely on AWS KMS.
- Requires a **client and server certificate** to configure a trusted connection between Redshift and the HSM.
- You **cannot** convert an unencrypted cluster to HSM-encrypted in place - you must create a new encrypted cluster and move the data into it.

### Access Privileges

- Managed with standard SQL **GRANT** / **REVOKE** commands.

```sql
GRANT SELECT ON TABLE foo TO bob;
REVOKE SELECT ON TABLE foo FROM bob;

-- Grant to a group instead of an individual user:
GRANT SELECT, INSERT ON TABLE sales TO GROUP analysts;
```

### Row-Level Security (RLS) + Federated Login

- **Row-Level Security (RLS)** - a database-engine feature that restricts which **rows** a query can see/modify based on who's running it, enforced inside the database itself (not in application code). Redshift supports RLS as a built-in, warehouse-level feature (RLS policies on tables) - the same security outcome as PostgreSQL's native row-security policies, via a different underlying implementation.
- Commonly paired with **Amazon Cognito** for authentication, including federated sign-in via **Login with Amazon (LWA)** or other identity providers - Cognito verifies *who* the user is, while the RLS policy filters rows by that identity (e.g. `WHERE seller_id = current_user`).

> **Example:** a retail dashboard where each seller should only see their own orders - an RLS policy filters `orders` rows by `seller_id = current_user`, while Cognito (federated to Login with Amazon) handles verifying "who is `current_user`" in the first place.

> **Exam tip:** "RLS + sign in with an Amazon.com account" -> **Redshift (native RLS) + Cognito**, or **RDS/Aurora PostgreSQL (native Postgres RLS via `CREATE POLICY`) + Cognito** - both are valid, AWS-documented database + auth combos for this pattern. Cognito User Pools authenticate the user and issue tokens; Cognito Identity Pools exchange that login (including Login with Amazon) for temporary AWS credentials - don't confuse the two when a question asks specifically which piece does what.

## Redshift Data API

A **secure HTTP endpoint** for running SQL statements against a Redshift cluster (provisioned or serverless) - without managing a persistent database connection.

**Key properties:**

- Supports individual queries or **batch** queries.
- **Asynchronous** - you submit a statement, then poll/retrieve results separately.
- **No drivers needed**, no connection pooling to manage.
- **Passwords are never sent via the API** - authentication uses AWS Secrets Manager or temporary IAM credentials.
- Callable from any **AWS SDK**: C++, Go, Java, JavaScript, .NET, Node.js, PHP, Python, Ruby.
- All calls are captured in **AWS CloudTrail**.

**Other use cases:**

- Application integration via REST endpoints.
- **ETL orchestration with AWS Step Functions** - serverless, event-driven ETL workflows.
- Direct access from **Amazon SageMaker notebooks**.
- Triggering from **Amazon EventBridge** (set `WithEvent=true` to stream events from the application into Lambda).
- Scheduling Data API operations on a timer.

> **Exam tip:** "Run SQL against Redshift from a Lambda function or Step Functions workflow, without managing JDBC connections or storing a password" -> **Redshift Data API**.

### Data API Limits (Finer Points)

| Limit | Value |
|---|---|
| Max query duration | 24 hours |
| Max active queries | 500 |
| Max query result size (gzipped) | 100 MB |
| Result retention time | 24 hours |
| Max query statement size | 100 KB |
| Max packet size per row | 64 KB |
| Client token retention time | 8 hours |
| `ExecuteStatement` throughput | 30 TPS (per API, varies by call) |

- Key API calls: `ExecuteStatement`, `BatchExecuteStatement`, `DescribeStatement`, `DescribeTable`, `GetStatementResult`, `CancelStatement`.
- Users need the **same IAM role or permissions** to operate on a given statement as whoever created it.
- The cluster **must be in a VPC**.

## Transaction Locking (LOCK Command)

Redshift normally lets queries read a table **while** it's being loaded/modified - readers just see the latest **committed snapshot**. That's fine for most workloads, but an ETL job running several DELETE/INSERT statements that each commit independently can let a reader see a genuinely half-finished intermediate state as real, committed data.

- Redshift's `LOCK` command (confirmed via docs.aws.amazon.com/redshift/latest/dg/r_LOCK.html) has **only one mode** - it always obtains a table-level lock in **`ACCESS EXCLUSIVE`** mode, blocking **both reads and writes** from every other session. Unlike full PostgreSQL (which offers several lock modes, e.g. `ACCESS SHARE`, `ROW EXCLUSIVE`), there's no "shared/read-only" option.
- Only meaningful inside a transaction block; views can't be locked; released automatically at `COMMIT`/`ROLLBACK` - there's no manual `UNLOCK`.

```sql
BEGIN;
LOCK TABLE fact_revenue, fact_expenses;
DELETE FROM fact_revenue WHERE ...;
INSERT INTO fact_revenue ...;
DELETE FROM fact_expenses WHERE ...;
INSERT INTO fact_expenses ...;
COMMIT;
```

Any dashboard query against either table during this window simply **waits** until `COMMIT`, then sees the fully-rebuilt data - never a half-finished state.

### Deadlock-Avoidance Rules

1. Lock **every** table the transaction touches, including ones it only *reads* inside that transaction.
2. Lock tables in the **same order every time**, regardless of which order the DML operations happen in.
3. Take all locks **at the very start** of the transaction, before any operations.

Violating any of these - e.g. two concurrent transactions locking table A then B, and table B then A - is the textbook Redshift deadlock.

> Because Redshift's `LOCK` has no read-only mode, locking a table blocks *everyone*, including read-only dashboard queries - scope locks to only the tables actually being rebuilt, and hold them for the shortest practical window.

### Alternative: Staging-Table-and-Swap

For a rebuild that runs for hours, even a brief exclusive lock can be unacceptable. Build the new data in a separate staging table, then atomically rename/swap it in - avoids locking the live table for the whole rebuild duration, at the cost of temporary double storage and more pipeline complexity.

> **Exam tip:** "ETL runs multiple statements, dashboards must never see partial/intermediate data, keep the fix simple (SQL-only, no new services)" -> wrap it in a transaction + `LOCK TABLE` the affected tables, commit at the end. "Rebuild takes hours and even brief locking is unacceptable" -> staging-table-and-swap instead.

## System Tables and Views

Redshift exposes operational metadata through several families of system tables/views - useful for troubleshooting slow queries, auditing, and capacity planning. The prefix itself tells you the category:

| Family | Contains |
|---|---|
| **STL_** | **Log** tables, generated from Redshift's internal logs, persisted to disk - real history over time |
| **STV_** | **Virtual/transient** tables - a snapshot of current in-memory cluster state, not persisted, resets on restart, not reliable for history |
| **SVL_** | **Views** joining multiple STL log tables together for convenience |
| **SVV_** | **Views** joining STV tables with catalog (`PG_`) tables for convenience |
| **SYS_** | Newer, **unified monitoring views** AWS now actively recommends over the legacy STL/SVL ones for query history - easier columns, works consistently across provisioned clusters, Serverless, and concurrency scaling (the older families don't all cover Serverless/concurrency scaling the same way) |
| **SVCS_** | Query details across both the main cluster **and** the concurrency-scaling cluster |

> Many system monitoring views/tables are **provisioned-cluster only** - not all of them are available on Redshift Serverless; `SYS_` views are the ones built to work consistently across both.

### Specific Tables Worth Knowing by Name

| Table/View | Family | Use it to... |
|---|---|---|
| `STL_QUERY` | STL | Look up basic info (start/end time, query text, `aborted` flag) for every query that's run. AWS's own docs now recommend **`SYS_QUERY_HISTORY`** as the easier replacement - note `query` (STL_QUERY) and `query_id` (SYS_QUERY_HISTORY) are different ID schemes and can't be joined across the two |
| `SVL_QLOG` | SVL | Join against `STL_QUERY` for queue time vs. execution time breakdowns |
| `STL_LOAD_ERRORS` | STL | Find out **why a `COPY` load failed** - the single most common "load troubleshooting" answer |
| `STL_ALERT_EVENT_LOG` | STL | See query-optimizer **alerts** flagged during execution - e.g. missing stats, large broadcasts, nested loop joins - a direct pointer to *why* a query is slow |
| `STL_WLM_QUERY` | STL | Queue/execution time **scoped to a query's WLM service class** - "how long did this query wait/run in its queue," not a general slow-query lookup |
| `SVL_QUERY_SUMMARY` | SVL | Per-step aggregated stats for one query (`maxtime`, `avgtime`, `rows`, `is_diskbased`) across all nodes - "which *step* of this query's plan was slow." AWS recommends `SYS_QUERY_DETAIL` as its replacement |
| `SVL_QUERY_REPORT` | SVL | Same idea as `SVL_QUERY_SUMMARY` but **per-slice**, not aggregated - diagnosing *skew* across node slices within one query |
| `STL_EXPLAIN` | STL | The actual `EXPLAIN` plan (`nodeid`, `parentid`, `plannode`) for a submitted query - the query *plan/strategy*, not how long it took. Main provisioned clusters only (not concurrency scaling or Serverless); AWS recommends `SYS_QUERY_EXPLAIN` as its replacement |
| `SVV_TABLE_INFO` | SVV | Per-table health at a glance: size, `unsorted`, `stats_off` (0 = fresh stats, 100 = stale -> run `ANALYZE`), `skew_rows`/`skew_sortkey1` - the starting point for "is this table in good shape" |
| `STV_BLOCKLIST` | STV | Disk blocks (1MB each) currently used per slice/table/column - storage/vacuum investigation, not query timing. Superuser only |
| `STV_TBL_PERM` | STV | Permanent-table info (row counts, block counts per slice) across all databases - storage, not execution time |

> **Exam tip:** "execution time / identify long-running queries" -> `STL_QUERY` (or `SYS_QUERY_HISTORY`). "Which step/node was slow" -> `SVL_QUERY_SUMMARY` / `SVL_QUERY_REPORT`. "Query plan" -> `STL_EXPLAIN`. "Table has skew / stale stats" -> `SVV_TABLE_INFO`. "WLM queue wait time" -> `STL_WLM_QUERY`. "Disk blocks / vacuum" -> `STV_BLOCKLIST`. "Row/block counts per table" -> `STV_TBL_PERM`. "A `COPY` command failed and I need to know why" -> `STL_LOAD_ERRORS`.

```sql
-- Example: analyze execution time of recent queries
SELECT q.query, q.starttime, q.endtime,
       DATEDIFF(seconds, q.starttime, q.endtime) AS execution_time,
       q.aborted, qr.queue_time, qr.exec_time, qr.total_exec_time
FROM stl_query q
JOIN svl_qlog qr ON q.query = qr.query
WHERE q.starttime > (GETDATE() - INTERVAL '1 day')
ORDER BY q.starttime DESC;
```

> **Exam tip:** "Investigate why a specific query was slow, including time spent queued vs. executing" -> query **STL/SVL** views like `stl_query` and `svl_qlog`.

## Exam Tips / Gotchas

- Moving an unencrypted cluster to HSM encryption **always requires creating a new cluster** - never in place.
- The Data API removes the need for drivers/persistent connections - ideal for serverless/event-driven callers (Lambda, Step Functions, EventBridge).
- System table families are organized by purpose (STL=historical logs, STV=live snapshot, SVL=views over STL, SVV=views over STV+catalog, SYS=newer unified monitoring, SVCS=main+scaling cluster) - and **not all are available on Serverless**; `SYS_` views are the ones built to work consistently across both.
- Know these by name: **`STL_LOAD_ERRORS`** (why did a `COPY` fail), **`STL_ALERT_EVENT_LOG`** (optimizer's own explanation for a slow query), **`SVV_TABLE_INFO`** (per-table health/skew/staleness at a glance), **`STL_EXPLAIN`** (the query plan itself).
- Redshift's `LOCK` command has **no read-only mode** - it's always `ACCESS EXCLUSIVE`, blocking every other session's reads and writes. Lock every table the transaction touches, in the same order every time, at the start of the transaction, to avoid deadlocks.
- RLS + "login with Amazon.com" -> **Redshift native RLS + Cognito**, or **RDS/Aurora PostgreSQL native RLS + Cognito** - both valid combos.

## Related

- [Amazon Redshift](Amazon-Redshift.md)
- [Amazon Redshift Serverless](Amazon-Redshift-Serverless.md)
- [Data Modeling & Performance](Amazon-Redshift-Data-Modeling-and-Performance.md)
- [Data Loading & Integration](Amazon-Redshift-Data-Loading-and-Integration.md)
- [AWS KMS](../../Domain-4-Data-Security-and-Governance/AWS-KMS.md)
