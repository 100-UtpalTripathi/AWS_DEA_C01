# Amazon DynamoDB - Reading, Writing & Indexes

> Part of the [Amazon DynamoDB](Amazon-DynamoDB.md) notes.

## Writing Data

- **PutItem**
  - Creates a new item, or fully replaces an existing item with the same Primary Key.
  - Consumes WCUs.
- **UpdateItem**
  - Edits an existing item's attributes, or creates the item if it doesn't exist.
  - Can implement **Atomic Counters** - a numeric attribute that's unconditionally incremented, safe under concurrent updates.
- **Conditional Writes**
  - Only accept a write/update/delete if specified conditions are met; otherwise returns an error.
  - Helps safely handle concurrent access to the same item.
  - No performance penalty for using them.

## Reading Data

### GetItem

- Reads a single item based on its Primary Key (HASH, or HASH+RANGE).
- Eventually consistent by default; can request **Strongly Consistent Reads** (costs more RCU, may take longer).
- `ProjectionExpression` lets you retrieve only specific attributes instead of the whole item.

### Query

- Returns items matching a `KeyConditionExpression`:
  - **Partition key value** - required, must use `=`.
  - **Sort key value** - optional; supports `=`, `<`, `<=`, `>`, `>=`, `BETWEEN`, `begins_with`.
- `FilterExpression` applies additional filtering **after** the Query runs (before results are returned to you).
  - Only works on non-key attributes - can't filter on the partition/sort key this way.
- Returns up to the `Limit` you specify, or up to **1 MB** of data, whichever comes first.
  - Supports pagination for anything beyond that.
- Can query the base table, a **Local Secondary Index**, or a **Global Secondary Index**.

### Scan

- Reads the **entire table**, then filters - inefficient compared to Query.
- Returns up to 1 MB per call; use pagination to read further.
- Consumes a large amount of RCU.
- Limit the impact with `Limit`, or by reducing result size and pausing between calls.
- **Parallel Scan** - multiple workers scan different data segments simultaneously.
  - Increases throughput, but also increases RCU consumption - limit its impact just like a regular Scan.
- Supports `ProjectionExpression` and `FilterExpression` (neither changes the RCU cost).

> **Exam tip:** Query is efficient (uses the index); Scan is a full-table read filtered client-side. Prefer Query whenever your access pattern allows it.

## Deleting Data

- **DeleteItem** - deletes a single item; supports conditional deletes.
- **DeleteTable** - deletes an entire table and all its items; much faster than calling `DeleteItem` on every row.

## Batch Operations

Reduce the number of API calls (and therefore latency) by batching. Operations within a batch run in parallel; if part of a batch fails, you retry just the failed items.

- **BatchWriteItem**
  - Up to **25** `PutItem`/`DeleteItem` operations per call.
  - Up to **16 MB** of data written per call, **400 KB** per item.
  - Cannot update items (use `UpdateItem` for that).
  - Failed writes come back in `UnprocessedItems` - retry with exponential backoff, or increase WCU.
- **BatchGetItem**
  - Returns items from one or more tables, up to **100 items** / **16 MB** per call.
  - Items are retrieved in parallel to minimize latency.
  - Failed reads come back in `UnprocessedKeys` - retry with exponential backoff, or increase RCU.

## PartiQL

- A SQL-compatible query language for DynamoDB.
- Supports `INSERT`, `UPDATE`, `SELECT`, `DELETE` (not the full SQL statement set).
- Can query across multiple DynamoDB tables.
- Supports batch operations.
- Can be run from: the AWS Management Console, NoSQL Workbench for DynamoDB, the DynamoDB APIs, the AWS CLI, or an AWS SDK.

## Local Secondary Index (LSI)

- An **alternative sort key** for the table - same partition key as the base table.
- The sort key is a single scalar attribute (String, Number, or Binary).
- Up to **5 LSIs per table**.
- **Must be defined at table creation time** - cannot be added later.
- Attribute projections control what's copied into the index: `KEYS_ONLY`, `INCLUDE` (specific attributes), or `ALL`.

## Global Secondary Index (GSI)

- An **alternative primary key** (partition key, or partition key + sort key) from the base table.
- Speeds up queries on non-key attributes by effectively re-indexing the table under a different key.
- Index key attributes must be scalar (String, Number, or Binary).
- Same attribute projection options as LSI: `KEYS_ONLY`, `INCLUDE`, `ALL`.
- **Must provision its own RCUs/WCUs**, separate from the base table.
- **Can be added or modified after table creation.**

## LSI vs. GSI

| Criteria | LSI | GSI |
|---|---|---|
| Partition key | Same as base table | Can be different from base table |
| Sort key | Different from base table (that's the point) | Can be anything |
| When it can be created | **Only at table creation** | Any time |
| Max per table | 5 | 20 (default soft limit, raisable) |
| Capacity | Shares the base table's RCU/WCU | Provisions its own RCU/WCU |
| Consistency | Supports strongly consistent reads | **Eventually consistent only** |

### Indexes & Throttling

- **GSI:** if writes are throttled on the GSI, **the main table gets throttled too** - even if the base table's own WCU is fine. Choose the GSI partition key carefully, and provision its WCU capacity carefully.
- **LSI:** uses the base table's RCU/WCU directly - no separate throttling considerations.

> **Exam tip:** "Need an alternate sort key, decided at table creation, no separate cost" -> **LSI**. "Need to query by a completely different key, added after the table already exists" -> **GSI** (but watch its own throttling - it can throttle the whole table).
