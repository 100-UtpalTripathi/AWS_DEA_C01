# Amazon Timestream

## Overview

- A fully managed, fast, scalable, **serverless time-series database**.
- Automatically scales capacity up/down to match load.
- Built to store and analyze **trillions of events per day**.
- Claims roughly **1,000x faster** and **1/10th the cost** of a comparable relational database for time-series workloads.

## Key Features

- **Scheduled queries** - run recurring queries automatically (e.g. hourly rollups).
- **Multi-measure records** - store several related metrics in a single row, instead of one-metric-per-row.
- **SQL compatibility** - query with standard SQL.
- **Automatic data tiering:**
  - Recent data kept in an in-memory store for fast access.
  - Historical data automatically moved to a cost-optimized magnetic store.
- **Built-in time-series analytics functions** - interpolation, smoothing, and pattern detection, usable directly in SQL, to spot trends in near real-time.
- Encryption in transit and at rest.

## Architecture / Typical Data Flow

**Common ingestion sources:**

- AWS IoT
- Amazon Kinesis Data Streams
- AWS Lambda
- Prometheus (metrics)
- Amazon MSK
- Kinesis Data Analytics for Apache Flink

**Common consumers:**

- **Amazon QuickSight** - dashboards/BI
- **Amazon SageMaker** - ML on time-series data
- Any **JDBC**-compatible tool

## Use Cases

- IoT applications (sensor telemetry at massive scale).
- Operational/application monitoring.
- Real-time analytics on time-ordered data.

## Timestream vs. DynamoDB (for time-series-shaped data)

| Criteria | Timestream | DynamoDB |
|---|---|---|
| Purpose-built for time series | Yes - tiering, time functions, SQL built in | No - you'd hand-roll time-bucketing in the key design |
| Query language | SQL, with time-series functions | PartiQL / key-based API, no native time-series functions |
| Storage cost over time | Automatic cheap tiering for old data | You manage TTL / storage-class decisions yourself |

> **Exam tip:** "High-volume sensor/IoT/metrics data, need SQL and automatic hot/cold tiering" -> **Timestream**. For simple key-value access with no time-series analytics need, DynamoDB may still be the right call.

## Related

- [Amazon DynamoDB](Amazon-DynamoDB/Amazon-DynamoDB.md)
- [Amazon Keyspaces](Amazon-Keyspaces.md)
