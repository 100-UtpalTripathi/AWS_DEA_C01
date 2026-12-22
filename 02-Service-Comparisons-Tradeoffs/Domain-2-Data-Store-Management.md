# Domain 2: Data Store Management - Service Comparisons & Tradeoffs

## Amazon S3 vs Amazon EBS vs Amazon EFS vs EC2 Instance Store

The classic "which storage service" exam question. All four store data on AWS, but they're built for fundamentally different access patterns and persistence guarantees.

| Criteria | S3 | EBS | EFS | Instance Store |
|---|---|---|---|---|
| Storage type | Object | Block | File (NFS) | Block (ephemeral) |
| Access | Over HTTP(S) API, from anywhere (with permissions) | Attached to a single EC2 instance (Multi-Attach: same-AZ cluster only) | Mounted by thousands of clients at once, across multiple AZs | Physically attached to one EC2 host |
| Availability Zone scope | Regional (spans AZs automatically) | Single AZ - locked to it | Multi-AZ (Standard/Standard-IA); single-AZ option available (One Zone) | Tied to one physical host |
| Survives instance stop/terminate? | N/A (not instance-attached) | Yes (unless "delete on termination" is set) | Yes | **No - data is lost** |
| Max size | 5 TB per object | Up to 64 TiB per volume (io2 Block Express) | No practical limit on total filesystem size | Fixed per instance type |
| Typical use case | Data lake, static assets, backups, ETL source/sink | Boot volumes, databases, low-latency block storage for one instance | Shared home directories, content management, Linux workloads needing concurrent shared access | Temporary/scratch data, caches, replicated stores (HDFS, Kafka) |
| Scaling | Effectively unlimited, automatic | Provisioned per-volume; resize manually | Elastic - grows/shrinks automatically with usage | Fixed; can't resize |
| OS-level access | Not a filesystem - accessed via API/SDK only | Raw block device; you format it with a filesystem | Mounted POSIX filesystem (NFS) | Raw block device; you format it with a filesystem |
| Windows support | Yes (via API/SDK) | Yes | No (use FSx for Windows File Server) | Yes (if instance type supports it) |
| Cost model | Pay per GB stored + requests | Billed separately, per GB-month | Pay for what you store, auto-scales | Included in instance price |

> **Exam tip:** "A single EC2 instance needs a fast, *persistent* local-feeling disk, e.g. for a database" -> **EBS**. "Many instances/AZs need to read and write the *same* files concurrently" -> **EFS**. "Need to store and serve objects via API, at any scale, from anywhere" -> **S3**. "Need the highest possible IOPS for *temporary* data and don't care if it vanishes on stop/terminate" -> **Instance Store**.

## When to Choose Which

| If... | Choose |
|---|---|
| A single EC2 instance needs a persistent boot volume or a database's local disk | EBS |
| Multiple EC2 instances across AZs need concurrent read/write access to the same files | EFS |
| You need object storage accessible via API/SDK from any service, any Region, any scale | S3 |
| A clustered Linux application needs shared-disk access within one AZ | EBS Multi-Attach (io1/io2) |
| Windows instances need shared file storage | Amazon FSx for Windows File Server (not EFS) |
| You need the absolute highest IOPS for temporary data (caches, HDFS/Kafka with their own replication) | EC2 Instance Store |
| Data must survive a stop/terminate, or move between instances | EBS or EFS - never Instance Store |
| You need to back up EBS, EFS, RDS, DynamoDB, etc. under one centralized policy | AWS Backup |

See also: [Amazon S3](../01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-S3/Amazon-S3.md), [Amazon EBS](../01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-EBS.md), [Amazon EFS](../01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-EFS.md), [EC2 Instance Store](../01-Topic-Notes/Domain-2-Data-Store-Management/EC2-Instance-Store.md), [AWS Backup](../01-Topic-Notes/Domain-2-Data-Store-Management/AWS-Backup.md).

## Amazon DynamoDB vs Amazon RDS

The classic SQL vs. NoSQL decision, and a very commonly tested one.

| Criteria | DynamoDB | RDS |
|---|---|---|
| Model | NoSQL, key-value / document | Relational (SQL) |
| Schema | Flexible - attributes can be added per item, can be null | Fixed schema, defined up front |
| Joins / aggregations | Not supported (or very limited) - design data so one item has what one query needs | Full SQL joins, `SUM`/`AVG`/etc. |
| Scaling | Horizontal, automatic (especially On-Demand mode) | Vertical by default; horizontal via Read Replicas |
| Performance at scale | Consistent low latency regardless of table size | Degrades with scale unless carefully tuned/sharded |
| Max item/row size | 400 KB per item | Much larger rows supported |
| Typical use case | High-scale key-value access patterns: sessions, shopping carts, gaming leaderboards, IoT | Transactional systems needing joins, complex queries, strong relational integrity |

> **Exam tip:** "Pre-written application already tightly coupled to a relational data model, needs joins/transactions" -> **RDS**. "Massive scale, simple access-by-key patterns, schema will evolve" -> **DynamoDB**.

See also: [Amazon DynamoDB](../01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-DynamoDB/Amazon-DynamoDB.md), [Amazon RDS](../01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-RDS.md).

## RDS vs. Aurora

| Criteria | RDS (MySQL/PostgreSQL/etc.) | Aurora |
|---|---|---|
| Engine | Open-source/commercial engines, run by AWS | AWS-proprietary, MySQL/PostgreSQL-compatible |
| Performance | Baseline | Up to 5x MySQL, up to 3x PostgreSQL |
| Storage | Manually provisioned, resized as needed | Auto-scales in 10GB increments, up to 128TB |
| Max read replicas | 5 | 15 |
| Failover | Seconds to low minutes (classic Multi-AZ) | Typically < 30 seconds, HA-native |
| Cross-Region DR | Manual (cross-region read replica) | Native: **Aurora Global Database**, sub-second lag |
| Point-in-time "undo" | Restore from backup only | **Backtrack** - fast in-place rewind |
| Cost | Lower | ~20% higher, usually more cost-efficient per unit of throughput |

> **Exam tip:** when a question emphasizes *maximum* performance, *fast* failover, or *cross-region* HA within the relational/RDS family, the answer is almost always **Aurora**.

See also: [Amazon RDS](../01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-RDS.md), [Amazon Aurora](../01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-Aurora.md).

## Purpose-Built Databases - Which One to Use

AWS's "use the right tool for the job" philosophy, applied to data stores. A favorite source of DEA scenario questions: read the access pattern in the question, match it to the database shape below.

| Service | Data Model | Best For | Query Style |
|---|---|---|---|
| **RDS / Aurora** | Relational (SQL) | Transactional systems needing joins, strong relational integrity, ACID | SQL |
| **DynamoDB** | Key-value / wide-item | Massive-scale, simple access-by-key patterns (sessions, carts, leaderboards) | API / PartiQL |
| **DocumentDB** | Document (JSON/BSON) | Lifting-and-shifting an existing MongoDB workload | MongoDB query language |
| **Neptune** | Graph (nodes/edges, or RDF triples) | Highly connected data - social graphs, fraud rings, recommendations, knowledge graphs | Gremlin / openCypher / SPARQL |
| **Amazon Keyspaces** | Wide-column (Cassandra-compatible) | Existing Cassandra/CQL workloads, IoT device data, time-series | CQL |
| **MemoryDB for Redis** | In-memory key-value (durable) | Redis as your actual, durable primary database | Redis commands |
| **ElastiCache** | In-memory cache | Caching layer in front of another database | Redis / Memcached commands |
| **Timestream** | Time-series | High-volume sensor/IoT/metrics data needing hot/cold tiering and time functions | SQL |

> **Exam tip:** these are all "purpose-built database" answers AWS wants you to recognize by *shape of the access pattern* in the question, not by memorizing feature lists. Relationships between records -> Neptune. MongoDB compatibility -> DocumentDB. Cassandra/CQL -> Keyspaces. Time-ordered sensor data -> Timestream. Durable Redis -> MemoryDB. Everything else at massive key-value scale -> DynamoDB.

See also: [Amazon DynamoDB](../01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-DynamoDB/Amazon-DynamoDB.md), [Amazon DocumentDB](../01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-DocumentDB.md), [Amazon Neptune](../01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-Neptune.md), [Amazon Keyspaces](../01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-Keyspaces.md), [Amazon MemoryDB for Redis](../01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-MemoryDB-for-Redis.md), [Amazon Timestream](../01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-Timestream.md).

## Redshift vs. Athena vs. EMR vs. RDS/Aurora - Big Data Analytics Engines

The other classic DEA scenario question: given a described analytics workload, which engine fits? All four can "run SQL over a lot of data," but the cost model, management overhead, and ideal data shape differ sharply.

| Criteria | Redshift | Athena | EMR | RDS / Aurora |
|---|---|---|---|---|
| What it is | Managed MPP data warehouse (provisioned or serverless) | Serverless, pay-per-query SQL over S3 | Managed Hadoop/Spark cluster | Managed relational (OLTP) database |
| Management overhead | Low-medium (cluster or serverless) | None - fully serverless | Medium-high (cluster/job tuning) | Low-medium |
| Data location | Loaded into Redshift (or queried in S3 via Spectrum) | Queried **in place** in S3 | Queried in HDFS, S3, or elsewhere | Loaded into the DB's own storage |
| Cost model | Per-node-hour (provisioned) or per-RPU-hour (serverless) | **Per query** (per TB scanned) | Per-cluster-hour (EC2 + EMR fee) | Per-instance-hour |
| Best for | Repeated, complex BI/analytics queries on structured data, at warehouse scale | Occasional/ad-hoc SQL queries directly over S3 data, no infrastructure to manage | Custom big-data processing (Spark/Hadoop/Hive/Presto), ML feature engineering, large-scale ETL | Transactional (OLTP) workloads needing ACID/joins at moderate scale |
| Query language | SQL | SQL (Presto/Trino engine) | Varies - Spark SQL, HiveQL, Pig, custom code | SQL |

> **Exam tip:** "One-off or infrequent query over data already in S3, don't want to provision anything" -> **Athena**. "Repeated, complex analytical queries, need the fastest possible BI performance at scale" -> **Redshift**. "Need custom distributed processing/ML frameworks, not just SQL" -> **EMR**. "Transactional application workload, not analytics" -> **RDS/Aurora**.

See also: [Amazon Redshift](../01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-Redshift/Amazon-Redshift.md), [Amazon Athena](../01-Topic-Notes/Domain-3-Data-Operations-and-Support/Amazon-Athena/Amazon-Athena.md), [Amazon EMR](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Amazon-EMR/Amazon-EMR.md), [Amazon RDS](../01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-RDS.md).

## AWS Glue vs. AWS Lake Formation

Lake Formation is built directly on top of Glue, so the two get conflated constantly.

| Criteria | AWS Glue | AWS Lake Formation |
|---|---|---|
| What it is | Crawlers, ETL, and the Data Catalog itself | A governance layer *on top of* Glue's crawlers/ETL/catalog |
| Access control | Table-level, via IAM on the Glue Catalog | Row-, column-, and cell-level, via data filters |
| Setup steps | Crawl -> catalog -> query | Register sources, grant permissions, run a blueprint workflow, then grant SELECT to consumers |
| Cost | Pay for Glue (crawler/ETL by the second) | No extra charge - pay for the underlying Glue/S3/EMR/Athena/Redshift usage |

> **Exam tip:** a scenario asking only "crawl S3 and make it queryable" -> **Glue** alone. A scenario adding "...but analysts should only see rows/columns relevant to their team" -> **Lake Formation**.

See also: [AWS Glue](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/AWS-Glue/AWS-Glue.md), [AWS Glue Data Catalog](../01-Topic-Notes/Domain-2-Data-Store-Management/AWS-Glue-Data-Catalog.md), [AWS Lake Formation](../01-Topic-Notes/Domain-2-Data-Store-Management/AWS-Lake-Formation.md), [AWS Lake Formation (Security & Governance)](../01-Topic-Notes/Domain-4-Data-Security-and-Governance/AWS-Lake-Formation-Security.md).

## Amazon DataZone vs. AWS Lake Formation

Both show up in "govern the data lake" scenarios, but one is the business-facing catalog/workflow, the other is the enforcement engine underneath it.

| Criteria | AWS Lake Formation | Amazon DataZone |
|---|---|---|
| Audience | Engineers/platform teams | Business users/analysts, plus engineers |
| Role | Row/column/cell-level **permission enforcement** on the Glue Catalog | **Business catalog + glossary + subscription workflow**, built on top of Lake Formation |
| Access model | Admin grants permissions directly | Consumer **subscribes**, producer **approves** -> DataZone calls Lake Formation to grant |
| Discovery | None built-in | Searchable catalog with business-glossary terms |

> **Exam tip:** "analysts need to discover data in business terms and self-service request access, with an approval step" -> **DataZone**. "need the actual row/column/cell permission grant that gets enforced" -> **Lake Formation** - DataZone calls it automatically on subscription approval, never replaces it.

Full detail: [Amazon DataZone](../01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-DataZone.md#amazon-datazone-vs-aws-lake-formation).

See also: [Amazon DataZone](../01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-DataZone.md), [AWS Lake Formation](../01-Topic-Notes/Domain-2-Data-Store-Management/AWS-Lake-Formation.md), [AWS Lake Formation (Security & Governance)](../01-Topic-Notes/Domain-4-Data-Security-and-Governance/AWS-Lake-Formation-Security.md).

## Apache Iceberg vs. Apache Hudi - Open Table Formats

Both add ACID transactions, upserts/deletes, schema evolution, and time travel on top of S3 - the question is which engines integrate with each, and which write pattern fits.

| Criteria | Apache Iceberg | Apache Hudi |
|---|---|---|
| AWS-native fit | **Athena** (`table_type = 'ICEBERG'`), Glue Data Catalog, EMR | EMR only (Spark/Hive/Flink) - no native Athena/Glue table type |
| Default write strategy | Copy-on-Write (Merge-on-Read also supported) | Merge-on-Read (Copy-on-Write also supported) |
| Strongest at | Read-heavy analytics, broad engine compatibility (Trino/Spark/Flink) | Write-heavy streaming upserts/CDC |
| Origin | Netflix | Uber |

> **Exam tip:** "need Athena to query an ACID table directly" -> **Iceberg**, the only one of the two Athena natively integrates with. "heavy streaming CDC/upsert workload on EMR, write latency is the priority" -> **Hudi** is the historically stronger fit.

Full detail: [Amazon Athena - ACID Transactions and Iceberg](../01-Topic-Notes/Domain-3-Data-Operations-and-Support/Amazon-Athena/Amazon-Athena-ACID-and-Iceberg.md#apache-hudi---an-alternative-table-format).

See also: [Amazon Athena - ACID Transactions and Iceberg](../01-Topic-Notes/Domain-3-Data-Operations-and-Support/Amazon-Athena/Amazon-Athena-ACID-and-Iceberg.md), [Amazon S3 Tables](../01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-S3/Amazon-S3-Tables.md).

## Amazon OpenSearch: Managed Domains vs. Serverless

| Criteria | Managed Domains | OpenSearch Serverless |
|---|---|---|
| Unit | Provisioned **domain** (you size the nodes) | **Collection** (search or time-series) |
| Scaling | Manual trigger (no downtime, but not automatic) | **Automatic**, on-demand |
| Storage tiers | Hot / UltraWarm / Cold available | No tiering exposed |
| Encryption at rest | Optional | **Required**, always on your KMS key |
| Capacity model | Instance types/counts | **OpenSearch Compute Units (OCUs)**, floor of 2 (indexing) + 2 (search) |
| Best for | Predictable workloads, full node/tier control | Unpredictable/spiky workloads, minimal ops |

> **Exam tip:** need UltraWarm/cold tiering for cost control on huge log volumes -> **managed domains** (Serverless has no tiering). Don't want to size nodes at all -> **Serverless**.

See also: [Amazon OpenSearch Service](../01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-OpenSearch-Service/Amazon-OpenSearch-Service.md), [Amazon OpenSearch - Architecture and Storage](../01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-OpenSearch-Service/Amazon-OpenSearch-Architecture-and-Storage.md), [Amazon OpenSearch - Index Management and Security](../01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-OpenSearch-Service/Amazon-OpenSearch-Index-Management-and-Security.md).
