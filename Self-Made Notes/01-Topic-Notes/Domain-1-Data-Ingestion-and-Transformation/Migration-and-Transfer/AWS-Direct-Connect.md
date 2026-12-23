# AWS Direct Connect

> Part of the [Migration & Transfer](README.md) services.

## Overview

- Links your internal network to AWS over a **dedicated, private fiber-optic connection** - "a standard Ethernet fiber-optic cable" from your network to an AWS Direct Connect location, bypassing the public internet entirely.
- Lets you create **virtual interfaces** directly to AWS services (e.g. S3) or to a VPC.
- **Pure networking infrastructure** - it does not transfer, sync, or migrate any data by itself. It's the pipe, not the mover.

## Why Use It

- **Consistent, dedicated bandwidth and lower latency** than a connection routed over the public internet.
- **More reliable** - avoids internet congestion/variability, useful for large or sustained data transfers.
- Often a **compliance/security** requirement - some workloads must not traverse the public internet at all.

## Direct Connect + DataSync: the Common Exam Pairing

AWS's own guidance pairs the two explicitly: **"AWS Direct Connect can significantly improve the reliability and speed of large data migrations when used with DataSync."**

```
On-Prem Network --(dedicated fiber)--> AWS Direct Connect Location --(private link)--> VPC / AWS Service
                                                                                              |
                                                                                   AWS DataSync (actually moves the data)
```

- **Direct Connect** supplies the dedicated, consistent-bandwidth private link.
- **DataSync** supplies the automation, scheduling, validation, and the actual file transfer.
- Neither replaces the other: Direct Connect alone moves nothing; DataSync alone can still run over the public internet, just without Direct Connect's bandwidth/latency guarantees.

## Exam Tips / Gotchas

- "Just a dedicated private network link, not a mover" -> **Direct Connect**. Naming Direct Connect alone as the answer to "how do I migrate this dataset" skips the part that actually moves the data.
- "Recurring, large, high-bandwidth transfers, need both automation and a reliable pipe" -> **Direct Connect + DataSync together**, not either alone.
- Don't confuse Direct Connect (a dedicated line) with a VPN (an encrypted tunnel over the public internet) - Direct Connect is the one that bypasses the internet entirely.

## Related

- [AWS DataSync](AWS-DataSync.md)
- [AWS Storage Gateway](AWS-Storage-Gateway.md)
- [AWS Snowball Family](AWS-Snowball-Family.md)
- [Migration & Transfer Services](README.md)
