# Amazon API Gateway

`Amazon API Gateway is a fully managed service for creating, publishing, securing, and monitoring APIs at scale. It sits between API clients and backend services such as AWS Lambda, HTTP endpoints, or VPC workloads. It handles request routing, protocol translation, throttling, authentication integration, and basic transformations so backends can focus on business logic.`

## 🗂 Resource Category

Application Integration • Networking and Content Delivery

## 🧠 Exam Memory Hook

> **Think: "Managed front door for REST and WebSocket APIs with auth, throttling, and routing = Amazon API Gateway"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS manages the API Gateway control plane, regional and edge API endpoints, request routing engine, scaling of the API Gateway fleet, and the underlying compute, networking, and storage infrastructure that processes API calls. AWS secures and patches the physical hardware, data centers, and the service platform software that runs API Gateway. AWS operates the multi-tenant API Gateway runtime, including service updates, availability-focused architecture, and integrations with AWS-native logging and metrics surfaces.

**Customer responsibilities:** The customer designs the API, defines resources and methods, configures integrations to backends (such as AWS Lambda, HTTP, or VPC links), and manages request/response models and transformations. The customer configures authentication and authorization by integrating with services such as Amazon Cognito or AWS IAM, defines throttling, usage plans, API keys, and custom domain names, and manages encryption in transit configuration options. The customer is responsible for securing backends, protecting sensitive data, monitoring logs and metrics, setting alarms, managing deployment stages, and versioning or deprecating APIs as needed for the workload lifecycle.

**Patching responsibilities:** AWS patches and maintains the underlying physical infrastructure, operating systems, and API Gateway service runtime that process and route API requests. There is no customer-accessible guest operating system within API Gateway, so customers do not patch OS-level components of the service, but they remain responsible for patching any backend compute (such as Amazon EC2, containers, or Lambda dependencies) that API Gateway invokes. Customers also maintain and patch their own application code, libraries, request/response mapping templates, client SDKs, and security configurations that interact with or are exposed through their APIs.

## 🎯 Commonly Used With

- AWS Lambda
- Amazon CloudWatch
- AWS Identity and Access Management
- Amazon Cognito
- AWS WAF

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    C["API client (web/mobile)"]
    DNS["Amazon Route 53 (API DNS)"]
    APIGW["Amazon API Gateway"]
    WAF["AWS WAF (optional)"]
    LAMBDA["AWS Lambda (backend logic)"]
    VPCLink["API Gateway VPC Link"]
    ALB["Application Load Balancer in VPC"]
    DB["Amazon RDS (application database)"]
    LOGS["Amazon CloudWatch Logs"]
    METRICS["Amazon CloudWatch Metrics"]

    C --> DNS
    DNS --> APIGW
    C --> APIGW
    APIGW --> WAF
    WAF --> APIGW
    APIGW --> LAMBDA
    APIGW --> VPCLink
    VPCLink --> ALB
    ALB --> DB
    APIGW --> LOGS
    APIGW --> METRICS

    %% Explanation: Clients resolve the API DNS name, send HTTPS requests to API Gateway, which applies auth/throttling and then invokes Lambda or private VPC backends via VPC Link.
```

## 💡 Top 5 Features

- Managed REST, HTTP, and WebSocket API front door that routes client requests to AWS Lambda, HTTP endpoints, or VPC resources without managing API servers.
- Built-in integrations with AWS Identity and Access Management and Amazon Cognito to control who can call APIs and to validate user tokens for secure access.
- Configurable throttling, quotas, and usage plans to protect backends from overload and to segment consumers by rate limits or plans.
- Request and response transformation using mapping templates and models to adapt client payloads to backend contracts and to simplify client integration.
- Native logging and metrics publishing to Amazon CloudWatch to monitor latency, error rates, and call volume and support operational visibility.

## ✅ Top 5 Use Cases

- Exposing serverless microservices by fronting multiple AWS Lambda functions with a single, well-defined REST API that handles authentication and throttling.
- Publishing a mobile backend API where clients require consistent endpoints while backends may evolve from Lambda to containers or EC2 without client changes.
- Providing a secure HTTPS entry point for private services in a VPC via API Gateway VPC Links and an internal load balancer when direct internet access is not desired.
- Implementing bidirectional, low-overhead WebSocket communication for chat, notifications, or device control without managing persistent WebSocket servers.
- Shielding legacy on-premises or partner HTTP services behind a consistent API interface, while controlling access and request rates from internet clients.

## 🏗 Architecture Placement

Amazon API Gateway typically sits at the application edge as the public or private API entry point that clients call over HTTPS or WebSocket. It receives requests from browsers, mobile apps, server-side applications, or other services and then forwards them to backends such as AWS Lambda, HTTP services, or VPC workloads. It can be placed in front of load balancers, private services via VPC links, or serverless functions and usually integrates with identity services and logging for security and observability. Its failure boundaries include the regional API endpoint and any downstream dependencies like Lambda, load balancers, or databases that it invokes.

## 🌍 5 Real-World Examples

- A retail company exposes its product catalog and checkout operations via Amazon API Gateway and AWS Lambda, simplifying API versioning while handling variable shopping traffic.
- A healthcare provider builds a patient portal API using Amazon API Gateway with Amazon Cognito for user authentication and Lambda for business logic to reduce backend exposure.
- A financial services platform publishes public market data APIs through Amazon API Gateway in front of containerized services in a VPC so it can throttle external clients.
- A media streaming service uses Amazon API Gateway WebSocket APIs to deliver real-time playback events between clients and coordination services without managing WebSocket servers.
- A logistics provider fronts its legacy on-premises shipment tracking service with Amazon API Gateway to standardize the external API while controlling access keys and request rates.

## 🎓 AWS Exam Clues

- Requirement for a fully managed HTTPS or WebSocket API front end that integrates with AWS Lambda or HTTP backends suggests Amazon API Gateway over running custom API servers.
- Scenarios mentioning API keys, usage plans, and per-consumer throttling commonly indicate Amazon API Gateway as the managed API management layer.
- If an exam question highlights validating JWT tokens from Amazon Cognito or IAM authorization for API methods, Amazon API Gateway is often the relevant API entry service.
- When bidirectional client communication using WebSockets is required without managing server infrastructure, Amazon API Gateway WebSocket APIs are a strong fit.
- If the design constraint is protecting private VPC services while still offering a controlled API endpoint to external clients, Amazon API Gateway with VPC Link is a key option.

## 📝 Quick Revision

> Amazon API Gateway is a managed API front door that routes, secures, and monitors REST, HTTP, and WebSocket calls to various AWS and HTTP backends. Use it when you need consistent API endpoints, auth integration, throttling, and transformations without operating API servers. For production, pay attention to regional placement, downstream dependency resilience, logging and throttling configuration, and cost driven by API call volume and feature usage.

## 🏷 Keywords

`REST API` • `HTTP API` • `WebSocket API` • `Integration with AWS Lambda` • `Usage plans and API keys` • `Throttling and quotas` • `Mapping templates` • `Custom domain names` • `Edge-optimized and regional endpoints` • `Private integration and VPC Link` • `CloudWatch logging and metrics` • `IAM and Cognito authorizers`
