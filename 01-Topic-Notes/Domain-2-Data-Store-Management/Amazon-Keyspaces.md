# Amazon Keyspaces (for Apache Cassandra)

## Overview

- A managed, **Apache Cassandra-compatible** database service.
- Apache Cassandra itself is an open-source, wide-column NoSQL distributed database.
- **Serverless**, scalable, highly available, fully managed by AWS.
- Automatically scales tables up/down based on application traffic.
- Tables are **replicated 3 times across multiple AZs**.
- Queried using **CQL (Cassandra Query Language)** - existing Cassandra drivers/tools mostly work unchanged.
- **Single-digit millisecond latency** at virtually any scale, handling thousands of requests per second.

## Capacity Modes

- **On-Demand** - pay per request, no capacity planning (same philosophy as DynamoDB On-Demand).
- **Provisioned**, with auto-scaling - specify throughput, let it scale automatically.

## Security & Durability

- Encryption at rest and in transit.
- Backups.
- **Point-in-Time Recovery (PITR)** - up to **35 days**.

## Use Cases

- Storing IoT device information.
- Time-series data.
- Any existing Cassandra/CQL workload that needs to move to a managed, serverless AWS service.

> **Exam tip:** "Existing Cassandra/CQL workload, want a managed serverless equivalent" -> **Amazon Keyspaces**.

## Related

- [Amazon DynamoDB](Amazon-DynamoDB/Amazon-DynamoDB.md)
- [Amazon Timestream](Amazon-Timestream.md)
