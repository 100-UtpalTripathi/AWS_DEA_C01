# Amazon S3

## Overview

Amazon S3 (Simple Storage Service) is AWS's object storage service.

- Store and retrieve any amount of data via a flat key-value structure (bucket + key = object).
- Accessed over HTTP(S)/API.
- Foundational to almost every AWS data pipeline:
  - Data lake storage
  - ETL source/sink
  - Static website hosting
  - Backups and archival

This page covers core object mechanics, performance, and event notifications. Deeper dives live in their own notes:

- [S3 Security & Encryption](Amazon-S3-Security-and-Encryption.md) - IAM vs bucket policies, access points, SSE-S3/KMS/C
- [S3 Versioning & Replication](Amazon-S3-Versioning-and-Replication.md) - versioning, CRR/SRR, Replication Time Control
- [S3 Storage Classes & Lifecycle](Amazon-S3-Storage-Classes-and-Lifecycle.md) - the full comparison table and when-to-choose guide
- [Amazon S3 Tables](Amazon-S3-Tables.md) - Iceberg-native managed tables for the data lakehouse
- [Amazon S3 Storage Lens](Amazon-S3-Storage-Lens.md) - organization-wide storage analytics

## S3 Objects

Every object has:

- **Key** - the full path/name of the object within the bucket (e.g. `folder/file.csv`)
- **Value (Body)** - the actual content/data of the object
- **Max object size** - **5 TB (5,000 GB)** per object
- **Metadata** - list of text key/value pairs
  - System-defined or user-defined
- **Tags** - Unicode key/value pairs
  - Up to **10 tags** per object
  - Useful for security (IAM policy conditions) and for targeting Lifecycle rules
- **Version ID** - present only if bucket versioning is enabled

> **Correction:** some source material lists max object size as "50TB" - that's a typo. The official, exam-correct figure is **5 TB (5,000 GB)**.

> **Exam tip:** uploading an object **> 5GB** requires **multi-part upload** (mandatory). AWS recommends using it starting around 100MB even though it's only *required* above 5GB.

## S3 Performance

**Multi-Part Upload**

- Splits a large file into parts and uploads them in parallel.
- Recommended for files > 100MB.
- Mandatory for files > 5GB.

**S3 Transfer Acceleration**

- Routes uploads through the nearest AWS Edge Location, over the fast AWS private backbone network, to the bucket's Region.
- Useful when uploading to a bucket that's geographically far from the uploader (e.g. file in USA, bucket in Australia).
- Compatible with multi-part upload.

**S3 Byte-Range Fetches**

- Parallelize GET requests by requesting specific byte ranges of an object.
- Speeds up large downloads (parallel parts).
- Retrieves only partial data (e.g. just a file's header).
- Gives better resilience - a failed range can be retried alone instead of restarting the whole download.

**S3 Select**

- Retrieve **only a subset of an object's data** using a simple SQL `SELECT` expression, evaluated by S3 itself - instead of pulling the whole object and filtering client-side.
- Works on CSV, JSON, or Parquet objects (optionally compressed).
- Can cut data transfer and app-side processing by a large margin for objects where you only need a few columns/rows out of a much bigger file.

> **Exam tip:** "a single object, pull out a few columns/rows via SQL, no catalog/schema setup, no separate query service" -> **S3 Select**. "query across many objects/a whole dataset as a table, with a persistent catalog" -> that's **Athena**'s job, not S3 Select - S3 Select operates **one object at a time** and has no concept of a table or partitions.

## S3 Event Notifications

- Event types: `s3:ObjectCreated`, `s3:ObjectRemoved`, `s3:ObjectRestore`, `s3:Replication`, etc.
- Filtering by object name/prefix/suffix (e.g. `*.jpg`)
- Native destinations: **SNS**, **SQS**, **Lambda**
- Typical latency: seconds, occasionally a minute or longer
- Classic use case: generate thumbnails automatically when an image is uploaded
- You can create as many "S3 events" as desired

> **IAM permissions gotcha:** the destination (SNS topic / SQS queue / Lambda function) must have a resource policy explicitly allowing the S3 service principal (`s3.amazonaws.com`) to publish/send/invoke, scoped with an `aws:SourceArn` condition matching the bucket ARN. Without that, the notification silently fails.

### S3 Event Notifications with Amazon EventBridge

| Native S3 Event Notifications | S3 + EventBridge |
|---|---|
| Destinations: SNS, SQS, Lambda only | 18+ AWS services as destinations (e.g. Step Functions, Kinesis Data Streams/Firehose) |
| Filtering: key name/prefix/suffix only | Advanced JSON filtering (metadata, object size, name, etc.) |
| No replay | Archive & Replay events |
| Simple, direct | Adds reliable delivery on top |

> **Exam tip:** advanced filtering (object size/metadata) or more than SNS/SQS/Lambda as a destination -> the answer is **S3 + EventBridge**.

## S3 Object Lambda: Transform Data On Retrieval

- Runs a Lambda function on **GET, LIST, or HEAD** requests to transform data *as it's returned*, via an **Object Lambda Access Point** sitting in front of a normal S3 Access Point. AWS's own framing: it "reduces the need" (not "eliminates the need") to store derivative copies of the same object.
- Classic use case: resize an image on-the-fly as it's retrieved, with no stored duplicate versions - attach a Lambda function to an Object Lambda Access Point and it transforms each object in-flight on GET.

> **Correction:** as of **Nov 7, 2025**, S3 Object Lambda is available only to **existing customers and select AWS Partners**, not new customers - worth knowing as a live-exam nuance if a scenario implies a brand-new account adopting it today.

**vs. other transform-shaped services** (a recurring distractor cluster):

| Service | What it actually does | Why it's the wrong fit here |
|---|---|---|
| **Lambda@Edge** | Runs at CloudFront edge locations, for any CloudFront viewer/origin request-response event | Not S3-integrated - no native "transform this S3 object on retrieval" hook |
| **Elastic Transcoder** | Batch media transcoding (pre-convert a whole library) | Offline/batch, not per-request real-time transformation |
| **AWS Step Functions** | Orchestrates multi-step workflows across services | Doesn't itself modify S3 object data on retrieval |

> **Exam tip (memorize):** "modify/resize/redact data *as it's returned* from an S3 GET, no extra stored copies" -> **S3 Object Lambda**. Mnemonic: Object Lambda = Lambda **on an S3 request**; Lambda@Edge = Lambda **on a CloudFront request**. Elastic Transcoder is batch/offline, not per-request. New customers can no longer adopt S3 Object Lambda (Nov 2025+).

## Exam Tips / Gotchas

- File > 5GB -> multi-part upload is **mandatory** (recommended already above 100MB).
- Uploading cross-continent to a distant bucket -> **Transfer Acceleration**.
- Need only part of a file, or resilient parallel downloads -> **Byte-Range Fetches**.
- Need a SQL subset of **one** object's columns/rows, no catalog -> **S3 Select**. Need SQL across a whole cataloged dataset -> **Athena**.
- Need advanced event filtering or more than SNS/SQS/Lambda -> **S3 + EventBridge**.
- S3 event destinations need a resource policy allowing `s3.amazonaws.com` (with `aws:SourceArn`), or notifications silently fail.
- Transform data as it's returned from a GET, no duplicate copies -> **S3 Object Lambda** (new-customer access restricted since Nov 2025).

## Related Services

- [AWS KMS](../../Domain-4-Data-Security-and-Governance/AWS-KMS.md)
- [AWS IAM](../../Domain-4-Data-Security-and-Governance/AWS-IAM.md)
- [Amazon EventBridge](../../Domain-1-Data-Ingestion-and-Transformation/Amazon-EventBridge.md)
- [Amazon S3 Access Control](../../Domain-4-Data-Security-and-Governance/Amazon-S3-Access-Control.md)
