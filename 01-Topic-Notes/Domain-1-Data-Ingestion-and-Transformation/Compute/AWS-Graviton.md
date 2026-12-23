# AWS Graviton

## Overview

- Amazon's own family of **ARM-based processors**, powering several EC2 instance types (and, by extension, several managed services built on EC2).
- Headline benefit: **best price-performance** among EC2 options for workloads that support ARM.
- AWS's current official claim: Graviton instances cost **up to 20% less** than comparable x86 instances and use **up to 60% less energy** (confirmed on aws.amazon.com/ec2/graviton).

> **Correction:** a commonly-cited figure claims "Graviton2 gives up to 7x the performance of first-generation Graviton." This comes from AWS's original 2019 Graviton2 launch announcement, but that page now 404s and the claim could not be re-confirmed from AWS's current live Graviton page. Treat the **20% cost / 60% energy** figures above as the solid, currently-confirmed numbers to cite; treat "7x" as a historical claim, not something to quote confidently as current doc language.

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
