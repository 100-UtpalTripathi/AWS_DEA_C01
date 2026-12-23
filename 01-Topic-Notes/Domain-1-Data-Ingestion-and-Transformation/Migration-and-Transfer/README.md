# Migration & Transfer Services

Index and quick-reference for AWS's migration and transfer services. These get confused with each other constantly because they all answer "how do I move X into AWS?" - but each targets a *different X*. Start here: figure out what you're actually moving, then go to the specific service note.

## Service Index

- [AWS Application Discovery Service](AWS-Application-Discovery-Service.md) - planning phase, inventories on-prem servers
- [AWS Application Migration Service (MGN)](AWS-Application-Migration-Service-MGN.md) - lift-and-shift whole servers
- [AWS Database Migration Service (DMS)](AWS-DMS.md) - migrate/replicate databases, with CDC
- [AWS Schema Conversion Tool (SCT)](AWS-Schema-Conversion-Tool-SCT.md) - convert a database schema between engines
- [AWS DataSync](AWS-DataSync.md) - move files/datasets at scale, over the network
- [AWS Snowball Family](AWS-Snowball-Family.md) - offline, physical bulk data transfer (**end of sale for new customers since Nov 7, 2025**; being discontinued entirely Dec 31, 2026)
- [AWS Storage Gateway](AWS-Storage-Gateway.md) - ongoing hybrid storage access (S3/FSx File, Volume, Tape Gateway), not a one-time transfer
- [AWS Direct Connect](AWS-Direct-Connect.md) - dedicated private network link to AWS, often paired with DataSync
- [AWS Data Exchange](AWS-Data-Exchange.md) - subscribe to third-party datasets
- [AWS Transfer Family](AWS-Transfer-Family.md) - managed FTP/FTPS/SFTP endpoints

## The Core Confusion: What Is Actually Being Moved?

| You're moving... | Use |
|---|---|
| An entire server/VM/application (OS, apps, everything) "as-is" | **AWS MGN** |
| Just a database's data, and/or its schema | **AWS DMS** (data) + **AWS SCT** (schema, only if engines differ) |
| Files/folders between on-prem (or another cloud) and S3/EFS/FSx | **AWS DataSync** |
| A massive one-time bulk dataset, and your network is too slow/expensive | **AWS Snowball** (offline, physical - end of sale for new customers; **AWS Data Transfer Terminal** is AWS's current recommendation) |
| Nothing is being moved - on-prem apps need ongoing, cached access to data durably stored in AWS | **AWS Storage Gateway** (match flavor to protocol: S3/FSx File, Volume (iSCSI), or Tape Gateway) |
| Just a dedicated, private, consistent-bandwidth network link (not a mover by itself) | **AWS Direct Connect** - commonly paired with DataSync for large/recurring transfers |
| Files via FTP/SFTP/FTPS, to/from external partners or users | **AWS Transfer Family** |
| Third-party data you don't own, into your own AWS account | **AWS Data Exchange** |
| Nothing yet - you're still figuring out what you even have on-prem | **AWS Application Discovery Service** |
| Data from a **named SaaS application** (Salesforce, Slack, Zendesk, ServiceNow, SAP) | **[Amazon AppFlow](../Amazon-AppFlow.md)** - not in this folder (it's not a one-time *migration* service), but answers the same "get X into AWS" question when X is SaaS data |

A full criteria-by-criteria comparison (mode, agent requirements, typical scenario) lives in [02-Service-Comparisons-Tradeoffs/Domain-1-Data-Ingestion-and-Transformation.md](../../../02-Service-Comparisons-Tradeoffs/Domain-1-Data-Ingestion-and-Transformation.md).

## Exam Tips / Gotchas

- These services are frequently **used together** in one migration story, not as alternatives to each other: Discovery (plan) -> SCT (convert schema, if needed) -> DMS (migrate data) or MGN (migrate whole server) -> DataSync/Snowball (bulk files) -> Transfer Family (ongoing external file exchange). Direct Connect can underlie any of these as the network path; Storage Gateway is a different kind of thing entirely - ongoing hybrid access, not a step in a migration.
- "Entire server" vs. "just the database" is the single most useful question to ask when a scenario mentions MGN or DMS - they're not interchangeable.
- "More than about a week over the network" is the classic trigger phrase for **Snowball** over DataSync - though Snowball Edge itself is end-of-sale for new customers as of Nov 7, 2025; **AWS Data Transfer Terminal** is AWS's current answer for that same need.
- "Move/migrate/sync a dataset" -> DataSync. "On-prem apps need ongoing, cached, unmodified access to data backed by AWS" -> **Storage Gateway** - this is the single most useful question to ask when a scenario mentions either: is this a one-time move, or ongoing access?
- Data Exchange is about data **you don't own** - don't confuse it with DataSync/DMS/Snowball, which move data you already have.
- **Direct Connect moves nothing by itself** - it's the network pipe. A scenario naming Direct Connect alone as "the migration answer" is skipping the step that actually copies data (usually DataSync).
