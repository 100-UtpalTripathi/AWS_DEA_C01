# Amazon EMR - Scaling, Serverless, and EMR on EKS

> Part of [Amazon EMR](Amazon-EMR.md).

## EMR Automatic Scaling vs. EMR Managed Scaling

| Criteria | EMR Automatic Scaling | EMR Managed Scaling |
|---|---|---|
| Status | The **older** way | Introduced **2020** - the current recommended approach |
| Rules | **Custom scaling rules** you write, based on CloudWatch metrics | AWS computes scaling for you - no custom rules needed |
| Cluster types supported | **Instance groups only** | **Instance groups and instance fleets** |
| Capacity mix | - | Scales **Spot, On-Demand, and Savings Plan** instances **within the same cluster** |
| Workloads | - | Spark, Hive, YARN |

**Managed Scaling behavior:**

- **Scale-up**: adds **core nodes first**, then **task nodes**, up to the specified maximum units.
- **Scale-down**: removes **task nodes first**, then core nodes - never below the configured minimum constraints.
- **Spot nodes are always removed before On-Demand instances** during scale-down.

> **Exam tip:** "mix Spot, On-Demand, and Savings Plan capacity, auto-scaled, within one cluster" -> **EMR Managed Scaling**, not the older Automatic Scaling (which is rule-based and instance-groups-only). Scale-down order to remember: task nodes before core nodes, Spot before On-Demand.

## Cost Optimization for a Provisioned Cluster: S3 + Graviton, and the Spot Risk Ladder

For "configure a cost-effective provisioned EMR cluster for Spark, without compromising reliability" scenarios, two levers carry **zero operational trade-off**:

- **S3 (EMRFS) as the data lake**, instead of HDFS-only storage - keeps data durable independent of the cluster. You can terminate the whole cluster (stop paying for compute) without losing data, then spin up a fresh cluster against the same S3 data later. This is why **ephemeral/transient EMR clusters** depend on S3 rather than HDFS-only.
- **Graviton (ARM) instances** for core and task nodes - supported on EMR since 5.30.0/6.1.0+, giving the same ~20% lower cost / better energy efficiency as plain EC2 Graviton (see [AWS Graviton](../Compute/AWS-Graviton.md)), with **no interruption risk at all** - a straightforward price-performance win.

**Spot Instances carry a real, AWS-documented risk ladder by node type** - don't treat "Spot on EMR" as a single yes/no:

| Node | Spot Risk |
|---|---|
| **Task** | **Safe** - holds no HDFS data; AWS's own docs call this "a strategic way to expand... capacity while minimizing costs" with "minimal effect" if terminated |
| **Core** | **Risky** - holds HDFS data; only use Spot here "when partial HDFS data loss is tolerable" |
| **Primary/Master** | **Riskiest** - only Spot if sudden termination of the *whole cluster* is acceptable |

> **Correction:** a test may mark "Spot Instances for task nodes" as the *wrong* answer in a "pick the two best cost optimizations" question, favoring S3 + Graviton instead - likely because Graviton carries zero trade-off while Spot (even on task nodes) carries some residual interruption risk, which a strict reading of "without compromising reliability" can be used to exclude. Don't walk away thinking Spot-on-task-nodes is actually unsafe - AWS's own guidance explicitly recommends it. In a differently-worded question ("which Spot placement is safest"), task nodes is the correct answer.

> **Exam tip:** Graviton changes the **instance architecture** (guaranteed improvement, no interruption risk); Spot changes the **pricing model** (deeper discount, interruption risk that depends on node type). They're not mutually exclusive - a well-architected cluster commonly combines both (e.g. Graviton Spot task nodes). "Which EMR node type is safe for Spot?" -> task nodes, every time.

## EMR Serverless

- Choose an **EMR release and runtime** (Spark, Hive, Presto) - no cluster to provision.
- Submit work as **job run requests** (scripts/queries).
- EMR **computes the resources your job needs and schedules workers accordingly**, all within **one Region** (across multiple AZs).
- You *can* specify **default worker sizes and pre-initialized capacity** if you want more predictable start times.
- **"Serverless? Really?"** - honestly, you still need to think about worker node sizing/configuration; it's not a complete abstraction away from capacity planning, just automated provisioning.

```bash
aws emr-serverless start-job-run \
  --application-id <application_id> \
  --execution-role-arn <execution_role_arn> \
  --job-driver '{
    "sparkSubmit": {
      "entryPoint": "s3://.../wordcount.py",
      "entryPointArguments": ["s3://DOC-EXAMPLE-BUCKET/output"],
      "sparkSubmitParameters": "--conf spark.executor.cores=1 --conf spark.executor.memory=4g"
    }
  }' \
  --configuration-overrides '{
    "monitoringConfiguration": {
      "s3MonitoringConfiguration": { "logUri": "s3://DOC-EXAMPLE-BUCKET/logs" }
    }
  }'
```

### Access Model

```
IAM user --> AWS CLI --> EMR Serverless Application (Spark/Hive/etc.) <-- Job execution role
                                   |
                                   v
                            Output & logs
```

- The **job execution role** needs: permission for the `emr-serverless.amazonaws.com` service principal to act, any required **S3 access** (scripts + data), **Glue access** (for SparkSQL against the Data Catalog), and relevant **KMS key** access.

### Application Lifecycle

```
Creating -> Created -> Starting -> Started -> Stopping -> Stopped -> Terminated
                           ^____________|
```

- **Not automatic** - you must explicitly call the lifecycle APIs: `CreateApplication`, `StartApplication`, `StopApplication`, and critically **`DeleteApplication`** to avoid ongoing charges.

> **Exam tip:** forgetting to call `DeleteApplication` is a classic "why am I still being billed" scenario for EMR Serverless.

### Pre-Initialized Capacity

- **Spark adds ~10% memory overhead** on top of what's requested for drivers and executors.
- When setting **initial capacity**, provision **at least 10% more** than what the job actually requests, or the job may fail to get the resources it needs.

```bash
aws emr-serverless create-application \
  --type "SPARK" --name "my_application_name" --release-label "emr-6.5.0-preview" \
  --initial-capacity '{
    "DRIVER":   { "workerCount": 5,  "resourceConfiguration": { "cpu": "2vCPU", "memory": "4GB" } },
    "EXECUTOR": { "workerCount": 50, "resourceConfiguration": { "cpu": "4vCPU", "memory": "8GB" } }
  }' \
  --maximum-capacity '{ "cpu": "400vCPU", "memory": "1024GB" }'
```

### EMR Serverless Security

Basically the same security model as cluster-based EMR:

- **EMRFS**: S3 encryption (SSE or CSE) at rest; **TLS in transit** between EMR nodes and S3.
- **S3**: SSE-S3, SSE-KMS.
- **Local disk encryption.**
- **Spark driver-executor communication is encrypted.**
- **Hive <-> Glue Metastore communication uses TLS.**
- Force HTTPS/TLS on S3 bucket policies via the `aws:SecureTransport` condition key.

## EMR on EKS

- Submit **Spark jobs onto an existing Amazon EKS cluster**, **without provisioning a separate EMR cluster**.
- **Fully managed.**
- **Shares the same Kubernetes cluster's resources** between Spark workloads and any other applications already running there (e.g. different Spark versions side-by-side, or entirely unrelated apps) - nodes can mix EC2 and Fargate.

```
Amazon EMR on Amazon EKS
        |
Amazon EKS (shared across apps: Spark 2.4, Spark 3.0, other apps)
        |
EC2 / Fargate nodes, across multiple AZs, backed by S3
```

> **Exam tip:** "already running a Kubernetes/EKS cluster and want to run Spark jobs on the *same* shared infrastructure as other apps" -> **EMR on EKS**, not a separate standalone EMR cluster.

### EMR on EKS Scaling: Vertical Autoscaling vs. KEDA

- **EMR on EKS's own vertical autoscaling** uses the Kubernetes **Vertical Pod Autoscaler (VPA)** to right-size each Spark executor pod's CPU/memory based on observed usage - this is the AWS-managed scaling story for EMR on EKS specifically.
- Since EMR on EKS jobs run as **ordinary Kubernetes pods**, you can also layer on **KEDA** (Kubernetes Event-Driven Autoscaling) - a general-purpose, open-source EKS autoscaler that scales pod counts based on external event sources (SQS queue depth, Kafka consumer lag, Prometheus metrics, etc.), not just CPU/memory.
- KEDA is **not EMR-specific** - it's a broader EKS capability you bolt on, complementary to (not a replacement for) EMR on EKS's built-in vertical autoscaling.

> **Exam tip:** "right-size how much CPU/memory each Spark executor pod gets, automatically" -> EMR on EKS's **vertical autoscaling (VPA)**. "scale the *number* of pods based on an external event source like a queue depth or Kafka lag" -> **KEDA**, layered on top since EMR on EKS workloads are just EKS pods underneath.

## EMR Cluster vs. EMR Serverless vs. EMR on EKS

The three deployment models for the same underlying frameworks (Spark, Hive, Presto):

| Criteria | EMR (classic cluster) | EMR Serverless | EMR on EKS |
|---|---|---|---|
| Infrastructure | You choose/manage EC2 nodes (master/core/task) | AWS-managed workers, no cluster to provision | Runs on your **existing EKS cluster** |
| Storage | HDFS, EMRFS, EBS, local disk - full choice | EMRFS/S3-oriented | Whatever the EKS cluster offers |
| Resource sharing | Dedicated to the EMR cluster | Dedicated to the serverless application | **Shared with other Kubernetes workloads** |
| Scaling | Managed Scaling / Automatic Scaling | Automatic, with optional pre-initialized capacity | Kubernetes-native scaling |
| Best for | Full control, custom instance types, long-running or transient clusters, needs HDFS | Spiky/unpredictable Spark/Hive/Presto jobs, no desire to size clusters | Teams already standardized on EKS wanting Spark alongside other K8s apps |

> **Exam tip:** "need HDFS or fine-grained node control" -> **classic EMR cluster**. "spiky job volume, don't want to size a cluster" -> **EMR Serverless**. "already have an EKS cluster, want Spark to share it with other apps" -> **EMR on EKS**.

## Related

- [Amazon EMR](Amazon-EMR.md)
- [Apache Spark](../Apache-Spark.md)
- [Amazon EKS](../Containers/Amazon-EKS.md)
- [AWS Glue Data Catalog](../../Domain-2-Data-Store-Management/AWS-Glue-Data-Catalog.md)
