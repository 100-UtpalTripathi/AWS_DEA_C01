# Amazon EKS (Elastic Kubernetes Service)

> Part of the [Containers](README.md) services.

## Overview

- A way to launch **managed Kubernetes clusters** on AWS.
- **Kubernetes** is an open-source system for automatic deployment, scaling, and management of containerized (usually Docker) applications.
- An **alternative to ECS** - same goal (run and orchestrate containers), but a **different, open-source API** instead of an AWS-proprietary one.
- Worker nodes can run on **EC2** or on **Fargate** (serverless).
- **Kubernetes is cloud-agnostic** - the same API/manifests work on AWS, Azure, GCP, or on-premises.
- **Multi-Region:** EKS has no native multi-Region cluster - deploy **one EKS cluster per Region**.
- Logs and metrics: **CloudWatch Container Insights**.

> **Exam tip:** "already running Kubernetes on-prem or in another cloud, migrating to AWS without rewriting orchestration" -> **EKS**, specifically *because* Kubernetes is cloud-agnostic and avoids locking the workload into an AWS-only API.

## Architecture

A typical EKS cluster spans multiple AZs inside a VPC:

```
VPC (spans 3 AZs)
  Public Subnets  - ELB + NAT Gateway per AZ, EKS Public Service LB
  Private Subnets - EKS Worker Nodes (in an Auto Scaling Group), running EKS Pods
                     EKS Private Service LB for internal-only traffic
```

- Public-facing services get an **EKS Public Service LB** in the public subnets.
- Internal-only services get an **EKS Private Service LB**, kept inside the private subnets.
- Worker nodes live in private subnets, grouped into an **Auto Scaling Group**, each running some number of **Pods**.

## Node Types

| Node Type | Who Manages the EC2 Instances | Notes |
|---|---|---|
| **Managed Node Groups** | EKS creates and manages the nodes for you | Nodes are part of an ASG **managed by EKS**; supports On-Demand or Spot |
| **Self-Managed Nodes** | You create the nodes yourself | Registered to the cluster, managed via **your own** ASG; can start from the prebuilt **Amazon EKS Optimized AMI**; supports On-Demand or Spot |
| **AWS Fargate** | AWS - no nodes at all | No node maintenance, nothing to manage beyond the Pod spec |

> **Exam tip:** "want EKS to handle node lifecycle/scaling for you, still choosing On-Demand vs. Spot" -> **Managed Node Groups**. "need a custom AMI or full control over the node, but still want it in the cluster" -> **Self-Managed Nodes**. "no interest in managing any nodes" -> **Fargate**.

## Pod-Level AWS Access: IRSA and EKS Pod Identity

Pods need to call AWS services (e.g. DynamoDB) securely, without embedding IAM user access/secret keys anywhere.

- **IRSA (IAM Roles for Service Accounts)** - binds a Kubernetes **service account** to an IAM role via the cluster's **OIDC provider**. Any pod using that service account gets temporary STS credentials scoped to just that role's permissions, fetched automatically by the AWS SDK - no static keys anywhere.
- **EKS Pod Identity** - a newer feature with the same end goal (per-pod IAM role, no static keys), but AWS manages the trust relationship for you - no OIDC provider to set up/maintain per cluster. Think "IRSA v2, less setup."
- **Instance profile on worker nodes** - the IAM role attached to the EC2 instances behind a node group. If the *node* has access to a service via its instance profile, *every* pod scheduled on that node can reach it too, even ones that shouldn't - this "blast radius" problem is exactly what IRSA/Pod Identity fix by scoping permissions per pod instead of per node.

> **Exam tip:** "EKS pods need secure access to an AWS service, no AWS credentials embedded in containers" -> **IRSA** or **EKS Pod Identity**, not an instance profile on the worker nodes (too broad - every pod on that node inherits it) and not static IAM user keys in env vars/Kubernetes secrets/S3 (long-lived, don't auto-rotate, and base64-encoded Kubernetes secrets aren't real encryption without KMS envelope encryption on top).

## Data Volumes

- Requires a **StorageClass manifest** defined on the EKS cluster.
- Backed by a **Container Storage Interface (CSI)**-compliant driver.
- Supported storage backends:
  - **Amazon EBS**
  - **Amazon EFS** (works with Fargate)
  - **Amazon FSx for Lustre**
  - **Amazon FSx for NetApp ONTAP**

## EKS vs. ECS (Quick Reference)

A full side-by-side table lives in [02-Service-Comparisons-Tradeoffs/Domain-1-Data-Ingestion-and-Transformation.md](../../../02-Service-Comparisons-Tradeoffs/Domain-1-Data-Ingestion-and-Transformation.md). The short version: **EKS** when portability/Kubernetes-native tooling matters; **ECS** when you want the simplest AWS-native option and don't need Kubernetes itself.

## Related

- [Amazon ECS](Amazon-ECS.md)
- [Amazon ECR](Amazon-ECR.md)
- [Docker Fundamentals](Docker-Fundamentals.md)
- [Amazon EFS](../../Domain-2-Data-Store-Management/Amazon-EFS.md)
- [Amazon EBS](../../Domain-2-Data-Store-Management/Amazon-EBS.md)
