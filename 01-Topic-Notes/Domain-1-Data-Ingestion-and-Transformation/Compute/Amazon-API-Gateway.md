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
- [AWS Step Functions](../AWS-Step-Functions.md)
- [Amazon SNS & SQS](../../Domain-3-Data-Operations-and-Support/Amazon-SNS-SQS.md)
- [Amazon CloudFront](../../Domain-4-Data-Security-and-Governance/Amazon-CloudFront.md)
- [Amazon VPC - Connectivity and Endpoints](../../Domain-4-Data-Security-and-Governance/Amazon-VPC-Networking/Amazon-VPC-Connectivity-and-Endpoints.md)
- [Amazon Route 53](../../Domain-4-Data-Security-and-Governance/Amazon-Route-53.md)
