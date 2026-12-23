# Amazon API Gateway

## Overview

- A fully managed service for building, deploying, and managing **REST, HTTP, and WebSocket APIs** - fronting backends like Lambda, other AWS services, or arbitrary HTTP endpoints.
- **AWS Lambda + API Gateway = no infrastructure to manage** - the classic serverless API pattern.

### Example: Building a Serverless API

```
Client --REST API (CRUD, proxy requests)--> API Gateway --> AWS Lambda --> Amazon DynamoDB
```

### Key Capabilities

- Supports the **WebSocket protocol** (not just REST/HTTP).
- Handles **API versioning** (v1, v2, ...).
- Handles **different environments** (dev, test, prod) via **stages**.
- Handles **security** (authentication and authorization).
- **Create API keys**, handle **request throttling**.
- **Swagger / OpenAPI import** to quickly define APIs from an existing spec.
- **Transform and validate** requests and responses.
- **Generate SDKs** and API specifications.
- **Cache API responses** - reduces backend load and latency for repeated requests.

## API Gateway Integrations

| Integration Type | What It Does | Example / Why |
|---|---|---|
| **Lambda Function** | Invokes a Lambda function | Easiest way to expose a REST API backed by Lambda |
| **HTTP** | Exposes an existing HTTP endpoint in the backend | Internal on-prem HTTP API, an Application Load Balancer - add rate limiting, caching, authentication, API keys on top of an existing backend |
| **AWS Service** | Exposes **any** AWS API directly through API Gateway | Start a Step Functions workflow, post a message to SQS - adds authentication, public exposure, and rate control to a raw AWS API call |

### AWS Service Integration Example: Kinesis Data Streams

```
Client --requests--> API Gateway --send records--> Kinesis Data Streams --> Kinesis Data Firehose --store .json files--> Amazon S3
```

- This pattern lets external clients **write directly into a Kinesis stream** through a managed, authenticated, rate-limited API - without a Lambda function in between just to proxy the `PutRecord` call.

> **Exam tip:** "expose an AWS service's API (Step Functions, SQS, Kinesis, etc.) to external/public clients, with authentication and rate limiting, without writing a Lambda proxy function" -> **AWS Service integration** in API Gateway - a direct AWS-service passthrough, not a Lambda-function integration.

### AWS Service Integration Authentication: the Execution Role

Even with no Lambda in the chain, the call from API Gateway to the backing AWS service (e.g. Kinesis `PutRecord`) is still a real, authenticated AWS API call - **API Gateway cannot call another AWS service anonymously**. Confirmed via AWS's own tutorial (docs.aws.amazon.com/apigateway/latest/developerguide/integrating-api-with-aws-services-kinesis.html): the integration requires an **IAM execution role** attached (the console labels this field "Execution role").

- **Trust policy** on that role -> who can assume it (here: the API Gateway service itself, via "AWS service" -> "API Gateway" as the trusted entity).
- **Permissions policy** on that role -> what it can actually do once assumed (the specific service actions needed, e.g. `kinesis:PutRecord`/`PutRecords`, ideally scoped to the specific stream's ARN).
- AWS's own tutorial uses the broad managed policy `AmazonKinesisFullAccess` "for simplicity," but explicitly flags: "As a best practice, you should create your own IAM policy to grant the minimum permissions required."

> **Exam tip:** "API Gateway calls an AWS service directly (no Lambda), must authenticate without embedding/distributing access keys" -> an **IAM execution role** with a trust policy trusting `apigateway.amazonaws.com` + a permissions policy scoped to just the needed action/resource ARN. This is the same trust-policy + permissions-policy shape used for [EKS IRSA](../Containers/Amazon-EKS.md#pod-level-aws-access-irsa-and-eks-pod-identity) and Redshift Spectrum cross-account role chaining elsewhere in this vault - the resource being accessed changes, the two-piece mechanic doesn't. Don't assume a broad managed policy like `AmazonKinesisFullAccess` is "the correct/secure answer" just because AWS's own tutorial uses it - that's flagged there as a simplicity shortcut, not a best practice.

## API Gateway + Redshift Data API: a Versioned, Throttled API in Front of a Database

A recurring "don't expose the database directly" pattern: build a maintainable, application-facing HTTP API that lets consumers query Redshift, with versioning and throttling, without giving consumers direct database connectivity or long-lived DB credentials.

- **API Gateway** as the consumer-facing layer -> **stages/paths** represent API versions (`/v1`, `/v2`, run side-by-side during a migration); **usage plans + API keys** enforce per-client throttling/quotas (tracking/metering only - still needs a real authorizer like Cognito/IAM/Lambda/JWT if the scenario also needs to authenticate *who's* calling).
- Backed by a Lambda (or similar) integration that calls the **Redshift Data API** - an async HTTP/SDK interface (`ExecuteStatement` -> `DescribeStatement`/`GetStatementResult`) that removes the need to manage JDBC/ODBC drivers, connection pools, or embedded DB credentials. Works against both provisioned clusters and Redshift Serverless workgroups.
- Credentials for the Data API come from **Secrets Manager** or **temporary IAM credentials** - never a password embedded in the API tier's code.

> **Exam tip:** "durable, versioned, throttled HTTP API in front of Redshift, API tier shouldn't manage JDBC/ODBC drivers or long-lived DB credentials" -> **API Gateway (stages + usage plans) + Redshift Data API**. Exposing Redshift directly (no API layer), a self-managed API server with its own JDBC connection pool, or a batch export to S3 each miss one piece of the requirement - no versioning/throttling, extra ops overhead, or "not actually a live request/response API," respectively. Full Data API detail: [Amazon Redshift - Data Loading and Integration](../../Domain-2-Data-Store-Management/Amazon-Redshift/Amazon-Redshift-Data-Loading-and-Integration.md).

## API Gateway - Endpoint Types

| Type | Scope | Notes |
|---|---|---|
| **Edge-Optimized** (default) | Global clients | Requests routed through **CloudFront edge locations** (lower latency for geographically distributed clients) - but the **API Gateway itself still lives in only one Region** |
| **Regional** | Clients within the same Region | Can be **manually combined with CloudFront** for more control over caching strategy and distribution, if you want edge behavior without the default automatic setup |
| **Private** | VPC-only | Accessible **only from your VPC**, via an **Interface VPC Endpoint (ENI)** - access controlled via a **resource policy** |

> **Exam tip:** "global clients, want CloudFront's edge caching automatically" -> **Edge-Optimized** (the default). "clients are all in the same Region, want to own the CloudFront configuration yourself" -> **Regional + manually attached CloudFront**. "API must never be reachable from the public internet, VPC-only" -> **Private**, via an Interface VPC Endpoint and a resource policy.

## API Gateway Security

### User Authentication

| Method | Best For |
|---|---|
| **IAM Roles** | Internal applications - callers are AWS principals you already manage |
| **Cognito** | Identity for **external users** (e.g. mobile app users) |
| **Custom Authorizer** | Your own authentication/authorization logic (typically a Lambda function) |

Confirmed via AWS docs: the actual mechanisms that decide **who can invoke** the API are IAM, a **Lambda authorizer** (custom logic), a **Cognito user pool authorizer**, or a **JWT authorizer** (validates a token from an OIDC provider, no Lambda needed). **Usage plans + API keys** are a separate system for tracking/throttling/quota-limiting individual clients once they're already allowed to call the API - not an auth mechanism.

> **Correction:** AWS's own usage-plans docs explicitly warn: **"Don't use API keys for authentication or authorization to control access to your APIs"** - use IAM, a Lambda authorizer, or a Cognito user pool instead. API keys only identify a client for usage tracking/throttling/quotas. Also treat "Cognito + OAuth 2.0 ensures GDPR compliance / handles data residency" skeptically if it appears in a scenario's explanation - authentication/authorization and **data residency** (where data/resources are physically stored and processed) are different concerns. Cognito/OAuth secure *access* to the API; data residency is controlled by **which AWS Region** the resources (API Gateway, databases, S3) are deployed in, plus encryption (KMS) and access controls (IAM/Lake Formation) - not by the authentication layer.

> **Exam tip:** "secure who can call the API" -> Cognito/IAM/Lambda/JWT authorizer. "Track/throttle/meter per-client usage" -> usage plans + API keys (a frequently-tested conflation - don't let "API keys" in an answer option imply security by itself). "Data must stay in a specific region" -> resource region selection, not an auth mechanism.

### Custom Domain Name (HTTPS)

- Integrates with **AWS Certificate Manager (ACM)** for the TLS certificate.
- **Certificate Region depends on the endpoint type:**
  - **Edge-Optimized endpoint** -> certificate **must be in `us-east-1`** (CloudFront's certificate requirement, since Edge-Optimized routes through CloudFront).
  - **Regional endpoint** -> certificate must be in the **same Region as the API Gateway** itself.
- Must set up a **CNAME** or **A-Alias record in Route 53** (or another DNS provider) pointing the custom domain at the API Gateway's domain name.

> **Exam tip:** this us-east-1-for-Edge-Optimized rule is the **exact same pattern** as CloudFront's own certificate requirement elsewhere in this vault - Edge-Optimized API Gateway endpoints are fundamentally CloudFront distributions under the hood, which is why they inherit CloudFront's us-east-1-only ACM constraint. Regional endpoints don't have this constraint because they aren't CloudFront-backed.

## Exam Tips / Gotchas

- API Gateway + Lambda is the **canonical serverless REST API pattern** - no servers anywhere in the chain.
- **Three integration types** (Lambda, HTTP, AWS Service) solve three different "what's behind the API" scenarios - don't default to assuming every integration is Lambda-backed.
- **Edge-Optimized is the default** endpoint type, optimized for geographically distributed clients via CloudFront - but the API Gateway resource itself is still single-Region regardless of endpoint type.
- **Private endpoints require an Interface VPC Endpoint + resource policy** - this is the same Interface-endpoint mechanism used elsewhere in this vault (Kinesis, SQS, SNS) for private AWS-service access.
- The **us-east-1 certificate rule for Edge-Optimized** is a specific, frequently tested detail - don't confuse it with Regional's same-Region requirement.

## Related

- [AWS Lambda](AWS-Lambda.md)
- [AWS SAM](AWS-SAM.md)
- [Amazon Kinesis Data Streams](../Amazon-Kinesis-Data-Streams/Amazon-Kinesis-Data-Streams.md)
- [Amazon Kinesis Data Firehose](../Amazon-Kinesis-Data-Firehose.md)
- [Amazon Redshift - Data Loading and Integration](../../Domain-2-Data-Store-Management/Amazon-Redshift/Amazon-Redshift-Data-Loading-and-Integration.md) - Redshift Data API
- [Amazon EKS](../Containers/Amazon-EKS.md) - same IAM trust-policy/permissions-policy pattern (IRSA)
- [AWS Step Functions](../AWS-Step-Functions.md)
- [Amazon SNS & SQS](../../Domain-3-Data-Operations-and-Support/Amazon-SNS-SQS.md)
- [Amazon CloudFront](../../Domain-4-Data-Security-and-Governance/Amazon-CloudFront.md)
- [Amazon VPC - Connectivity and Endpoints](../../Domain-4-Data-Security-and-Governance/Amazon-VPC-Networking/Amazon-VPC-Connectivity-and-Endpoints.md)
- [Amazon Route 53](../../Domain-4-Data-Security-and-Governance/Amazon-Route-53.md)
