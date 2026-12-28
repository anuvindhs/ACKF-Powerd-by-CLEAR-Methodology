# Amazon SQS

`A fully managed message queuing service that decouples and buffers messages between distributed application components. Producers send messages to queues and consumers poll or receive messages to perform work, using API operations or integrations. It typically fits between producers and downstream processors to enable asynchronous, resilient processing in AWS architectures.`

## 🗂 Resource Category

Application Integration

## 🧠 Exam Memory Hook

> **Think: "Decouple producers and consumers + reliable polling = Amazon SQS"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and maintains the underlying service control plane, servers, networking, storage, and managed runtime that run Amazon SQS; AWS secures and patches the physical infrastructure and the managed service platform; AWS provides the API endpoints, scaling of the SQS service, and built-in integrations such as metrics published to Amazon CloudWatch.

**Customer responsibilities:** The customer configures queue types and settings (standard or FIFO), access control (IAM policies), encryption settings and KMS keys, visibility timeout and retry/DLQ policies, client-side code that sends and receives messages, and monitors metrics and logs for operational health and message processing behaviour; the customer is responsible for data content, retention choices, and any compliance controls applied to message payloads.

**Patching responsibilities:** AWS patches the physical infrastructure, hypervisor (where applicable), and the managed SQS service platform and runtimes; guest operating system and application patching are not applicable to SQS itself because it is a managed service; the customer patches and maintains their own client applications, libraries, runtimes, and dependencies that send to or receive from queues.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    PROD["Producer"]
    SQS["Amazon SQS"]
    DLQ["Dead Letter Queue"]
    CON["Consumer"]
    CW["Amazon CloudWatch"]
    PROD --> SQS
    SQS --> CON
    SQS --> DLQ
    SQS --> CW
```

## 💡 Top 5 Features

- Standard queues for high-throughput, at-least-once delivery semantics.
- FIFO queues that provide message ordering and deduplication to help achieve exactly-once processing when configured.
- Visibility timeout to give consumers time to process messages before they become available again.
- Dead-letter queues to isolate and retain messages that cannot be processed successfully.
- Server-side encryption support integrated with AWS KMS for encrypting message bodies at rest.

## ✅ Top 5 Use Cases

- Decoupling microservices so producers and consumers can scale and evolve independently without synchronous dependencies.
- Buffering bursts of traffic to absorb variable incoming request rates and smooth downstream processing.
- Asynchronous task queues for background job processing using worker fleets on EC2 or container services.
- Integrating with AWS Lambda using event source mapping to process messages without managing polling logic.
- Reliable delivery of workflow events where failed processing is captured to a dead-letter queue for investigation.

## 🏗 Architecture Placement

Amazon SQS typically sits between producers (API layers, ingestion services, or other AWS services) and consumers (workers, Lambda functions, or backend processors), accepting messages via API calls and delivering them to consumers that poll or are integrated via an event source mapping. Queues are regional and exist within an AWS account; messages are pulled by consumers or delivered through supported integrations, and monitoring is commonly done via Amazon CloudWatch. Placement and integration behaviour depend on queue type (standard vs FIFO) and configured consumers.

## 🎯 Commonly Used With

```
- AWS Lambda
- Amazon EC2
- Amazon SNS
- Amazon CloudWatch
- AWS Identity and Access Management
```

## 🌍 5 Real-World Examples

- Retail order intake places order messages on an SQS queue to decouple the storefront from downstream fulfillment services, reducing coupling and smoothing load on fulfillment systems.
- Media processing pipeline uses SQS to queue uploaded files for asynchronous transcoding workers, enabling resilient retries and predictable worker scaling.
- Financial services trade enrichment publishes trade events to SQS for downstream validation and enrichment services to process asynchronously, isolating upstream latency from downstream processing.
- Logistics tracking systems buffer device telemetry into SQS to absorb intermittent spikes and allow fleet processors to consume and reconcile updates reliably.
- Healthcare appointment systems enqueue notification tasks so worker processes can send messages or perform integrations without blocking the user-facing application, while preserving retry and DLQ handling for failures.

## 🎓 AWS Exam Clues

- Choose SQS when you need to decouple components and tolerate asynchronous processing with polling-based consumers.
- Select FIFO queues when message ordering and deduplication are required; use standard queues when throughput and at-least-once delivery are priorities.
- Use a dead-letter queue to capture messages that repeatedly fail processing for later analysis or replay.
- Consider visibility timeout, message retention, and consumer delete behavior when planning for long-running message processing.
- Secure access with IAM policies and use KMS for server-side encryption when message confidentiality and access control are required.

## 📝 Quick Revision

> Amazon SQS is a managed message queue for decoupling producers and consumers using standard or FIFO queues; producers send messages and consumers poll or use integrations to process them. Key production considerations include delivery semantics (at-least-once vs ordered/deduplicated), visibility timeout and retry behavior, DLQs for failed messages, and monitoring via CloudWatch.

## 🏷 Keywords

`Standard queue` • `FIFO queue` • `Visibility timeout` • `Dead-letter queue` • `Long polling` • `Message batching` • `Message attributes` • `Delay queue` • `Message deduplication` • `At-least-once delivery` • `Server-side encryption KMS` • `Event source mapping`
