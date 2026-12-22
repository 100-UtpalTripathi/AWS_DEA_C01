# Compute

Index for AWS's non-container compute options used in data engineering - from raw EC2 up through fully serverless functions. For containerized compute (Docker/ECS/EKS/ECR), see [Containers](../Containers/README.md) instead.

## Service Index

- [EC2 in Data Engineering](EC2-for-Data-Engineering.md) - pricing models, Auto Scaling, EC2's role underneath EMR
- [AWS Graviton](AWS-Graviton.md) - Amazon's own ARM processor family, best price-performance
- [AWS Lambda](AWS-Lambda.md) - serverless functions, the connective tissue of event-driven pipelines
- [AWS SAM](AWS-SAM.md) - IaC framework for deploying serverless (Lambda/API Gateway/DynamoDB) apps
- [Amazon API Gateway](Amazon-API-Gateway.md) - REST/HTTP/WebSocket APIs fronting Lambda, AWS services, or HTTP backends
- [AWS Batch](AWS-Batch.md) - run Docker-packaged batch jobs without managing clusters

## How Much Control Do You Want? (The Core Spectrum)

These five sit on one spectrum, from "you manage everything" to "you manage nothing":

| Least managed | | | | Most managed |
|---|---|---|---|---|
| **EC2** (full control, any workload) | **AWS Batch** (EC2/Spot under the hood, but AWS schedules it) | **AWS Lambda** (fully serverless functions, 15-min max runtime) | **AWS SAM** (not compute itself - the IaC layer for deploying Lambda-based apps) | **AWS Graviton** (not a service - a processor choice available *across* EC2, Lambda, and more) |

> **Exam tip:** Graviton and SAM aren't alternatives to EC2/Batch/Lambda - Graviton is a **processor option** layered onto other compute choices, and SAM is a **deployment framework** for Lambda-based apps, not a runtime itself. Don't treat all five as mutually exclusive answers to "which compute service should I use?"

## Exam Tips / Gotchas

- "Arbitrary long-running workload, need full control over the instance" -> **EC2**.
- "Run a Docker-packaged job to completion, don't want to manage clusters" -> **AWS Batch**.
- "React to events, run for under 15 minutes, don't want any servers at all" -> **Lambda**.
- "Deploying a Lambda + API Gateway + DynamoDB app as one unit, want fast iterative deploys" -> **SAM**.
- "Need the best price-performance for an EC2-backed service" -> look for a **Graviton ("g"-suffixed)** instance option.

## Related

- [Containers (ECS / EKS / ECR / Docker)](../Containers/README.md)
- [Amazon EMR](../Amazon-EMR/Amazon-EMR.md)
