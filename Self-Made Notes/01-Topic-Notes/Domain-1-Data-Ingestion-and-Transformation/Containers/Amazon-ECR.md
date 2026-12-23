# Amazon ECR (Elastic Container Registry)

> Part of the [Containers](README.md) services.

## Overview

- Store and manage **Docker images** on AWS.
- **Private** repositories (the default for your own images), plus a **public** side: the **Amazon ECR Public Gallery** (`gallery.ecr.aws`).
- **Fully integrated with ECS and EKS** - both can pull images directly from it.
- Backed by **Amazon S3** under the hood.
- Access is controlled entirely through **IAM** - a permission error pulling/pushing an image traces back to a missing **IAM policy**, not an ECR-specific permission system.
- Supports **image vulnerability scanning**, **versioning**, **image tags**, and **image lifecycle policies** (e.g. auto-expire untagged images).

## Typical Flow

```
ECR Repository
  Docker Image A       Docker Image B
        |                     |
        | pull (via IAM Role) | pull
        v                     v
  EC2 Instance (ECS Cluster) / Fargate Task
```

- An ECS task pulls its image from ECR using the IAM role attached to the EC2 instance (EC2 launch type) or the task itself (Fargate) - see [Amazon ECS - IAM Roles](Amazon-ECS.md#iam-roles-for-ecs).

## ECR vs. Docker Hub

| Criteria | Amazon ECR | Docker Hub |
|---|---|---|
| Default visibility | Private (public gallery available) | Public (private repos available on paid tiers) |
| Access control | IAM | Docker Hub's own account/org permissions |
| AWS integration | Native - IAM, ECS/EKS, CloudWatch, S3-backed | None - pulled over the public internet like any registry |
| Typical use | Your own application images, used by ECS/EKS | Public base images (Ubuntu, MySQL, etc.) to build **from** |

> **Exam tip:** "need a private, IAM-governed registry fully integrated with ECS/EKS" -> **ECR**. "need a public base image to build on" -> **Docker Hub** is the conventional source, even in an AWS-centric pipeline.

## Related

- [Amazon ECS](Amazon-ECS.md)
- [Amazon EKS](Amazon-EKS.md)
- [Docker Fundamentals](Docker-Fundamentals.md)
