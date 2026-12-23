# Data Skew and Partitioning Strategies

> Cross-cutting concept - critical for Domain 1 (ETL performance on Glue/EMR/Spark) and shows up in Domain 2 scenarios (DynamoDB hot partitions, Kinesis hot shards). See also [Data Sampling Techniques](Data-Sampling-Techniques.md).

## Overview

**Data skew** = data is not evenly distributed across partitions, shards, or nodes in a distributed system. A few partitions end up far larger/busier than others, so the overall job runs only as fast as the slowest ("straggler") partition - even though most partitions finished quickly.

**Where it shows up on the exam:**

- **Spark/EMR/Glue:** a `GROUP BY` or `JOIN` on a skewed key (e.g. 80% of rows share one `customer_id`) causes one task/executor to process way more data than the rest, blowing up job runtime.
- **DynamoDB:** a "hot" partition key (e.g. everyone writes to `date=2026-10-04`) throttles because that one partition absorbs all read/write capacity.
- **Kinesis Data Streams:** a hot shard (one partition key gets disproportionate traffic) causes `ProvisionedThroughputExceeded` on that shard while others sit idle.

## Techniques to Address Skew

### 1. Adaptive Partitioning

- **Definition:** dynamically adjust partitioning at runtime based on the actual data characteristics seen, instead of a fixed static scheme decided up front.
- **Example:** Spark's **Adaptive Query Execution (AQE)** (`spark.sql.adaptive.enabled=true`) automatically detects skewed partitions during a shuffle and splits them into smaller sub-partitions at runtime.
- **Use case:** a Glue ETL job (Spark-based) joining a huge fact table against a dimension table where the join key is skewed - enabling AQE skew-join optimization avoids manually tuning partition counts.

### 2. Salting

- **Definition:** add a random "salt" value (e.g. a random number 0-9) to a skewed key to artificially spread its rows across more partitions, then aggregate the results back afterward.
- **Example (Spark join salting):** key `customer_id=123` has 10M rows. Add a random salt 0-9 to create `123_0, 123_1, ..., 123_9` - the join work for that one customer spreads across 10 partitions instead of 1, then results are combined.
- **Example (DynamoDB write sharding):** instead of partition key `date=2026-10-04` (hot - everything writes to the same partition), use `date#<random 0-9>` as the key. Spreads writes across 10 partitions; reads then fan out across all 10 suffixes and merge results.
- **Use case:** the classic DynamoDB "hot partition key" scenario - a leaderboard or IoT-by-day table where one key gets all the traffic. Salting is the standard fix tested on the exam.

### 3. Repartitioning

- **Definition:** explicitly redistribute data across a different number of partitions based on its *current* distribution, rather than waiting for the skew to cause problems.
- **Example:** `df.repartition(200, "customer_id")` in Spark to rebalance after noticing skew, or Kinesis **stream resharding** (split a hot shard into two, merge cold shards) to redistribute throughput.
- **Use case:** a Kinesis stream where one partition key (e.g. a single very active IoT device) consistently hits shard limits - split that shard so the hot key's traffic is spread, or reconsider the partition key design.

### 4. Sampling

- **Definition:** use a sample of the data first to estimate its distribution, then decide the partitioning/processing strategy accordingly - a *detection* technique more than a direct fix.
- **Example:** sample 1% of a dataset before a big Glue job to check for skewed keys, then decide whether to salt or repartition before running the full job.
- **Use case:** pre-flight check before kicking off an expensive EMR job on unfamiliar data, to avoid discovering skew only after the job has run for hours.

### 5. Custom Partitioning

- **Definition:** define your own partitioning rule/function using domain knowledge, instead of relying on a generic hash/range partitioner.
- **Example:** a custom Spark `Partitioner` that routes known high-volume customer IDs to their own dedicated partitions while hashing the rest normally; or designing a Kinesis partition key as `customerID + "-" + hour` instead of just `customerID` to spread a busy customer's events across the hour.
- **Use case:** you know in advance which keys are "hot" (e.g. the top 10 enterprise customers in a SaaS platform) and want deterministic control over how their data is spread, rather than leaving it to chance.

## Comparison Table

| Technique | When to use | Fix type |
|---|---|---|
| Adaptive Partitioning | Spark/Glue jobs with unpredictable, runtime-dependent skew | Automatic / engine-level |
| Salting | Known hot key (DynamoDB hot partition, Spark join skew) | Manual key redesign |
| Repartitioning | Skew discovered after the fact; Kinesis hot shard | Manual redistribution |
| Sampling | Unknown data - need to detect skew before acting | Detection, not a fix |
| Custom Partitioning | You know the domain-specific hot keys in advance | Manual, deterministic |

## Exam Tips

- **DynamoDB hot partition key** scenario -> answer is almost always **write sharding / salting** the partition key (add a random or calculated suffix).
- **Kinesis hot shard** scenario -> answer is usually **resharding** (split) or redesigning the **partition key** to distribute more evenly.
- **Spark/Glue/EMR skewed join/group-by** -> **AQE (adaptive query execution)** or **salting the join key** are the standard answers.
