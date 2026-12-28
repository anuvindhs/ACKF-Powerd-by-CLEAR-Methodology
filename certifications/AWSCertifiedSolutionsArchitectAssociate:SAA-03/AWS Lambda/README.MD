# AWS Lambda

`AWS Lambda is a serverless compute service that runs your code in response to events without you managing servers. You upload functions, define triggers, and Lambda executes them with managed scaling and high-availability across multiple Availability Zones in a Region. It is typically used as glue logic, backend processing, and event handlers in modern AWS architectures.`

## 🗂 Resource Category

Compute

## 🧠 Exam Memory Hook

> **Think: "Event-driven code + no servers to manage = AWS Lambda"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and secures the underlying physical infrastructure, networking, and the Lambda service control plane. AWS manages the execution environment for supported runtimes, including provisioning, lifecycle management, and platform-level security patches. AWS maintains and patches the underlying operating systems, container platform, and managed language runtimes according to the Lambda service model.

**Customer responsibilities:** The customer designs the Lambda functions, writes and uploads code, and packages any required libraries and dependencies. The customer configures triggers, concurrency limits, environment variables, networking settings, IAM roles and permissions, logging, and error handling behavior. The customer is responsible for securing data processed by the function, managing secrets and configuration, monitoring metrics and logs, and handling application-level retries and business logic failures.

**Patching responsibilities:** AWS patches the underlying physical hosts, hypervisors or container hosts, and the managed Lambda runtime environment for supported languages. The customer remains responsible for patching any application-layer dependencies bundled with the function, such as libraries or frameworks, and for updating function code to use newer runtime versions when needed. There is no customer-managed guest operating system for standard Lambda runtimes, but customers using custom runtimes or container images must maintain and patch those runtimes and images at the application layer.

## 🎯 Commonly Used With

- Amazon API Gateway
- Amazon EventBridge
- Amazon S3
- Amazon DynamoDB
- Amazon CloudWatch

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Client app (web/mobile)"]
    APIGW["Amazon API Gateway"]
    LAMBDA["AWS Lambda (backend functions)"]
    DB["Amazon DynamoDB (data store)"]
    S3["Amazon S3 (assets/logs)"]
    EB["Amazon EventBridge (events)"]
    CW["Amazon CloudWatch (logs/metrics)"]

    U --> APIGW
    APIGW --> LAMBDA
    LAMBDA --> DB
    LAMBDA --> S3
    EB --> LAMBDA
    LAMBDA --> CW
```

## 💡 Top 5 Features

- Runs code in response to events from many AWS services and custom applications, enabling event-driven architectures without managing servers.
- Automatically scales the number of function instances based on incoming requests, which can handle bursty or unpredictable workloads without manual capacity planning.
- Supports multiple language runtimes and custom runtimes, so teams can choose familiar programming languages to implement application logic.
- Integrates with AWS IAM for fine-grained execution roles, helping enforce least-privilege access to other AWS resources from functions.
- Provides built-in logging and metrics integration with Amazon CloudWatch, enabling visibility into function execution, performance, and errors.

## ✅ Top 5 Use Cases

- Implementing RESTful or WebSocket APIs using Amazon API Gateway with Lambda for the compute layer when traffic is spiky or unpredictable.
- Processing object uploads to Amazon S3, such as generating thumbnails or transforming data, when workloads are event-driven and do not require long-running servers.
- Building serverless data processing pipelines that respond to events from Amazon EventBridge or Amazon Kinesis, where elasticity and reduced operations overhead are priorities.
- Running lightweight backend tasks for mobile or web applications, such as authentication flows or business rules, without maintaining application servers.
- Automating operational tasks such as scheduled cleanups, resource checks, or notifications by triggering Lambda from Amazon EventBridge scheduled rules or other AWS events.

## 🏗 Architecture Placement

AWS Lambda is a regional serverless compute service that typically sits in the application or integration layer, executing code in response to events or requests. It is commonly invoked by API Gateway, EventBridge, S3, DynamoDB, or other AWS services and can call downstream services such as databases, queues, and storage. Lambda functions can run with VPC configuration to access private resources or run without VPC attachment when accessing public AWS endpoints. It is often used at failure boundaries where retries, idempotency, and dead-letter queues help isolate and handle downstream failures.

## 🌍 5 Real-World Examples

- A retail application uses Lambda behind Amazon API Gateway to power its product catalog APIs, reducing the need to run idle web servers during off-peak hours.
- A media company triggers Lambda from S3 object creation events to transcode uploaded video files and store the outputs in separate S3 buckets for streaming.
- A financial services organization uses Lambda to validate and enrich transaction events from a streaming service before writing them into Amazon DynamoDB.
- A healthcare provider uses Lambda with EventBridge to orchestrate workflow steps when patient records change, helping integrate multiple backend systems without dedicated middleware servers.
- A logistics platform uses Lambda to process IoT device events and update shipment status in near real time while scaling automatically during peak shipping periods.

## 🎓 AWS Exam Clues

- Scenario mentions event-driven compute that should scale automatically without managing servers or operating systems, pointing to AWS Lambda over Amazon EC2.
- Requirement to run short-lived backend logic behind an HTTPS API with fine-grained per-request scaling often indicates API Gateway plus Lambda.
- If the design calls for reacting to S3 object events, DynamoDB stream changes, or EventBridge rules with custom code, Lambda is a primary candidate.
- When the question emphasizes reduced operational overhead, no server patching, and pay-per-invocation pricing for intermittent workloads, Lambda is favored over always-on instances.
- A need to run code in a VPC for accessing private databases while still benefiting from serverless scaling suggests configuring Lambda with VPC access and appropriate IAM roles.

## 📝 Quick Revision

> AWS Lambda is a regional serverless compute service that runs your code in response to events without you managing servers or operating systems. Use it for event-driven, spiky, or intermittent workloads where automatic scaling and reduced operational overhead are important. Consider invocation model, timeout limits, VPC networking configuration, cold-start latency, and downstream service reliability when designing Lambda-based architectures.

## 🏷 Keywords

`serverless compute` • `event-driven` • `function invocation` • `concurrency` • `cold start` • `Lambda runtime` • `execution role` • `environment variables` • `provisioned concurrency` • `Lambda@Edge` • `VPC-enabled Lambda` • `pay-per-invocation`
