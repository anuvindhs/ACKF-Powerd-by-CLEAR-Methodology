# AWS Step Functions

`AWS Step Functions is a serverless workflow service that coordinates multiple AWS services into ordered steps. It uses state machines to define each step, branch, retry, and wait in a process. It normally sits between an application entry point and the services that perform the work.`

## 🗂 Resource Category

Application Integration

## 🧠 Exam Memory Hook

> **Think: workflow steps with retries and branching = AWS Step Functions**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and patches the underlying infrastructure and the Step Functions service platform that runs state machines, execution tracking, and orchestration APIs. AWS secures the managed service boundary, maintains the control plane, and handles service-side patching and availability of the orchestration platform. AWS does not manage the customer’s workflow logic, task code, data within the workflow, or the permissions the customer grants to other services.

**Customer responsibilities:** The customer designs the workflow, defines the state machine, configures IAM permissions, and controls which services or tasks the workflow can invoke. The customer secures the input and output data, monitors execution results, handles workflow retries or error paths as designed, and maintains the applications, functions, containers, or jobs that perform the actual work. The customer also patches any code or resources called by the workflow, such as Lambda functions, container images, or application dependencies.

**Patching responsibilities:** AWS patches the physical infrastructure and the managed Step Functions platform. There is no guest operating system or customer-managed runtime for Step Functions itself. The customer patches the code, libraries, dependencies, and any guest operating systems inside services invoked by the workflow, such as EC2-based workers or container hosts, when those are used.

## 🎯 Commonly Used With

- AWS Lambda
- Amazon EventBridge
- Amazon ECS
- Amazon DynamoDB
- Amazon SNS

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    A["Application"]
    S["AWS Step Functions"]
    L["AWS Lambda"]
    E["Amazon ECS"]
    D["Amazon DynamoDB"]
    A --> S
    S --> L
    S --> E
    S --> D
```

## 💡 Top 5 Features

- Visual state machine design lets you model workflow steps in a way that is easier to understand than code alone.
- Choice, Parallel, and Map states let a workflow branch, fan out, or iterate over items without building all orchestration logic yourself.
- Built-in retry and catch handling helps define what happens when a step fails or needs another attempt.
- Native service integrations let the workflow invoke supported AWS services directly without extra glue code.
- Execution history provides step-by-step visibility into what happened during a workflow run.

## ✅ Top 5 Use Cases

- Orchestrating a serverless order process that validates input, writes records, and sends notifications in sequence.
- Coordinating a multi-step data pipeline where one task prepares data, another transforms it, and a final task stores the result.
- Managing a business approval workflow that waits for a human response before continuing to the next step.
- Running a batch processing workflow that fans out work items, handles failures, and then aggregates results.
- Controlling a microservices process that needs branching logic, retries, and clear execution tracking across services.

## 🏗 Architecture Placement

AWS Step Functions sits in the middle of an application workflow as the orchestration layer. Client applications, API-driven back ends, or event sources start an execution, and Step Functions then invokes Lambda functions, ECS tasks, Batch jobs, or other supported services in the defined order. It does not store application data itself; it coordinates the steps that do the work.

## 🌍 5 Real-World Examples

- A retail checkout workflow can use Step Functions to reserve inventory, charge payment, and trigger confirmation messages in a controlled sequence.
- A healthcare intake process can route patient data through validation, document processing, and notification steps while keeping each stage visible.
- A financial operations team can coordinate review, approval, and settlement tasks across several services with built-in error handling.
- A media pipeline can use a workflow to prepare files, start processing jobs, and move to the next stage only when each task completes.
- A government service portal can orchestrate form validation, case creation, and downstream notifications without hard-coding the sequence into one application.

## 🎓 AWS Exam Clues

- The requirement mentions a workflow with multiple steps, branching, and retries rather than a single compute service.
- The question describes coordinating services or tasks, especially when each step may depend on the result of the previous one.
- The scenario needs visible execution status or step-by-step orchestration across AWS services.
- The workflow should continue after failures using defined retry or catch behavior instead of manual scripting alone.
- A direct comparison with Lambda often comes down to orchestration versus running one piece of code.

## 📝 Quick Revision

> AWS Step Functions is a managed workflow orchestration service for coordinating multiple AWS services and application tasks. Use it when you need branching, retries, waits, or visible execution history across steps. For the exam, focus on permissions and workflow design, and remember that charges are driven by workflow executions and state transitions, not by server management.

## 🏷 Keywords

`state machine` • `workflow orchestration` • `state transitions` • `Choice state` • `Parallel state` • `Map state` • `Retry` • `Catch` • `execution history` • `serverless workflow` • `task state` • `service integration`
