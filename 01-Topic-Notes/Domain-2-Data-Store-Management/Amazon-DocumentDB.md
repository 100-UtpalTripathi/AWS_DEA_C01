# Amazon DocumentDB

## Overview

- AWS's own implementation of **MongoDB** compatibility - the same relationship Aurora has to PostgreSQL/MySQL.
- MongoDB is a NoSQL **document database**, used to store, query, and index JSON-like (BSON) data.
- Similar deployment model to Aurora:
  - Fully managed, highly available, replicated across **3 AZs**.
  - Storage automatically grows in **10 GB increments**.
  - Automatically scales to handle **millions of requests per second**.

## When to Choose DocumentDB

- Your application/driver already speaks **MongoDB's wire protocol** - a MongoDB workload being lifted into AWS.
- You need a flexible, schema-less document model, but still want AWS-managed HA and scaling, Aurora-style.

## DocumentDB vs. DynamoDB

| Criteria | DocumentDB | DynamoDB |
|---|---|---|
| Data model | Document (JSON/BSON), MongoDB-compatible | Key-value with flexible item attributes |
| Query flexibility | Rich query language (MongoDB syntax), including nested-document queries | Simple key-based access patterns; Query/Scan |
| Best for | Lifting-and-shifting an existing MongoDB workload | Net-new, massive-scale key-value workloads |
| Max item size | Generally supports larger documents | Hard 400 KB limit per item |

> **Exam tip:** "Existing MongoDB application, migrating to AWS with minimal code change" -> **DocumentDB**. "New application, need the highest possible scale with simple access patterns" -> **DynamoDB**.

## Related

- [Amazon DynamoDB](Amazon-DynamoDB/Amazon-DynamoDB.md)
- [Amazon Aurora](Amazon-Aurora.md)
