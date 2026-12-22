# Test Series Review — Extra Concepts & Tradeoffs

Running log of concepts, gotchas, and tradeoffs that came up from questions marked incorrect in test series. Flat list, most recent entry at the bottom — for memorization and revision, not full note-taking (if a gap turns out to be a whole missing topic, it should get a proper note under `01-Topic-Notes/` instead, and just a link left here).

<!--
## <topic> — <date>

**Task:** 

**Basics:** 

**Correct way:** 

**Doesn't work:** 

**Related concepts (tradeoffs):** 
-->

## EKS pods accessing AWS services (DynamoDB) — 2026-12-21

**Task:** EKS pods need secure access to DynamoDB, no AWS credentials embedded in containers.

**Basics:**
- **IAM role** -> identity assumed temporarily for permissions, no long-lived keys (unlike an IAM user's access/secret key).
- **OIDC provider on EKS** -> lets the cluster's Kubernetes service accounts be trusted by IAM, the same way an EC2 instance profile lets an EC2 instance assume a role.
- **Service account** -> a Kubernetes-level identity attached to a pod (like a "login" the pod runs as inside the cluster).

**Correct way:** **IRSA (IAM Roles for Service Accounts)** — bind a Kubernetes service account to an IAM role via the cluster's OIDC provider. Any pod using that service account gets temporary STS credentials scoped to just that role's permissions, fetched automatically by the AWS SDK. No static keys anywhere.

Example: Pod A runs as service account `sa-dynamo-writer` -> bound to role `DynamoWriterRole` (only `dynamodb:PutItem`). Pod B on the *same node* runs as a different service account bound to a read-only role. Each pod only gets what its own role allows, even though they share a node.

**Doesn't work:**
- Env vars with IAM user access/secret key -> credentials hardcoded into the pod spec/image, visible to anyone who can `describe` the pod, never auto-rotate.
- Credentials stored in S3, fetched by pod -> still static long-lived keys, just relocated; exposed if the bucket or its access is ever misconfigured.
- Kubernetes secrets mounted as volumes -> secret data is only base64-encoded (trivially decodable, not real encryption) unless you add KMS envelope encryption on top; still a static credential sitting in the cluster.

**Related concepts (tradeoffs):**
- **Instance profile on worker nodes** -> IAM role attached to the EC2 instances behind the EKS node group. Example: if the *node* has DynamoDB access via instance profile, *every* pod scheduled on that node can reach DynamoDB, even ones that shouldn't — this "blast radius" problem is exactly what IRSA fixes by scoping permissions per pod instead of per node.
- **EKS Pod Identity** -> newer AWS feature, same end goal as IRSA (per-pod IAM role, no static keys), but AWS manages the trust relationship for you — no need to set up/maintain an OIDC provider per cluster yourself. Think "IRSA v2, less setup."

## DynamoDB capacity mode for a major sale event — 2026-12-21

**Task:** DynamoDB table must handle a sale event expected to be 3x larger than previous sales — sudden, massive traffic spike.

**Basics:**
- **Provisioned capacity mode** -> you set Read/Write Capacity Units (RCU/WCU) ahead of time; DynamoDB throttles requests once that ceiling is hit.
- **On-Demand capacity mode** -> no capacity planning at all; DynamoDB serves however many requests arrive, billed per request instead of per pre-booked unit.
- **DynamoDB Auto Scaling** -> a feature that works *with* provisioned mode — watches a CloudWatch utilization metric and raises/lowers the provisioned RCU/WCU automatically, but only after a target-utilization alarm fires.

**Correct way:** switch to **On-Demand mode** — scales in real time to the actual request rate, so a sudden spike on sale day is simply served, with no pre-planning or lag.

Example: normal traffic ~500 requests/sec, sale-day traffic jumps to ~1500 requests/sec within minutes. On-Demand just absorbs it. Provisioned + Auto Scaling instead has to wait for CloudWatch to detect sustained high utilization (e.g., >70% for a couple of minutes) before it adds capacity — during that gap, requests get throttled.

**Doesn't work:**
- DynamoDB **Auto Scaling** (provisioned mode) -> reactive, not instant; can throw `ProvisionedThroughputExceededException` during the detection lag before it scales up.

**Related concepts (tradeoffs):**
- **Provisioned vs on-demand cost** -> on-demand is pay-per-request (higher unit cost), provisioned is cheaper for steady, predictable load. Example: a table with flat, well-known daily traffic should stay on provisioned (cheaper); this sale-event table should move to on-demand because the spike is sharp, short-lived, and hard to predict in advance.
- **Adaptive capacity** -> a separate, always-on DynamoDB feature that reshapes how *existing* throughput is distributed across partitions when one partition key gets disproportionately hot (e.g., one viral product ID). It doesn't add new total capacity, so it wouldn't fix a table-wide spike like this sale event — different problem than what capacity mode solves.

## Row-Level Security + "login with Amazon.com account" (choose TWO) — 2026-12-21

**Task:** app needs (1) Row Level Security (RLS) in its database and (2) users to sign in with their existing Amazon.com account. Pick two valid database + auth combos.

**Basics:**
- **Row-Level Security (RLS)** -> a database engine feature that restricts which *rows* a query can see/modify based on who's running it, enforced inside the DB itself (not in application code).
- **Amazon Cognito** -> managed user-identity service. **User Pools** = a sign-up/sign-in directory you own; **Identity Pools** = exchange a login token (from a User Pool, Google, SAML, or "Login with Amazon") for temporary AWS credentials.
- **Login with Amazon (LWA)** -> an OAuth identity provider that lets users sign in with their existing Amazon.com account; it plugs into Cognito as one of several supported federated identity providers.

**Correct way:** two valid combos, both pairing a database with **native RLS support** + **Cognito** for the Amazon.com login:
- **Amazon Redshift** (built-in RLS policies on tables) + Cognito.
- **Amazon RDS for PostgreSQL** (native RLS via Postgres `CREATE POLICY`) + Cognito.

Example: a retail dashboard where each seller should only see their own orders -> an RLS policy filters `orders` rows by `seller_id = current_user`, while Cognito (federated to Login with Amazon) handles verifying "who is `current_user`" in the first place.

**Doesn't work:**
- **Amazon Aurora** -> marked wrong in this question because the given answer treats it as lacking "native" Cognito/Amazon.com integration, even though Aurora PostgreSQL supports RLS the same way RDS PostgreSQL does. Likely a test-maker's arbitrary RDS-vs-Aurora distinction rather than a real AWS limitation (Cognito authenticates users and doesn't care which Postgres-compatible backend is behind it) — worth remembering this question's expected answer, not necessarily the technical truth.

**Related concepts (tradeoffs):**
- **Cognito User Pools vs Identity Pools** -> User Pools is the directory + login screen; Identity Pools is the piece that turns *any* login (including Login with Amazon) into temporary IAM credentials. For "sign in with Amazon.com," Login with Amazon is configured as a federated identity source feeding a Cognito Identity Pool.
- **Redshift RLS vs Postgres (RDS/Aurora) RLS** -> same concept, different engines: Redshift added RLS as a warehouse-level feature on top of its columnar engine, while RDS/Aurora PostgreSQL RLS comes from native Postgres row-security policies. Same security outcome, different underlying implementation.
- **DynamoDB fine-grained access control** -> DynamoDB has no built-in "RLS," but gets a similar effect via IAM policy condition keys (`dynamodb:LeadingKeys`) tied to a Cognito identity, restricting a user to only their own items. Useful contrast: different AWS databases solve "restrict access to a user's own rows/items" in different ways.

## GuardDuty vs Inspector vs Macie vs Security Hub vs Access Analyzer — 2026-12-21

**Concept:** these all sound like "security scanning" services but each answers a different question — exam questions hinge on matching the scenario's trigger phrase to the right one.

**Basics (what each actually does, with an example):**
- **Amazon GuardDuty** -> continuous *threat detection*. Watches VPC Flow Logs, CloudTrail, DNS logs, S3 data events, EKS audit logs; ML + threat-intel feeds flag *active malicious/anomalous behavior*.
  - Example: an EC2 instance suddenly starts calling out to a known crypto-mining pool, or an IAM access key is suddenly used from a new country -> GuardDuty finding.
- **Amazon Inspector** -> automated *vulnerability scanning* of your own workloads (EC2, container images in ECR, Lambda). Finds known CVEs and unintended network exposure.
  - Example: an EC2 instance is running an old OpenSSL version with a published CVE -> Inspector flags it for patching, before anyone exploits it.
- **Amazon Macie** -> *sensitive data discovery*, scoped to S3. ML + pattern matching finds PII, credentials, financial data sitting in buckets.
  - Example: a data lake bucket accidentally contains a CSV with customer SSNs and card numbers -> Macie finds and flags it.
- **AWS Security Hub** -> *aggregator/dashboard*, not its own detector. Collects findings from GuardDuty, Inspector, Macie, Config, IAM Access Analyzer into one place, plus runs compliance benchmarks (CIS, PCI-DSS).
  - Example: a security team wants one view of every finding across every account in an AWS Organization -> Security Hub, not any single detector.
- **AWS IAM Access Analyzer** -> finds resources (S3 buckets, IAM roles, KMS keys, Lambda, etc.) shared with something *outside* your account/org — unintended external exposure, not malicious activity.
  - Example: a developer's S3 bucket policy accidentally grants read access to an unrelated AWS account -> Access Analyzer flags that external share.

**Exam trigger phrases -> service:**

| Phrase in the question | Service |
|---|---|
| Compromised instance / unusual API calls / malicious traffic | GuardDuty |
| Known vulnerabilities / CVEs / patching EC2, containers, Lambda | Inspector |
| Discover PII / sensitive data in S3 | Macie |
| Centralized findings view / compliance standard (CIS, PCI) | Security Hub |
| Resource shared outside the account / unintended public access | IAM Access Analyzer |

**Related concepts (tradeoffs):**
- **AWS Config** -> tracks resource *configuration* changes and checks them against rules (e.g. "is EBS encryption enabled everywhere") — about compliance/drift over time, not live threats or vulnerabilities. Its evaluations can also feed into Security Hub.
- **AWS Trusted Advisor** -> broad best-practice checks across cost, performance, security, fault tolerance, service limits — shallower and more general than any service above; good for a quick account health check, not deep scanning.
- **AWS WAF vs Shield** -> a different layer entirely: WAF filters malicious web requests (SQLi, XSS) at the app layer, Shield protects against DDoS at the network layer. Neither scans your resources — they block attacks in transit.

> **Exam tip:** "sensitive data" + "S3" -> Macie. "Vulnerability" + "EC2/container/Lambda" -> Inspector. "Suspicious/anomalous activity" + "account/network behavior" -> GuardDuty. "Single dashboard across all of these" -> Security Hub. "Externally shared resource" -> IAM Access Analyzer.

## Redshift Spectrum cross-account access to S3 — 2026-12-21

**Task:** Redshift Spectrum (Account A) needs to query an S3 bucket that lives in a different AWS account (Account B), without making the bucket public.

**Basics:**
- **Redshift Spectrum** -> queries data directly in S3 (via external tables) using an IAM role attached to the cluster; it doesn't copy data into Redshift first.
- **IAM role chaining** -> one IAM role's permissions let it assume a second IAM role (possibly in another account); the caller ends up using the second role's permissions temporarily.
- **Resource-based policy (e.g., S3 bucket policy)** -> a policy attached to the resource itself (not to a user/role) that can name a principal from a *different* AWS account and grant it access directly — this is how cross-account access normally works without any role-assumption.

**Correct way:** confirmed against AWS docs (docs.aws.amazon.com/redshift/latest/dg/c-spectrum-iam-policies.html) — two valid, AWS-documented options exist:
1. **IAM role chaining** -> create a role in Account B (the S3 account) with S3 permissions on the bucket; the Redshift cluster's own role in Account A is granted permission to assume it; Account B's role trusts Account A's role. Both ARNs are passed comma-separated to `IAM_ROLE` in `CREATE EXTERNAL SCHEMA` (up to 10 chained roles). This is what the pasted question's answer describes.
2. **Direct bucket policy** -> simpler alternative, no second role needed: Account B just adds a bucket policy naming Account A's existing Redshift IAM role ARN as principal, granting it `s3:GetObject`/`s3:ListBucket`/etc. directly.

Example: Account A's cluster role is `MyRedshiftRole`. Account B creates `AcmeDataRole` with S3 read permissions and a trust policy allowing `MyRedshiftRole` to assume it. Query uses `iam_role 'arn:...:role/MyRedshiftRole,arn:...:role/AcmeDataRole'` — Redshift assumes `MyRedshiftRole`, which assumes `AcmeDataRole`, which actually reads the S3 data.

**Doesn't work:**
- Making the S3 bucket public / using a bucket ACL -> exposes data beyond just the Redshift cluster, violates least privilege.
- Network-level fixes (VPC peering, VPC endpoints alone) -> cross-account S3 access is a **permissions** problem (IAM/bucket policy), not a network-reachability problem; S3 is already reachable publicly via its endpoint, the blocker is always authorization.

**Related concepts (tradeoffs):**
- **Role chaining vs direct bucket policy** -> chaining is useful when Account B wants to keep full control of a role scoped only to specific access patterns (and can revoke the trust relationship independently); a direct bucket policy is simpler when Account B is fine naming Account A's role directly. Exam answers favor whichever one the scenario explicitly describes — here it's chaining because the explanation describes "create a role in the S3 account... assume this role."
- **S3 Access Points** -> an alternative, newer pattern for simplifying access to a shared bucket (including cross-account) by creating named access points with their own policies, instead of one large bucket policy — same underlying permissions model, different management ergonomics.

## Redshift system tables for query performance — 2026-12-21

**Task:** analyze query execution times and identify long-running queries on a Redshift cluster — which system table/view to query.

**Basics (naming convention — all prefixes share the `STL_`/`STV_`/`SVL_`/`SVV_`/`SYS_` pattern, so the prefix itself tells you the category):**
- **STL_** -> log tables, generated from Redshift's internal logs, persisted to disk (real history over time).
- **STV_** -> virtual/transient tables, a snapshot of current in-memory cluster state — not persisted, resets on restart, not reliable for history.
- **SVL_** -> views joining multiple STL log tables together for convenience.
- **SVV_** -> views joining STV tables with catalog (`PG_`) tables for convenience.
- **SYS_** -> newer unified monitoring views AWS now actively recommends over the older STL/SVL ones for query history — easier columns, works consistently across provisioned clusters, Redshift Serverless, and concurrency scaling (older STL/SVL/STV tables don't all cover serverless/concurrency scaling the same way).

**Correct way (confirmed via docs.aws.amazon.com/redshift/latest/dg/r_STL_QUERY.html):** **STL_QUERY** — an STL log table with query text, start/end time (UTC, includes queue time), `aborted` flag, concurrency-scaling status. Built exactly for "which queries ran, how long did each take."

Example: `SELECT query, substring(querytext,1,40), starttime, endtime, DATEDIFF(ms, starttime, endtime) AS duration_ms FROM stl_query ORDER BY duration_ms DESC LIMIT 10;` -> top 10 slowest queries.

> AWS's own STL_QUERY doc page now says: *"We recommend that you use the SYS monitoring view SYS_QUERY_HISTORY for your queries"* — same job, newer/easier view. Note: `query` (STL_QUERY) and `query_id` (SYS_QUERY_HISTORY) are different ID schemes and can't be joined across the two families.

**Doesn't work:**
- **STV_BLOCKLIST** -> disk blocks (1 MB each) currently used per slice/table/column; about storage/vacuum, not query timing. Superuser only.
- **STV_TBL_PERM** -> permanent-table info (row counts, block counts per slice) across all databases; about storage, not execution time.
- **STL_WLM_QUERY** -> does have queue/execution time, but scoped to a query's WLM (Workload Management) service class — answers "how long did this query wait/run in its queue," not a general "which queries took longest" view. (Also has a SYS_QUERY_HISTORY recommendation banner now.)

**Related concepts (tradeoffs) — covers the other ways this same question gets asked:**
- **SVL_QUERY_SUMMARY** -> per-step aggregated stats for one query (`maxtime`, `avgtime`, `rows`, `is_diskbased`) across all nodes — use when the question is "which *step* of this query's plan was slow," not total duration. AWS recommends `SYS_QUERY_DETAIL` as its replacement.
- **SVL_QUERY_REPORT** -> same idea as SVL_QUERY_SUMMARY but per-slice (not aggregated) — use for diagnosing *skew* across node slices within one query.
- **STL_EXPLAIN** -> the actual `EXPLAIN` plan (`nodeid`, `parentid`, `plannode`) for a submitted query — use when the question is about the query *plan/strategy*, not how long it took. Only covers main provisioned clusters, not concurrency scaling or serverless. AWS recommends `SYS_QUERY_EXPLAIN` as its replacement.
- **SVV_TABLE_INFO** -> not about query timing at all — table-level health: size, `unsorted`, `stats_off` (0 = fresh stats, 100 = stale -> run `ANALYZE`), `skew_rows`/`skew_sortkey1`. Use when the question is "why are queries against this *table* slow" (design/maintenance issue) rather than "which query took longest."
- **STL_WLM_QUERY** again, as contrast -> if the scenario specifically mentions WLM queues/service classes, this (or SYS_QUERY_HISTORY) is the right table, not plain STL_QUERY.

> **Exam tip:** "execution time / identify long-running queries" -> STL_QUERY (or SYS_QUERY_HISTORY). "Which step/node was slow" -> SVL_QUERY_SUMMARY / SVL_QUERY_REPORT. "Query plan" -> STL_EXPLAIN. "Table has skew / stale stats" -> SVV_TABLE_INFO. "WLM queue wait time" -> STL_WLM_QUERY. "Disk blocks / vacuum" -> STV_BLOCKLIST. "Row/block counts per table" -> STV_TBL_PERM.

## EC2 instance type selection: c6g.2xlarge for compute-intensive + cost-effective — 2026-12-21

**Task:** pick an EC2 instance type for compute-intensive, cost-sensitive data processing/preprocessing (preparing data for ML).

**Basics (instance type naming, confirmed via docs.aws.amazon.com/ec2/latest/instancetypes/instance-type-names.html):** name = `[family][generation][options].[size]`.
- **Family letter:** `c` = compute optimized, `m` = general purpose, `r` = memory optimized, `p` = GPU accelerated, `i` = Intel-specific family.
- **Generation number:** e.g. the `6` in `c6g`, `5` in `m5`/`r5a`, `3` in `p3` — just the version of that family.
- **Options letters (3rd position):** `g` = AWS Graviton processor (ARM-based), `a` = AMD processor (no letter = Intel, the default), `n` = network **and EBS** optimized, `d` = instance store volumes included.
- **AWS Graviton** = AWS's own ARM-based CPU. AWS's current official claim: Graviton instances cost **up to 20% less** than comparable x86 instances and use **up to 60% less energy** — confirmed on aws.amazon.com/ec2/graviton.

> **Correction:** the pasted explanation's "Graviton2 gives up to 7x the performance of first-generation Graviton" is the commonly-cited figure from AWS's original 2019 Graviton2 launch announcement, but it could not be re-confirmed from AWS's current live Graviton page in this pass (that announcement page now 404s). Treat the **20% cost / 60% energy** figures above as the solid, currently-confirmed numbers to cite; treat "7x" as a historical claim, not something to quote confidently as current doc language.

**Correct way:** **c6g.2xlarge** — `c` (compute-optimized family, matches "compute-intensive") + `g` (Graviton processor, matches "cost-effective"). Right family for the bottleneck (CPU) and right processor for the cost goal.

**Doesn't work:**
- **m5.large** -> `m` = general purpose (balanced compute/memory/network, not specialized for a compute-heavy bottleneck); no Graviton cost edge either (no `g`).
- **p3.2xlarge** -> `p` = GPU-accelerated, built for deep learning *training*/GPU-bound work, not general data preprocessing — GPU instances cost much more, so it fails the "cost-effective" requirement for a non-GPU workload.
- **r5a.large** -> `r` = memory-optimized (fits a RAM-bound workload, not compute-bound) + `a` = AMD (a real x86 cost optimization, but doesn't get Graviton's ARM price edge).

**Related concepts (tradeoffs):**
- **Family choice by bottleneck** -> CPU-bound -> `c` (compute optimized); RAM-bound (big in-memory datasets, caching) -> `r` (memory optimized); GPU/ML training -> `p` (or inference-specific `inf1`/`inf2` using AWS Inferentia chips); balanced/unsure -> `m` (general purpose) as the safe default.
- **Processor suffix tradeoff** -> no letter = Intel, `a` = AMD (both x86), `g` = Graviton (ARM). Graviton is cheaper/more efficient per AWS's own figures, but needs ARM64-compatible software — the gotcha: if a scenario mentions **legacy x86-only binaries/software**, that's a reason to *not* pick a Graviton instance despite the cost win.
- **Other option letters worth recognizing** -> `n` = network+EBS optimized (high-throughput networking workloads), `d` = instance store included (local NVMe, e.g. for temporary/scratch storage), `z` = high CPU clock frequency, `e` = extra storage/memory/GPU memory variant.
- **Graviton shows up across the DEA exam, not just EC2** -> Glue, EMR, Lambda, RDS/Aurora, OpenSearch, and ElastiCache all offer Graviton-based options — "reduce cost" scenarios anywhere in the vault should make you think "is a Graviton option available here," same logic as this entry.

> **Exam tip:** "compute-intensive + cost-effective" -> `c*g` (compute family + Graviton). "GPU / deep learning training" -> `p` family. "Memory-intensive" -> `r` family. "Legacy x86-only software" mentioned -> don't pick a Graviton (`g`) instance even if cost-effective is also asked for.

## Glue DataBrew — purpose-built transformations (phone numbers + others) — 2026-12-21

**Task:** clean/normalize a phone number column (e.g. `(415) 555-2671`) into a standard international format in DataBrew.

**Basics:** DataBrew work is done through **recipe steps**, grouped into categories: Basic column, **Data cleaning** (Format/Clean/Extract), Data quality (Missing/Invalid/Duplicates/Outliers), **PII** (Mask/Encrypt/Shuffle), Column structure (Split/Merge), **Column formatting**, Data structure (Pivot/Join/Union), Data science (Encode/Scale), and Functions (Math/Date/Web/Text). Many column types get a **purpose-built step** instead of forcing you to hand-roll it from generic string functions (find-replace, regex, split, concat).

**Correct way (confirmed via docs.aws.amazon.com/databrew/latest/dg/recipe-actions.FORMAT_PHONE_NUMBER.md):** **`FORMAT_PHONE_NUMBER`** (Column formatting category) — normalizes a phone number into **E.164** international format (the only supported target format). Takes a `defaultRegion` (or `defaultRegionColumn`) parameter to correctly interpret a number with no country code.

Example: `(415) 555-2671` with `defaultRegion = "US"` -> `+14155552671`. Numbers DataBrew can't parse into a valid phone number are left unchanged rather than erroring.

**Doesn't work:**
- Multi-step **generic string processing** (regex extract digits, concat a `+1`, strip formatting characters) -> can technically get the same result, but is more fragile (breaks on other countries/formats) and is *not* what the exam wants when AWS ships a purpose-built step for exactly this. The exam principle here: when a specialized managed feature directly addresses the requirement, prefer it over a DIY general-purpose construction — "could it be done" isn't the test, "is there a more direct AWS-native way" is.

**Related concepts (tradeoffs) — other DataBrew purpose-built transforms, same "don't DIY it" logic:**
- **`FORMAT_DATE`** (Data cleaning) + **Date/time functions** (`DATE_ADD`, `DATE_DIFF`, `CONVERT_TIMEZONE`, `DATE_FORMAT`, `WEEK_NUMBER`, etc.) -> reformat/recompute dates without manual string parsing, same way `FORMAT_PHONE_NUMBER` handles phone numbers.
- **`IP_TO_INT` / `INT_TO_IP`** and **`URL_PARAMS`** (Web functions) -> convert an IP address to/from its integer form, or pull query-string parameters out of a URL — purpose-built instead of regex-ing a URL or IP string by hand.
- **`NUMBER_FORMAT`** + decimal precision / thousands separator / abbreviate-numbers steps (Column formatting) -> numeric display formatting; confirmed as general numeric formatting, **not** currency-specific (no dedicated currency-conversion transform exists).
- **PII transforms** (`MASK_*`, `CRYPTOGRAPHIC_HASH`, `ENCRYPT`/`DETERMINISTIC_ENCRYPT`/`DECRYPT`, `SHUFFLE_ROWS`, `REPLACE_WITH_RANDOM_*`) -> see the full table already in [AWS Glue DataBrew](01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/AWS-Glue-DataBrew.md#handling-pii-in-databrew-transformations) — same family of "specialized step instead of generic transformation."
- **Gap to remember:** no confirmed DataBrew transform exists for **geocoding/lat-long extraction, currency conversion, credit-card-specific handling, or email validation** — if an exam option claims a named DataBrew feature for one of these, treat it as a likely distractor rather than assuming it's real.

> **Exam tip:** whenever a DataBrew question describes cleaning a *specific, recognizable data type* (phone number, date, IP address, URL), check for a purpose-built transform first — only fall back to "use find-and-replace/regex/split" as the answer when no specialized step is confirmed to exist.

## API Gateway + Cognito for a customer-data API with regional compliance (GDPR) — 2026-12-21

**Task:** design API access to customer data that (1) stays compliant with regional privacy regulations like GDPR and (2) securely supports multiple vendors calling the API.

**Basics:**
- **OAuth 2.0** -> an authorization framework (not an AWS service) for issuing tokens that let a client call an API on a user's behalf, without sharing the user's actual credentials.
- **Amazon Cognito User Pools** -> a managed user directory; can act as an **API Gateway authorizer**, validating a bearer token on each request before it reaches your backend.
- **API Gateway authorizer options** (confirmed via docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-control-access-to-api.html): **IAM** roles/policies, **Lambda authorizer** (custom logic), **Cognito user pool authorizer**, and **JWT authorizer** (validates a JSON Web Token from an OIDC provider, no Lambda needed) — these are the mechanisms that actually decide *who can invoke* the API.
- **Usage plans + API keys** -> a separate system for **tracking, throttling, and quota-limiting** individual clients (e.g. per vendor) once they're already allowed to call the API — not an auth mechanism.

**Correct way (per this question):** Cognito User Pools + OAuth 2.0 as the API Gateway authorizer for authentication/authorization, **plus** API Gateway usage plans + API keys layered on top to track and throttle each vendor's usage individually.

> **Correction:** AWS's own API Gateway docs explicitly contradict part of this question's reasoning. The usage-plans page states, as a flagged best practice: **"Don't use API keys for authentication or authorization to control access to your APIs"** — instead use IAM, a Lambda authorizer, or a Cognito user pool. API keys only identify a client for **usage tracking/throttling/quotas**, they do not "authenticate vendors" as the explanation claims. Also treat "OAuth 2.0 + Cognito ensures GDPR compliance and handles data residency" skeptically — authentication/authorization and **data residency** (where your data/resources are physically stored and processed) are different concerns; Cognito/OAuth secure *access* to the API, they don't by themselves satisfy GDPR's data-residency or consent-management obligations. Use this question to remember the *mechanics* (Cognito/OAuth for authN/authZ, usage plans/keys for per-client metering), not the compliance framing.

**Doesn't work:**
- Relying on **API keys alone** (no Cognito/IAM/Lambda authorizer) to secure the API -> explicitly against AWS's documented best practice; API keys are not an access-control mechanism.
- Assuming usage-plan throttles/quotas are a hard security/cost boundary -> AWS docs note these are "best-effort," not hard limits.

**Related concepts (tradeoffs):**
- **Cognito User Pools vs Identity Pools** -> User Pools authenticates users and issues tokens (what an API Gateway Cognito authorizer validates); Identity Pools exchanges a login (from a User Pool or another IdP) for temporary **AWS** credentials — different job, don't confuse "authorizer for my API" with "federated AWS access."
- **JWT authorizer vs Lambda authorizer** -> JWT authorizer validates a token from an OIDC provider with no custom code; a Lambda authorizer runs your own logic (e.g. combining multiple checks) — pick Lambda when the authorization decision needs custom business logic beyond "is this token valid."
- **Actual data-residency controls** -> handled by **which AWS Region** your resources (API Gateway, databases, S3 buckets) are deployed in, plus encryption (KMS) and access controls (IAM/Lake Formation) — not by the authentication layer. If a scenario specifically needs EU customer data to stay in the EU, the lever is region selection, not Cognito/OAuth.

> **Exam tip:** "secure who can call the API" -> Cognito/IAM/Lambda/JWT authorizer. "Track/throttle/meter per-client usage" -> usage plans + API keys (two different problems, often tested together to see if you conflate them). "Data must stay in a specific region" -> resource region selection, not an auth mechanism.

## High-Yield Mindset: "When NOT to Use X" — 2026-12-21

The exam tests trade-off judgement, not just feature recall — the goal is instant recall of the **disqualifying condition** for each pair, not just knowing both services exist.

- **Redshift vs Athena** -> Redshift = persistent warehouse for heavy, *repeated* joins/BI workloads; Athena = serverless, pay-per-TB-scanned for *ad-hoc/infrequent* queries straight on S3.
  - *Example:* a live BI dashboard re-running the same 15 joins every 5 min over 10 TB -> Redshift. An analyst running one query a month over archived S3 logs -> Athena.
  - *Tradeoff:* Athena's cost is unpredictable at high query frequency (scanned-bytes pricing adds up); Redshift has fixed/reserved cost but you pay for cluster capacity even when idle (unless Serverless).

- **Kinesis Data Streams (KDS) vs MSK vs Firehose** -> KDS = custom real-time consumer apps you control; MSK = you specifically need Kafka-protocol compatibility/ecosystem; Firehose = simplest, fully-managed delivery to S3/Redshift/OpenSearch, no custom real-time processing.
  - *Example:* migrating an existing on-prem Kafka Connect pipeline -> MSK (not KDS — different API/protocol, can't just swap in). Just need clickstream data landing in S3 as Parquet every 60s -> Firehose. Multiple custom consumer apps reading the same stream for real-time anomaly detection -> KDS.
  - *Tradeoff:* Firehose is zero-ops but least customizable and buffers (adds latency, min. buffering interval); MSK gives full Kafka compatibility but you own broker/cluster sizing and ops overhead even in its "managed" form; KDS is cheapest at small scale (per-shard) but you build the consumer logic yourself.

- **IAM vs Lake Formation** -> IAM = access to AWS resources/APIs (coarse: can you touch this bucket/table at all); Lake Formation = fine-grained **column/row-level** data permissions on top of IAM, scoped to the Glue Data Catalog/data lake.
  - *Example:* "Analyst A sees all columns, Analyst B sees the same table minus the SSN column" -> Lake Formation (IAM alone can't see inside a table). "Only the data-eng role can run Glue jobs at all" -> plain IAM.
  - *Tradeoff:* Lake Formation adds real governance granularity, but requires registering the data lake location and switching to its explicit-grant model — IAM Allow + Lake Formation's own grants can interact in non-obvious ways if you mix the two casually.

- **Glue vs EMR** -> Glue = serverless, managed Spark/Python-shell ETL, AWS owns the infra; EMR = cluster-level control, custom frameworks (Hive/Presto/Trino/HBase/Flink), bootstrap actions, non-Spark engines.
  - *Example:* nightly Spark job converting data to Parquet with Data Catalog integration, no cluster tuning wanted -> Glue. Ad-hoc Presto/Trino cluster, or a workload needing custom bootstrap scripts/instance types -> EMR.
  - *Tradeoff:* Glue = less control but auto-scales and bills per DPU-hour of actual runtime; EMR = full flexibility but you (at least partially) own cluster sizing/tuning, even with EMR Serverless (which is still Spark/Hive-only, not the full EMR flexibility).

- **DynamoDB vs RDS vs Redshift** -> key-value/document, high-throughput OLTP (no joins) vs relational OLTP (joins/transactions/referential integrity) vs analytical OLAP (aggregations over large historical datasets).
  - *Example:* shopping cart/session store with spiky, unpredictable traffic -> DynamoDB. Order-management system needing relational integrity across orders/customers/inventory -> RDS/Aurora. Company-wide 5-year sales reporting -> Redshift.
  - *Tradeoff:* DynamoDB scales effectively infinitely but has no native joins (denormalize or do it in app code); RDS gives you joins/ACID but scales mostly vertically (read replicas help reads, not writes); Redshift is terrible at single-record low-latency lookups despite being great at big aggregations.

- **Step Functions vs MWAA (Airflow)** -> Step Functions = native AWS state-machine orchestration (serverless, pay-per-transition); MWAA = managed Apache Airflow, pick it when you already have Airflow DAGs/custom operators or need cross-system (not just AWS) orchestration.
  - *Example:* "Glue job -> wait -> Lambda -> SNS notify, all within AWS" -> Step Functions. "Migrating 200 existing Airflow DAGs with custom operators hitting external SaaS APIs" -> MWAA.
  - *Tradeoff:* Step Functions has zero idle cost (pay only per execution) but orchestration logic is JSON (Amazon States Language), not Python, with a smaller "existing operator" ecosystem; MWAA gives you the full Python/Airflow ecosystem but its environment has a baseline running cost even when idle.

- **S3 Storage Classes — Glacier/Deep Archive retrieval-time disqualifier** -> Standard/IA/Glacier Instant Retrieval = milliseconds; Glacier Flexible Retrieval = minutes (expedited) to 3-5 hrs (standard) to 5-12 hrs (bulk); Glacier Deep Archive = 12 hrs (standard) or 48 hrs (bulk) — cheapest, slowest.
  - *Example:* "Must be able to produce an old record within an hour if an auditor asks" -> disqualifies Deep Archive's default (12h) -> needs Glacier Flexible Retrieval Expedited or Instant Retrieval instead. "10-year-old backups, retrieval almost never needed" -> Deep Archive is fine despite the 12-48h wait.
  - *Tradeoff:* the cheaper the storage class, the longer (and sometimes costlier-per-request) the retrieval — a retrieval-time requirement in the scenario is often the one detail that silently disqualifies the cheapest-looking answer.

> **Exam tip:** for every "which service" question, actively look for the one constraint in the scenario (frequency, latency, existing tooling, retrieval time, join complexity) that **disqualifies** the otherwise-attractive option — that's usually the actual thing being tested, not whether you've heard of the service.

## Deep-Dive High-Yield Topics — 2026-12-21

A broader checklist of frequently-tested internals, cross-checked against AWS docs. Organized the same way as the "When NOT to Use X" section above: concept -> example -> tradeoff, so a disqualifying detail jumps out fast.

### Redshift Internals

- **Distribution styles (KEY, EVEN, ALL, AUTO)**
  - **KEY** -> rows hashed onto a slice by one column's value; collocates matching join keys on the same slice so joins run locally instead of shuffling over the network.
  - **EVEN** -> plain round-robin across slices; use when a table doesn't participate in joins, or no column is a good KEY candidate (e.g. staging/log tables).
  - **ALL** -> a full copy of the table on every node; good for small, slow-changing dimension tables joined constantly against big fact tables. Storage cost multiplies by node count — bad for large or high-churn tables.
  - **AUTO** (default) -> Redshift starts a small table as ALL, then switches it to KEY or EVEN automatically as it grows, in the background with minimal impact (no fixed row-count threshold is documented). Monitor via `SVV_ALTER_TABLE_RECOMMENDATIONS` / `SVL_AUTO_WORKER_ACTION`.
  - *Example:* a `customer_id`-keyed fact table joined constantly to a `customer_id`-keyed dimension -> KEY on `customer_id` so the join never shuffles. A tiny, rarely-updated country-code lookup table -> ALL.
  - *Tradeoff:* KEY risks a "hot slice" if the column has a few very popular values (skew); ALL risks storage bloat/slow writes if the table is actually large or frequently updated; EVEN is the safest-but-slowest default since every join still shuffles.

- **Sort keys: compound vs interleaved**
  - **Compound** (default) -> sorts by listed columns in order; most effective for queries filtering/range-scanning on a *prefix* of those columns. Cheap to maintain, plays well with ongoing INSERT/UPDATE/DELETE.
  - **Interleaved** -> gives equal weight to up to 8 columns so filters on *any subset, any order* still benefit — but skew requires `VACUUM REINDEX` to fix, doesn't support concurrency scaling or datashares, and degrades further as unsorted rows accumulate. AWS's current guidance is to use `SORTKEY AUTO` instead of manually choosing interleaved.
  - *Example:* a table almost always filtered by `WHERE sale_date BETWEEN ...` -> compound sort key on `sale_date`. A table queried unpredictably by `region` sometimes, `product_id` other times -> historically "interleaved," but AUTO is the safer modern default.
  - *Tradeoff:* interleaved = flexible filter columns, heavy reindex maintenance; compound = cheap to maintain, only helps when the filter matches the prefix order.

- **VACUUM — DELETE ONLY vs FULL vs REINDEX**
  - Redshift doesn't physically reclaim space or re-sort immediately on UPDATE/DELETE — VACUUM does that. Redshift already **auto-vacuums and auto-analyzes in the background by default**, so manual VACUUM is mostly for forcing it after a big bulk load/delete, or fixing a specific problem now.
  - **VACUUM FULL** (the default, bare `VACUUM`) -> reclaims deleted-row space **and** re-sorts the table (skips the sort step if already ≥95% sorted).
  - **VACUUM DELETE ONLY** -> reclaims space, no re-sort; rarely needed manually since Redshift already runs a background "VACUUM DELETE."
  - **VACUUM SORT ONLY** -> re-sorts without reclaiming space.
  - **VACUUM REINDEX** -> specifically for interleaved sort keys: re-examines interleaved key distribution, then runs a full vacuum. Requires naming the table.
  - *Example:* just deleted 40% of a table's rows and need the space back immediately -> `VACUUM DELETE ONLY` (faster than a full re-sort). An interleaved-sort-key table has degraded badly due to skew -> `VACUUM REINDEX`.
  - *Tradeoff:* FULL is the most thorough but most expensive (locks/time); DELETE ONLY and SORT ONLY are cheaper, targeted fixes when you know exactly which problem you have.

- **ANALYZE + system tables**
  - `ANALYZE` updates the table statistics the query planner uses (join order, scan strategy) — also auto-runs by default (threshold: ≥10% of rows changed, `analyze_threshold_percent`). Manual ANALYZE is mainly for forcing it right after a big load rather than waiting.
  - System table prefixes (full breakdown already in this file's "Redshift system tables for query performance" entry above): **STL_** = log tables persisted to disk (real history), **STV_** = virtual/transient snapshot tables (not persisted, resets on restart), **SVL_** = views joining STL tables, **SVV_** = views joining STV + catalog tables, **SYS_** = newer unified monitoring views AWS now recommends over the legacy ones.
  - *Exam trigger:* "query ran slow, investigate why" -> check `SVV_TABLE_INFO` (stats_off/skew) and consider ANALYZE before assuming it's a distribution/sort-key problem.

- **Redshift Spectrum vs native tables**
  - **Native tables** -> data on the cluster's own storage (local SSD cache on RA3/RG, offloaded to S3-backed managed storage beyond that) — fastest since co-located with compute.
  - **Spectrum** -> queries external tables sitting directly in S3 (via the Glue Data Catalog), executed on a **separate dedicated Spectrum compute fleet**, not your cluster's own nodes — lets multiple clusters query the same S3 data without copying it.
  - *Example:* 7 years of rarely-touched raw logs in S3 -> Spectrum external table, no need to load it in. Today's live transactional fact table hit constantly by dashboards -> native table.
  - *Tradeoff:* Spectrum avoids duplicating/loading data but doesn't support `UPDATE` on external tables and is generally slower per-query than a well-distributed native table.

- **Concurrency scaling, WLM queues, RA3 vs DC2**
  - **Concurrency scaling** -> automatically adds transient parallel clusters during query bursts, billed only while actively running queries; enabled per WLM queue. Doesn't support writes to interleaved-sort-key or ALL-distribution tables, temp tables, or UDFs.
  - **WLM queues** -> route queries to different compute/memory allocations by user group/query group/rules. **Automatic WLM** (AWS's recommended default) lets Redshift decide concurrency and memory dynamically with query priorities; **Manual WLM** means you fix memory % and concurrency slots per queue yourself (max 50 slots/queue, ~15 or fewer recommended). Switching modes needs a cluster reboot.
  - **RA3 vs DC2** -> **RA3** (and the newer Graviton-based "RG") uses **managed storage**: local SSD as a fast cache, true data lives in S3-backed storage, so **compute and storage scale independently**. **DC2** (dense compute, local SSD tightly coupled to compute) no longer appears in current AWS node-type docs alongside RA3/RG — current guidance says simply "choose RG or RA3" — treat DC2 as previous-generation if it still shows up as an exam option.
  - *Example:* a workload needing more storage but not more compute -> RA3/RG (scale storage without overpaying for unneeded compute). The reverse (DC2-style coupling) forces you to add a whole node just for storage headroom.
  - *Tradeoff:* RA3/RG's independent scaling is strictly more flexible — the only reason DC2 would still be "correct" on an exam is if the question is explicitly about older/legacy architecture.

- **COPY/UNLOAD performance best practices**
  - Always use `COPY` for bulk loads, never row-by-row `INSERT` ("prohibitively slow" per AWS docs).
  - Split input into **multiple, evenly-sized compressed files** (ideally a multiple of the cluster's slice count) so COPY loads them in parallel — one giant file kills parallelism.
  - Compress inputs (gzip/lzop/bzip2) to cut transfer time; COPY can auto-apply optimal compression encodings on load.
  - Gotcha: input must be UTF-8; VARCHAR lengths are measured in **bytes**, not characters — trips people up with multi-byte text.
  - *Example:* loading a 500GB daily extract as one uncompressed CSV -> no parallelism, slow. Splitting into 100 x 5GB gzip files -> all slices load in parallel, much faster.

### AWS Glue

- **Crawlers** -> populate the Glue Data Catalog by inferring schema. Custom classifiers run first in your specified order (first match wins), otherwise built-in classifiers (JSON/CSV/Avro, etc.) run. Infers Hive-style partitions from folder structure like `sales/year=2019/month=Jan/day=1` into one table with partition keys `year/month/day` — if the path doesn't use `key=value` style, columns get default names (`partition_0`, `partition_1`...). Schema-change policy options: update the catalog to match the source (default), "add new columns only," or "ignore/don't update."
  - *Example:* re-running a crawler on a stable, unchanging dataset on a tight recurring schedule just burns DPU-cost and risks picking up unwanted schema drift — prefer **incremental crawls** or S3-event-triggered crawls once a dataset is stable, rather than blind recurring schedules.
  - *Tradeoff:* the default "always sync schema to source" policy is convenient but can silently reshape columns downstream jobs depend on; switching to "add new columns only" is safer for production pipelines.

- **Glue Jobs: Spark vs Python Shell vs Ray**
  - **Spark** (`glueetl`) -> standard distributed ETL, the default choice for most data processing.
  - **Python Shell** (`pythonshell`) -> lightweight non-Spark scripts, only 0.0625 or 1 DPU, **no job bookmark support**, ~14-20GB local disk — good for small scripts/API calls/light transforms, not large-scale distributed work.
  - **Ray** -> a distributed-Python job type, an alternative to Spark syntax for distributed workloads (e.g. ML/data processing) without writing Spark code.
  - *Example:* a small script that just calls an external API and writes a few thousand rows -> Python Shell (no need to pay for a Spark cluster). A nightly job transforming terabytes -> Spark.
  - *Tradeoff:* Spark = full distributed power but DPU overhead even for small jobs; Python Shell = near-zero overhead but caps out fast and can't track bookmarks.

- **Job bookmarks** -> track already-processed data across runs to avoid reprocessing. **JDBC sources**: bookmark key defaults to the primary key *if* it's sequential with no gaps, otherwise you must specify your own key column(s) — not strictly "must be monotonically increasing," just sequential-with-no-gaps or manually specified. **S3 sources**: tracked by object last-modified time. **Not supported**: Python Shell jobs, or Lake Formation tables with cell-level filters. Gotcha: changing the source path while bookmarks are enabled can skip files; resetting a bookmark (`aws glue reset-job-bookmark`) does **not** clean up already-written target data.
  - *Example:* a daily job reading new files landing in an S3 prefix -> bookmark tracks "already processed by last-modified time," so reruns only pick up genuinely new files.

- **DPUs (Data Processing Units)** -> 1 DPU = 4 vCPUs + 16GB RAM. Standard workers scale G.025X (0.25 DPU, streaming-only) through G.1X/G.2X/G.4X.../G.16X; memory-optimized "R" workers (R.1X-R.8X) double the RAM per DPU. Billed per DPU-hour, by the second, 1-minute minimum. **Flex execution** (cheaper, less time-sensitive) only supports G.1X/G.2X.
  - *Tradeoff:* more/bigger DPUs = faster job, higher cost per run — right-size to actual data volume instead of over-provisioning by default.

- **Glue Data Catalog vs Hive Metastore** -> the Data Catalog is a fully managed, serverless "drop-in replacement for the Apache Hive Metastore" — one per account per region, natively wired into Athena/Redshift Spectrum/EMR/Glue, access-controlled via IAM + Lake Formation. An external/self-hosted Hive Metastore still shows up for on-prem Hadoop/Hive-dependent tooling or multi-cloud setups expecting the real Hive Metastore API.
  - *Tradeoff:* Data Catalog = zero ops, pay-per-object/request, deeply AWS-native; self-hosted Hive Metastore = more portable across non-AWS engines, but you own the infrastructure.

- **Glue Studio visual ETL vs scripted jobs** -> Studio's drag-and-drop builder generates the underlying PySpark script for you, no Spark knowledge required — but the moment you hand-edit the generated script, the job **permanently converts to script-only mode** (no going back to visual). Hand-written Glue ETL scripts give full control from the start.
  - *Exam trigger:* "analyst/less-experienced engineer needs a pipeline without learning Spark" -> Glue Studio visual. "Need custom logic the visual builder can't express" -> scripted Glue ETL.

- **DynamicFrames vs DataFrames** -> Spark DataFrames need a schema upfront — on messy/inconsistent semi-structured data, Spark's inference often just calls everything a string. Glue's **DynamicFrame** is self-describing: it computes schema on the fly and explicitly encodes inconsistencies as a **choice (union) type** per column, resolved via `resolveChoice()` (actions: `cast:<type>`, `make_cols`, `make_struct`, `project:<type>`). Convert with `.toDF()` / `DynamicFrame.fromDF()` once resolved, to use native Spark APIs.
  - *Example:* a JSON field that's sometimes an integer, sometimes a string across different files -> DynamicFrame tags it as a choice type instead of silently stringifying everything, so you explicitly decide how to resolve it.
  - *Tradeoff:* DynamicFrame = more resilient to messy/schema-drifting data (Glue-specific API); DataFrame = standard Spark API, better when you need Spark-native operations DynamicFrame doesn't expose.

- **Partitioning strategy impact on cost/performance** -> partitioning (e.g. by date in the S3 folder structure) lets `push_down_predicate` (catalog-level, Spark SQL syntax) or `catalogPartitionPredicate` (server-side, faster at millions of partitions) skip irrelevant partitions entirely — less data pulled from S3 means fewer DPU-hours and faster jobs. Read via `from_catalog` (not `from_options`) to get partition columns; write via `partitionKeys` in the sink.
  - *Tradeoff:* too few/wrong partitions = full-table scans every run; too many tiny partitions = the "small file problem" (see Athena below) — partition on the column your queries actually filter by, usually date.

### Athena

- **CTAS (CREATE TABLE AS SELECT)** -> creates a new table and writes its data to S3 in one step. Common uses: convert CSV/JSON to **Parquet/ORC** (cheaper/faster since Athena bills per TB scanned), partition/bucket the output via `WITH (...)`, migrate to Apache Iceberg. Confirmed gotchas: max **100 partitions per single CTAS** (use CTAS + `INSERT INTO` beyond that); `external_location` must point to an **empty** S3 prefix (CTAS never overwrites); `ORDER BY` in the SELECT is ignored (output order isn't guaranteed).
  - *Example:* a nightly CTAS converting a day's raw JSON logs into Parquet, partitioned by `year/month/day`.
  - *Tradeoff:* CTAS is a one-time/batch transform, not incremental — for ongoing conversion you'd still pair it with a scheduled job.

- **Workgroups** -> separate users/teams/apps into logical groups with their own settings: per-query and per-workgroup **data usage control limits** (cap bytes scanned, alert via SNS/CloudWatch on threshold), override of the **query results S3 location**, per-workgroup **engine version**, and tags for **cost allocation** between teams.
  - *Example:* a "data-science-adhoc" workgroup with a strict daily scanned-bytes cap, separate from a "reporting-prod" workgroup with no cap, so one runaway ad-hoc query can't blow the team's whole Athena bill.
  - *Tradeoff:* workgroup settings can be enforced even over a user's own query settings — good for governance, but a source of confusing failures if someone forgets their workgroup has a cap.

- **Federated queries** -> Athena queries *non-S3* sources (RDS, DynamoDB, CloudWatch Logs, JDBC sources, etc.) through **Data Source Connectors**, deployed from the AWS Serverless Application Repository, referenced via a Glue Data Catalog connection and queried by name right alongside S3-backed tables.
  - *Example:* one query joining a DynamoDB table of live sessions with a historical S3/Parquet orders table, no ETL step needed to move the DynamoDB data first.
  - *Tradeoff:* convenient for ad-hoc cross-source joins, but each federated call adds connector latency/cost — not a substitute for real ETL if the join is a recurring, heavy workload.

- **Partition projection vs Glue Catalog partitions** -> traditional Glue Catalog partitions require every partition **registered** (crawler or `MSCK REPAIR TABLE`/`ALTER TABLE ADD PARTITION`) and looked up via `GetPartitions` at query time. **Partition projection** computes partition values/locations directly from table properties — no catalog lookup, much faster for tables with huge partition counts — but only for predictable patterns (integer ranges, continuous date sequences, enumerated values). Confirmed gotchas: queries outside the projected range silently return **zero rows, not an error**; `SHOW PARTITIONS` won't list projected-only partitions; projection **only works when queried through Athena** — Redshift Spectrum/EMR/Athena-for-Spark still need standard registered partitions.
  - *Example:* a table partitioned by `date` with 10 years of daily partitions -> projection computes the range formulaically instead of registering/looking up thousands of entries.
  - *Tradeoff:* projection trades lookup overhead for the risk of silent zero-row results if the projected range config is wrong — and doesn't help if the same table is also queried from Spectrum/EMR.

- **Performance: file formats, compression, small-file problem** -> columnar formats (Parquet/ORC) let Athena skip whole column blocks via predicate pushdown (block min/max stats) and read only needed columns — fewer bytes scanned = lower cost (Athena bills per TB scanned). Compression shrinks files further. The **small-file problem**: many tiny files add per-file overhead and hurt parallel-read efficiency — compact into fewer, larger files (commonly via CTAS or a Glue compaction job).
  - *Example:* 10,000 1MB JSON files -> CTAS into ~80 x 128MB Parquet files = faster scans, lower scanned-byte cost.
  - *Tradeoff:* bigger files scan more efficiently but are less "fresh" if compaction runs on a delay — balance compaction frequency against how real-time the data needs to be.

### Streaming Architecture Trade-offs

- **Kinesis Data Streams shard math** -> confirmed limits: each shard supports **1MB/sec or 1,000 records/sec writes**, and **2MB/sec reads** shared across classic consumers (enhanced fan-out gives each registered consumer its own dedicated 2MB/sec per shard instead of sharing). Formula: `shards needed = max(ingest_MB/sec / 1, ingest_records/sec / 1000)`, rounded up — check the read side separately against consumer throughput needs.
  - *Example:* ingesting 5MB/sec at 2,000 records/sec -> `max(5, 2) = 5` shards minimum for writes.
  - *Tradeoff:* on-demand mode (auto-scales, starts at 4MB/sec write / 8MB/sec read) removes this math entirely but costs more per unit at steady, predictable high volume than a right-sized provisioned shard count.

- **Firehose buffering/transformation and destinations** -> buffers by **size (MB) and time interval (seconds)**, flushing on whichever threshold hits first. An optional **Lambda transformation** step runs custom logic on each buffered batch before delivery. Confirmed destinations: **S3, Redshift, OpenSearch Service/Serverless, Splunk, Apache Iceberg Tables, and custom HTTP endpoints** (Snowflake as a destination is being phased out in 2026-2027).
  - *Example:* buffering 5MB or 300 seconds (whichever first) of clickstream events, running a Lambda to redact PII, then delivering as Parquet to S3.
  - *Tradeoff:* bigger/longer buffers = fewer, bigger, more-efficient delivery files, but higher end-to-end latency before data lands — tune to match how "near-real-time" the consumer actually needs it.

- **MSK Connect vs Kinesis connectors** -> **MSK Connect** is a managed **Apache Kafka Connect** runtime — deploy existing Kafka Connect connectors (source, e.g. Debezium CDC; sink, e.g. S3) without provisioning/patching the Connect infrastructure yourself; AWS autoscales and monitors connector health. Kinesis Data Streams has no equivalent plugin ecosystem — its "connectors" are really **KCL-based consumer apps you write**, Lambda triggers on the stream, or routing through Kinesis Data Analytics/Managed Service for Apache Flink.
  - *Example:* migrating an existing on-prem Kafka pipeline that already uses a Debezium source connector -> MSK Connect keeps that exact connector. A pipeline not built around Kafka Connect at all -> a Lambda trigger or KCL consumer on KDS is the natural fit.
  - *Tradeoff:* MSK Connect gives you the mature Kafka Connect ecosystem "for free" if you're already on MSK; KDS requires writing your own consumer logic (more flexible, more code) unless Firehose's built-in destinations already cover the need.

- **Exactly-once vs at-least-once processing** -> confirmed via AWS docs: Kinesis Data Streams/KCL are **at-least-once by default**. Producer retries after a timeout can create duplicate records with different sequence numbers; consumer restarts (worker failure, rescaling, resharding, redeploys) resume from the last checkpoint, which can **reprocess already-handled records**. AWS does **not** provide automatic exactly-once delivery — the documented fix is making the **consumer idempotent** (e.g. dedupe by a unique record key) or relying on a destination that naturally absorbs duplicates (e.g. versioned upserts in OpenSearch).
  - *Example:* a payment-processing consumer must not double-charge on a duplicate record -> dedupe using the record's unique transaction ID, rather than assuming Kinesis won't redeliver.
  - *Tradeoff:* at-least-once is simple/cheap (just retry on failure) but pushes correctness onto consumer code; true exactly-once requires deliberate idempotency design — no AWS streaming service gives you exactly-once "for free" at this layer.

### Data Store Management (General)

- **S3 lifecycle policies & storage class transitions** -> standard waterfall: Standard -> Standard-IA -> Glacier Instant Retrieval -> Glacier Flexible Retrieval -> Glacier Deep Archive (Deep Archive transitions are **one-way** — a lifecycle rule can't move an object back out). Confirmed **minimum storage duration billing** (not an eligibility rule — a billing rule): Standard-IA/One Zone-IA = **30 days**, Glacier Flexible/Instant Retrieval = **90 days**, Deep Archive = **180 days** — deleting or transitioning out early still bills the full minimum. Confirmed: objects **smaller than 128KB don't transition by default** to any class, unless explicitly overridden with a size filter.
  - *Example:* a rule transitions logs to Deep Archive after 90 days; someone deletes a file at day 20 of being in Deep Archive -> still billed as if it sat the full 180-day minimum.
  - *Tradeoff:* the cheapest classes save the most per-GB but carry the steepest early-deletion penalty and slowest retrieval — don't archive data you might need to delete or restore unpredictably soon.

- **Data format choices (Parquet/ORC/Avro/CSV/JSON)** -> columnar formats (Parquet/ORC) excel at analytical, scan-and-aggregate workloads via column pruning + per-column compression. Row-based formats (Avro/CSV/JSON) suit write-heavy/streaming ingestion or needing the full row every time; Avro specifically carries its schema with the data and supports schema evolution, a common reason it's used for Kafka/streaming schemas.
  - *Example:* a landing zone ingesting raw Kafka events -> Avro (schema evolution, write-optimized). The same data converted nightly for BI -> Parquet (column pruning, cheaper Athena scans).
  - *Tradeoff:* converting to Parquet/ORC adds an ETL step and up-front cost, but pays off on every subsequent analytical query — worth it once a dataset is queried repeatedly.

- **DynamoDB GSIs/LSIs, DAX** (capacity modes covered earlier in this file) -> **GSI**: different partition key (+ optional sort key) than the base table, addable/removable **any time**, its own provisioned throughput, **eventually consistent reads only** (no `GetItem` on a GSI). **LSI**: same partition key as the base table, different sort key, **must be created at table-creation time** (max 5, can't add later), shares the base table's throughput, but supports **strongly consistent reads** — tradeoff: a **10GB size limit per partition key value** once a table has any LSIs. **DAX**: in-memory caching layer, drops read latency from single-digit-ms to **microseconds** for eventually-consistent reads; writes are write-through (go to DynamoDB first, succeed only if both succeed); strongly consistent reads bypass the cache entirely; best when cache hit rate is high (AWS cites >90%).
  - *Example:* a new query pattern discovered after the table already has data and heavy traffic -> GSI (addable anytime). A need for strongly consistent reads on an alternate sort order known from day one -> LSI (must plan ahead). A read-heavy, latency-critical lookup with repeated keys -> add DAX in front.
  - *Tradeoff:* GSI flexibility costs eventual consistency; LSI's strong consistency costs the 10GB-per-partition-key ceiling and "must decide at creation" rigidity; DAX speeds reads but fits poorly with write-heavy or low-cache-hit-rate access patterns.

- **Data lakehouse pattern: S3 + Glue Catalog + Lake Formation** -> the standard AWS governed-data-lake stack: **S3** holds the raw files, **Glue Data Catalog** is the shared metadata/schema layer every engine (Athena, Redshift Spectrum, EMR, Glue) reads from, **Lake Formation** sits on top adding fine-grained (column/row/tag-based) permissions instead of relying on raw S3/IAM access alone.
  - *Example:* raw files land in S3, a crawler registers them in the Glue Data Catalog, Lake Formation grants Analyst A all columns and Analyst B the same table minus the SSN column — Athena, Redshift Spectrum, and EMR all respect the same grant.
  - *Tradeoff:* this stack gives engine-agnostic governance (set permissions once, enforced everywhere) at the cost of extra setup (registering the lake location with Lake Formation, moving off plain IAM/bucket-policy access control).

### Security & Permissions Boundaries

- **IAM policy types** -> **Identity-based** policies attach to a user/group/role and actually **grant** permissions. **Resource-based** policies attach to a resource itself (e.g. an S3 bucket policy) and can name a principal from a *different account* directly (IAM's only native resource-based policy type is a role's trust policy). **Permissions boundaries** set the **maximum** an identity-based policy can grant a specific user/role — grant nothing themselves, only cap. **SCPs** (AWS Organizations level) cap the maximum for every IAM user/role in an account/OU — also grant nothing, only restrict, and apply even to the account's root user.
  - *Example:* a permissions boundary on a dev-team role caps it at "never exceed read-only on prod," even if someone later attaches an overly broad identity policy to that role by mistake.
  - *Tradeoff:* boundaries and SCPs are both "ceiling, not grant" — a common exam trap is assuming either one *grants* access; real access always needs an identity-based (or resource-based) policy underneath the ceiling too.

- **KMS key policies vs IAM policies** -> every KMS key **always** has a resource-based key policy — confirmed: "unless the key policy explicitly allows it, you cannot use IAM policies to allow access to a KMS key." The **default key policy** includes an "Enable IAM User Permissions" statement granting the account root `kms:*`, which **delegates** control to IAM policies within that same account — so same-account access typically just needs an IAM policy once that default statement is present. Cross-account access needs the key policy to explicitly allow the external principal **and** an IAM policy in that external account.
  - *Example:* Account A's Lambda role has `kms:Decrypt` in its IAM policy, but the KMS key (in Account B) has a custom key policy that never mentions Account A's role -> access denied regardless of the IAM policy, because the key policy is the actual gate.
  - *Tradeoff:* the default key policy makes same-account KMS access feel like "just another IAM permission," which can lull you into forgetting the key policy is a **second, independent gate** the moment cross-account access or a custom (non-default) key policy is involved.

- **Lake Formation tag-based access control (LF-TBAC)** -> instead of granting resource-by-resource (scales as `principals × resources`), attach **LF-Tags** (key-value pairs, e.g. `department=sales`) to catalog resources (databases/tables/columns, inherited downward and overridable) and grant permissions **based on matching tags** on the principal side — scales as `principals + resources` instead. AWS calls this "the recommended method" once you have many Data Catalog objects. **LF-Tags are not IAM tags** — separate, non-interchangeable systems.
  - *Example:* 500 tables tagged `department=sales` or `department=finance` -> grant "sales analysts read anything tagged `department=sales`" once, instead of 500 individual named-resource grants.
  - *Tradeoff:* LF-TBAC scales far better for large data lakes, but needs disciplined, consistent tagging up front — messy tagging undermines the whole benefit.

- **VPC endpoints for private data access** -> **Gateway endpoints** — only for **S3 and DynamoDB** — route via VPC route tables, don't use PrivateLink, and are free. **Interface endpoints** — most other AWS services — are PrivateLink-based, create an ENI in your subnet, and incur hourly + per-GB charges.
  - *Example:* a Glue job in a private subnet reading S3 and writing DynamoDB with no NAT gateway -> two Gateway endpoints. The same job calling Secrets Manager -> needs an Interface endpoint instead (not a Gateway-endpoint service).
  - *Tradeoff:* Gateway endpoints are simpler and free but cover only two services; everything else needs the more flexible, billed Interface endpoint model.

### SQL / Query Concepts

- **Intermediate SQL — joins, window functions, CTEs**
  - **Joins**: INNER (only matches both sides), LEFT/RIGHT OUTER (all rows one side + matches from the other, NULLs where unmatched), FULL OUTER (all rows both sides). A join on a low-cardinality/skewed key in a distributed engine (Redshift/Spark) can create a "hot" slice/partition — ties directly to the Redshift distribution-style discussion above.
  - **Window functions** (`OVER (PARTITION BY ... ORDER BY ...)`) compute a value across a set of related rows **without collapsing them** into one output row (unlike `GROUP BY`) — `ROW_NUMBER()`, `RANK()`, running totals (`SUM(...) OVER (...)`), `LAG()`/`LEAD()` to compare to the previous/next row.
  - **CTEs** (`WITH x AS (...)`) are named, reusable subqueries for structuring a complex query into steps — in most engines a CTE is **not automatically materialized/cached** (often just inlined), so referencing it twice doesn't guarantee the inner query only runs once.
  - *Example:* "rank each customer's orders by date, keep only the most recent" -> `ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY order_date DESC) = 1`, not `GROUP BY` (which would collapse rows and lose per-row detail).

- **Query optimization across Athena/Redshift** -> the recurring theme: **scan less data**. Partition pruning (read only relevant partitions), columnar formats + predicate pushdown (read only relevant columns/blocks), avoiding `SELECT *`, right-sized file counts (avoid both the small-file problem and a single unsplittable giant file), and in Redshift specifically, good distribution/sort key choices so joins and filters don't force full shuffles/scans.
  - *Tradeoff:* most of these trade some up-front design/ETL effort (partition keys, format conversion, distribution styles) for much cheaper and faster queries on every subsequent run — worth it whenever a dataset is queried more than a handful of times.

### AI/ML Awareness (newer exam content)

- **SageMaker's role in data pipelines** -> **Feature Store** = a managed ML feature repository with an **online store** (latest value only, low-millisecond reads, for real-time inference) and an **offline store** (full history, S3/Parquet, queryable via Athena, for training/batch inference) — its purpose is reducing **training-serving skew** by using the same features in both places. **Data Wrangler** = a visual tool (part of SageMaker Studio) for importing/cleaning/transforming/featurizing data for ML with little/no code, exporting directly to Feature Store or SageMaker Pipelines.
  - *Example:* a fraud-detection model needs the exact same "average transaction amount, last 30 days" feature at training time and at real-time scoring time -> Feature Store's online+offline pair keeps both in sync.
  - *Exam angle:* DEA-C01 only needs **recognition** that Feature Store/Data Wrangler exist and what role they play in a pipeline, not hands-on SageMaker implementation detail.

- **Amazon Bedrock** -> fully managed access to **foundation models** from multiple providers through one API, for building generative AI applications without managing model-serving infrastructure. Customization is via **Knowledge Bases** (RAG-style grounding in your own data), prompt engineering, or fine-tuning *existing* models — Bedrock does **not train a model on your data by default**, and is about using/adapting existing foundation models, not training one from scratch.
  - *Example:* a support-ticket summarization feature built by calling a Bedrock-hosted foundation model with your own prompt, rather than standing up and training a custom LLM.
  - *Exam angle:* "need generative AI without managing infrastructure or training a model" -> Bedrock. "Need to store/serve numeric ML features for a classic model" -> SageMaker Feature Store — a different problem entirely.

- **Amazon Q — data-related use cases** -> **Amazon Q Business** = enterprise assistant grounded in your company's connected data sources (50+ connectors — wikis, S3, Salesforce, etc.) for natural-language Q&A over your own content. **Amazon Q Developer** = a coding/dev-tools assistant (natural-language-to-SQL, coding help for data pipelines, AWS console tasks). **Amazon Q in QuickSight** = generative BI — build dashboards/visuals/calculated fields and get natural-language Q&A and executive summaries directly in QuickSight.
  - *Example:* a business user typing "show me revenue by region last quarter" directly in QuickSight and getting a generated chart -> Amazon Q in QuickSight, not a custom-built NLP layer.
  - *Exam angle:* "business users want natural-language answers from dashboards" -> Amazon Q in QuickSight. "Developers want AI-assisted coding/SQL generation" -> Amazon Q Developer.

> **Exam tip:** this whole deep-dive section is really the same "When NOT to Use X" discipline applied one level deeper — inside a single service, not just across services. Know the disqualifying detail (DC2 isn't current-gen, LSIs can't be added later, API keys ≠ auth, bookmarks don't work on Python Shell, projection silently returns zero rows) as sharply as you know the headline feature.

## Troubleshooting a serverless Glue Spark job: runtime spike + executor memory pressure — 2026-12-22

**Task:** a serverless Glue Spark ETL job suddenly runs much longer than usual and starts failing, with failures suspected to be executor memory pressure. Pick the most effective troubleshooting path.

**Basics (confirmed via docs.aws.amazon.com/glue/latest/dg/monitoring-awsglue-with-cloudwatch-metrics.html and related pages):**
- Glue publishes its own **CloudWatch job metrics** every 30 seconds (dashboards show 1-min values) — this is "observability native to Glue job runs," not something you bolt on separately.
- **Parallelism/capacity check:** `glue.driver.ExecutorAllocationManager.executors.numberAllExecutors` vs `numberMaxNeededExecutors` — a persistent gap between them means tasks are backlogged waiting for executors/DPU capacity, i.e. "not enough executors/parallelism for the current data volume."
- **Memory-pressure check:** `glue.ALL.jvm.heap.usage` (and per-executor `glue.<executorId>.jvm.heap.usage`) — AWS explicitly states this metric "can identify executor OOM," and the per-executor-ID version lets you go straight to that executor's log for a stack trace. `glue.driver.aggregate.numKilledTasks` is explicitly described by AWS as flagging "abnormalities in data skew that result in exceptions (OOMs) that kill tasks."
- **Runtime-regression check:** `glue.driver.aggregate.elapsedTime` (ETL elapsed time) — the metric to actually notice "this run took way longer than usual" in the first place.
- Two settings must be enabled to get this observability: the **Job metrics** option and the **AWS Glue Observability metrics** option — AWS lists "Debugging OOM exceptions and job abnormalities" and "Debugging demanding stages/straggler tasks" as supported use cases for these.
- **CloudWatch Logs:** continuous logging writes driver + executor logs to the log group **`/aws-glue/jobs/logs-v2`** (stream prefixed by job run ID) — this is where the actual stack trace for the failing operation (a specific join, aggregation, etc.) lands, found via the executor ID the heap metric pointed you to.

**Correct way:** use Glue's own native job metrics first to tell whether the problem is a **capacity/parallelism** issue (executor-count gap) or a **memory-pressure** issue (climbing heap usage + killed tasks) — then go straight to that job run's CloudWatch Logs (`/aws-glue/jobs/logs-v2`) to pull the exact stack trace for the failing stage, using the specific executor ID the metrics identified.

Example: job runtime triples overnight with no code change. `numberAllExecutors` is persistently below `numberMaxNeededExecutors` -> DPU/worker shortage, fix by increasing workers/DPUs. Separately, `glue.ALL.jvm.heap.usage` climbs toward 1.0 right before each failure and `numKilledTasks` rises -> executor OOM, likely a skewed join or an oversized broadcast -> pull the driver/executor log in `/aws-glue/jobs/logs-v2` for that run to see exactly which stage threw it.

**Doesn't work:**
- **Exporting logs elsewhere before analysis** -> pure added delay; the logs are already sitting in CloudWatch Logs the moment the job runs, no export step needed to start looking.
- **Migrating the workload to a managed cluster (e.g. EMR)** -> massive operational overhead as a *troubleshooting* step — you'd take on cluster management just to get visibility Glue already gives you natively, for free, on the job you already have.
- **CloudTrail-based management-event anomaly detection** -> wrong signal entirely. CloudTrail tracks **API calls** (who called which AWS API, when) — it has no visibility into Spark's internal task/executor resource behavior running inside a job.

**Related concepts (tradeoffs):**
- **Job Run Insights vs. raw metrics/logs** -> a separate opt-in feature (Glue 2.0+, enable via `--enable-job-insights=true` or a Studio checkbox) that analyzes a **failed** run specifically and narrates a root cause + recommended action (failing script line, last Spark action before failure, time-ordered exceptions) — writes to its own log streams. Confirmed it only triggers on failure (nothing generated for a successful run), and AWS's own example is a missing Python module, not memory pressure specifically — treat it as a complementary "plain-language failure summary" tool, not a replacement for watching the heap/executor metrics over time (which is what catches a *gradual* regression, not just one hard failure).
- **DPU/parallelism shortage vs. memory pressure** -> easy to conflate (both look like "job got slower or started failing") but need different fixes: an executor-count gap is fixed by adding more workers/DPUs (more parallelism); OOM from data skew often ISN'T fixed by just adding more DPUs — it needs addressing the skew itself (salting a key, repartitioning, adjusting broadcast-join thresholds) or moving to a memory-optimized worker type (the "R" worker types from the DPUs entry above).
- **Data skew as the common root cause** -> rising `numKilledTasks` + OOM is frequently a sign that one partition/key is far larger than the rest, not that the job simply needs more total capacity — the same skew concept shows up across Redshift distribution styles, Glue partitioning, and DynamoDB hot partitions elsewhere in this file; it's a recurring root cause across almost every AWS data engine, not unique to Glue.

> **Exam tip:** "sudden runtime increase + failures" on a Glue job -> reach for Glue's own CloudWatch job metrics (executor count vs. needed, JVM heap usage, killed tasks) first, then CloudWatch Logs for the exact stack trace. Exporting logs elsewhere, migrating to EMR, or using CloudTrail anomaly detection are the wrong tool, overkill, and the wrong signal, respectively — a near-identical pattern to the "When NOT to Use X" disqualifying-detail logic used throughout this file.

## S3 -> EventBridge -> Lambda with filtering + replay — 2026-12-22

**Task:** automatically process new S3 objects via Lambda, filtered to a specific prefix, with the ability to later **re-run** that same processing for recent arrivals after the team changes the Lambda's logic.

**Basics (confirmed via docs.aws.amazon.com/AmazonS3/latest/userguide/EventBridge.html, EventNotifications.html, and the EventBridge event-patterns/archive pages):**
- **Direct S3 Event Notifications** (the classic feature) -> you choose specific event types in the bucket's own notification config, delivered **at-least-once** straight to SNS/SQS/Lambda/EventBridge. Simple, but **no built-in archive/replay** — confirmed absent from this feature entirely.
- **S3 -> EventBridge integration** -> a bucket-level toggle that, once enabled, sends **all** supported event types (Object Created, Object Deleted, Object Restore, Object Tags, Object ACL Updated, etc.) to the EventBridge default bus. Confirmed: you do **not** choose event types at the S3 level here — "unlike other destinations, you don't need to select which event types you want to deliver... all events below are sent to EventBridge." Filtering happens entirely downstream, in EventBridge **rules**.
- **EventBridge rule / event pattern** -> a JSON pattern (supports exact-match, **prefix-match**, and other operators on nested fields, e.g. `{"detail":{"object":{"key":[{"prefix":"incoming/"}]}}}`) decides which events reach a given target — this is how you get "only objects in this prefix trigger the Lambda," even though S3 itself sent every event type to the bus.
- **EventBridge Archive** -> created on an event bus, filtered by its own event pattern, with a configurable **retention in days** — confirmed the *default* is indefinite retention, but a bounded value (e.g. 7 days) is a normal configuration choice, not a special feature.
- **EventBridge Replay** -> re-sends archived events back through the **same source bus** they originally came from (confirmed: "archive events can only be replayed to the source event bus") — so they get re-evaluated against that bus's rules again, including the same prefix-filter rule that triggers the Lambda, **without needing the original S3 objects re-uploaded**. Confirmed limits: up to 10 concurrent replays per account/region, replayed events carry a `replay-name` tag, and a managed rule stops them from re-entering the archive; AWS also recommends waiting ~10 minutes after an event arrives before replaying it (archive ingestion lag).

**Correct way:** **S3 -> EventBridge** (all events sent) -> an **EventBridge rule** with a prefix-based event pattern routes only the relevant objects to **Lambda** -> an **EventBridge Archive** (e.g. 7-day retention) sitting on the same bus. When the team updates the Lambda's logic, they **replay** the archived events for recent arrivals back through the bus, re-triggering the same rule -> Lambda, with zero re-upload and no custom replay system built by hand.

Example: objects land under `incoming/` -> S3 sends the event to EventBridge -> a rule matching `detail.object.key` prefix `incoming/` invokes the Lambda -> a 7-day archive on that bus captures the same matched events. Three days later the team fixes a bug in the Lambda -> they replay the last 3 days of archived events, re-running the corrected logic against the same arrivals, no re-upload needed.

**Doesn't work:**
- **Polling (scheduled Glue jobs, cron on EC2 listing the bucket)** -> adds real operational overhead (something to run, schedule, and monitor) and needs custom tracking logic to know which objects are actually "new" since the last poll — event-driven S3/EventBridge already solves exactly this problem.
- **Direct S3-to-Lambda notifications** -> handles "trigger on new object" fine, but confirmed has **no native archive/replay** — re-running recent processing after a logic change would require building your own event log and replay mechanism from scratch.

**Related concepts (tradeoffs):**
- **Direct S3 Event Notifications vs. S3->EventBridge** -> direct notifications let you pick event types right at the S3 level, with a simple straight pipe to one or a few destinations — less setup, but no downstream rule-based filtering, no fan-out to multiple independent targets, and no archive/replay. Routing through EventBridge instead means more setup (now you filter downstream via rules) but buys you replay, multi-target fan-out, and cross-account/cross-service routing.
- **Archive retention tradeoff** -> indefinite retention (the default) costs more storage/ops surface the longer it runs; a bounded window (e.g. 7 days) matches a scenario where you'll only ever need to replay "recent" arrivals — the retention choice is really "how far back could we plausibly need to re-run this."
- **Replay scope** -> replay always goes back to the **source bus**, never directly at one target — good, because replayed events get re-evaluated by every matching rule on that bus (the same routing/filtering logic reapplies automatically), but you can't replay "straight into one Lambda" bypassing the rule.

> **Exam tip:** "automate on new S3 arrivals AND need to re-run recent processing later" -> S3 -> EventBridge (not direct S3 notifications) + an EventBridge Archive with replay. "Just react to new objects, no replay requirement" -> direct S3 Event Notification to Lambda is simpler and sufficient on its own. Polling (scheduled Glue/cron) is the wrong tool whenever an event-driven trigger is available.

## Redshift LOCK to prevent dashboards seeing partial ETL updates — 2026-12-22

**Task:** a Redshift ETL job runs multiple data-modification statements (e.g. delete + re-insert) rebuilding tables during a financial close. Dashboards/users must never see a partially-updated intermediate state. Pick the right concurrency mechanism.

**Basics:**
- Redshift normally lets queries read a table **while** it's being loaded/modified — readers just see the latest **committed snapshot**, not blocked by a write in progress. This is fine for most workloads, but if an ETL's statements commit independently rather than as one atomic unit, each individual commit becomes visible to new queries right away — a reader genuinely could see "rows deleted, inserts not yet done" as real committed data, not just a timing illusion.
- **Shared vs. exclusive locks (general DB concept, as stated in the question):** shared-style locks let other readers in but block writers; exclusive-style locks block both readers and writers.
- **Redshift's `LOCK` command** (confirmed via docs.aws.amazon.com/redshift/latest/dg/r_LOCK.html): has **only one mode** — it "obtains a table-level lock in `ACCESS EXCLUSIVE` mode." Unlike full PostgreSQL (which offers several lock modes, e.g. `ACCESS SHARE`, `ROW EXCLUSIVE`), Redshift's `LOCK TABLE` always blocks **both reads and writes** from other sessions: "causes reads and writes on the table to wait... from other transactions or sessions." Only meaningful inside a transaction block; views can't be locked; released automatically at `COMMIT` or `ROLLBACK` — there's no manual `UNLOCK`.

**Correct way:** wrap the whole rebuild in one explicit transaction, `LOCK TABLE` every affected table **before** making any changes, run all the DELETE/INSERT statements, then `COMMIT` — this blocks every other session's reads *and* writes on those tables for the entire window, and the lock releases automatically the instant the transaction commits. Needs only a SQL change to the existing ETL job — no new services, data paths, or orchestration.

Example:
```sql
BEGIN;
LOCK TABLE fact_revenue, fact_expenses;
DELETE FROM fact_revenue WHERE ...;
INSERT INTO fact_revenue ...;
DELETE FROM fact_expenses WHERE ...;
INSERT INTO fact_expenses ...;
COMMIT;
```
Any dashboard query against either table during this window simply **waits** until `COMMIT`, then sees the fully-rebuilt data — never a half-finished state.

**Doesn't work / weaker alternatives:**
- Relying on Redshift's default snapshot isolation alone, with no explicit `LOCK` -> fine only if every statement is genuinely inside one uncommitted transaction; doesn't protect against the ETL accidentally running steps as separate auto-committed statements, and does nothing to stop a reader from seeing a real intermediate commit.
- Standing up a new orchestration layer (pausing dashboard refresh schedules, building a separate staging-table pipeline) -> can work, but is exactly the added service/data-path complexity and operational overhead the explanation flags as unnecessary when a single SQL-level fix solves it directly.

**Related concepts (tradeoffs):**
- **Deadlock-avoidance rules for `LOCK`** (confirmed via the Redshift serializable-isolation and concurrent-writes docs): (1) lock **every** table the transaction touches, including ones it only *reads* inside that transaction; (2) lock tables in the **same order every time**, regardless of which order the DML operations happen in; (3) take all locks **at the very start** of the transaction, before any operations. Violating any of these — e.g. two concurrent transactions locking table A then B, and table B then A — is the textbook Redshift deadlock.
- **Lock scope vs. blast radius** -> because Redshift's `LOCK` has no "shared/read-only" mode, locking a table blocks *everyone*, including read-only dashboard queries — so locks should be scoped to only the tables actually being rebuilt and held for the shortest practical window, since every extra second of lock time is extra dashboard downtime.
- **Staging-table-and-swap pattern** (worth knowing even though it's more than this question needs) -> build the new data in a separate staging table, then atomically rename/swap it in — avoids locking the live table for the whole rebuild duration, at the cost of temporary double storage and more pipeline complexity. Worth it when a rebuild runs for hours and even a brief exclusive lock is unacceptable.

> **Exam tip:** "ETL runs multiple statements, dashboards must never see partial/intermediate data, keep the fix simple (SQL-only, no new services)" -> wrap it in a transaction + `LOCK TABLE` the affected tables, commit at the end. "Rebuild takes hours and even brief locking is unacceptable" -> that's when a staging-table-and-swap pattern becomes the better answer instead.

## Column-level PII access (healthcare data lake): RBAC + LF-Tags — 2026-12-22

**Task:** S3 data lake, registered in Lake Formation, cataloged in Glue Data Catalog, queried via Athena. Need: `ClinicalResearch` analysts query **non-PII columns only**; `Compliance` analysts query **both PII and non-PII columns**. Tables/columns are added frequently; minimize ongoing permission maintenance. Pick TWO steps.

**Basics:** this is a direct application of the **Lake Formation tag-based access control (LF-TBAC)** entry already in this file's Deep-Dive section — same mechanism, applied to a column-level PII scenario:
- **RBAC via IAM roles** -> one role per job function (`ClinicalResearch`, `Compliance`); users assume the role matching their job, not a personal one-off grant per user.
- **LF-Tags** (confirmed via docs.aws.amazon.com/lake-formation/latest/dg/tag-based-access-control.html) -> key-value tags attached to databases/tables/**columns** in the Glue Data Catalog (e.g. `classification=PII` / `classification=non-PII`); columns inherit a tag from their table but can **override** it individually — this is exactly what lets you mark just the PII columns differently from the rest of the same table. Grant SELECT to each IAM role based on matching tag values, instead of a grant per physical table/column.

> **Correction:** the pasted explanation calls these "policy tags" — that term does **not** appear in AWS Lake Formation documentation. AWS's actual, confirmed term is **LF-Tag** ("In Lake Formation, these attributes are called LF-Tags"). "Policy tags" is a *different* product's feature name (Google BigQuery's column-level security), so don't let this question's wording make you think AWS has a separate "policy tag" feature — it's LF-Tags doing the same job here.

**Correct way (the two steps):**
1. **RBAC with IAM roles** -> `ClinicalResearch` and `Compliance` roles represent the job functions; analysts assume the matching role to run Athena queries.
2. **Tag-based access control in Lake Formation (LF-Tags)** -> tag columns by PII sensitivity, then grant SELECT to each role based on those tags. Onboarding new data becomes "apply the right tag to the new table/column" instead of writing a brand-new grant every time a table or column is added — directly satisfying "minimize ongoing permission maintenance."

**Doesn't work:**
- **Bucket/prefix-level or whole-table access control** -> too coarse: can't separate PII columns from non-PII columns sitting in the *same* table.
- **Physical data separation** (duplicating PII into a separate bucket/table/pipeline) -> shifts the problem into costly, complex data duplication and ETL maintenance rather than solving it with access control.
- **Encryption-based schemes** (e.g. different KMS keys per column) -> confuses **encryption** (protects data at rest/in transit) with **authorization** (who is allowed to see which columns) — encryption alone doesn't implement a business-logic access rule like "ClinicalResearch can't see PII."

**Related concepts (tradeoffs):**
- **Column-level LF-Tag granularity** -> confirmed columns can carry their own LF-Tag, inherited from the table but overridable — this column-level override is the specific feature that makes "same table, different column visibility per role" possible without splitting the table in two.
- **RBAC (IAM roles) + LF-TBAC, the general pattern** -> IAM role answers "who is this person, logically" (identity/job function); the LF-Tag grant answers "what can that identity see, by a durable classification rule" (tag) rather than a grant hard-coded to each physical resource — this combo is the go-to answer any time a question says "job-function-based access" + "data grows constantly, minimize maintenance."
- **Named-resource grants vs. LF-TBAC** (full comparison already in this file's Deep-Dive Security section) -> named grants scale as `principals × resources`; LF-TBAC scales as `principals + resources` — the entire reason it fits a frequently-growing data lake better than per-table/per-column grants.
- **Unconfirmed nuance worth double-checking before an exam if it comes up precisely:** whether a single LF-Tag grant can be scoped to *only* SELECT on specific tagged columns within an otherwise-ungranted table, versus needing the grant at the table level with column-level tag overrides doing the actual filtering — the console/CLI examples checked here only showed database- and table-level grants explicitly, so treat the exact column-grant mechanics as a detail to verify against the latest docs rather than something to state with full confidence.

> **Exam tip:** "job-function-based access" + "PII vs non-PII columns" + "data grows, minimize ongoing permission maintenance" -> **RBAC (IAM roles) + Lake Formation LF-Tags**, not bucket/prefix controls, not physical data duplication, not encryption-as-authorization. If a question says "policy tags" in a Lake Formation context, mentally translate that to **LF-Tags** — same concept, AWS's real term.

## SageMaker Unified Studio: Domain -> Domain Unit -> Project — 2026-12-22

**Task:** organize and delegate work inside SageMaker Unified Studio so that each department gets an isolated workspace, but everything still sits under one shared governance umbrella, minimizing duplicated administration — this question is about **structuring collaboration**, not about data access control.

**Basics:** SageMaker Unified Studio is built on top of **Amazon DataZone** — its console runs at `console.aws.amazon.com/datazone` and its API is the DataZone API, confirmed by checking its own docs. So its organizational model is DataZone's, and (unlike the Unified-Studio-specific admin pages, which didn't render on this pass) DataZone's own terminology page gives clean, confirmed definitions:
- **Domain** -> "the organizing entity for connecting together your assets, users, and their projects," giving "the flexibility to reflect the data and analytics needs of your organizational structure" — one domain can cover a whole enterprise, or an org can run multiple domains per business unit. It's the top-level governance boundary everything else sits inside.
- **Domain Unit** -> organizes "assets and other domain entities under specific business units and teams," and critically provides **delegated authority**: domain unit owners (not just the central domain/account owner) can set authorization permissions for their own unit's resources, letting you "limit who can create and use which environment profiles depending on the business unit." This is the mechanism that lets departments self-administer without a central admin doing it for them.
- **Project** -> where "a group of users collaborate on... business use cases," publishing/discovering/subscribing to/consuming data assets. A project itself "acts as an identity principal that receives access grants to underlying resources" (not individual users directly) — members hold roles like owner, contributor, consumer, steward, viewer. Confirmed (via a "move project to a different domain unit" feature existing) that a project sits in **one domain unit at a time**.

**Correct way:** one shared **Domain** for the whole organization (single governance boundary, one place to administer overall policy) -> a separate **Domain Unit per department** (e.g. ClinicalResearch, Compliance) so each gets delegated control over its own users/permissions -> **Projects created inside each department's Domain Unit** for the actual day-to-day work (building/operating department-specific data engineering assets). This gives every department an isolated workspace while staying under one domain, and pushes ongoing permission administration down to each domain unit's own owners instead of one central team doing it for everyone.

**Doesn't work (general reasoning, since the specific wrong multiple-choice options weren't visible in what was shared — treat this as the logical contrast, not quoted distractors):**
- A **separate Domain per department** -> loses the "one shared governance umbrella" requirement and actually *increases* administration, since every domain needs its own independent setup/policies rather than sharing one.
- **Projects with no Domain Units at all** (flat structure directly under one domain) -> can't reflect the organization's actual departmental structure, and loses the delegated-authority benefit — a central admin would have to manage every project's permissions directly instead of each department self-administering through its own domain unit.

**Related concepts (tradeoffs):**
- **Domain Unit's delegated authority is the actual payoff** -> the reason this model "reduces ongoing permission maintenance" isn't just tidier folders — it's that domain unit owners can manage their own unit's access going forward, so the central team isn't a bottleneck for every new project/user a department adds.
- **Project as the identity principal** -> access grants attach to the *project*, not to individual users directly — onboarding a new person to a department's work means adding them as a project member with a role (owner/contributor/consumer/steward/viewer), not re-wiring resource-level grants for that person.
- **How this compares to Lake Formation LF-TBAC** (see the entry just above) -> both patterns exist to avoid "a grant per person per resource" as things scale, but at different layers: LF-TBAC solves **data-column-level authorization** (who sees which columns) via tags; Domain/Domain Unit/Project solves **workspace/collaboration structure** (who works in which team's isolated space) via a containment hierarchy — a SageMaker Unified Studio project would likely still rely on Lake Formation underneath for the actual column-level data permissions.

> **Exam tip:** if a SageMaker Unified Studio question is about **organizing teams/departments and delegating administration** (not about column/row data permissions), reach for **Domain -> Domain Unit -> Project**. If it's about **who can see which data columns**, that's the Lake Formation LF-Tag entry above instead — don't conflate the two just because both show up in "data platform governance" scenarios.

## API Gateway + Redshift Data API for a versioned, throttled data API — 2026-12-22

**Task:** build a maintainable, application-facing HTTP API that lets consumers query Redshift data — with versioning and request throttling — without giving consumers direct database connectivity.

**Basics:**
- **API Gateway** as the consumer-facing layer -> **stages/paths** can represent API versions (e.g. `/v1`, `/v2`, run side-by-side during a migration); **usage plans + API keys** enforce per-client throttling/quotas to protect the backend (as established earlier in this file, API keys here are for **tracking/throttling**, not authentication — if the scenario also needs to authenticate *who's* calling, that still needs a Cognito/IAM/Lambda/JWT authorizer alongside this).
- **Amazon Redshift Data API** (confirmed via docs.aws.amazon.com/redshift/latest/mgmt/data-api.html): "removes the need to manage database drivers, connections, network configurations, data buffering, credentials, and more" — a secure **HTTP endpoint + AWS SDK integration**, no persistent database connection required. Confirmed it works against **both provisioned Redshift clusters and Redshift Serverless workgroups**.
- **Credentials** -> via **Secrets Manager** (a secret ARN holding username/password) or **temporary IAM credentials** (`GetClusterCredentialsWithIAM`/`GetClusterCredentials` for provisioned, `GetCredentials` for Serverless) — confirmed "you don't need to pass passwords in the API calls," so no long-lived DB secret sits embedded in the API tier's code.
- **Asynchronous by design** -> `ExecuteStatement` returns a statement ID immediately; you separately call `DescribeStatement`/`ListStatements` to check status and `GetStatementResult`/`GetStatementResultV2` to fetch results — not a blocking JDBC-style call.
- Confirmed limits worth knowing: max query duration **24 hours**, max **1,000** active queries per cluster, max result size **500MB** (gzip, call ends if exceeded), results retained **max 24 hours**, max statement size **200KB**, max **500** sessions per cluster/workgroup.

**Correct way:** **API Gateway** in front as the consumer-facing layer (stages/paths for versioning, usage plans + API keys for throttling), backed by a Lambda integration (or similar) that calls the **Redshift Data API** to actually run the SQL — so the API tier never installs/manages JDBC/ODBC drivers or holds a persistent database connection, and credentials live in Secrets Manager or IAM rather than embedded in application code.

**Doesn't work:**
- **Exposing Redshift directly to consumers** (no API layer at all) -> no versioning, no throttling, and consumers need direct database connectivity/credentials — hard to evolve and operationally risky.
- **A custom API service on self-managed compute** (e.g. EC2 running your own REST server with a JDBC connection pool) -> can work, but now you own patching/scaling/driver management/connection pooling yourself, and you don't get API Gateway's native versioning/throttling for free — more operational overhead to reach the same result.
- **Batch export to S3** -> fine for scheduled distribution (an offline/pull pattern), but doesn't meet "application-facing HTTP API with request throttling and versioning" at all — it's not a live request/response API.

**Related concepts (tradeoffs):**
- **Redshift Data API vs. a JDBC/ODBC connection pool in the API tier** -> the Data API trades a little latency/complexity (async submit-then-poll, a 24h max runtime, a 500MB result cap) for removing driver/connection management entirely — a strong fit for a stateless Lambda-backed API where holding a persistent DB connection per invocation is awkward or costly. A traditional JDBC pool still wins for a long-running backend service that wants lower per-query overhead and is fine owning the connection lifecycle itself.
- **Secrets Manager vs. temporary IAM credentials (Data API)** -> Secrets Manager suits a shared service-level DB user; IAM-based temporary credentials map the *calling* IAM principal directly to a Redshift DB user, giving per-caller audit trails without a shared secret at all — closer to least-privilege.
- **Usage plans + API keys, same correction as before** -> these enforce tracking/throttling per client, not authentication — don't let "API keys" in an answer option imply security by itself; pair it with a real authorizer whenever the scenario also needs to control *who* can call the API.

> **Exam tip:** "need a durable, versioned, throttled HTTP API in front of Redshift, without the API tier managing JDBC/ODBC drivers or long-lived DB credentials" -> **API Gateway (stages + usage plans) + Redshift Data API (Secrets Manager or IAM temp credentials)**, and it works the same way for both provisioned clusters and Redshift Serverless. Direct DB exposure, a self-managed API server, and a batch S3 export each miss one specific piece of the requirement — no lifecycle controls, extra ops overhead, and "not actually a live API," respectively.

## Vector index (HNSW/IVFFlat) for embedding similarity search in Aurora PostgreSQL — 2026-12-22

**Task:** improve the performance of embedding-based similarity search (semantic search / RAG retrieval) for a table that keeps structured attributes and vector embeddings together in the same Aurora PostgreSQL database.

**Basics:**
- **Embeddings** -> numeric vectors representing the meaning of text (or other content); a user query is converted into a query embedding, and the system finds the most similar stored embeddings via **nearest-neighbor search** — fundamentally different from an equality/range lookup on a scalar column (int, timestamp, string).
- **B-tree indexes** (Postgres's default/typical index) are built for equality and range comparisons on scalar values — they have no efficient structure for "which of these vectors, in high-dimensional space, is closest to this one." They simply don't apply to this problem.
- **pgvector extension** (confirmed via docs.aws.amazon.com/AmazonRDS/.../AuroraPostgreSQL.VectorDB.html): adds a `vector(n)` column type usable right alongside ordinary columns in the same table (e.g. `id uuid`, `chunks text`, `metadata json`, `embedding vector(1024)`); Aurora PostgreSQL 13.12+/14.9+/15.4+/16+ ship pgvector 0.5.0 or higher.
- **Vector index types** purpose-built for this: **HNSW** (Hierarchical Navigable Small World) — confirmed added in pgvector 0.5.0, supports concurrent inserts/updates/deletes, gives low-latency similarity search (example: `CREATE INDEX ... USING hnsw (embedding vector_cosine_ops) WITH (ef_construction=256)`); **IVFFlat** (inverted file index) — the other standard pgvector index type, with parallelized index builds as of 0.5.0 (confirmed via AWS's release note).
- Without any vector index, pgvector falls back to an **exact/brute-force scan** — comparing the query vector against every stored row's vector one at a time. A vector index trades perfect exactness for approximate-nearest-neighbor (ANN) speed at scale.
- Supported distance operators include **cosine** (`vector_cosine_ops`, confirmed via the Aurora example) — general pgvector behavior also includes **L2/Euclidean** (`vector_l2_ops`) and **inner product** (`vector_ip_ops`) operator classes, which is well-established pgvector-extension behavior rather than something re-confirmed on the Aurora-specific page this session.

**Correct way:** add a vector index (HNSW or IVFFlat) directly on the embedding column, inside the same Aurora PostgreSQL table — this keeps structured attributes and vectors in one data store while making the similarity queries fast, instead of forcing a B-tree (or no index at all) to do a job it isn't built for.

Example: a RAG knowledge-base table has `id`, `chunks` (text), `metadata`, and `embedding vector(1024)`. A user's question is embedded into a 1024-dim query vector; `SELECT chunks FROM kb ORDER BY embedding <=> query_vector LIMIT 5` finds the 5 most similar chunks. Without an index this is a full sequential scan computing distance against every row — slow at scale. `CREATE INDEX ON kb USING hnsw (embedding vector_cosine_ops)` makes the same query approximate-but-fast.

**Doesn't work:**
- **Relying on a B-tree index on the embedding column** -> B-trees only support equality/range comparisons on scalar values; they have no mechanism for "find nearest in high-dimensional space," so they don't speed up similarity search at all.
- **No index at all** -> gives exact results but scales terribly — every query becomes a full sequential scan against every stored vector.

**Related concepts (tradeoffs):**
- **HNSW vs IVFFlat** (general, stable pgvector-extension behavior — not specific to Aurora) -> HNSW generally gives faster, more accurate queries at the cost of more memory and a slower index build; IVFFlat is cheaper/faster to build (and its builds are parallelized in recent pgvector versions) but needs representative data already loaded to train its clusters well, and may need rebuilding as data shifts significantly. Pick HNSW when query speed/accuracy matters more than build cost; pick IVFFlat when a cheaper index that you're willing to rebuild periodically is good enough.
- **Distance metric choice** -> cosine distance is the common default for text embeddings (direction matters more than magnitude); L2/Euclidean and inner product are the other supported operator classes — the embedding *model* you use typically dictates which metric its vectors were optimized for, not something to pick arbitrarily.
- **Hybrid search** -> pairing a vector index with a traditional text index (e.g. a GIN index on `to_tsvector(...)`, which is AWS's own recommendation on the Aurora Bedrock-knowledge-base page) lets you combine keyword/full-text search with semantic similarity search in the same table — a common RAG pattern, not an either/or choice.
- **Aurora + pgvector vs. a dedicated vector database** (e.g. OpenSearch Service/Serverless's vector engine) -> keeping embeddings in Aurora alongside relational data avoids a second data store/sync pipeline, which fits a requirement like "keep structured attributes and vectors in the same data store" — a dedicated vector database usually wins on raw vector-search scale/feature depth, but adds an extra system to operate and keep in sync.

> **Exam tip:** "semantic search / RAG / embedding similarity gets slow" in a relational database -> add a purpose-built **vector index (HNSW or IVFFlat)** on the embedding column, not a B-tree, and not "no index." "Keep structured + vector data together in one store" -> Aurora/Postgres + pgvector; "need a dedicated, larger-scale vector search engine" -> points toward OpenSearch Service/Serverless's vector engine instead.

## API Gateway -> Kinesis (AWS service integration): IAM execution role, not anonymous access — 2026-12-22

**Task:** API Gateway integrates directly with Kinesis Data Streams (an "AWS service integration" — no Lambda in between) to put records onto a stream. How does API Gateway authenticate to Kinesis, without embedding or distributing access keys?

**Basics:**
- **API Gateway AWS service integration** lets API Gateway itself call an AWS service action (e.g. Kinesis `PutRecord`/`PutRecords`) directly from an API method — no Lambda function involved.
- Even with no Lambda, this call to Kinesis is still a real, authenticated AWS API call — **API Gateway cannot call Kinesis anonymously**. Confirmed via AWS's own tutorial (docs.aws.amazon.com/apigateway/.../integrating-api-with-aws-services-kinesis.html): the integration requires an **IAM execution role** attached (the console labels this field "Execution role"), and "to allow the API to invoke Kinesis actions, you must have the appropriate IAM policies attached to an IAM role."
- Two IAM pieces work together — the same general pattern as IRSA (first entry in this file) and Redshift Spectrum cross-account role chaining: **trust policy** (who can assume the role — here, the API Gateway service itself, set by choosing "AWS service" -> "API Gateway" as the trusted entity when creating the role) and **permissions policy** (what the role can actually do once assumed — the specific Kinesis actions it needs).
- AWS's own tutorial uses the broad managed policy `AmazonKinesisFullAccess` "for simplicity," but explicitly notes: "As a best practice, you should create your own IAM policy to grant the minimum permissions required" — i.e. scope the permissions policy down to just `PutRecord`/`PutRecords`, resource-scoped to the specific stream's ARN, for least privilege.

**Correct way:** create an IAM role with a trust policy that lets the API Gateway service assume it, attach a permissions policy granting only the Kinesis write actions needed (`PutRecord`/`PutRecords`) scoped to the specific stream ARN, then configure that role as the integration's execution role in API Gateway. No access keys are embedded or distributed anywhere — AWS vends and rotates the temporary credentials automatically whenever the service assumes the role.

Example: an API Gateway method `POST /events` integrates directly with Kinesis `PutRecord` on stream `events-stream`. The execution role's trust policy allows `apigateway.amazonaws.com` to assume it; its permissions policy allows only `kinesis:PutRecord` on `arn:aws:kinesis:...:stream/events-stream` — not `AmazonKinesisFullAccess`, and not access to any other stream.

**Doesn't work:**
- **Assuming API Gateway can call Kinesis "anonymously"** -> every AWS API call, including one API Gateway makes on your behalf, must be signed with AWS credentials; there's no such thing as an anonymous AWS service-to-service call.
- **Embedding/distributing long-term IAM user access keys** in the API Gateway configuration -> works technically but reintroduces the exact static-credential risk this pattern exists to avoid (same theme as the IRSA/EKS entry), and requires manual rotation instead of AWS handling it automatically.
- **Using the broad `AmazonKinesisFullAccess` managed policy as a long-term solution** -> fine for a tutorial/quick start (literally why AWS's own tutorial uses it), but violates least privilege in production — should be narrowed to the needed actions on the specific stream ARN.

**Related concepts (tradeoffs):**
- **Same trust-policy + permissions-policy pattern used everywhere else IAM roles show up in this file** -> IRSA for EKS pods (first entry), Redshift Spectrum cross-account role chaining — the specific resource being accessed changes, but the two-piece mechanic (who can assume it / what it can do) doesn't.
- **Direct AWS service integration vs. Lambda integration** -> a direct service integration (like this Kinesis example) skips Lambda entirely, cutting cost/latency for a simple pass-through ("just put this record on the stream"), but loses the ability to run custom validation/transformation logic that a Lambda integration would give — pick direct integration for simple proxy-style calls, Lambda when the payload needs real processing first.
- **Least-privilege scoping** -> AWS's own tutorial explicitly flags its own example (`AmazonKinesisFullAccess`) as "for simplicity" only, not a best practice — a reminder that a tutorial's quickest-path example isn't automatically the exam's "most secure/correct" answer.

> **Exam tip:** "API Gateway calls an AWS service directly (no Lambda), needs to authenticate without embedding/distributing access keys" -> an **IAM role** with a trust policy trusting the API Gateway service + a permissions policy scoped to just the needed actions/resource ARN. Recognize this as the same trust-policy + permissions-policy shape as IRSA-for-EKS and Redshift-Spectrum-role-chaining elsewhere in this file.

## S3 Access Point + VPC interface endpoint policy: every layer must independently allow the request — 2026-12-22

**Task:** a Glue job reads S3 through a VPC-origin **S3 Access Point**; the Glue job's IAM role and the access point policy both already correctly restrict access to the `/finance/` prefix — yet the job still fails to read the data. Why, and what's the fix?

**Basics:**
- **S3 Access Points** -> named network endpoints attached to a bucket, each with its own resource policy, optionally restricted to a specific VPC ("VPC-origin" access point). Confirmed (AWS S3 docs): "For an application or user to be able to access objects through an access point, both the access point and the underlying bucket... must permit the request" — accessing via an access point is a **dual check**, not a single bucket-policy check.
- **Interface VPC endpoint (AWS PrivateLink) for S3** -> lets traffic reach S3 privately without the public internet. When one is in the path, its own **endpoint policy** acts as an additional permission filter. Confirmed (AWS S3 docs): "Requests from your VPC to Amazon S3 only succeed through an access point if the VPC endpoint policy grants access to both the access point and the underlying bucket."
- So a request routed through an access point *and* a VPC interface endpoint has to clear (at least) four independent gates: **IAM permissions on the calling role**, the **access point policy** (scoped to the access point ARN), the **bucket policy** (if present), and the **VPC endpoint policy** — and every one of them has to say yes.

**Correct way:** the Glue role and the access point policy are already correctly scoped to `/finance/`, so neither is the problem. The failure is that the **VPC interface endpoint policy** only lists the **bucket** and bucket-object ARNs (`corp-data-lake`, `corp-data-lake/finance/*`) as allowed resources — but because the job connects *through the access point*, the resources the request actually presents are the **access point ARN and its object ARNs**, which the endpoint policy never mentions. Fix: update the VPC endpoint policy to explicitly allow the needed S3 actions on the **access point's own resources** (not just the bucket), while still scoping it to the finance data only — satisfying both private connectivity (PrivateLink) and least privilege at the endpoint layer too.

**Doesn't work:**
- **Re-checking/loosening only the Glue job's IAM role** -> already correct; the role was never the layer causing the failure.
- **Re-checking/loosening only the access point policy** -> already correct; same reasoning.
- **Loosening the VPC endpoint policy broadly** (e.g. allow all S3 actions on all resources) -> fixes the symptom but defeats least privilege at exactly the layer this scenario is testing.

**Related concepts (tradeoffs):**
- **This is the same "boundary that only caps, never grants" shape as permissions boundaries/SCPs** (covered earlier in this file's Security deep-dive) -> a VPC endpoint policy plays an equivalent structural role for network-path traffic: a cap on what can pass through that specific endpoint, independent of the identity's own permissions. Every layer has to be correct; none of them substitute for another.
- **The same resource can have two different "ARN faces"** -> the finance objects have both a bucket-ARN identity and an access-point-ARN identity; a policy written for one face silently does not cover requests arriving via the other. Whenever a question introduces an access point (or similar indirection — a request via CloudFront, a Lambda via a VPC), check that *every* policy layer references the resource the request actually arrives as.
- **Not fully confirmed in AWS's own docs during this fact-check** -> AWS confirms the endpoint policy must "grant access to both the access point and the underlying bucket," but doesn't spell out the exact access-point ARN syntax expected in an endpoint-policy `Resource` element, nor explicitly label the failure mode an "explicit Deny" vs. a plain not-listed-so-blocked outcome — treat the mechanism (must separately list access point resources) as confirmed, the precise ARN syntax as something to verify hands-on if it matters.

> **Exam tip:** "request routed through an S3 Access Point fails, even though the IAM role and access point policy are correct" -> check the **VPC (interface) endpoint policy** next — it must separately allow the access point's own resources, not just the underlying bucket. Every layer in the path (identity policy, access point policy, bucket policy, endpoint policy) must independently allow the request; one layer missing the correct resource ARN is enough to block it.

## JDBC vs ODBC for relational database connectivity (EMR Spark vs. a legacy Windows tool) — 2026-12-22

**Task:** choose the correct database connectivity interface for two different workloads: (1) a JVM-based workload (a Scala Spark job on Amazon EMR) connecting to a relational database, and (2) a legacy Windows tool that explicitly requires an ODBC DSN.

**Basics:**
- **JDBC (Java Database Connectivity)** -> the standard interface Java/JVM languages use to connect to relational databases (confirmed AWS lists it as one of the standard access methods, e.g. alongside ODBC/Python on Redshift's connection docs). A JDBC driver is a `.jar` file loaded onto the JVM's classpath, which makes it largely platform-independent — the same driver jar works wherever the JVM runs, as long as that specific database's driver is available.
- **ODBC (Open Database Connectivity)** -> the other standard interface, usable by a much wider range of tools regardless of programming language (not JVM-specific), but it depends on an **OS-specific driver installation** — e.g. on Windows, installing an ODBC driver and configuring a **DSN (Data Source Name)** through the ODBC Data Source Administrator before any tool can use it.
- Both are real, AWS-supported access methods (confirmed: Redshift's own connection docs list "JDBC, Python, or ODBC" as supported data-access methods, with separate driver-download pages for each) — neither is deprecated or a workaround.

**Correct way:** for the JVM-based Scala Spark job on EMR, use **JDBC** with the database-specific JDBC driver jar — the native, platform-independent fit for a JVM workload. For the legacy Windows tool that explicitly requires an ODBC DSN, use **ODBC** — install the OS-specific driver and configure the DSN, since that's literally what the tool requires.

**Doesn't work:**
- **Swapping JDBC and ODBC** (ODBC for the Spark job, or JDBC for the legacy Windows tool) -> each tool is written against a specific driver API; a Scala/JVM app doesn't load a native ODBC driver the way a JDBC jar loads onto the classpath, and a tool with an explicit ODBC-DSN requirement isn't satisfied by installing a JDBC jar instead.
- **Assuming drivers are unnecessary** -> both JDBC and ODBC require installing/providing the appropriate database-specific driver; neither lets you "just connect directly" with no driver at all.
- **Routing both workflows through an unrelated service as a shortcut** -> introducing a service that isn't a direct, minimal-change connectivity method for the stated requirement adds complexity without matching what each tool's connectivity model actually needs.

**Related concepts (tradeoffs):**
- **Driver platform-independence is the real axis being tested** -> JDBC's platform-independence comes from running inside the JVM itself (the same jar works wherever the JVM runs); ODBC's broader language support comes at the cost of needing a native, OS-specific driver binary per platform. That's the actual tradeoff behind pairing "JVM-based workload" with one interface and "legacy Windows tool" with the other.
- **EMR on AWS Outposts** -> when a scenario also emphasizes on-premises proximity/latency to the source database, that's a hint toward deploying EMR itself into the customer's own data center via **Outposts**, rather than a pure networking workaround (VPN/Direct Connect) alone — flagged as **unconfirmed in this fact-check pass**, since the specific AWS Outposts-for-EMR docs page didn't return readable content when checked; verify against AWS's own page if the exact scenario details matter.
- **Redshift Data API vs. JDBC/ODBC** (see the entry earlier in this file) -> a third option that avoids managing either kind of driver/connection entirely, at the cost of being async and Redshift-specific — worth considering whenever the actual requirement is "no driver management," rather than "must use the JVM's native interface" or "must satisfy a legacy tool's ODBC requirement."

> **Exam tip:** "JVM-based workload (Spark/Scala on EMR) needs relational DB connectivity" -> **JDBC**. "Legacy tool explicitly requires an ODBC DSN" -> **ODBC**, with an OS-specific driver install. Don't swap them, don't assume no driver is needed, and don't reach for an unrelated service when the requirement is a direct, minimal-change connectivity fix.

## Two access patterns, two purpose-built stores: pgvector+HNSW for product similarity, MemoryDB for durable session state — 2026-12-22

**Task:** a workload has two distinct data access patterns in the same system — (1) **product similarity search**: vector similarity search over embeddings, combined with structured filters (brand, price, availability) in the same store; (2) **session state**: extremely low-latency key/value access that must stay durable across Availability Zones. Pick the right purpose-built managed service for each.

**Basics:**
- **Product similarity pattern** -> needs both vector nearest-neighbor search *and* ordinary SQL-style filtering (`WHERE brand = ... AND price < ...`) in the same store — this is the same pgvector/Aurora PostgreSQL pattern from the vector-index entry earlier in this file: a relational database with the **pgvector** extension and an **HNSW** (or IVFFlat) index lets a single query combine structured filtering with `ORDER BY embedding <=> query_vector`.
- **Session state pattern** -> needs durability (survives node failure/restart) *as well as* in-memory speed — a stricter requirement than plain caching, where losing data on eviction/failure is acceptable.
- **Amazon MemoryDB for Redis** (confirmed via docs.aws.amazon.com/memorydb/latest/devguide/what-is-memorydb-for-redis.html): "a durable, in-memory database service that delivers ultra-fast performance," usable "as a high-performance primary database for your microservices applications, eliminating the need to separately manage both a cache and durable database." Durability comes from a **Multi-AZ transactional log**: "MemoryDB also stores data durably across multiple Availability Zones (AZs) using a Multi-AZ transactional log to enable fast failover, database recovery, and node restarts" — layered under in-memory storage, giving "microsecond read and single-digit millisecond write latency." Compatible with **Valkey and Redis OSS** (AWS's own wording — not exclusively "Redis").
- **MemoryDB vs. ElastiCache** (confirmed, AWS's own comparison page): "ElastiCache is a service that is commonly used to cache data from other databases and data stores" — ElastiCache's primary positioning is as a cache *in front of* another system of record, while MemoryDB is positioned as "a durable, in-memory database for workloads that require an ultra-fast, primary database" — i.e. MemoryDB can *be* the system of record itself.

**Correct way:** use **Aurora PostgreSQL + pgvector + an HNSW index** for the product-similarity service (vector search and structured filters together, one store) — and use **MemoryDB for Redis** as the primary session store (durable via Multi-AZ transactional log, in-memory-speed key/value) rather than a transient cache sitting in front of something else.

**Doesn't work:**
- **A key/value database relying on secondary indexes for vector search** (e.g. DynamoDB GSIs/LSIs) -> no native vector nearest-neighbor indexing/search mechanism; secondary indexes are built for exact-match/range lookups on attributes, not approximate nearest-neighbor over high-dimensional embeddings.
- **A search/analytics-oriented service as the session store** (e.g. OpenSearch) -> optimized for search/analytics query patterns, not for durable, low-latency session storage as a primary data store.
- **Treating ElastiCache as the durable system of record for sessions** -> AWS's own positioning is "commonly used to cache data from other databases" — a cache in front of a durable store, not itself the durable store; using it as the primary session store risks losing session data on eviction/failure unless you add the durability MemoryDB already gives natively.
- **An analytics-oriented service for real-time API serving** -> built for batch/analytical query patterns, not the millisecond-level request/response latency a live API needs.

**Related concepts (tradeoffs):**
- **MemoryDB vs ElastiCache, the actual AWS-stated distinction** -> ElastiCache accelerates access to an *existing* primary database (you keep managing durability elsewhere); MemoryDB *is* the durable primary database — pick ElastiCache when you already have a system of record and just want faster reads, pick MemoryDB when the in-memory store itself needs to be durable and authoritative.
- **Same "two patterns, two purpose-built services" theme as this file's Deep-Dive sections** -> don't force one database to do both jobs (vector search on a pure key/value store, or a cache used as a durable store) — match each access pattern to the service purpose-built for it instead.
- **Reuses the pgvector/HNSW entry earlier in this file** -> same "Aurora PostgreSQL + pgvector + HNSW" answer applies whenever a question needs vector similarity search *combined with* structured relational filtering in one store — same reasoning, same correct-answer shape, not a new concept.

> **Exam tip:** "vector similarity + structured filters, same store" -> **Aurora PostgreSQL + pgvector + HNSW/IVFFlat**. "Extremely low-latency key/value with durability across AZs, as the primary store" -> **MemoryDB for Redis** (Multi-AZ transactional log gives durability most caches don't) — not ElastiCache (a cache in front of another database), not a key/value store with no native vector support, and not an analytics engine for either half.
