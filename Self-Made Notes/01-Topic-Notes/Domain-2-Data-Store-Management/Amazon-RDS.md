# Amazon RDS

## Overview

- Hosted **relational** database service - AWS manages the underlying infrastructure, patching, and backups.
- Supported engines:
  - Amazon Aurora (see dedicated note)
  - MySQL
  - PostgreSQL
  - MariaDB
  - Oracle
  - SQL Server
- **Not designed for "big data"** workloads.

> **Exam angle:** RDS often appears as the example of *what not to use* for massive-scale analytics, or in the context of **migrating from RDS to Redshift** once a relational database becomes an analytics bottleneck.

## ACID Compliance

RDS databases are fully ACID-compliant:

- **Atomicity** - a transaction either completes fully, or not at all.
- **Consistency** - a transaction brings the database from one valid state to another.
- **Isolation** - concurrent transactions don't interfere with each other.
- **Durability** - once committed, a transaction's effects survive even a crash.

> This is the core differentiator vs. NoSQL options like DynamoDB, which trade strict ACID guarantees for horizontal scale and schema flexibility.

## Multi-AZ vs. Read Replicas

The single most commonly tested RDS topic - these solve **different problems** and are frequently confused.

| Criteria | Multi-AZ | Read Replica |
|---|---|---|
| Purpose | High availability / disaster recovery | Read scaling / performance |
| Replication | **Synchronous** | **Asynchronous** |
| Serves read traffic? | Only with the newer **Multi-AZ DB cluster** option (2 standbys) - **not** with the classic single-standby **Multi-AZ DB instance** | Yes - that's the whole point |
| Failover | Automatic | Not automatic - you manually promote it |
| Location | Same Region, different AZ | Same Region, cross-Region, or even cross-account |
| Max count | 1 standby (instance) or 2 standbys (cluster) | Up to 5 (standard RDS); Aurora supports up to 15 |

### Multi-AZ DB Instance Deployment (classic, 1 standby)

- One standby instance in a different AZ, replicated **synchronously**.
- The standby does **not** serve read traffic - it exists purely for failover.
- Automatic failover on instance failure, AZ outage, or maintenance.
- The DB endpoint doesn't change during failover - your app just reconnects via DNS, no reconfiguration needed.

### Multi-AZ DB Cluster Deployment (newer, 2 standbys)

- Three total instances across three AZs: one writer, two readable standbys.
- Standbys **can serve read traffic**, unlike the classic single-standby option.
- Faster failover than the classic deployment, since standbys are already running and already readable.

### Read Replicas

- Used purely for **read scaling**, not HA - though one can be manually promoted to a standalone primary in a DR scenario.
- Source DB must have automated backups enabled before you can create a read replica.
- A Read Replica can itself be deployed as Multi-AZ.

> **Exam tip:** Multi-AZ = HA/DR (synchronous, standby, automatic failover). Read Replica = scaling (asynchronous, can lag, manual promotion).

## Storage Types

| Type | Best For |
|---|---|
| **General Purpose SSD (gp2/gp3)** | Default choice for most workloads - balanced cost/performance |
| **Provisioned IOPS SSD (io1/io2)** | I/O-intensive workloads needing consistent, low-latency, high-throughput storage (large production databases) |
| **Magnetic** (legacy, previous generation) | Not recommended for new instances - kept only for backward compatibility |

## Backups

### Automated Backups

- Taken daily during your configured backup window; captures the **entire instance**, not individual databases.
- Enables **Point-in-Time Recovery (PITR)** to any moment within the retention window (1-35 days).
- Stored in S3.
- First backup is a full snapshot; subsequent backups are **incremental**.
- Restoring **always creates a brand-new DB instance** - you never restore in place.

### Manual DB Snapshots

- User-initiated; persist until you explicitly delete them (not tied to the retention window).
- Up to **100 manual snapshots per Region**.
- Can be copied across Regions/accounts, and shared with other accounts.

> **Exam tip:** need to recover to an exact moment in time -> automated backups + PITR. Need an indefinitely-retained backup (e.g. before a risky migration) -> manual snapshot.

## RDS Proxy

- A fully managed **connection pooler** sitting between your application and RDS/Aurora.
- Problems it solves:
  - **Connection storms** from serverless/Lambda apps opening a new DB connection per invocation.
  - **Slow failover** - RDS Proxy keeps connections open and transparently redirects them to the new primary, cutting failover impact on the app.
- Pools and reuses database connections instead of opening a new one per request.
- Enforces IAM authentication for clients; can use **Secrets Manager** for the underlying DB credentials.
- Must live in the **same VPC** as the database, and can only be associated with the **writer** instance - not a read replica directly.

> **Exam tip:** "Serverless/Lambda app overwhelming RDS with connections" -> **RDS Proxy**.

## Using the LOCK Command

- Relational databases implicitly lock tables/rows to prevent two writes (or a read during an in-progress write) from conflicting.
- You can also lock explicitly:
  - **Shared Lock** (`FOR SHARE`) - allows reads, blocks writes; multiple transactions can hold it at once.
  - **Exclusive Lock** (`FOR UPDATE`) - blocks all reads and writes by other transactions; only one transaction can hold it.

```sql
LOCK TABLES employees WRITE;  -- locks the entire table for writes
UNLOCK TABLES;                -- releases it

SELECT * FROM employees WHERE department='Finance' FOR SHARE;   -- shared lock
SELECT * FROM employees WHERE employee_id=123 FOR UPDATE;        -- exclusive lock
```

> Redshift also supports a `LOCK` command for the same purpose. Always make sure a transaction holding a lock completes - an incomplete transaction holding a lock can cause a **deadlock**.

## Operational Best Practices

- Use **CloudWatch** to monitor memory, CPU, storage, and replica lag.
- Schedule automated backups during a period of naturally low write IOPS.
- Slow recovery after failure usually means insufficient I/O:
  - Move to a DB instance class with more I/O capacity.
  - Move to General Purpose or Provisioned IOPS storage.
- Set your application's DNS TTL for the DB endpoint to **30 seconds or less**, so failover is picked up quickly.
- **Test failover** before you actually need it.
- Provision enough RAM to hold your entire "working set" of frequently accessed data/indexes.
  - If `ReadIOPS` stays small and stable, that's a good sign your working set fits comfortably in memory.
- If the database sits behind an API, use **Amazon API Gateway** rate limiting to protect it from traffic spikes.

## Query Optimization

- Use **indexes** to speed up `SELECT` statements.
- Use `EXPLAIN` plans to identify which indexes you actually need.
- Avoid full table scans.
- Run `ANALYZE TABLE` periodically to keep the query planner's statistics fresh.
- Simplify `WHERE` clauses.
- Apply engine-specific optimizations (below).

## Engine-Specific Tuning Notes

**MySQL / MariaDB:**

- Keep tables well under 16 TB, ideally under 100 GB.
- Have enough RAM to hold the indexes of actively-used tables.
- Try to keep the table count under 10,000.
- Use the **InnoDB** storage engine.

**PostgreSQL:**

- When bulk-loading data: temporarily disable backups and Multi-AZ, tune `maintenance_work_mem` / `max_wal_size` / `checkpoint_timeout`, disable `synchronous_commit` and `autovacuum`, and make sure tables stay logged.
- Under normal operation, keep `autovacuum` enabled.

**SQL Server:**

- Use RDS DB Events to monitor failovers.
- Do **not** enable simple recovery mode, offline mode, or read-only mode - each one **breaks Multi-AZ**.
- Deploy into all AZs.

**Oracle:**

- "Its own beast" - distinct licensing/edition considerations generally outside typical exam depth.

## Security

- **VPC** provides network isolation; **Security Groups** control network access to DB instances - see [Amazon VPC Networking](../Domain-4-Data-Security-and-Governance/Amazon-VPC-Networking/Amazon-VPC-Networking.md).
- **Encryption at rest** via **KMS**; **encryption in flight** via **SSL**.
- **IAM policies** protect the RDS **API** (creating/modifying/deleting instances) - separate from authenticating to the database itself.
- **IAM database authentication** - generates a short-lived auth token instead of a password; supported by **PostgreSQL, MySQL, and MariaDB**.
  - You still **manage user permissions within the database itself** - IAM auth replaces the *password*, not the database's own grant system.
- **MSSQL Server and Oracle** support **TDE (Transparent Data Encryption)** instead, at the engine level.

> **Exam tip:** see [AWS Secrets Manager - Secrets Manager vs. IAM Database Authentication](../Domain-4-Data-Security-and-Governance/AWS-Secrets-Manager.md#secrets-manager-vs-iam-database-authentication---two-ways-to-avoid-hardcoded-db-passwords) for the full comparison between these two ways of avoiding a hardcoded DB password.

## Exam Tips / Gotchas

- RDS is "not for big data" - a question describing huge-scale analytics, or migrating away from a relational bottleneck, usually points to **Redshift**, not RDS.
- Multi-AZ solves HA; Read Replicas solve read scaling - don't conflate them.
- Restoring any RDS backup or snapshot **always creates a new instance**.
- SQL Server Multi-AZ breaks if you enable simple recovery / offline / read-only mode.
- Lambda/serverless app overwhelming RDS with connections -> **RDS Proxy**.

## Related

- [Amazon Aurora](Amazon-Aurora.md)
- [Amazon Redshift](Amazon-Redshift/Amazon-Redshift.md)
- [Amazon DynamoDB](Amazon-DynamoDB/Amazon-DynamoDB.md)
- [AWS Secrets Manager](../Domain-4-Data-Security-and-Governance/AWS-Secrets-Manager.md)
- [AWS KMS](../Domain-4-Data-Security-and-Governance/AWS-KMS.md)
- [Amazon VPC Networking](../Domain-4-Data-Security-and-Governance/Amazon-VPC-Networking/Amazon-VPC-Networking.md)
