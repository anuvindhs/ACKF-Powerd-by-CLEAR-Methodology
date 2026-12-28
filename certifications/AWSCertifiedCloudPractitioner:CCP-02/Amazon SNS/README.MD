# Amazon SNS

`Amazon Simple Notification Service is a managed publish/subscribe messaging service for sending messages to multiple subscribers at once. Applications, AWS services, or end users publish to a topic, and SNS delivers the message to subscribed endpoints such as email, SMS, HTTP or HTTPS, AWS Lambda, and other AWS services. It normally sits between an event source and one or more consumers in an event-driven architecture.`

## 🗂 Resource Category

Application Integration • Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Publish one message, fan out to many subscribers = Amazon SNS"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and secures the underlying SNS service platform, including the infrastructure that runs the service and the managed control plane. AWS maintains and patches the physical infrastructure, networking, and service software required to operate SNS, while the customer configures topics, subscriptions, delivery settings, and access policies.

**Customer responsibilities:** The customer configures topics, subscriptions, message permissions, encryption settings, filtering, and delivery targets. The customer is responsible for the content of published messages, IAM access control, endpoint security, monitoring delivery behaviour, and any application logic or downstream systems that receive the notifications.

**Patching responsibilities:** AWS patches the physical infrastructure and the SNS managed service platform. There is no customer-managed guest operating system, hypervisor, or runtime to patch for SNS itself. The customer patches any downstream systems, endpoint applications, or code that publishes to or receives from SNS, and remains responsible for any software running outside the service.

## 🎯 Commonly Used With

- AWS Lambda
- Amazon SQS
- Amazon CloudWatch
- AWS Identity and Access Management
- Amazon EventBridge

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    A["Application or AWS service"]
    T["Amazon SNS topic"]
    L["AWS Lambda"]
    Q["Amazon SQS queue"]
    E["Email or SMS subscriber"]
    A --> T
    T --> L
    T --> Q
    T --> E
```

## 💡 Top 5 Features

- Pub/sub topics let one publisher send a message to multiple subscribers.
- Fanout delivery supports sending the same event to several endpoints at the same time.
- Message filtering can route messages only to subscriptions that match filter criteria.
- Multiple subscription protocols are supported, including email, SMS, HTTP or HTTPS, and AWS Lambda.
- FIFO topics support ordered message delivery for workloads that need sequencing.

## ✅ Top 5 Use Cases

- Send application alerts to operations teams, email subscribers, and automated responders from one event source.
- Distribute backend events from one microservice to several downstream consumers without tight coupling.
- Notify customers about order status, shipment updates, or account activity through SMS or email.
- Trigger serverless workflows when a message is published to a topic.
- Fan out a business event into queues and functions so each downstream system processes it independently.

## 🏗 Architecture Placement

Amazon SNS is usually placed between producers and multiple consumers in an application or event-driven architecture. Producers publish messages to an SNS topic, and the topic forwards those messages to subscribed endpoints such as AWS Lambda functions, Amazon SQS queues, HTTP or HTTPS endpoints, or email and SMS recipients. It is a regional service and is often used alongside IAM for access control and CloudWatch for monitoring.

## 🌍 5 Real-World Examples

- A retail application publishes an order event to an SNS topic so inventory, billing, and shipping systems can react independently.
- A healthcare portal sends appointment reminders to patients by publishing a notification to an SNS topic with email and SMS subscriptions.
- A banking application sends fraud-review alerts to an operations queue and a response Lambda function from the same published message.
- A logistics platform uses SNS to notify dispatch systems and customer update services when a parcel status changes.
- A software team publishes deployment notifications to an SNS topic so support staff receive email alerts and automation can start a follow-up task.

## 🎓 AWS Exam Clues

- The requirement is to send one message to many subscribers rather than store work items for later processing.
- The scenario mentions alerts, notifications, or fanout to multiple endpoints from a single publisher.
- The design includes topics and subscriptions, often with Lambda, SQS, email, or SMS as targets.
- The question emphasizes decoupling producers from consumers instead of direct synchronous calls.
- The service is about notification delivery, while message buffering and long-term work queues point to Amazon SQS instead.

## 📝 Quick Revision

> Amazon SNS is a managed pub/sub notification service used to fan out messages from one publisher to multiple subscribers. Use it when you need event distribution, alerts, or lightweight integration between systems, and remember that AWS manages the service platform while you control topics, subscriptions, permissions, and message content. Charges are driven by message publishing and delivery, so access control and subscription design matter.

## 🏷 Keywords

`pub/sub` • `topic` • `subscription` • `fanout` • `notification` • `SMS` • `email` • `HTTP endpoint` • `Lambda target` • `message filtering` • `FIFO topic` • `decoupling`
