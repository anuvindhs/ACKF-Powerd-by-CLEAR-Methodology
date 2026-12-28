# Amazon SNS

`Amazon SNS is a fully managed publish/subscribe messaging service for decoupling event publishers from subscribers. It delivers messages to multiple endpoints such as SQS queues, HTTP/S endpoints, email, SMS, and Lambda. It typically sits in the middle of event-driven architectures to fan out notifications to many downstream systems at once.`

## 🗂 Resource Category

Application Integration

## 🧠 Exam Memory Hook

> **Think: "Fan-out notifications to many subscribers in real time = Amazon SNS"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and patches the physical infrastructure, networking, and managed messaging platform that runs Amazon SNS. AWS manages the control plane APIs, message storage layer used during delivery, regional service availability, and integrations with other AWS services. AWS secures the underlying service platform and implements IAM enforcement, server-side encryption mechanisms, and TLS termination for SNS endpoints.

**Customer responsibilities:** The customer designs topics and subscriptions, defines message formats, and configures which endpoints (Lambda, SQS, HTTP/S, email, SMS) receive messages. The customer manages IAM policies, topic policies, access control, encryption settings, logging, and monitoring for their SNS usage. The customer is responsible for securing and operating subscriber applications or endpoints that consume SNS messages and for handling failures, retries, and idempotency in their own code or systems.

**Patching responsibilities:** AWS patches the physical servers, networking equipment, operating systems, and the SNS service software that implement publish/subscribe messaging. There is no customer-managed guest operating system inside SNS itself. The customer patches any EC2 instances, container images, Lambda code, on-premises systems, mobile apps, or web services that act as SNS publishers or subscribers, including their runtimes, libraries, and business logic.

## 🎯 Commonly Used With

- Amazon SQS
- AWS Lambda
- Amazon EventBridge
- Amazon CloudWatch
- AWS Identity and Access Management

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    APP["Producer application"]
    SNS["Amazon SNS topic"]
    SQS1["Amazon SQS queue (orders)"]
    SQS2["Amazon SQS queue (analytics)"]
    LAMBDA["AWS Lambda (notification handler)"]
    HTTP["HTTP/S endpoint (external system)"]
    CW["Amazon CloudWatch (metrics & alarms)"]

    APP -->|Publish message| SNS
    SNS -->|Fan-out| SQS1
    SNS -->|Fan-out| SQS2
    SNS -->|Invoke| LAMBDA
    SNS -->|POST| HTTP

    SQS1 -->|Worker pulls messages| PROC1["Order processor"]
    SQS2 -->|Worker pulls messages| PROC2["Analytics processor"]
    LAMBDA --> DOWNSTREAM["Downstream AWS services"]

    SNS --> CW
```

## 💡 Top 5 Features

- Managed publish/subscribe topics that allow one publisher message to be delivered to many independent subscribers, solving the need for scalable fan-out notifications.
- Support for multiple subscriber protocols such as Amazon SQS, AWS Lambda, HTTP/S, email, and SMS, enabling integration with diverse systems without custom brokers.
- Message filtering on subscriptions so that subscribers receive only messages matching specific attributes, reducing downstream processing load and network traffic.
- Server-side encryption with AWS Key Management Service (AWS KMS) for topics to protect messages at rest when regulatory or security requirements mandate encryption.
- Durable, regionally scoped messaging infrastructure managed by AWS, removing the need to operate and scale custom pub/sub or notification servers.

## ✅ Top 5 Use Cases

- Sending a single event, such as an order placement, to multiple downstream services like billing, inventory, and analytics using SNS fan-out to separate SQS queues.
- Pushing near-real-time user notifications via SMS or email when critical events occur, using SNS to trigger telecom or email delivery without building custom gateways.
- Triggering AWS Lambda functions from SNS for lightweight event processing when workloads require serverless, event-driven reactions to application or infrastructure events.
- Distributing application or system alerts from monitoring tools to on-call engineers using SNS topics subscribed by email, SMS, or chat integrations for incident response.
- Broadcasting configuration or cache invalidation events from a control plane application to many subscriber services so each can update state without tight coupling.

## 🏗 Architecture Placement

Amazon SNS is a regional, application-integration service that typically sits between event producers and multiple consumer systems. Producers such as applications, microservices, or monitoring tools publish messages to SNS topics via API calls or SDKs. SNS then delivers these messages to subscribed endpoints like SQS queues, Lambda functions, HTTP/S webhooks, email addresses, or SMS numbers. It forms a logical boundary for decoupling services and scaling event fan-out rather than residing inside a VPC data path.

## 🌍 5 Real-World Examples

- A retail platform publishes order-created events to an SNS topic, which fans out to separate SQS queues for fulfillment, fraud checks, and analytics, improving parallel processing.
- A healthcare appointment system uses SNS to send SMS reminders and email confirmations from a central scheduling service, reducing missed appointments.
- A financial services trading platform publishes trade execution events to SNS, which triggers Lambda-based risk checks and downstream ledger updates without coupling systems directly.
- A media streaming service uses SNS to notify multiple backend services when a new video is uploaded so that encoding, thumbnail generation, and metadata indexing can run independently.
- A logistics company connects warehouse management systems to SNS topics so shipment status changes are pushed to mobile courier apps and customer notification workflows in near real time.

## 🎓 AWS Exam Clues

- Requirement to send a single event to many subscribers or services at once, especially with independent consumers, points to SNS fan-out topics.
- Scenarios mentioning push-based notifications to SMS, email, or mobile endpoints from AWS resources typically indicate Amazon SNS rather than SQS or EventBridge.
- When a design needs event distribution plus downstream buffering and retry, exam patterns often use SNS to fan out to SQS queues where workers poll messages.
- If the question highlights message attribute-based filtering so that only certain subscribers receive specific messages, SNS subscription filters are a strong fit.
- Need to invoke Lambda functions from multiple publishers without each service integrating directly with Lambda often suggests placing an SNS topic in the middle.

## 📝 Quick Revision

> Amazon SNS is a fully managed, regional publish/subscribe messaging service for broadcasting messages from producers to many subscribers. Use it when you need fan-out notifications, multi-protocol delivery, or loose coupling between event sources and consumers. Consider topic-level access control, message filtering, and integration with SQS or Lambda for resilience, buffering, and downstream processing patterns.

## 🏷 Keywords

`Publish/subscribe` • `Topic` • `Fan-out` • `Subscription filter` • `SMS notifications` • `Email notifications` • `HTTP/S endpoint` • `Lambda trigger` • `SQS subscription` • `KMS encryption` • `Event-driven` • `Decoupling`
