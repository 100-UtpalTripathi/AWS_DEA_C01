# Docker Fundamentals

> Part of the [Containers](README.md) services.

## What Is Docker?

- A software development platform for packaging and deploying apps as **containers**.
- A containerized app **runs identically regardless of where it's run** - any machine, no compatibility issues, predictable behavior.
- Works with any language, any OS, any technology - the container carries its own runtime and dependencies.
- Use cases: **microservices architectures**, lift-and-shift of on-premises apps into AWS without rewriting them.

## Docker on a Single Host

A single server (e.g. one EC2 instance) can run **many independent containers** side by side, each with its own app/runtime, all sharing that one host's OS and resources:

```
EC2 Instance
  +-- docker: Java app
  +-- docker: Node.js app
  +-- docker: MySQL
  +-- docker: Java app (another instance)
  +-- ...
```

## Docker vs. Virtual Machines

Docker is "sort of" a virtualization technology, but not really one - it shares resources with the host instead of virtualizing an entire guest OS per workload. That's *why* many containers fit on one server where only a few VMs would.

| | Virtual Machines | Docker Containers |
|---|---|---|
| Isolation layer | **Hypervisor** | **Docker Daemon** |
| Per-workload overhead | A full **Guest OS** per VM | None - containers share the **host OS kernel** |
| Density per server | Lower (each VM carries its own OS) | Higher (no per-container OS) |
| Startup time | Minutes (booting a full OS) | Seconds (just starting a process) |

> **Exam tip:** "why are containers more efficient / denser than VMs on the same hardware?" -> containers share the **host OS kernel** via the Docker Daemon; VMs each need their own **Guest OS** under a hypervisor.

## Where Are Docker Images Stored?

Images live in **Docker Repositories**:

- **Docker Hub** (`hub.docker.com`) - public repository; the default place to find base images for common technologies/OSes (Ubuntu, MySQL, etc.).
- **Amazon ECR** (Elastic Container Registry) - AWS-native:
  - **Private** repositories (the common case for your own app images).
  - A **public** side too: **Amazon ECR Public Gallery** (`gallery.ecr.aws`).

See [Amazon ECR](Amazon-ECR.md) for the full picture on AWS's registry.

## Getting Started with Docker

```
Dockerfile --(docker build)--> Docker Image --(docker run)--> Running Container
                                     |  push                        ^  pull
                                     v                               |
                          Docker Repository (Docker Hub / Amazon ECR)
```

A minimal `Dockerfile`:

```dockerfile
FROM ubuntu:18.04
COPY . /app
RUN make /app
CMD python3 /app/app.py
```

- `FROM` - base image to build on.
- `COPY` - bring app code into the image.
- `RUN` - build-time commands.
- `CMD` - what runs when the container starts.

## Related

- [Amazon ECS](Amazon-ECS.md)
- [Amazon EKS](Amazon-EKS.md)
- [Amazon ECR](Amazon-ECR.md)
