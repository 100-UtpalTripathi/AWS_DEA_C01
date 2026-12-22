# Amazon Redshift - Data Loading & Integration

> Part of the [Amazon Redshift](Amazon-Redshift.md) notes. Zero-ETL source list cross-checked against current AWS documentation - it has grown well beyond Aurora alone since this topic was last taught.

## COPY Command

The standard way to **load** large amounts of data into Redshift from outside sources.

- **Parallelized and efficient** - loads in parallel across all compute node slices.
- Sources: **S3**, **EMR**, **DynamoDB**, or remote hosts (via SSH).
- Loading from S3 requires a **manifest file** and an **IAM role** with S3 read access.

```sql
COPY sales
FROM 's3://my-bucket/sales/'
IAM_ROLE 'arn:aws:iam::123456789012:role/RedshiftCopyRole'
FORMAT AS PARQUET;
```

**More depth:**

- If the data is **already inside Redshift** in another table, don't use COPY - use `INSERT INTO ... SELECT` or `CREATE TABLE AS` instead.
- COPY can **decrypt** data as it loads from S3, using hardware-accelerated SSL to stay fast.
- Supports **Gzip**, **lzop**, and **bzip2** compression to speed up the load further.
- **Automatic compression** option: COPY analyzes the incoming data and figures out the optimal compression scheme for storing it.
- **Special case - narrow tables** (lots of rows, few columns): try to load with a **single COPY transaction**. Otherwise, Redshift's hidden metadata columns (tracking each load) can end up consuming a disproportionate amount of space relative to the actual data.

```sql
-- Example: COPY with automatic compression and gzip
COPY sales
FROM 's3://my-bucket/sales/2026-10-04.csv.gz'
IAM_ROLE 'arn:aws:iam::123456789012:role/RedshiftCopyRole'
GZIP
COMPUPDATE ON;
```

## UNLOAD Command

The reverse of COPY - **exports** data from a Redshift table into files in S3.

```sql
UNLOAD ($$SELECT * FROM sales WHERE sale_date > CURRENT_DATE - 30$$)
TO 's3://my-bucket/exports/sales_'
IAM_ROLE 'arn:aws:iam::123456789012:role/RedshiftUnloadRole'
PARQUET;
```

## Other Loading Features

- **Enhanced VPC Routing** - forces COPY/UNLOAD traffic through your VPC instead of over the public internet.
- **Auto-copy from Amazon S3** - automatically loads new files as they land in an S3 location, without a manually scheduled/triggered COPY job.
- **Amazon Aurora zero-ETL integration** - auto-replicates data from Aurora straight into Redshift (see Zero-ETL below).
- **Redshift Streaming Ingestion** - ingest directly from **Kinesis Data Streams** or **Amazon MSK**, without staging through S3 first.

## Zero-ETL Integrations

Fully managed, continuous replication from an operational/transactional source **directly into Redshift**, with no ETL pipeline to build or maintain. You keep querying/updating the source normally while Redshift serves analytics off a near-real-time copy.

**Supported sources (current, broader than just Aurora):**

- Amazon Aurora MySQL
- Amazon Aurora PostgreSQL
- Amazon DynamoDB
- Amazon RDS for MySQL
- Amazon RDS for Oracle
- Amazon RDS for PostgreSQL
- Oracle Database@AWS
- SaaS applications (via AWS Glue): Salesforce, SAP, ServiceNow, Meta/Instagram ads, Zendesk, and others
- Self-managed MySQL, PostgreSQL, SQL Server, and Oracle

> **Exam tip:** "Need near-real-time analytics on operational data (e.g. DynamoDB or Aurora) without building/maintaining a pipeline" -> **zero-ETL integration**, not a custom Glue job.

## DBLINK (PostgreSQL <-> Redshift)

- Connects Redshift to a PostgreSQL database (including one running on RDS).
- A straightforward way to copy and sync data between PostgreSQL and Redshift without a separate ETL tool.

```sql
-- Run on the PostgreSQL side:
CREATE EXTENSION postgres_fdw;
CREATE EXTENSION dblink;

CREATE SERVER foreign_server
  FOREIGN DATA WRAPPER postgres_fdw
  OPTIONS (host '<redshift_ip>', port '<port>', dbname '<database_name>', sslmode 'require');

CREATE USER MAPPING FOR <rds_postgresql_username>
  SERVER foreign_server
  OPTIONS (user '<redshift_username>', password '<password>');
```

## Cross-Region Snapshot Copy Grants (KMS-Encrypted Clusters)

To copy a snapshot of a **KMS-encrypted** cluster to another Region for backup/DR:

1. **In the destination Region:**
   - Create a KMS key (if you don't already have one there).
   - Create a **snapshot copy grant** with a unique name, referencing that KMS key ID.
2. **In the source Region:**
   - Enable snapshot copying, pointing at the copy grant you just created in the destination Region.

> Encryption keys are Region-specific - a copy grant is how you tell Redshift which destination-Region key should re-encrypt the copied snapshot.

## Service Integrations

Redshift integrates directly with:

- **S3** (COPY/UNLOAD, Spectrum, data lake export)
- **DynamoDB** (COPY, zero-ETL)
- **EMR / EC2**
- **AWS Database Migration Service (DMS)**
- **AWS Glue Connector for Redshift**

## Redshift Federated Queries

Query and analyze data **live**, across Redshift plus external operational databases, without an ETL pipeline.

- Ties Redshift directly to **Amazon RDS or Aurora** (PostgreSQL and MySQL).
- Incorporates **live** RDS/Aurora data into Redshift queries - avoids building an ETL pipeline just to join operational data with the warehouse.
- Offloads computation to the remote database where possible, reducing data movement.

**Setup requirements:**

- Network connectivity between the Redshift cluster and RDS/Aurora - same VPC subnet, or VPC peering.
- Credentials stored in **AWS Secrets Manager**, referenced by the Redshift cluster's IAM role.
- Connect via `CREATE EXTERNAL SCHEMA` (the same mechanism used to connect to S3/Redshift Spectrum).
- Query `SVV_EXTERNAL_SCHEMAS` to see available external schemas.

```sql
CREATE EXTERNAL SCHEMA apg
FROM POSTGRES
DATABASE 'database-1' SCHEMA 'myschema'
URI 'aurora-instance.xxxxx.us-west-2.rds.amazonaws.com'
IAM_ROLE 'arn:aws:iam::123456789012:role/Redshift-SecretsManager-RO'
SECRET_ARN 'arn:aws:secretsmanager:us-west-2:123456789012:secret:federation/apg-creds';

SELECT count(*) FROM apg.lineitem;
```

**Key constraints:**

- **Read-only** access to the external source.
- Query costs are incurred on the **external** database too (you're running compute there).
- You can query RDS/Aurora **from** Redshift - not the other way around.

> **Exam tip:** "Join live operational data in RDS/Aurora with warehouse data, without an ETL pipeline" -> **Redshift Federated Query**. "Load a snapshot of data into Redshift continuously without building a pipeline" -> **zero-ETL integration**. The two solve similar-sounding problems differently: federated query reads live, in place; zero-ETL replicates a copy.

## Related

- [Amazon S3](../Amazon-S3/Amazon-S3.md)
- [Amazon DynamoDB](../Amazon-DynamoDB/Amazon-DynamoDB.md)
- [AWS Glue Data Catalog](../AWS-Glue-Data-Catalog.md)
