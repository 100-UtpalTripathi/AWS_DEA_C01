# Amazon SageMaker Fundamentals

## Amazon SageMaker AI - Overview

- **Fully managed service** for developers/data scientists to build, train, and deploy ML models.
- Solves a real pain point: doing the **entire** ML lifecycle (data prep, training, tuning, deployment) in one place, and provisioning the servers for it, is normally difficult and fragmented across tools.
- Simplified ML process:

```
Historical Data (features + label) --> Build ML Model --> Train & Tune --> Apply model to New Data --> Prediction
e.g. years of IT experience, years of AWS experience, time on course  -->  predicted exam score
```

## SageMaker Feature Store

- A **feature** is a property used to train an ML model - e.g. predicting political party from "features" like address, income, age.
- ML models need **fast, secure access** to feature data for training - and keeping features **organized and shareable across models** is its own challenge, which is exactly what Feature Store solves.
- **Where features come from is up to you** - Feature Store doesn't generate features, it organizes and serves ones you've already engineered.

### How It Organizes Data

| Concept | Role |
|---|---|
| **Feature Group** | A table-like collection of related features |
| **Record identifier** | The "primary key" within a Feature Group |
| **Feature name** | The individual feature/column |
| **Event time** | Timestamp of when the feature value was recorded - enables point-in-time correctness |

### Data Ingestion and Access

```
Data Ingestion (streaming or batch)
  Amazon Kinesis / Amazon MSK --> Online Store  --(PutRecord / GetRecord API)--> low-latency, real-time inference
  Spark, Data Wrangler, others --> Offline Store (S3) --(batch, via Athena/Data Wrangler/etc.)--> training
```

- **Online Store**: low-latency, real-time access via `PutRecord`/`GetRecord` APIs - built for serving features at **inference time**.
- **Offline Store**: backed by **S3**, for **batch** access - works with anything that reads from S3 (Athena, Data Wrangler, Spark). **Automatically creates a Glue Data Catalog** for the offline store, so it's immediately queryable.

> **Exam tip:** "need real-time, low-latency feature lookups during inference" -> **Online Store**. "need to batch-train a model against historical features, queryable via SQL" -> **Offline Store (S3) + the auto-generated Glue Data Catalog**, queried via Athena.

### Security

- **Encrypted at rest and in transit.**
- Works with **KMS customer master keys**.
- **Fine-grained access control with IAM.**
- Can be secured with **AWS PrivateLink**.

## SageMaker ML Lineage Tracking

- Creates and stores your **ML workflow (MLOps)** history - a running record of your models, for **auditing and compliance**.
- Tracking entities can be created **automatically** (by SageMaker itself during jobs) or **manually**.
- Integrates with **AWS Resource Access Manager (RAM)** for **cross-account lineage** - tracking a model's provenance even when pieces of the pipeline span multiple AWS accounts.

### Lineage Entities

| Entity | What It Represents |
|---|---|
| **Trial component** | A processing job, training job, or transform job |
| **Trial** | A model composed of trial components |
| **Experiment** | A group of Trials for a given use case |
| **Context** | A logical grouping of entities |
| **Action** | A workflow step or model deployment |
| **Artifact** | An object/data - e.g. an S3 bucket, or an image in ECR |
| **Association** | Connects two entities, with an optional type: `ContributedTo`, `AssociatedWith`, `DerivedFrom`, `Produced`, `SameAs` |

### Querying Lineage

- Use the **`LineageQuery`** API, part of the **SageMaker SDK for Python**.
- Answers questions like "find all models/endpoints that use a given artifact."
- Can produce a **visualization** of the lineage graph (requires an external `Visualizer` helper class).

> **Exam tip:** "need an auditable history of exactly which data/code/jobs produced a given model, including across AWS accounts" -> **SageMaker ML Lineage Tracking**, not a hand-rolled logging system - it's purpose-built MLOps provenance tracking with native RAM cross-account support.

## Exam Tips / Gotchas

- **The official DEA-C01 exam guide explicitly keeps "perform ML training and inferences" out of scope.** Feature Store, Data Wrangler, and SageMaker Catalog/Unified Studio show up because the exam tests *using* these artifacts inside a data pipeline (serving/storing/cataloging features and data) - not the mechanics of training or tuning a model. Don't over-invest in SageMaker training internals for this exam; the data-engineering-adjacent pieces (Feature Store, Data Wrangler, lineage, catalogs) are the actual testable surface.
- Feature Store is an **organizer and server** for features you've already built - it doesn't do feature engineering itself.
- **Online Store = low-latency inference. Offline Store = S3-backed batch training data, auto-cataloged in Glue.** This split mirrors the broader "hot path vs. batch path" pattern seen elsewhere in this vault (e.g. Kinesis Data Streams vs. Firehose).
- Lineage Tracking's **Association types** (`ContributedTo`, `DerivedFrom`, `Produced`, etc.) describe *how* two entities relate, not just *that* they relate - useful for precisely answering "what fed into this model" questions.

## Related

- [SageMaker Data Labeling and Preparation](02-SageMaker-Data-Labeling-and-Preparation.md)
- [Amazon Kinesis Data Streams](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Amazon-Kinesis-Data-Streams/Amazon-Kinesis-Data-Streams.md)
- [Amazon MSK](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Amazon-MSK.md)
- [AWS Glue Data Catalog](../01-Topic-Notes/Domain-2-Data-Store-Management/AWS-Glue-Data-Catalog.md)
- [Amazon Athena](../01-Topic-Notes/Domain-3-Data-Operations-and-Support/Amazon-Athena/Amazon-Athena.md)
- [AWS KMS](../01-Topic-Notes/Domain-4-Data-Security-and-Governance/AWS-KMS.md)
- [AWS IAM](../01-Topic-Notes/Domain-4-Data-Security-and-Governance/AWS-IAM.md)
