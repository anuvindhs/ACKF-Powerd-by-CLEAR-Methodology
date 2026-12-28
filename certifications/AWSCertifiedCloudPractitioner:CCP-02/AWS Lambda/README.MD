# AWS Lambda

`AWS Lambda is a serverless compute service where you run code without managing servers or operating systems. You upload functions and configure when they should run, and Lambda automatically provisions and scales the compute capacity. It commonly sits behind API endpoints, event sources, and data streams to perform application logic or automation tasks on demand.`

## 🗂 Resource Category

Compute

## 🧠 Exam Memory Hook

> **Think: "Run code on events without servers = AWS Lambda"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and secures the underlying physical infrastructure, networking, and storage that support AWS Lambda. AWS manages and patches the Lambda service platform, including the managed runtimes it provides (such as specific versions of Python, Node.js, or Java) and the service control plane. AWS also manages the scaling, high availability design of the Lambda platform, and the isolation between customer functions.

**Customer responsibilities:** The customer is responsible for writing, testing, packaging, and updating the Lambda function code and its dependencies. The customer configures triggers, event sources, environment variables, timeouts, memory and runtime settings, networking configuration (such as VPC access), and IAM permissions and roles for each function. The customer must secure their data, implement appropriate logging and monitoring, handle errors and retries in their logic where needed, and manage how Lambda integrates with other AWS services or external systems.

**Patching responsibilities:** AWS patches and maintains the physical servers, networking, storage, hypervisor layers, and the managed Lambda service platform including the managed runtimes it offers. The customer does not manage a guest operating system for standard Lambda functions, but is responsible for updating their application code, third-party libraries, and any custom runtime logic they package. When container images are used for Lambda, the customer must maintain and patch the contents of those images (such as language runtimes and libraries) while AWS still manages the underlying Lambda infrastructure and execution environment.

## 🎯 Commonly Used With

- Amazon API Gateway
- Amazon S3
- Amazon EventBridge
- Amazon DynamoDB
- Amazon CloudWatch

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    C["Client application"]
    APIGW["Amazon API Gateway"]
    EVB["Amazon EventBridge (events)"]
    S3["Amazon S3 (object storage)"]
    LAMBDA["AWS Lambda (functions)"]
    DDB["Amazon DynamoDB (NoSQL data)"]
    CW["Amazon CloudWatch (logs/metrics)"]

    C --> APIGW
    APIGW --> LAMBDA
    S3 --> LAMBDA
    EVB --> LAMBDA
    LAMBDA --> DDB
    LAMBDA --> S3
    LAMBDA --> CW
```

## 💡 Top 5 Features

- Runs code in response to events from many AWS services, such as API calls, file uploads, or messages, without provisioning servers.
- Automatically scales the number of function invocations based on incoming requests or events, reducing the need for capacity planning.
- Supports multiple programming language runtimes and allows packaging of dependencies with the function or in container images.
- Provides fine-grained configuration such as memory size, timeout, environment variables, and VPC access per function.
- Integrates with AWS CloudWatch for logging and metrics so you can monitor execution behavior and troubleshoot issues.

## ✅ Top 5 Use Cases

- Building serverless APIs where API Gateway receives HTTP requests and AWS Lambda processes business logic without dedicated servers.
- Processing files uploaded to Amazon S3, such as resizing images or validating data, immediately when new objects are created.
- Reacting to data changes in services like Amazon DynamoDB streams to perform downstream updates or notifications.
- Running scheduled background jobs, such as periodic clean-up tasks or report generation, triggered by Amazon EventBridge rules.
- Implementing lightweight integration or orchestration logic between different AWS services without maintaining long-running servers.

## 🏗 Architecture Placement

AWS Lambda typically sits in the application logic layer, being invoked by event sources such as API Gateway, S3, EventBridge, or data streams. It usually runs inside a specific AWS Region close to the services and data it interacts with. Lambda functions often read from or write to databases, storage services, and messaging services, and they send logs and metrics to monitoring tools. In many architectures, Lambda replaces traditional application servers for short-lived, event-driven workloads.

## 🌍 5 Real-World Examples

- A retail company uses AWS Lambda behind an API Gateway endpoint to handle shopping cart operations without managing web servers, improving agility for feature changes.
- A media organization triggers AWS Lambda whenever a video file lands in Amazon S3 to create different resolutions and store the results for streaming.
- A bank uses AWS Lambda to process DynamoDB stream events when transactions are written, adding additional validation and posting notifications to downstream systems.
- A healthcare provider uses scheduled AWS Lambda functions to generate daily summary reports from stored data and place them in secure storage for analysts.
- A logistics company uses AWS Lambda functions invoked by EventBridge to react to shipment status events and update external tracking systems in near real time.

## 🎓 AWS Exam Clues

- Requirement to run code without provisioning or managing servers or operating systems points strongly to AWS Lambda.
- Scenario mentions event-driven execution triggered by S3 uploads, DynamoDB streams, or EventBridge rules, rather than always-on servers.
- Need for automatic scaling of individual functions based on request volume, with short-lived stateless executions, aligns with Lambda.
- Requirement for a pay-per-use compute model based mainly on number of requests and execution duration can indicate AWS Lambda over traditional instances.
- Comparison where the alternative is managing EC2 instances or container hosts for small, bursty tasks often favors AWS Lambda to reduce operational overhead.

## 📝 Quick Revision

> AWS Lambda is a serverless compute service for running code in response to events without managing servers or operating systems. Use it for short-lived, event-driven workloads like APIs, file processing, or automation where automatic scaling and minimal infrastructure management are desired. Access is controlled with IAM roles and policies, and charges are driven mainly by number of requests and function execution duration plus configured resources.

## 🏷 Keywords

`serverless compute` • `functions` • `event-driven` • `invocation` • `runtime` • `provisioned concurrency` • `IAM execution role` • `environment variables` • `triggers` • `cold start` • `Lambda Layers` • `container image support`
