# AWS Storage Gateway

> Part of the [Migration & Transfer](README.md) services.

## Overview

- A **hybrid-storage appliance**, not a one-time transfer job: "connects an on-premises software appliance with cloud-based storage to provide seamless and secure integration between your on-premises IT environment and the AWS storage infrastructure."
- On-prem applications keep talking to the gateway **unmodified**, via a familiar storage protocol (NFS, SMB, iSCSI, or virtual tape) - the actual bytes live durably in AWS, with **local caching** keeping frequently-used data fast.
- This is **ongoing infrastructure**, not something that runs once and finishes - the key distinction from [AWS DataSync](AWS-DataSync.md).

## The Four Gateway Types

| Gateway | Protocol | Backed By | Use Case |
|---|---|---|---|
| **S3 File Gateway** | NFS / SMB | Amazon S3 | File shares that need to look local but live durably in S3 |
| **FSx File Gateway** | SMB | Amazon FSx for Windows File Server | Low-latency on-prem access to an FSx file share |
| **Volume Gateway** | iSCSI (block storage) | S3 (cached or fully-stored volume architectures) | Block-storage volumes backed by durable cloud storage |
| **Tape Gateway** | Virtual Tape Library (VTL) | S3 / Glacier | Replacing a physical backup-tape process with virtual tapes |

- **Volume Gateway** architectures: **cached volumes** (primary data in S3, only a working cache stored locally) vs. **stored volumes** (full data stored locally, async backed up to S3).
- **Tape Gateway**: "a durable, cost-effective tape-based solution for archiving data in the AWS Cloud" - a drop-in replacement for physical tape infrastructure that existing backup software already expects.

## Storage Gateway vs. DataSync

Both move data between on-prem and AWS, but solve different problems:

| Criteria | Storage Gateway | AWS DataSync |
|---|---|---|
| Nature | Ongoing **hybrid access** - apps keep working against a local interface | **Transfer/migrate/sync** - a job that moves a dataset, once or on a schedule |
| After it runs | Infrastructure stays in place, serving ongoing reads/writes | Data now mostly lives in its new home |
| Protocol model | NFS / SMB / iSCSI / virtual tape | Direct copy into S3 / EFS / FSx |

> **Exam tip:** "our apps need to keep working, unmodified, against a local cached view of data that's durably backed by AWS" -> **Storage Gateway** (match the specific flavor - File/Volume/Tape - to the protocol mentioned in the scenario). "Move/migrate/sync this dataset from on-prem into AWS storage" -> **DataSync**. A scenario about "replace our physical tape backup process" -> **Tape Gateway** specifically, not DataSync or S3 File Gateway.

## Exam Tips / Gotchas

- Storage Gateway is not wrong because it "can't" move data to S3 - it's the wrong answer when the requirement is a one-time bulk migration, because it's built for ongoing hybrid access instead.
- Match the gateway flavor to the protocol named in the scenario: NFS/SMB file access -> S3/FSx File Gateway; iSCSI block volumes -> Volume Gateway; tape backup software -> Tape Gateway.

## Related

- [AWS DataSync](AWS-DataSync.md)
- [AWS Direct Connect](AWS-Direct-Connect.md)
- [AWS Snowball Family](AWS-Snowball-Family.md)
- [Migration & Transfer Services](README.md)
