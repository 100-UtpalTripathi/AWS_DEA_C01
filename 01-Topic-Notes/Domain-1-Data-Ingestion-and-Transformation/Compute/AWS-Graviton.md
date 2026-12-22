# AWS Graviton

## Overview

- Amazon's own family of **ARM-based processors**, powering several EC2 instance types (and, by extension, several managed services built on EC2).
- Headline benefit: **best price-performance** among EC2 options for workloads that support ARM.

## Recognizing a Graviton Instance

The "g" in the instance family name is what marks it as Graviton-powered - e.g. **M7g**, **C7g**, **R7g**, **T4g**, **X2gd**, **Im4gn**, **Is4gen**, **G5g**. (Plain "M7" without the "g" would be the Intel/AMD x86 variant of that same family, not Graviton.)

| Instance Family | Category | Graviton Example |
|---|---|---|
| General purpose | Balanced compute/memory/network | **M7g**, **T4g** |
| Compute optimized | CPU-bound workloads | **C7g**, **C6g** |
| Memory optimized | Large in-memory datasets | **R7g**, **X2gd** |
| Storage optimized | High disk throughput/IOPS | **Im4gn**, **Is4gen** |
| Accelerated computing | Game streaming, ML inference | **G5g** |

> **Exam tip:** the "g" suffix is the tell - if a question's instance type ends in "g" (m7g, c7g, r7g...), it's Graviton/ARM, and the question is probably testing whether you know Graviton = best price-performance.

## Where Graviton Shows Up in Data Engineering

Graviton isn't just an EC2 choice - it's offered as an option across many managed data services, since they run on EC2 under the hood:

- **Amazon MSK**
- **Amazon RDS**
- **Amazon MemoryDB**
- **Amazon ElastiCache**
- **Amazon OpenSearch Service**
- **Amazon EMR**
- **AWS Lambda** (ARM64 architecture option)
- **AWS Fargate**

> **Exam tip:** "Need the best price-performance for [RDS/EMR/ElastiCache/Lambda/etc.]" -> look for a **Graviton (ARM/"g"-suffixed)** option among the answers.

## Related

- [EC2 in Data Engineering](EC2-for-Data-Engineering.md)
