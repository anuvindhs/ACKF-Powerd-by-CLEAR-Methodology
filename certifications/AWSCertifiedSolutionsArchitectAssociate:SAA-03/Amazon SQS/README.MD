# Amazon SQS

`Amazon SQS is a fully managed message queuing service for decoupling and buffering communication between distributed components. Producers send messages to queues, and consumers poll and process them asynchronously. It is typically used between application tiers, microservices, or event producers and worker fleets.`

## 🗂 Resource Category

Application Integration

## 🧠 Exam Memory Hook

> **Think: "Decouple components + durable queue of messages = Amazon SQS"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and patches the underlying SQS service infrastructure, including physical servers, networking, storage, and the managed queuing platform. AWS manages service availability, internal scaling of the queueing system, and durability mechanisms for stored messages. AWS secures and patches the control plane and data plane software that implements queues, APIs, authentication integration with IAM, and encryption mechanisms when using AWS-managed keys.

**Customer responsibilities:** The customer designs the queuing pattern, creates and configures queues, sets policies, permissions, encryption settings, and dead-letter queues. The customer secures access with IAM, configures network controls such as VPC endpoints when needed, and implements producers and consumers that send, poll, and delete messages correctly. The customer monitors application-level metrics, handles message ordering and idempotency within application logic, and manages replay, error handling, and throughput of workers processing the messages.

**Patching responsibilities:** AWS patches the physical infrastructure, operating systems, and the managed Amazon SQS service software stack. There is no customer-accessible guest operating system or runtime layer inside SQS itself. The customer patches and maintains any client applications, SDKs, containers, serverless functions, or EC2 instances that send to or receive from SQS, including their operating systems, runtimes, libraries, and business logic. The customer also updates any custom encryption libraries or message serializers used around SQS.

## 🎯 Commonly Used With

- AWS Lambda
- Amazon EC2
- Amazon SNS
- Amazon CloudWatch
- AWS Identity and Access Management

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    P["Producer service"]
    ALB["Application Load Balancer (optional)"]
    W["Worker fleet (EC2/containers/Lambda)"]
    Q["Amazon SQS queue"]
    DLQ["Amazon SQS dead-letter queue"]
    LOGS["Amazon CloudWatch (metrics/logs)"]

    P --> ALB
    ALB --> P

    P --> Q
    W --> Q
    Q --> W

    Q --> DLQ

    W --> LOGS
```

## 💡 Top 5 Features

- Fully managed, scalable message queue that buffers requests so producers and consumers can scale independently in response to variable or bursty traffic.
- Supports at-least-once delivery and visibility timeouts, requiring idempotent consumers and enabling resilient processing even when workers fail or restart.
- Provides standard queues for high-throughput, best-effort ordering and FIFO queues for workloads that require message ordering and exactly-once processing semantics within the queue.
- Integrates with IAM for fine-grained access control over who can send, receive, or manage messages and queues.
- Supports dead-letter queues so that messages failing processing repeatedly can be isolated for later inspection without blocking the main queue.

## ✅ Top 5 Use Cases

- Buffering incoming web or mobile requests into a queue so a backend worker fleet can process them at a controlled rate during traffic spikes.
- Decoupling microservices so that failures or slowness in one downstream component do not directly impact the upstream producer service.
- Offloading long-running or non-critical background jobs, such as generating reports or resizing images, from synchronous API calls into asynchronous workers.
- Implementing an order processing pipeline where each order message is reliably queued even if the processing system is temporarily unavailable or scaling up.
- Collecting tasks from multiple producers across accounts or regions and routing them into a central processing system that polls the queue.

## 🏗 Architecture Placement

Amazon SQS typically sits between application components as a durable buffer, with producers such as web services, microservices, or event sources sending messages into the queue. Consumers such as worker applications, serverless functions, or container tasks poll messages, process them, and then delete them from the queue. It is a regional service accessed over HTTPS or via VPC endpoints and usually connects to compute services like Amazon EC2, AWS Lambda, or container platforms. Failure boundaries normally include the workers and producers separately, while the queue itself is designed to remain available and durable independently of those components.

## 🌍 5 Real-World Examples

- A retail platform queues order events in Amazon SQS so payment, inventory, and shipping subsystems can process them asynchronously without slowing the checkout experience.
- A media company uses Amazon SQS to queue video transcoding jobs from a web portal and lets an autoscaling worker fleet process the jobs as capacity becomes available.
- A healthcare analytics application pushes de-identified lab result events into SQS and processes them with downstream batch workers, smoothing load on the analytics engine.
- A logistics provider collects shipment status updates from edge devices into SQS so backend systems can handle bursts in messages without overloading databases.
- A financial services platform places fraud-check tasks into an SQS queue so multiple independent fraud detection workers can scale horizontally without tightly coupling to transaction services.

## 🎓 AWS Exam Clues

- Scenario mentions decoupling application tiers with a durable buffer where producers and consumers should scale independently and tolerate worker failures.
- Requirement highlights at-least-once delivery with polling consumers and acceptance that the consumer must handle duplicate messages via idempotent processing.
- Question contrasts queue semantics with publish-subscribe fan-out, where a single message should be processed by exactly one consumer rather than broadcast to many.
- Design asks for handling bursts or smoothing workload on downstream systems by absorbing spikes without dropping messages or overprovisioning compute.
- Requirement includes dead-letter handling for messages that repeatedly fail processing, with isolation for later manual or automated inspection.

## 📝 Quick Revision

> Amazon SQS is a fully managed message queuing service used to decouple and buffer communication between distributed components. Use it when you need reliable, at-least-once message delivery between loosely coupled producers and consumers that can scale independently. Consider queue type (standard vs FIFO), idempotent consumers, dead-letter queues, and the cost impact of message volume and polling patterns.

## 🏷 Keywords

`Message queue` • `Decoupling` • `Asynchronous processing` • `Standard queue` • `FIFO queue` • `At-least-once delivery` • `Visibility timeout` • `Long polling` • `Dead-letter queue` • `Idempotent consumer` • `Producer-consumer pattern` • `Durable messaging`
