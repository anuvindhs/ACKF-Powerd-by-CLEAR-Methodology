# Amazon EventBridge

`Amazon EventBridge is a serverless event bus service for routing events between AWS services, SaaS applications, and your own applications. It uses rules to match incoming events and forward them to configured targets without you managing servers or polling loops. It typically sits in the middle of your architecture to decouple producers from consumers and enable event-driven patterns.`

## 🗂 Resource Category

Application Integration

## 🧠 Exam Memory Hook

> **Think: "Event bus + rules-based routing between producers and consumers = Amazon EventBridge"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and secures the underlying EventBridge control plane, data plane, and regional infrastructure including servers, networking, storage, and service-side encryption mechanisms. AWS manages scaling, availability characteristics of the service, event bus implementation, rule evaluation engine, and built-in integrations with supported AWS and SaaS sources. AWS patches and maintains the physical infrastructure, hypervisors, and the managed service platform that stores, routes, and delivers events.

**Customer responsibilities:** The customer designs the event-driven architecture, defines which event buses to use, configures rules, schedules, and targets, and ensures appropriate IAM permissions are in place. The customer is responsible for securing access to events using IAM policies and resource policies, classifying and protecting any sensitive data contained in events, and monitoring metrics, logs, and dead-letter or failure handling using complementary services. The customer must configure retry behaviour and error handling where supported, manage schema evolution in the applications that produce and consume events, and ensure downstream targets can handle the event volume and failure modes.

**Patching responsibilities:** AWS patches and maintains the physical hosts, networking, operating systems, and the EventBridge service software that receives, matches, and routes events. Because EventBridge is serverless, there is no customer-managed guest operating system or runtime layer inside the service to patch. The customer remains responsible for patching any compute resources or services that act as producers or consumers of events, including their operating systems (for example on Amazon EC2), runtimes (for example in AWS Lambda functions or containers), application libraries, and business logic that processes the events.

## 🎯 Commonly Used With

- AWS Lambda
- Amazon SNS
- Amazon SQS
- Amazon CloudWatch
- AWS Step Functions

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    APPSRC["Application or SaaS producer"]
    SRV["AWS service event source"]
    EB["Amazon EventBridge (event bus)"]
    RL["EventBridge rule"]
    LMB["AWS Lambda (consumer)"]
    SQS["Amazon SQS (queue target)"]
    SNS["Amazon SNS (notification target)"]
    STEP["AWS Step Functions (workflow)"]
    LOGS["Amazon CloudWatch (metrics/logs)"]

    APPSRC --> EB
    SRV --> EB
    EB --> RL
    RL --> LMB
    RL --> SQS
    RL --> SNS
    RL --> STEP
    EB --> LOGS
```

## 💡 Top 5 Features

- Serverless event bus that automatically scales with the volume of events, removing the need to provision or manage brokers or polling infrastructure.
- Rules-based event filtering using the event pattern syntax so only matching events are delivered to each target, reducing unnecessary processing by consumers.
- Native integrations with many AWS services and supported SaaS providers, allowing events to flow between systems without custom glue code for each integration.
- Support for multiple event buses, including default, custom, and partner buses, enabling separation of concerns and multi-tenant or multi-domain designs.
- Scheduled rules that can trigger events on a cron or rate expression, allowing time-based workflows without maintaining separate scheduler infrastructure.

## ✅ Top 5 Use Cases

- Decoupling microservices so that when one service emits a business event, multiple independent consumers can react without hard-coded dependencies or direct integrations.
- Building audit or compliance pipelines where events from various AWS services are routed to logging, archival, or analytics targets under strict access controls.
- Coordinating workflows where events from infrastructure or applications trigger AWS Lambda functions or Step Functions for automated remediation or processing.
- Integrating external SaaS platforms with AWS workloads by routing partner events into EventBridge and then to internal services, reducing custom API polling and webhooks management.
- Implementing centralized governance or operations events handling across multiple accounts by aggregating events and forwarding them to security, monitoring, or automation tools.

## 🏗 Architecture Placement

Amazon EventBridge sits in the middle of an event-driven architecture as a regional event bus that connects producers and consumers. Applications, AWS services, and supported SaaS systems send events to an event bus, where rules inspect and filter them before forwarding to targets such as Lambda, SQS, SNS, and Step Functions. It commonly participates in cross-account or multi-application designs where loose coupling and fan-out are required. Failure boundaries to consider include regional outages, misconfigured rules or permissions that prevent delivery, and the resilience and scaling of each downstream target service.

## 🌍 5 Real-World Examples

- A retail platform sends order-created events to Amazon EventBridge, which routes them to inventory, billing, and notification services so each domain processes the order independently.
- A financial institution forwards security-related AWS service events through Amazon EventBridge to a central account where automation functions enrich and store them for investigation.
- A healthcare provider integrates its appointment scheduling SaaS with Amazon EventBridge so new or changed bookings trigger Lambda-based workflows that update internal systems.
- A media streaming service uses Amazon EventBridge scheduled rules to periodically trigger quality-of-service checks and pipeline maintenance tasks without running dedicated scheduler servers.
- A telecommunications company routes infrastructure change events via Amazon EventBridge into Step Functions workflows that coordinate approval, rollout, and rollback of network changes.

## 🎓 AWS Exam Clues

- Scenario mentions routing events from multiple AWS services or SaaS providers to several targets with filtering logic and without managing message brokers or polling.
- Requirement calls for event pattern-based filtering so that only specific types of events from a shared stream are delivered to a given consumer.
- Design needs loosely coupled, event-driven microservices where producers should not know about specific consumers or transport-level details.
- Use case involves scheduled invocations using cron or rate expressions without running EC2 instances or container-based schedulers.
- Question contrasts Amazon SNS, Amazon SQS, and an event bus, and the requirement is to match complex event patterns and integrate many AWS and SaaS sources.

## 📝 Quick Revision

> Amazon EventBridge is a serverless event bus for routing events from AWS services, SaaS applications, and custom apps to multiple targets using rules. Use it when you need loosely coupled, event-driven architectures with pattern-based filtering and native integrations. Consider regional scope, IAM and resource policies, and the resilience and throughput limits of downstream targets when designing production workloads.

## 🏷 Keywords

`event bus` • `event-driven architecture` • `event pattern filtering` • `custom event bus` • `partner event bus` • `scheduled rule` • `SaaS integration` • `cross-account events` • `fan-out to multiple targets` • `CloudWatch events compatibility` • `serverless integration` • `decoupled microservices`
