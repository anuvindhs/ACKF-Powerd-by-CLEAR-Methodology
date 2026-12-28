# AWS Step Functions

`AWS Step Functions is a serverless workflow orchestration service that coordinates multiple AWS services into state machines. It runs defined workflows using states such as tasks, choices, parallels, waits, and error handlers. It typically sits between event sources and downstream services to manage complex, long-running, or multi-step business processes.`

## 🗂 Resource Category

Application Integration • Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Serverless workflows + visual state machines for coordinating steps = AWS Step Functions"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and secures the underlying Step Functions control plane, data plane, and infrastructure, including servers, networking, storage, and service runtimes. AWS manages the orchestration engine that runs state machines, handles state persistence, retries, and service integrations. AWS patches and maintains the managed service platform, including scaling, availability management, and internal security controls for the Step Functions service.

**Customer responsibilities:** The customer designs and defines state machines, including workflow logic, timeouts, retries, and error handling. The customer configures which AWS services are called, IAM roles and policies used by Step Functions to invoke other services, encryption settings, logging, and tracing options. The customer secures input and output data, monitors workflow executions, configures alarms, and maintains any Lambda functions, container tasks, or applications that workflows invoke.

**Patching responsibilities:** AWS patches the physical infrastructure, networking, and the managed Step Functions orchestration platform. There is no customer-accessible operating system or runtime layer to patch within Step Functions itself. The customer is responsible for patching any compute targets that workflows call, such as the guest operating system and runtimes on Amazon EC2, container images for Amazon ECS or Amazon EKS, and function code and dependencies for AWS Lambda. The customer also maintains and updates any libraries, business logic, and external systems integrated into the workflows.

## 🎯 Commonly Used With

- AWS Lambda
- Amazon ECS
- Amazon SNS
- Amazon SQS
- Amazon EventBridge

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    E["Event source (API, UI, schedule)"]
    EV["Amazon EventBridge (optional)"]
    SF["AWS Step Functions (state machine)"]
    L["AWS Lambda (business logic)"]
    SQS["Amazon SQS (buffer queue)"]
    SNS["Amazon SNS (notifications)"]
    ECS["Amazon ECS (batch or microservice task)"]
    DB["Amazon DynamoDB or other data store"]
    LOGS["Amazon CloudWatch Logs"]

    E --> EV
    EV --> SF
    E --> SF
    SF --> L
    SF --> SQS
    SF --> SNS
    SF --> ECS
    L --> DB
    ECS --> DB
    SF --> LOGS

    subgraph Orchestration
        SF
    end

    subgraph Compute
        L
        ECS
    end

    subgraph Integration
        SQS
        SNS
        DB
    end

    subgraph Observability
        LOGS
    end
```

## 💡 Top 5 Features

- Visual workflows defined as state machines using Amazon States Language, helping teams reason about and review complex business processes in diagrams instead of only code.
- Built-in service integrations that allow workflows to directly call many AWS services without needing custom glue code, reducing boilerplate Lambda functions.
- Native support for retries, error handling, and fallbacks at the state level so workflows can automatically handle transient failures based on defined policies.
- Support for both Standard and Express workflows so you can choose between long-running, durable executions and high-throughput, short-lived event processing.
- Step-by-step execution history, input/output passing, and integrated logging and tracing that improve observability and debugging for distributed applications.

## ✅ Top 5 Use Cases

- Coordinating long-running business processes such as order fulfillment where multiple services, approvals, and compensating actions are required over time.
- Orchestrating microservices where each service is implemented as Lambda functions or containers, while centralizing flow, branching, and error handling logic.
- Managing data processing pipelines that involve validation, enrichment, fan-out, parallel processing, and aggregation across several AWS services.
- Implementing event-driven workflows that respond to events from Amazon EventBridge or Amazon SQS and then call downstream services in a controlled sequence.
- Replacing custom orchestration code inside a monolith with an external workflow layer to improve visibility, resilience, and change control of business processes.

## 🏗 Architecture Placement

AWS Step Functions typically sits in the middle of an event-driven or service-oriented architecture as the orchestration layer that coordinates calls between services. It is regional and is usually triggered by events, API calls, or scheduled jobs, then invokes Lambda functions, containers, queues, or other AWS services. It passes inputs and outputs between steps, manages branching and retries, and records execution history while relying on other services for compute, storage, and networking. It often integrates with monitoring services so operations teams can observe workflow health and failures across system boundaries.

## 🌍 5 Real-World Examples

- A retail company uses AWS Step Functions to coordinate order validation, payment processing, inventory checks, shipping label creation, and customer notifications across several backend services.
- A healthcare analytics team uses AWS Step Functions to run a multi-stage data pipeline that de-identifies data, transforms it, and loads it into analytics stores with explicit audit trails.
- A financial services provider uses AWS Step Functions to orchestrate loan application workflows that branch based on risk checks, external credit service responses, and human review steps.
- A media platform uses AWS Step Functions to automate video processing, including metadata extraction, transcoding jobs, thumbnail generation, and publishing steps using serverless components.
- A logistics company uses AWS Step Functions to coordinate shipment tracking updates, exception handling, and alerting across microservices and external carrier APIs.

## 🎓 AWS Exam Clues

- Scenario describes coordinating multiple AWS services or microservices into a single business process with visual workflows and explicit steps, including branching and retries.
- Requirement mentions long-running or durable workflows and the need to track state transitions, inputs, and outputs over minutes, hours, or longer.
- Question highlights need for centralized error handling, retries, and compensating actions across several services instead of burying that logic inside each Lambda function.
- Workload is serverless or event-driven and must orchestrate Lambda, SQS, SNS, or container tasks without provisioning or managing workflow infrastructure.
- Design requirement calls for separating orchestration logic from service implementation code to improve observability, change control, and auditability of business processes.

## 📝 Quick Revision

> AWS Step Functions is a serverless workflow orchestrator that coordinates AWS services and custom code using visual state machines. Use it when you need durable, observable, and centrally managed workflows across multiple services or microservices. Consider the choice between Standard and Express workflows, and remember cost is driven by state transitions and execution volume or duration depending on the workflow type.

## 🏷 Keywords

`State machine` • `Amazon States Language` • `Standard workflow` • `Express workflow` • `Task state` • `Choice state` • `Parallel state` • `Wait state` • `Service integration` • `Error handling` • `Retry policy` • `Execution history`
