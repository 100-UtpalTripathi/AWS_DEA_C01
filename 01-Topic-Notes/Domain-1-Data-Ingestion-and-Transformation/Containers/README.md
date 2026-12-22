# Containers

Index and quick-reference for container services on AWS. Three separate questions get conflated here - keep them apart and the rest falls into place.

## Service Index

- [Docker Fundamentals](Docker-Fundamentals.md) - what a container is, how it differs from a VM, where images come from
- [Amazon ECS](Amazon-ECS.md) - AWS's own container orchestrator
- [Amazon EKS](Amazon-EKS.md) - AWS's managed Kubernetes
- [Amazon ECR](Amazon-ECR.md) - AWS's private (+ public) Docker image registry

## The Core Confusion: Three Separate Questions

| Question | Answer |
|---|---|
| *What format is my app packaged in?* | A **Docker image**, built from a `Dockerfile` |
| *Where do images live?* | **Amazon ECR** (AWS-native, private by default) or **Docker Hub** (public) |
| *What schedules and runs my containers?* | The **orchestrator**: **Amazon ECS** or **Amazon EKS** |
| *What actually executes them - a server I manage, or serverless?* | The **launch type**: EC2 / Fargate (ECS and EKS both offer this choice) |

## Amazon ECS vs. Amazon EKS vs. AWS Batch

The other recurring mix-up: ECS/EKS run **long-lived services** (containers that should keep running, get load-balanced, and restart if they die); AWS Batch runs **finite jobs** that start, do work, and exit - even though Batch also packages work as Docker images.

| Criteria | Amazon ECS | Amazon EKS | AWS Batch |
|---|---|---|---|
| Orchestration API | AWS-proprietary | Kubernetes (open-source, portable) | N/A - job scheduler, not an orchestrator |
| Best for | Long-running services/microservices, AWS-only shops | Long-running services, teams already invested in Kubernetes or multi-cloud | Finite batch/computing jobs (ETL, simulations, nightly runs) |
| Launch types | EC2, Fargate, ECS Anywhere, ECS Managed Instances | EC2 (managed or self-managed nodes), Fargate | EC2, Spot (fully managed provisioning) |
| Scheduling model | You define Services (desired task count, kept running) | You define Deployments/Pods (Kubernetes-native) | Jobs run once and exit; schedule via EventBridge, orchestrate via Step Functions |

> **Exam tip:** "containers that must keep running and serve traffic" -> **ECS or EKS**. "run this Docker image once, on a schedule or on demand, and exit when done" -> **AWS Batch**, even though the question mentions Docker.

Full ECS-vs-EKS and launch-type comparison tables live in [02-Service-Comparisons-Tradeoffs/Domain-1-Data-Ingestion-and-Transformation.md](../../../02-Service-Comparisons-Tradeoffs/Domain-1-Data-Ingestion-and-Transformation.md).

## Exam Tips / Gotchas

- "Need the fastest path to running containers with the least AWS-specific lock-in, or team already runs Kubernetes elsewhere" -> **EKS**.
- "Need to run containers with the simplest AWS-native setup, no interest in Kubernetes" -> **ECS**.
- "No EC2 instances to manage at all" -> **Fargate** launch type (works under both ECS and EKS).
- "Docker image, but it's a job that finishes and exits, not a service" -> **AWS Batch**, not ECS/EKS.

## Related

- [AWS Batch](../Compute/AWS-Batch.md)
- [AWS Lambda](../Compute/AWS-Lambda.md)
