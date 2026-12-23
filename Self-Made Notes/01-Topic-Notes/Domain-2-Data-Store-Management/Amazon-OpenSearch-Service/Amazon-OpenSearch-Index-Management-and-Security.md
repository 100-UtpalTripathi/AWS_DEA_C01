# Amazon OpenSearch - Index Management and Security

> Part of [Amazon OpenSearch Service](Amazon-OpenSearch-Service.md).

## Index State Management (ISM)

Automates index lifecycle policies. Examples:

- Delete old indices after a period of time.
- Move indices to **read-only** after a period of time.
- Move indices **hot -> UltraWarm -> cold** over time.
- Reduce replica count over time.
- Automate index snapshots.

- ISM policies run **every 30-48 minutes**, with **random jitter** so they don't all fire at once.
- Can send **notifications** when a policy action completes.

## Index Rollups and Transforms

| Feature | Purpose |
|---|---|
| **Index rollups** | Periodically roll up old data into **summarized** indices - saves storage; the new index typically has fewer fields and coarser time buckets. |
| **Index transforms** | Similar mechanism, but aimed at creating a **different view** for analyzing data differently (groupings/aggregations), not just storage savings. |

## Cross-Cluster Replication

- Replicates **indices, mappings, and metadata** across domains.
- Use cases: **high availability** during an outage; replicating data **geographically** for lower read latency.
- A **"follower"** index pulls data from a **"leader"** index.
- Requires **fine-grained access control** and **node-to-node encryption**.
- **"Remote Reindex"** lets you copy indices from one cluster to another **on demand**, outside the leader/follower replication model.

## Security

- **Resource-based policies**, **identity-based policies**, **IP-based policies** - an OpenSearch-specific access policy layered on top of standard IAM.
- **Request signing** (SigV4).
- **VPC** deployment for network isolation.
- **Encryption at rest** via **KMS**.
- **Encryption in transit** via **HTTPS (TLS)**.
- **Authentication**: **IAM**, or **Cognito**-based.
  - **Cognito** specifically lets end-users log into **OpenSearch Dashboards** through an **enterprise identity provider** (e.g. Microsoft Active Directory) via **SAML** - the federation path for organizations that don't want to manage IAM users directly for every dashboard viewer.

### Securing Dashboards

Getting from *outside* a VPC to a Dashboards UI *inside* one is the recurring challenge:

- **Cognito** for user authentication.
- An **Nginx reverse proxy on EC2**, forwarding to the OpenSearch domain.
- An **SSH tunnel** for port 5601 (the Dashboards port).
- **VPC Direct Connect** or **VPN** for full private network access.

```
On-Premises Client / Active Directory --> Reverse Proxy (EC2, in VPC subnet) --> OpenSearch Domain
```

## Performance

- **JVM memory pressure** can result from:
  - **Unbalanced shard allocation** across nodes.
  - **Too many shards** in the cluster.
- **Fewer shards** often improves performance once you're hitting `JVMMemoryPressure` errors.
- **Delete old/unused indices** as a first, cheap mitigation.

## Amazon OpenSearch Serverless

- **On-demand autoscaling** - no domain capacity to plan.
- Works against **"collections"** instead of provisioned domains - a collection is **"search"** or **"time series"** type.
- **Always encrypted** with your KMS key; encryption at rest is **required**, not optional.
- **Data access policies** can be configured across many collections at once.
- Capacity measured in **OpenSearch Compute Units (OCUs)**:
  - You can set an **upper limit**.
  - The **lower limit is always 2 OCUs for indexing + 2 OCUs for search** - there's a floor, it's never truly zero.

### Managed Domains vs. OpenSearch Serverless

| Criteria | Managed Domains | OpenSearch Serverless |
|---|---|---|
| Unit | Provisioned **domain** (nodes you size) | **Collection** (search or time-series) |
| Scaling | Manual (scale up/down without downtime, but you trigger it) | **Automatic**, on-demand |
| Encryption at rest | Optional | **Required**, always on your KMS key |
| Capacity model | Instance types/counts | **OCUs**, floor of 2+2 |
| Best for | Predictable workloads, full control over node sizing/tiers | Unpredictable/spiky workloads, minimal ops |

> **Exam tip:** "don't want to size nodes or plan capacity for search workload" -> **OpenSearch Serverless**. "need UltraWarm/cold storage tiers or fine-grained node control" -> **managed domains** (Serverless doesn't expose the hot/warm/cold tiering model).

## Related

- [Amazon OpenSearch Service](Amazon-OpenSearch-Service.md)
- [Amazon OpenSearch - Architecture and Storage](Amazon-OpenSearch-Architecture-and-Storage.md)
- [AWS KMS](../../Domain-4-Data-Security-and-Governance/AWS-KMS.md)
