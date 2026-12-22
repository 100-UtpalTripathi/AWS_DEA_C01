# Amazon ECS (Elastic Container Service)

> Part of the [Containers](README.md) services.

## Overview

- Amazon's own container orchestration platform.
- Running Docker containers on AWS via ECS = launching **ECS Tasks** on an **ECS Cluster**.
- A **Task Definition** describes what to run (image, CPU/RAM, ports, roles); a **Task** is one running instance of that definition; a **Service** keeps a desired number of Tasks running and replaces ones that die.

## Launch Types

### EC2 Launch Type

- **You provision and maintain the infrastructure** - the EC2 instances themselves.
- Each EC2 instance must run the **ECS Agent** to register itself into the ECS Cluster.
- AWS then takes care of starting/stopping containers **on top of** those instances.

### Fargate Launch Type

- **Serverless** - no EC2 instances to provision or manage at all.
- You just create **Task Definitions** specifying the CPU/RAM each task needs.
- AWS runs ECS Tasks for you based on that spec.
- To scale, simply **increase the number of tasks** - no instance-level scaling to think about.

### Other Launch Types (verified against current AWS documentation - not in the source slides)

- **ECS Anywhere** - run and manage ECS Tasks on your **own infrastructure** (on-premises or another cloud), registered into an ECS Cluster, for teams that can't fully move workloads into AWS yet.
- **ECS Managed Instances** - a newer middle ground: AWS manages the underlying EC2 capacity for you (unlike the EC2 launch type), while still giving more control over the instances than Fargate. Referenced directly by the S3 Files data-volume feature (below), which supports it alongside Fargate.

### EC2 vs. Fargate Launch Type

| Criteria | EC2 Launch Type | Fargate Launch Type |
|---|---|---|
| Infrastructure management | You provision/patch/scale the EC2 instances | None - fully serverless |
| ECS Agent | Must run on every instance | N/A |
| Scaling unit | EC2 instances + tasks | Tasks only |
| Control over the host | Full (instance type, AMI, placement) | None |
| Best for | Needing specific instance types/GPUs, maximizing EC2 Reserved/Spot discounts, dense bin-packing of many small tasks | Minimizing operational overhead, spiky/unpredictable workloads, no desire to manage servers |

> **Exam tip:** "no EC2 instances to manage, pay per task" -> **Fargate**. "need control over instance type or want to use Reserved/Spot pricing directly" -> **EC2 launch type**.

## IAM Roles for ECS

Two distinct roles answer two distinct questions - a classic exam gotcha when conflated:

- **EC2 Instance Profile** (EC2 launch type only) - used by the **ECS Agent itself**, not your application code:
  - Makes API calls to the ECS service.
  - Sends container logs to CloudWatch Logs.
  - Pulls Docker images from ECR.
  - Reads sensitive data from Secrets Manager or SSM Parameter Store on the agent's behalf.
- **ECS Task Role** - what **your application code inside the container** is allowed to do:
  - Each Task (or Service) can have its **own, different** role (e.g. Task A -> S3 access, Task B -> DynamoDB access).
  - Defined directly in the **Task Definition**.

> **Exam tip:** "the container's application code needs access to S3/DynamoDB/etc." -> **ECS Task Role**. "the ECS agent needs to pull images or write logs" -> **EC2 Instance Profile**.

## Load Balancer Integrations

| Load Balancer | Recommendation |
|---|---|
| **Application Load Balancer (ALB)** | Supported and the right default for most use cases; required for dynamic host-port mapping under the EC2 launch type |
| **Network Load Balancer (NLB)** | Only for high-throughput/high-performance needs, or to pair with AWS PrivateLink |
| **Classic Load Balancer (CLB)** | Supported but **not recommended** - lacks advanced features and **doesn't support Fargate** |

## Data Volumes

### Amazon EFS

- Mount an EFS file system directly onto ECS tasks.
- Works for **both EC2 and Fargate** launch types.
- Tasks in **any AZ share the same data** on the EFS file system.
- **Fargate + EFS = fully serverless persistent storage** - no instances and no separate storage layer to manage.
- Use case: persistent, multi-AZ shared storage for containers.

### Amazon S3 Files

- Mount an **S3 bucket exposed as a file system** onto ECS tasks.
- Works for **Fargate and ECS Managed Instances** - the **EC2 launch type is NOT supported**.
- Changes made by the container **sync automatically** back to the S3 bucket.
- Use case: containers that need shared file-style access to data that already lives in S3.

> **Exam tip:** need shared storage across AZs and both launch types -> **EFS**. Need to treat existing S3 data as a mounted file system (but not under the plain EC2 launch type) -> **S3 Files**.

## Related

- [Amazon EKS](Amazon-EKS.md)
- [Amazon ECR](Amazon-ECR.md)
- [Docker Fundamentals](Docker-Fundamentals.md)
- [AWS Batch](../Compute/AWS-Batch.md)
- [Amazon EFS](../../Domain-2-Data-Store-Management/Amazon-EFS.md)
