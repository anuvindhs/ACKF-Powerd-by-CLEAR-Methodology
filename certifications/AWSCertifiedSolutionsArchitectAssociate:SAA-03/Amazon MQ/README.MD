# Amazon MQ

`Amazon MQ is a managed message broker service that supports open-source APIs such as Apache ActiveMQ and RabbitMQ. It allows applications using standard messaging protocols to communicate without managing broker infrastructure. It typically sits between producers and consumers to coordinate reliable, decoupled messaging for existing or migrated workloads.`

## 🗂 Resource Category

Application Integration

## 🧠 Exam Memory Hook

> **Think: "Managed ActiveMQ/RabbitMQ broker for existing protocols = Amazon MQ"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS operates and patches the underlying physical infrastructure, networking, storage, and the managed Amazon MQ control plane. AWS provisions and maintains the broker instances and clusters according to the selected engine (ActiveMQ or RabbitMQ) and deployment mode, applies platform-level security controls, and manages service-level authentication and authorization features that are part of the service. AWS is responsible for service availability within the Amazon MQ service scope and for integrating Amazon MQ with AWS Identity and Access Management where applicable.

**Customer responsibilities:** The customer designs the messaging topology (queues, topics, exchanges), configures broker settings and security policies, manages users and credentials inside the broker where required, and integrates applications using supported protocols. The customer is responsible for securing data in transit and at rest using service-provided options, configuring network access via VPC and security groups, and implementing client-side retry, backoff, and error handling logic. The customer monitors broker metrics and logs, tunes capacity via instance size, engine type, and deployment options, plans for business continuity, and manages message content, retention patterns, and compliance obligations.

**Patching responsibilities:** AWS patches the physical hosts, networking devices, storage hardware, and the managed broker platform software that underpins the Amazon MQ service. AWS also manages updates to the selected broker engine versions within the Amazon MQ maintenance model. The customer is responsible for patching and maintaining any libraries, SDKs, or messaging clients used in their applications, as well as the operating systems, runtimes, and dependencies of those applications running on EC2, containers, or on-premises. There is no customer access to patch the underlying broker operating system directly; patching at that layer is handled by AWS as part of the managed service platform.

## 🎯 Commonly Used With

- Amazon EC2
- Amazon ECS
- Amazon EKS
- AWS Lambda
- Amazon CloudWatch

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    A["Application producer (EC2/ECS/Lambda)"]
    B["Amazon MQ broker"]
    C["Application consumer (EC2/ECS/on-premises)"]
    VPC["Amazon VPC"]
    CW["Amazon CloudWatch (metrics/logs)"]
    SM["AWS Secrets Manager (credentials)"]

    A -->|AMQP/MQTT/JMS/STOMP| B
    C -->|AMQP/MQTT/JMS/STOMP| B
    VPC --> B
    B --> CW
    SM --> A
    SM --> C
```

## 💡 Top 5 Features

- Supports open protocols and APIs such as AMQP, MQTT, JMS, and STOMP, enabling migration of existing messaging applications with minimal code changes.
- Provides managed Apache ActiveMQ and RabbitMQ engines so teams avoid installing, operating, and upgrading broker software themselves.
- Offers deployment options such as single-instance and multi-AZ configurations to match durability and availability requirements for messaging workloads.
- Integrates with Amazon VPC, security groups, and AWS Identity and Access Management to control network and access boundaries for brokers.
- Exposes detailed metrics and logs that can be used with Amazon CloudWatch to monitor broker health, throughput, and resource utilization for capacity planning.

## ✅ Top 5 Use Cases

- Migrating on-premises ActiveMQ or RabbitMQ workloads to AWS while preserving existing protocols and client libraries to reduce application refactoring.
- Supporting legacy or third-party applications that depend on JMS or other standard messaging protocols and need a managed broker in the cloud.
- Enabling reliable asynchronous communication between microservices when the organization standardizes on ActiveMQ or RabbitMQ semantics rather than SQS/SNS APIs.
- Providing a bridge during hybrid migrations where on-premises systems and cloud applications exchange messages over familiar broker protocols.
- Centralizing event distribution for line-of-business applications that already embed protocol-specific clients and require controlled, stateful broker behavior.

## 🏗 Architecture Placement

Amazon MQ usually runs as a regional, VPC-attached broker that sits between producing and consuming applications. Producers and consumers, which may run on Amazon EC2, containers, Lambda, or on-premises, connect to the broker using supported messaging protocols. The broker then routes, stores, and forwards messages based on its queues, topics, or exchanges, often with monitoring through Amazon CloudWatch and credential storage via AWS Secrets Manager. Failure boundaries typically include the broker instance or cluster and the network path between clients and the broker.

## 🌍 5 Real-World Examples

- A bank runs trade processing systems on EC2 and on-premises servers that use JMS over ActiveMQ, and moves the broker layer to Amazon MQ to reduce infrastructure management effort.
- A healthcare provider connects legacy hospital systems to new FHIR-based services using RabbitMQ semantics on Amazon MQ, improving interoperability without rewriting existing integration engines.
- A retail company decouples order placement from warehouse fulfillment using Amazon MQ as a managed RabbitMQ broker so both older ERP systems and new microservices can consume events.
- A telecommunications provider uses Amazon MQ to coordinate provisioning messages between customer-facing portals and backend network management systems that rely on MQTT and AMQP.
- An education platform migrates its background job processing from self-managed ActiveMQ to Amazon MQ, gaining managed broker updates while keeping existing worker code unchanged.

## 🎓 AWS Exam Clues

- Requirement mentions JMS, AMQP, MQTT, or STOMP protocols and minimizing code changes from existing ActiveMQ or RabbitMQ workloads.
- Scenario describes migrating a self-managed ActiveMQ or RabbitMQ broker to a managed equivalent in AWS without changing messaging semantics.
- Workload involves stateful message routing patterns or broker-specific features that standard SQS/SNS cannot provide but existing applications already use.
- There is a need for VPC-attached brokers that applications reach over traditional messaging protocols, including hybrid connectivity from on-premises.
- Question contrasts simple, fully serverless queuing needs (often pointing to Amazon SQS) with requirements for a managed, open-protocol message broker (pointing to Amazon MQ).

## 📝 Quick Revision

> Amazon MQ is a managed message broker service for Apache ActiveMQ and RabbitMQ that supports standard messaging protocols. Use it when you must preserve existing JMS/AMQP/MQTT/RabbitMQ clients or broker-specific behavior rather than rewriting to SQS/SNS. Consider deployment mode for availability boundaries and instance sizing for throughput and cost, and design clients for reconnection and backoff on broker or network failures.

## 🏷 Keywords

`Managed message broker` • `Apache ActiveMQ` • `RabbitMQ engine` • `JMS support` • `AMQP protocol` • `MQTT protocol` • `STOMP protocol` • `VPC-attached broker` • `Hybrid messaging` • `Legacy integration` • `Multi-AZ broker` • `Migration from self-managed brokers`
