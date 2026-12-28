# Amazon EventBridge

`Amazon EventBridge is a serverless event bus service that routes events from AWS services, SaaS applications, and custom applications to targets based on rules. It is commonly used to connect decoupled application components without polling. It fits in the middle of an event-driven architecture between event producers and consumers.`

## 🗂 Resource Category

Application Integration • Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Event arrives and a rule routes it = Amazon EventBridge"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates the EventBridge service platform, including the underlying infrastructure, service software, availability of the managed event bus, and patching of the AWS-managed components that run the service. AWS also secures and maintains the regional service endpoints and the control plane that accepts, stores, matches, and delivers events according to configured rules and permissions. The customer does not manage servers for the service itself.

**Customer responsibilities:** The customer configures event buses, rules, targets, event patterns, permissions, and any required encryption, logging, and data handling settings. The customer is responsible for the security and correctness of event producers and consumers, the IAM permissions used to publish or receive events, and the behavior of downstream targets such as Lambda functions, SQS queues, Step Functions workflows, or API destinations. The customer also monitors event flow, retries, failures, and application logic, and maintains the code and configuration of any custom integrations or targets.

**Patching responsibilities:** There is no customer-managed operating system, guest OS, or worker node for the EventBridge service itself. AWS patches the physical infrastructure and the managed EventBridge platform. The customer patches any code, libraries, dependencies, containers, operating systems, or applications used by the event-producing or event-consuming systems, including Lambda function code, EC2 instances, containers, or external endpoints.

## 🎯 Commonly Used With

- AWS Lambda
- Amazon SQS
- AWS Step Functions
- AWS Identity and Access Management
- Amazon CloudWatch

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    A["Application or AWS service"] --> B["Amazon EventBridge"]
    B --> C["AWS Lambda"]
    B --> D["Amazon SQS"]
    B --> E["AWS Step Functions"]
    B --> F["API destination or external application"]
    G["Amazon CloudWatch"] --> B
```

## 💡 Top 5 Features

- Event bus routing sends matching events to configured targets using rules and event patterns.
- Supports custom events, AWS service events, and SaaS partner events on the same routing model.
- Decouples producers and consumers so applications do not need direct point-to-point integration.
- Can archive events and replay them to support testing or recovery workflows when configured.
- Supports scheduled event generation for time-based automation and recurring tasks.

## ✅ Top 5 Use Cases

- Route application events to different services when business actions such as order creation or ticket updates occur.
- Trigger serverless workflows when an AWS service event indicates a change in infrastructure or resource state.
- Send selected events to queues for asynchronous processing and buffering of spikes in demand.
- Schedule recurring automation jobs without running a dedicated scheduler server.
- Integrate SaaS application events into AWS workflows so external systems can trigger cloud automation.

## 🏗 Architecture Placement

Amazon EventBridge sits between event producers and event consumers in an event-driven architecture, usually at the account or regional application-integration layer. AWS services, custom applications, or SaaS partners send events to an event bus, and rules route matching events to targets such as Lambda, SQS, Step Functions, or an API destination. It does not replace the downstream service; it coordinates event delivery and filtering.

## 🌍 5 Real-World Examples

- A retail order system publishes order-created events to EventBridge, which routes them to inventory checks, payment processing, and notification workflows.
- A healthcare scheduling application sends appointment-change events to EventBridge so billing, messaging, and reporting systems stay in sync.
- A financial services platform uses EventBridge to forward compliance-relevant system events to separate review and alerting workflows.
- A logistics application routes shipment-status events to processing queues and workflow automation for tracking updates and exception handling.
- A government portal uses scheduled EventBridge events to start nightly data-processing jobs and operational checks without a dedicated scheduler server.

## 🎓 AWS Exam Clues

- The requirement mentions event-driven architecture with rules that match events and route them to targets.
- The question describes integrating AWS services or SaaS applications without direct polling between systems.
- The workload needs filtering, fan-out, or decoupled event delivery rather than request-response messaging.
- The scenario mentions scheduled automation or recurring jobs without managing a cron server.
- The clue involves reacting to AWS service state changes and sending them to Lambda, SQS, or Step Functions.

## 📝 Quick Revision

> Amazon EventBridge is a serverless event bus for routing events from AWS services, custom applications, and SaaS sources to targets based on rules. Use it when you need event-driven integration, scheduled automation, or decoupled workflows. In exams, focus on event patterns, target routing, IAM permissions, and the fact that charges are driven by event usage and related routing features rather than servers.

## 🏷 Keywords

`event bus` • `event pattern` • `rule` • `target` • `archive` • `replay` • `scheduled event` • `fan-out` • `decoupled architecture` • `API destination` • `custom event` • `SaaS partner event`
