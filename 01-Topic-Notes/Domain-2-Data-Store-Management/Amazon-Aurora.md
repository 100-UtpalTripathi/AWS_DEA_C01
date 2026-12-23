# Amazon Aurora

> Part of the RDS family - see also [Amazon RDS](Amazon-RDS.md).

## Overview

- A **proprietary AWS database engine** - not open source - offered as an engine choice within RDS.
- **MySQL- and PostgreSQL-compatible**: existing drivers and tools work against Aurora as if it were a real MySQL/PostgreSQL database.
- "Cloud-optimized": AWS claims up to **5x** the performance of MySQL on RDS, and up to **3x** the performance of PostgreSQL on RDS.
- Costs roughly **20% more** than standard RDS - but the performance gain usually makes it more cost-efficient per unit of work.

## Storage

- Grows automatically in **10 GB increments**, up to **128 TB** per database volume - no manual provisioning needed.
- Storage is striped across hundreds of volumes under the hood.
- Continuous backup to S3.

## High Availability & Read Scaling

**Architecture:**

- **6 copies of your data, spread across 3 Availability Zones** (2 copies per AZ).
- Quorum-based reads/writes:
  - **4 of 6** copies required to acknowledge a **write**.
  - **3 of 6** copies required to satisfy a **read**.
- Self-healing via peer-to-peer replication between storage nodes.
- One instance is the **writer** (master); up to **15 Aurora Read Replicas** can serve reads.
- Writer failover is **automatic and typically under 30 seconds**.
- Supports cross-region replication (see **Aurora Global Database** below).

**Endpoints:**

- **Writer endpoint** - always points at the current master/writer instance.
- **Reader endpoint** - load-balances connections across all available read replicas.

## Aurora Auto Scaling

- Storage auto-expands from 10 GB up to the maximum, with zero manual intervention.
- **Aurora Serverless** automatically scales compute capacity up and down based on actual load, without you managing instance sizing.

## Aurora Global Database

- One **primary Region** (read/write) plus up to **10 secondary Regions** (read-only).
- Cross-region replication latency is **typically under 1 second** - far faster than logical/binlog-based replication.
- Replication happens at the **storage layer**, not through the database engine - minimal performance hit on the primary.
- Each secondary Region's cluster scales independently, supporting up to **16** read replicas (vs. 15 in a standalone cluster).
- **Switchover** - a planned, zero-data-loss relocation of the primary to a secondary Region (e.g. for a Regional rotation drill).
- **Failover** - an unplanned-outage recovery mechanism; achieves a lower RTO/RPO than a typical cross-region replication setup.
- **Write forwarding** (optional) - lets a secondary Region's cluster forward write requests back to the primary, so an app can "write" locally without needing to know where the primary actually is.

> **Exam tip:** "Need sub-second cross-Region replication with a fast RTO/RPO for an Aurora-backed, globally-distributed app" -> **Aurora Global Database**.

## Features of Aurora

- Automatic failover
- Backup and recovery
- Isolation and security
- Industry compliance certifications
- Push-button scaling
- Automated patching with **zero downtime**
- Advanced monitoring
- Routine maintenance automation
- **Backtrack** - rewind a cluster to an earlier point in time **without** restoring from a backup; fast, in-place "undo" (MySQL-compatible Aurora only)

> **Gotcha:** Aurora Global Database does **not** support Backtrack.

## Security

- **VPC** network isolation; **Security Groups** control network access to the cluster.
- **Encryption at rest** via KMS - covers the data, automated backups, snapshots, and read replicas.
- **Encryption in transit** via SSL.
- **IAM database authentication** - supported for **PostgreSQL and MySQL** only (unlike RDS, Aurora has **no MariaDB** engine option, so that third option from RDS's IAM auth list doesn't apply here).
  - User permissions are still **managed within the database itself** - IAM auth replaces the password, not the grant system.

## Aurora as a Vector Store (pgvector)

- The **pgvector** extension (delivered via Trusted Language Extensions for PostgreSQL) adds a native `vector(n)` column type to Aurora PostgreSQL, usable right alongside ordinary columns in the same table (e.g. `id uuid`, `chunks text`, `metadata json`, `embedding vector(1024)`). Aurora PostgreSQL 13.12+/14.9+/15.4+/16+ ship pgvector **0.5.0 or higher**.
- Without any vector index, pgvector falls back to an **exact/brute-force scan** - comparing the query vector against every stored row one at a time. A vector index trades perfect exactness for approximate-nearest-neighbor (ANN) speed at scale. A plain **B-tree index** (Postgres's default) does not help here at all - B-trees are built for equality/range comparisons on scalars, with no mechanism for "which vector is closest in high-dimensional space."
- Two purpose-built vector index types:
  - **HNSW** (Hierarchical Navigable Small World) - added in pgvector 0.5.0, supports **concurrent inserts/updates/deletes**, gives low-latency/high-accuracy similarity search at the cost of more memory and a slower index build. Example: `CREATE INDEX ON kb USING hnsw (embedding vector_cosine_ops) WITH (ef_construction=256)`.
  - **IVFFlat** (inverted file index) - cheaper/faster to build (parallelized builds as of pgvector 0.5.0), but needs representative data already loaded to train its clusters well, and may need periodic rebuilding as data shifts.
  - Pick **HNSW** when query speed/accuracy matters more than build cost; pick **IVFFlat** when a cheaper index you're willing to rebuild periodically is good enough.
- Supported distance operators: **cosine** (`vector_cosine_ops` - the common default for text embeddings, since direction matters more than magnitude), **L2/Euclidean** (`vector_l2_ops`), and **inner product** (`vector_ip_ops`). The embedding *model* you use typically dictates which metric its vectors were optimized for.
- **Hybrid search**: pairing a vector index with a traditional text index (e.g. a GIN index on `to_tsvector(...)`, AWS's own recommendation on the Aurora Bedrock-knowledge-base page) lets you combine keyword/full-text search with semantic similarity search in the same table - a common RAG pattern, not an either/or choice.
- Adds vector-specific SQL operators, so a vector search is just another SQL query: `SELECT chunks FROM kb ORDER BY embedding <=> query_vector LIMIT 5`.
- **Advantage over a dedicated vector store** (e.g. OpenSearch Service/Serverless's vector engine, or Amazon MemoryDB for Redis) when you need complex relational filtering logic *combined with* vector search, with structured and vector data living in one place - avoiding a second data store/sync pipeline. A dedicated vector database usually wins on raw vector-search scale/feature depth, but adds an extra system to operate and keep in sync. See [Amazon MemoryDB for Redis](Amazon-MemoryDB-for-Redis.md) for the companion pattern - durable key/value session storage is a *different* access pattern that Aurora+pgvector isn't the right fit for either.
- A good fit for **small/medium RAG systems** that are mostly structured data with a vector-search component - not necessarily the right call for massive, vector-search-first workloads.

> **Exam tip:** "semantic search / RAG / embedding similarity gets slow" in a relational database -> add a purpose-built **vector index (HNSW or IVFFlat)** on the embedding column, not a B-tree, and not "no index." "Keep structured + vector data together in one store" -> Aurora/Postgres + pgvector; "need a dedicated, larger-scale vector search engine" -> OpenSearch Service/Serverless's vector engine instead.

## RDS vs. Aurora

| Criteria | RDS (MySQL/PostgreSQL/etc.) | Aurora |
|---|---|---|
| Engine | Open-source or commercial engines, run by AWS | AWS-proprietary, MySQL/PostgreSQL-compatible |
| Performance | Baseline | Up to 5x MySQL, up to 3x PostgreSQL |
| Storage | Manually provisioned, resized as needed | Auto-scales in 10GB increments, up to 128TB |
| Max read replicas | 5 | 15 |
| Failover time | Seconds to low minutes (classic Multi-AZ) | Typically < 30 seconds, HA-native |
| Cross-Region DR | Manual setup (cross-region read replica) | Native: **Aurora Global Database**, sub-second lag |
| Point-in-time "undo" | Restore from backup only | **Backtrack** - fast in-place rewind |
| Cost | Lower | ~20% higher, but often more cost-efficient per unit of throughput |

> **Exam tip:** when a question emphasizes *maximum* performance, *fast* failover, or *cross-region* HA within the RDS family, the answer is almost always **Aurora**, not plain RDS.

## Exam Tips / Gotchas

- Aurora failover is **near-instant** (<30s) and HA-native - faster than standard RDS Multi-AZ.
- Aurora costs **~20% more** than RDS but is usually more cost-efficient per unit of throughput.
- **Aurora Global Database replication is sub-second**, happening at the storage layer rather than through the DB engine.
- **Backtrack is NOT available** on an Aurora Global Database.
- Need vector search + structured SQL together, on a small/medium RAG system -> **Aurora + pgvector**. Need large-scale, vector-search-first workloads -> a dedicated search/vector engine (e.g. OpenSearch).

## Related

- [Amazon RDS](Amazon-RDS.md)
- [Amazon OpenSearch Service](Amazon-OpenSearch-Service/Amazon-OpenSearch-Service.md)
- [AWS Secrets Manager](../Domain-4-Data-Security-and-Governance/AWS-Secrets-Manager.md)
- [AWS KMS](../Domain-4-Data-Security-and-Governance/AWS-KMS.md)
