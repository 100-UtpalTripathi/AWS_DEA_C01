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

## System Tables and Views

Redshift exposes operational metadata through several families of system tables/views - useful for troubleshooting slow queries, auditing, and capacity planning.

| Family | Contains |
|---|---|
| **SYS views** | Query and workload usage monitoring (works for both provisioned and serverless, where applicable) |
| **STV tables** | Transient data - a snapshot of current system state |
| **SVV views** | Metadata about database objects, built on top of STV tables |
| **STL views** | Historical data, generated from logs persisted to disk |
| **SVCS views** | Query details across both the main cluster **and** the concurrency scaling cluster |
| **SVL views** | Query details for the **main cluster only** |

> Many system monitoring views/tables are **provisioned-cluster only** - not all of them are available on Redshift Serverless.

### Specific Tables Worth Knowing by Name

| Table/View | Family | Use it to... |
|---|---|---|
| `STL_QUERY` | STL | Look up basic info (start/end time, query text) for every query that's run |
| `SVL_QLOG` | SVL | Join against `STL_QUERY` for queue time vs. execution time breakdowns |
| `STL_LOAD_ERRORS` | STL | Find out **why a `COPY` load failed** - the single most common "load troubleshooting" answer |
| `STL_ALERT_EVENT_LOG` | STL | See query-optimizer **alerts** flagged during execution - e.g. missing stats, large broadcasts, nested loop joins - a direct pointer to *why* a query is slow |
| `SVV_TABLE_INFO` | SVV | Per-table health at a glance: size, skew, stats staleness, unsorted percentage - the starting point for "is this table in good shape" |

> **Exam tip:** "a `COPY` command failed and I need to know why" -> **`STL_LOAD_ERRORS`**. "a query is slow and I want the optimizer's own explanation of why" -> **`STL_ALERT_EVENT_LOG`**. "check whether a table needs a `VACUUM`/`ANALYZE`, or has distribution skew" -> **`SVV_TABLE_INFO`**.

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
- System table families are organized by purpose (SYS=monitoring, STV=live snapshot, SVV=metadata, STL=historical logs, SVCS=main+scaling cluster, SVL=main cluster only) - and **not all are available on Serverless**.
- Know these three by name: **`STL_LOAD_ERRORS`** (why did a `COPY` fail), **`STL_ALERT_EVENT_LOG`** (optimizer's own explanation for a slow query), **`SVV_TABLE_INFO`** (per-table health/skew/staleness at a glance).

## Related

- [Amazon Redshift](Amazon-Redshift.md)
- [Amazon Redshift Serverless](Amazon-Redshift-Serverless.md)
- [AWS KMS](../../Domain-4-Data-Security-and-Governance/AWS-KMS.md)
