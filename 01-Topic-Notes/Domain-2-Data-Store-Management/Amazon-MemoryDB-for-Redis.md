# Amazon MemoryDB for Redis

## Overview

- A **Redis-compatible, durable, in-memory database** service - a primary database, not just a cache.
- Ultra-fast performance - supports over **160 million requests/second**.
- Durability via a **Multi-AZ transactional log**, so data survives node failure/restart (unlike a typical pure cache).
- Scales from tens of GBs to hundreds of TBs of storage.
- Use cases: web/mobile apps, online gaming, media streaming, microservices that need a primary data store with in-memory speed.

## MemoryDB vs. ElastiCache for Redis

| Criteria | MemoryDB for Redis | ElastiCache for Redis |
|---|---|---|
| Role | Primary, durable database | Cache layer in front of another database |
| Durability | Durable - Multi-AZ transactional log | Not generally treated as the system of record |
| Use case | Redis as your actual database | Redis as a cache/speed layer for an existing database |

> **Exam tip:** "Need Redis as the actual durable data store, not just a cache" -> **MemoryDB**. "Need to cache reads from another database" -> **ElastiCache**.

## Related

*(Amazon ElastiCache doesn't have its own note yet - ask to add it when needed.)*
