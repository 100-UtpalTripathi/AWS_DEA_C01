# Amazon MemoryDB for Redis

## Overview

- A **Redis-compatible, durable, in-memory database** service - a primary database, not just a cache.
- Ultra-fast performance - supports over **160 million requests/second**, with "microsecond read and single-digit millisecond write latency."
- Durability via a **Multi-AZ transactional log**: AWS's own description is that MemoryDB "stores data durably across multiple Availability Zones (AZs) using a Multi-AZ transactional log to enable fast failover, database recovery, and node restarts" - layered underneath in-memory storage, so data survives node failure/restart (unlike a typical pure cache).
- Usable "as a high-performance primary database for your microservices applications, eliminating the need to separately manage both a cache and durable database."
- Compatible with **Valkey and Redis OSS** (AWS's own current wording - not exclusively "Redis" anymore).
- Scales from tens of GBs to hundreds of TBs of storage.
- Use cases: web/mobile apps, online gaming, media streaming, microservices that need a primary data store with in-memory speed - and, notably, **durable session state** that must survive node failure/restart across Availability Zones, which plain caching does not guarantee.

## MemoryDB vs. ElastiCache for Redis

AWS's own positioning: "ElastiCache is a service that is commonly used to cache data from other databases and data stores" - i.e. ElastiCache accelerates access to an *existing* primary database (you keep managing durability elsewhere). MemoryDB is positioned as "a durable, in-memory database for workloads that require an ultra-fast, primary database" - i.e. MemoryDB can *be* the system of record itself.

| Criteria | MemoryDB for Redis | ElastiCache for Redis |
|---|---|---|
| Role | Primary, durable database | Cache layer in front of another database |
| Durability | Durable - Multi-AZ transactional log | Not generally treated as the system of record |
| Use case | Redis as your actual database | Redis as a cache/speed layer for an existing database |

> **Exam tip:** "Need Redis as the actual durable data store, not just a cache" -> **MemoryDB**. "Need to cache reads from another database" -> **ElastiCache**. Pick ElastiCache when you already have a system of record and just want faster reads; pick MemoryDB when the in-memory store itself needs to be durable and authoritative.

## Worked Pattern: Two Access Patterns, Two Purpose-Built Stores

A common exam scenario pairs **product similarity search** (vector similarity + structured filters, e.g. brand/price/availability, in one store) with **session state** (extremely low-latency key/value access that must stay durable across Availability Zones) in the same system - and expects two *different* purpose-built services, not one database doing both jobs:

- **Product similarity** -> **Aurora PostgreSQL + pgvector + HNSW/IVFFlat** (see [Amazon Aurora](Amazon-Aurora.md)) - vector search and structured relational filters together, one store.
- **Session state** -> **MemoryDB for Redis** as the primary session store - durable via the Multi-AZ transactional log, in-memory-speed key/value - rather than a transient cache sitting in front of something else.

**Doesn't work:**
- A key/value database relying on secondary indexes for vector search (e.g. DynamoDB GSIs/LSIs) -> no native vector nearest-neighbor indexing; secondary indexes are built for exact-match/range lookups, not approximate nearest-neighbor over embeddings.
- A search/analytics-oriented service (e.g. OpenSearch) as the session store -> optimized for search/analytics query patterns, not durable low-latency session storage as a primary store.
- Treating **ElastiCache** as the durable system of record for sessions -> risks losing session data on eviction/failure unless you add the durability MemoryDB already gives natively.

> **Exam tip:** "vector similarity + structured filters, same store" -> **Aurora PostgreSQL + pgvector + HNSW/IVFFlat**. "Extremely low-latency key/value with durability across AZs, as the primary store" -> **MemoryDB for Redis** - not ElastiCache (a cache in front of another database), not a key/value store with no native vector support, and not an analytics engine for either half. Don't force one database to do both jobs - match each access pattern to the service purpose-built for it.

## Related

- [Amazon Aurora](Amazon-Aurora.md) - pgvector/HNSW companion pattern for the "two purpose-built stores" scenario above
- *(Amazon ElastiCache doesn't have its own note yet - ask to add it when needed.)*
