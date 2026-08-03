# AWS Step Functions

`AWS Step Functions is a serverless workflow orchestration service that lets you coordinate distributed components and microservices using state machines. It operates by executing state machine definitions (Amazon States Language) to sequence, retry, and route tasks across AWS services and custom code. It normally fits between event sources or APIs and the compute/data services those workflows coordinate in a regional AWS account.`

## 🗂 Resource Category

Application Integration • Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Stateful orchestration + service integrations + visual state machine = AWS Step Functions"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and maintains the underlying service platform, control plane, execution infrastructure, and managed runtimes for workflow execution; AWS secures and patches the underlying physical infrastructure, hosts, and managed runtime; AWS provides the service APIs, console, and managed integrations with supported AWS services.

**Customer responsibilities:** The customer designs and deploys state machine definitions, configures IAM permissions and resource policies, supplies any task code or container images, configures logging, monitoring and alarms, and implements application-level error handling and data validation.

**Patching responsibilities:** AWS patches the physical infrastructure, hypervisor where applicable, and the managed service runtime platform used to execute workflows; the customer patches any guest operating systems, runtimes, libraries, dependencies, and application code that they deploy to compute resources invoked by Step Functions (for example on Amazon EC2, container images, or Lambda function dependencies).

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    EV["Amazon EventBridge"]
    API["Amazon API Gateway"]
    SFN["AWS Step Functions"]
    LAM["AWS Lambda"]
    SQS["Amazon SQS"]
    DDB["Amazon DynamoDB"]
    API --> SFN
    EV --> SFN
    SFN --> LAM
    SFN --> SQS
    LAM --> DDB
```

## 💡 Top 5 Features

- Visual state machine orchestration defined using Amazon States Language.
- Native integrations to invoke many AWS services from states without custom polling glue code.
- Support for Standard workflows for long-running, auditable executions and Express workflows for high-throughput short-lived executions.
- Built-in state management including retries, catches, timeouts, and wait states configured per state.
- Execution history, logging, and metrics that can be emitted to Amazon CloudWatch and traced when configured.

## ✅ Top 5 Use Cases

- Orchestrating serverless microservices where multiple AWS services and Lambda functions must run in a defined sequence with retry and error handling.
- Implementing long-running business processes or approval workflows that require human wait states and auditability.
- Coordinating batch and data-processing pipelines where jobs are dispatched, monitored, retried, and results aggregated.
- Implementing saga or compensating transaction patterns across distributed services to maintain data consistency.
- High-throughput event-driven processing using Express Workflows when low-latency, large-volume ephemeral executions are needed.

## 🏗 Architecture Placement

AWS Step Functions sits as a workflow orchestration layer typically invoked by events, API requests, or scheduled triggers and it coordinates tasks across compute and data services. It normally receives requests from Amazon EventBridge, API Gateway, or SDK calls and invokes services such as AWS Lambda, Amazon SQS, and databases. The service is regional and operates at the account level to manage state machine executions. Depending on configuration, it connects to logging and monitoring services for observability.

## 🎯 Commonly Used With

```
- AWS Lambda
- Amazon EventBridge
- Amazon SQS
- Amazon DynamoDB
- Amazon CloudWatch
```

## 🌍 5 Real-World Examples

- In banking, coordinating multi-step payment processing and reconciliation where each step invokes a microservice and failures require compensating actions to maintain consistency.
- In healthcare, orchestrating an ingestion pipeline that validates incoming records, runs transformations, and stores validated data in a database with retries on transient errors.
- In retail, managing order fulfillment workflows that sequence inventory checks, payment processing, shipping requests, and notifications to downstream systems.
- In media, coordinating a transcoding pipeline where jobs are queued, workers process segments, and results are aggregated and persisted for publishing.
- In telecommunications, automating provisioning workflows that call multiple APIs, wait for human approval at a step, and record execution history for auditing.

## 🎓 AWS Exam Clues

- Choose when you need stateful, auditable orchestration across multiple services with built-in retry and wait semantics.
- Consider Step Functions for workflows requiring long-running executions or human approval points where execution history is needed.
- Use Express Workflows when the requirement is high-throughput, short-lived event processing; use Standard Workflows for durable, long-running processes.
- Prefer Step Functions over ad-hoc orchestration code when you want declarative state machines and managed execution semantics.
- Evaluate IAM and resource policies carefully because Step Functions needs permissions to call integrated AWS services and to pass roles to tasks.

## 📝 Quick Revision

> AWS Step Functions provides serverless state machine orchestration for coordinating distributed tasks and AWS services. Use it when workflows require state, retries, timeouts, or human waits; pick Standard vs Express based on execution duration and throughput needs. Ensure correct IAM permissions, logging, and error/compensation handling are configured for production.

## 🏷 Keywords

`state machine` • `Amazon States Language` • `Standard Workflow` • `Express Workflow` • `task state` • `wait state` • `choice state` • `parallel state` • `execution history` • `service integration` • `visual workflow` • `error handling`
