# Amazon DynamoDB

## Overview

- Fully managed, **NoSQL** database - not a relational database.
- Highly available by default - replicated across multiple AZs.
- Scales to massive workloads: millions of requests per second, trillions of rows, hundreds of TB of storage.
- Fast and consistent performance - low latency on retrieval, regardless of table size.
- Integrated with **IAM** for security, authorization, and administration.
- Enables event-driven programming via **DynamoDB Streams**.
- Low cost with **auto-scaling** capabilities.
- Offers **Standard** and **Standard-Infrequent Access (IA)** table classes.

This page covers the fundamentals. Deeper dives live in their own notes:

- [Capacity Modes & Performance](Amazon-DynamoDB-Capacity-and-Performance.md) - provisioned vs on-demand, WCU/RCU math, partitions, throttling, DAX
- [Reading, Writing & Indexes](Amazon-DynamoDB-Operations-and-Indexes.md) - PutItem/Query/Scan, batch ops, PartiQL, LSI vs GSI
- [Streams & Change Data Capture](Amazon-DynamoDB-Streams-and-CDC.md) - DynamoDB Streams vs Kinesis Data Streams for DynamoDB, integration patterns
- [Security & Advanced Features](Amazon-DynamoDB-Security-and-Advanced-Features.md) - TTL, encryption, PITR, S3 import/export, Global Tables, fine-grained access control

## SQL vs. NoSQL - Why DynamoDB Exists

**Traditional (RDBMS) architecture:**

- Uses SQL and strict schemas - data modeling requirements must be decided up front.
- Supports query joins, aggregations, and complex computations.
- Scales **vertically** (bigger CPU/RAM/IO) or **horizontally** via read replicas (e.g. RDS Read Replicas).

**NoSQL databases (DynamoDB, MongoDB, etc.):**

- Non-relational and distributed by design.
- Little to no support for query joins - all data needed for a query should live in one item/row.
- No aggregation functions like `SUM` or `AVG` built into the query engine.
- Scale **horizontally** by design.

> There's no "right or wrong" between SQL and NoSQL - they require modeling the data, and thinking about your queries, differently.

## DynamoDB Basics

- DynamoDB is made of **Tables**.
- Each table has a **Primary Key**, which must be decided at table creation time.
- Each table can hold an effectively unlimited number of **items** (rows).
- Each item has **attributes**, which can be added over time and can be null.
- **Maximum item size: 400 KB.**
- Supported data types:
  - **Scalar types:** String, Number, Binary, Boolean, Null
  - **Document types:** List, Map
  - **Set types:** String Set, Number Set, Binary Set

## Primary Key Design

DynamoDB offers two primary key options, chosen at table creation:

### Option 1: Partition Key Only (HASH)

- Must be **unique** for every item.
- Should be **diverse** (high cardinality) so data spreads evenly across partitions.
- Example: `User_ID` on a users table.

### Option 2: Partition Key + Sort Key (HASH + RANGE)

- The **combination** of partition key + sort key must be unique.
- Data is grouped by partition key, then sorted by sort key within that group.
- Example: a `users-games` table with `User_ID` as partition key and `Game_ID` as sort key.

> **Exam tip - partition key selection exercise:** for a movies database, `movie_id` is a great partition key (high cardinality, unique per item). `movie_language` is a poor choice - it only takes a handful of values and is likely skewed toward one language, concentrating traffic on a few partitions.

## Use Cases & Anti-Patterns

**Good fits:**

- Mobile apps, gaming, digital ad serving
- Live voting, audience interaction for live events
- Sensor networks, log ingestion
- Access control for web-based content
- Metadata storage for Amazon S3 objects
- E-commerce shopping carts, web session management

**Anti-patterns (use something else instead):**

| Scenario | Why not DynamoDB | Use instead |
|---|---|---|
| Pre-written app tightly coupled to a relational database | No SQL joins/complex transactions | Amazon RDS |
| Needs joins or complex multi-table transactions | Not what NoSQL is built for | RDS / a relational engine |
| Storing Binary Large Objects (BLOBs) | Poor fit for 400KB item limit | Store the blob in **S3**, metadata in DynamoDB |
| Large data with a low I/O rate | Paying for throughput you don't need | Amazon **S3** |

## Related

- [Amazon RDS](../Amazon-RDS.md)
- [Amazon S3](../Amazon-S3/Amazon-S3.md)
