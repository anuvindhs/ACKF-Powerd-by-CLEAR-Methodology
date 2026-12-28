# AWS AppSync

`A managed GraphQL service that provides a single, client-facing GraphQL endpoint for queries, mutations, and subscriptions. It operates by executing resolvers that map GraphQL fields to configured data sources such as AWS Lambda, Amazon DynamoDB, Amazon S3, or HTTP endpoints. AppSync typically sits at the API layer to aggregate and orchestrate data from multiple back-end systems for web and mobile clients.`

## 🗂 Resource Category

Application Integration

## 🧠 Exam Memory Hook

> **Think: "Client-driven API + schema federation + real-time subscriptions = AWS AppSync"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and manages the AppSync control plane and service platform, the underlying physical infrastructure, compute, networking, and the managed runtime that executes GraphQL request handling, resolver execution platform, connection management for subscriptions, and the service control plane. AWS secures and patches the underlying infrastructure and managed service platform, and provides monitoring metrics that integrate with Amazon CloudWatch. AWS maintains the availability and operational health of the AppSync service itself according to the service's operational model.

**Customer responsibilities:** The customer configures GraphQL schemas, resolvers, pipeline logic, data source connections, authentication and authorization settings, IAM roles and policies, VPC configuration for private data sources, request mapping templates or Lambda resolver code, and caching policies. The customer secures data access through appropriate authentication (for example Amazon Cognito, IAM, or OIDC), authorisation logic, and network controls, and monitors application-level metrics, logs, resolver performance, and end-to-end traces. The customer is responsible for the code, dependencies, and runtimes of any data sources they operate (for example AWS Lambda functions, EC2 instances, or self-managed databases).

**Patching responsibilities:** AWS patches the physical infrastructure and the managed AppSync service platform, including the runtime components that AppSync uses to host resolvers and manage WebSocket connections for subscriptions. For serverless usage, there is no guest operating system or hypervisor patching required by the customer for AppSync itself. The customer patches and maintains operating systems, runtimes, libraries, dependencies, and applications for any customer-managed data sources (for example EC2, self-hosted databases, or container hosts), and patches code and packaged dependencies for customer-provided Lambda functions or other compute resources invoked by AppSync.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    C["Client (web or mobile)"]
    APPSYNC["AWS AppSync"]
    AUTH["Amazon Cognito"]
    LAMBDA["AWS Lambda"]
    DDB["Amazon DynamoDB"]
    S3["Amazon S3"]
    C --> APPSYNC
    C --> AUTH
    APPSYNC --> AUTH
    APPSYNC --> LAMBDA
    APPSYNC --> DDB
    APPSYNC --> S3
```

## 💡 Top 5 Features

- Managed GraphQL endpoint supporting queries, mutations, and real-time subscriptions.
- Resolver model supporting direct resolvers and pipeline resolvers, including Velocity Template Language and Lambda resolvers.
- Built-in support for real-time subscriptions and WebSocket connection management for push updates to clients.
- Fine-grained authorization integration with AWS IAM, Amazon Cognito, and OIDC/JWT providers.
- Optional server-side response caching to reduce backend load for frequently requested queries.

## ✅ Top 5 Use Cases

- Provide a single GraphQL API that aggregates multiple back-end services to simplify client-side data fetching for web and mobile applications.
- Enable real-time features such as live feeds or collaboration by using GraphQL subscriptions to push updates to connected clients.
- Implement a backend-for-frontend pattern where AppSync composes data from Lambda, databases, and HTTP microservices behind a tailored schema.
- Support offline-first mobile applications and sync workflows when used with client libraries (for example AWS Amplify) to reconcile local and remote data.
- Cache frequently executed queries at the API layer to reduce direct load on databases and microservices.

## 🏗 Architecture Placement

AppSync sits at the API layer as a managed GraphQL endpoint receiving requests from web and mobile clients, and optionally from server-side applications. It normally authenticates requests using IAM, Amazon Cognito, or OIDC and invokes configured data sources such as AWS Lambda, Amazon DynamoDB, Amazon S3, or HTTP endpoints; it can access private resources by using VPC-enabled data sources. AppSync is a regional, managed service that handles connection management for subscriptions and integrates with Amazon CloudWatch for metrics and logging.

## 🎯 Commonly Used With

```
- Amazon DynamoDB
- AWS Lambda
- Amazon Cognito
- Amazon CloudWatch
- Amazon S3
```

## 🌍 5 Real-World Examples

- A retail mobile app uses AppSync to combine product metadata from DynamoDB and pricing from Lambda-backed microservices, reducing client-side request complexity.
- A healthcare patient portal aggregates records from multiple services through AppSync, providing a single query surface while enforcing fine-grained access controls via Cognito.
- A media application uses AppSync subscriptions to stream live comments and interactions to viewers during broadcasts with minimal custom connection management.
- A logistics tracking dashboard receives near-real-time location updates via AppSync subscriptions and composes route and shipment data from DynamoDB and backend services.
- An education app implements offline-capable student work submission using AppSync with client-side sync so learners can work offline and reconcile changes when reconnected.

## 🎓 AWS Exam Clues

- Choose AppSync for client-driven APIs when clients need flexible queries that reduce over-fetching and under-fetching of data.
- Use AppSync when real-time updates (GraphQL subscriptions) are required and you want the service to manage connections and push events.
- Consider resolver complexity and whether to use VTL mapping templates or Lambda resolvers for complex business logic or data transformations.
- Select AppSync when you need integrated authentication with Amazon Cognito, IAM, or OIDC/JWT and field-level authorization capabilities.
- Remember operational considerations like response caching, monitoring with CloudWatch, and tracing resolver performance for production workloads.

## 📝 Quick Revision

> AWS AppSync is a managed GraphQL service that provides queries, mutations, and subscriptions and maps schema fields to configured data sources. Use it for client-driven APIs that aggregate multiple backends and require real-time updates; plan for resolver design, authorization strategy, and monitoring/tracing in production.

## 🏷 Keywords

`GraphQL` • `subscriptions` • `resolvers` • `Velocity Template Language` • `pipeline resolvers` • `data sources` • `Amazon DynamoDB` • `AWS Lambda` • `Amazon Cognito` • `response caching` • `real-time updates` • `offline sync`
