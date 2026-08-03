# Amazon MQ

`A fully managed message broker service that provides managed Apache ActiveMQ and RabbitMQ brokers to support standard messaging protocols and APIs. It operates by provisioning and operating broker instances in a customer VPC while exposing standard broker endpoints to producers and consumers. It typically fits where enterprise or lift-and-shift messaging (JMS, AMQP, MQTT, STOMP, OpenWire) is required to decouple applications, integrate legacy brokers, or support protocol-compatible clients.`

## 🗂 Resource Category

Application Integration

## 🧠 Exam Memory Hook

> **Think: "Managed ActiveMQ/RabbitMQ brokers + VPC enterprise messaging = Amazon MQ"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and maintains the underlying physical infrastructure, network, hypervisor, and the managed broker platform that provisions and runs broker instances. AWS is responsible for the managed service control plane and the host environment for the brokers, and for operating updates and maintenance of the service platform according to its maintenance model. AWS also provides integration points for monitoring and logging that the service emits (for example, metrics and logs to Amazon CloudWatch).

**Customer responsibilities:** The customer configures broker settings, broker users and credentials, access controls, client connectivity, message routing, and retention policies where configurable; secures credentials and client-side TLS configuration; deploys and maintains producer and consumer applications; and configures monitoring, alarms, and backups or snapshots if required by their operational model. The customer is responsible for message-level security, access policies, data lifecycle, application logic, and compatibility testing for client libraries.

**Patching responsibilities:** AWS patches and maintains the physical infrastructure and hypervisor; AWS patches and maintains the managed broker runtime and the host operating system that it controls as part of the managed service. The customer patches and maintains their client applications, application runtimes, libraries, and dependencies. If customers run any self-managed components (for example, proxies or connectors on EC2), the customer is responsible for patching those guest operating systems and software.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    APP["Producer (EC2/ECS)"]
    MQ["Amazon MQ (broker in VPC)"]
    CON["Consumer (EC2/Lambda)"]
    ADMIN["Admin via AWS Console (IAM)"]
    CW["Amazon CloudWatch"]
    APP --> MQ
    MQ --> CON
    ADMIN --> MQ
    MQ --> CW
```

## 💡 Top 5 Features

- Managed broker instances for Apache ActiveMQ and RabbitMQ without managing host infrastructure.
- Support for standard messaging protocols and APIs to maintain compatibility with existing clients.
- Broker deployment into a customer VPC with TLS support for encrypted client connections.
- Integration with Amazon CloudWatch for metrics and broker logs exposure.
- Availability deployment options designed to provide broker redundancy across Availability Zones.

## ✅ Top 5 Use Cases

- Lift-and-shift of on-premises JMS (ActiveMQ) or RabbitMQ workloads to a managed cloud broker with compatible endpoints.
- Decoupling microservices where protocol compatibility (AMQP, JMS, MQTT, STOMP) is required by existing clients.
- Bridging or federating messages between on-premises systems and cloud applications using a managed broker hosted in a VPC.
- IoT or telemetry ingestion where MQTT or AMQP clients publish to a centrally managed broker before downstream processing.
- Background job queues and work distribution where producers run on EC2/ECS and consumers are EC2, ECS, or Lambda functions.

## 🏗 Architecture Placement

Amazon MQ runs as a regional managed broker deployed into a customer VPC and is accessed by producers and consumers running in the same VPC, peered VPCs, or via supported connectivity. Client applications (EC2, ECS, on-premises systems, or Lambda) connect to broker endpoints using standard messaging protocols; the broker emits metrics and logs to monitoring services such as Amazon CloudWatch. Administrative actions are performed through the AWS APIs or Console and governed by IAM identities and policies.

## 🎯 Commonly Used With

```
- Amazon VPC
- AWS Identity and Access Management
- Amazon CloudWatch
- AWS Lambda
- Amazon EC2
```

## 🌍 5 Real-World Examples

- A financial trading application uses Amazon MQ to host an enterprise JMS broker to decouple trade ingestion services from downstream risk processing, simplifying operational management of the broker platform.
- A healthcare integration layer uses Amazon MQ to accept HL7 messages from legacy systems via an ActiveMQ-compatible endpoint and route them to modern processing services running on EC2.
- A retail platform consolidates order events from point-of-sale systems to a RabbitMQ-compatible broker in Amazon MQ to ensure protocol compatibility with existing order-processing consumers.
- A logistics provider uses Amazon MQ to collect telemetry from edge gateways over MQTT, enabling downstream consumers to process delivery updates in near real time.
- A government agency creates a secure message bus in Amazon MQ inside a VPC to centralize exchange of inter-service notifications while controlling access via IAM and network controls.

## 🎓 AWS Exam Clues

- Choose when existing applications require JMS, AMQP, MQTT, STOMP, or OpenWire compatibility with minimal client changes.
- Consider Amazon MQ when you want AWS to manage broker infrastructure while retaining broker-level configuration and user credentials.
- Prefer managed brokers in VPC when network isolation and TLS-protected endpoints are required for enterprise messaging.
- Use Amazon MQ rather than SQS when protocol features (transactions, durable subscriptions, broker-managed queues/topics) are required by the application.
- Operational considerations include broker sizing, availability model, client connection limits, and monitoring of message throughput and latency.

## 📝 Quick Revision

> Amazon MQ provides managed Apache ActiveMQ and RabbitMQ brokers in your VPC for protocol-compatible messaging. Use it when existing or enterprise applications require broker semantics (JMS/AMQP/MQTT/STOMP); plan for broker sizing, availability mode, security controls, and application-side patching and monitoring.

## 🏷 Keywords

`ActiveMQ` • `RabbitMQ` • `Broker` • `AMQP` • `MQTT` • `STOMP` • `OpenWire` • `VPC` • `TLS` • `Multi-AZ` • `CloudWatch` • `JMS`
