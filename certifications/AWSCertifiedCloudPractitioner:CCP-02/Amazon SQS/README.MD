# Amazon SQS

`Amazon Simple Queue Service (Amazon SQS) is a managed message queuing service that stores messages between components until a consumer is ready to process them. It is commonly used to decouple distributed applications, buffer work, and smooth traffic spikes in an AWS architecture. Producers send messages to a queue and consumers read and delete them when processing is complete.`

## 🗂 Resource Category

Application Integration

## 🧠 Exam Memory Hook

> **Think: "Buffered messages between app parts = Amazon SQS"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates, secures, maintains, and patches the SQS service infrastructure and managed queue platform. AWS manages the underlying physical infrastructure, networking, storage, and the service control plane used to send, store, receive, and delete messages. AWS is responsible for patching the service platform itself, but it does not manage customer application code or the systems that produce or consume messages.

**Customer responsibilities:** The customer configures queues, access policies, encryption settings, message visibility settings, retention settings, dead-letter queue behavior, and application logic. The customer secures IAM permissions, monitors queue depth and consumer health, and is responsible for the code that sends, receives, processes, and deletes messages. If consumers run on customer-managed compute such as Amazon EC2, the customer also maintains and patches the guest operating system, runtime, libraries, dependencies, and application code on that compute.

**Patching responsibilities:** AWS patches the physical infrastructure and the managed SQS service platform. There is no customer-managed guest operating system or runtime inside SQS to patch. Any producer or consumer applications, along with their operating systems, runtimes, libraries, and dependencies when they run on customer-managed compute, remain the customer's responsibility.

## 🎯 Commonly Used With

- AWS Lambda
- Amazon Simple Notification Service
- Amazon EC2
- Amazon ECS
- Amazon CloudWatch

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    P["Producer application"]
    Q["Amazon SQS queue"]
    C["Consumer application"]
    L["AWS Lambda"]
    M["Amazon CloudWatch"]
    P --> Q
    Q --> C
    Q --> L
    C --> M
    L --> M
```

## 💡 Top 5 Features

- Stores messages durably until a consumer retrieves them, which helps decouple application components.
- Supports standard queues for high-throughput, best-effort ordering and at-least-once delivery.
- Supports FIFO queues when message ordering and exactly-once processing semantics are required by the design.
- Provides long polling so consumers can wait for messages instead of repeatedly making empty receive requests.
- Supports dead-letter queues to isolate messages that cannot be processed successfully after repeated attempts.

## ✅ Top 5 Use Cases

- Buffering web or API requests so backend workers can process jobs asynchronously instead of failing during traffic spikes.
- Decoupling a microservices workflow so one service can publish work without depending on the immediate availability of another service.
- Queueing background tasks such as image processing, report generation, or order processing for later consumption.
- Separating event producers from consumers in a retail or logistics system to reduce tight coupling between applications.
- Holding failed messages in a dead-letter queue for later inspection and replay by operations teams.

## 🏗 Architecture Placement

Amazon SQS sits between producers and consumers in an application integration pattern. Applications, AWS Lambda functions, containers, or EC2 instances send messages to the queue, and worker processes poll the queue and delete messages after successful processing. It is regional and is often paired with monitoring and permissions services around the queue rather than directly exposed to end users.

## 🌍 5 Real-World Examples

- A retail checkout service places order events on an SQS queue so downstream inventory and fulfillment workers can process them independently.
- A healthcare portal queues document-processing jobs so background workers can validate files without delaying the user request.
- A logistics platform uses SQS to buffer shipment updates while multiple consumers enrich tracking data and update internal systems.
- A finance team sends reconciliation tasks to SQS so batch workers can process them outside peak hours without coupling to the front-end application.
- A government workflow queues case-processing tasks so multiple back-end services can handle steps in sequence without direct synchronous calls.

## 🎓 AWS Exam Clues

- The requirement is to decouple application components with a managed queue rather than call a service synchronously.
- The design needs temporary message buffering when consumers may be slower or unavailable than producers.
- The scenario mentions dead-letter queues for messages that fail repeated processing.
- The question describes ordered processing or FIFO semantics and message deduplication needs.
- The architecture focuses on polling workers, message visibility, and asynchronous processing rather than publish-subscribe fanout.

## 📝 Quick Revision

> Amazon SQS is a managed queue for sending work between decoupled application components. Use it when producers and consumers should operate independently, especially for asynchronous processing and buffering spikes. Remember that AWS manages the queue service itself, while the customer controls queue settings, access, and the applications that send and receive messages.

## 🏷 Keywords

`message queue` • `decoupling` • `asynchronous processing` • `standard queue` • `FIFO queue` • `long polling` • `dead-letter queue` • `visibility timeout` • `message retention` • `polling consumer` • `producer` • `consumer`
