# Amazon Connect

`Amazon Connect is a cloud contact center service for handling customer voice, chat, and task interactions. It fits in the customer service layer of an AWS architecture, where contact flows route incoming interactions to agents or automated steps. The service is configured in AWS, while customer systems can connect through integrations and APIs.`

## 🗂 Resource Category

Business Applications • Artificial Intelligence and Machine Learning

## 🧠 Exam Memory Hook

> **Think: "Cloud contact center + contact flows + agents = Amazon Connect"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and manages the Amazon Connect service platform, including the underlying contact center infrastructure, telephony integration, networked service components, and the managed software layer that delivers the service. AWS patches the AWS-owned physical infrastructure and the managed service platform. AWS also maintains availability of the service control plane and the service features that are part of Amazon Connect itself.

**Customer responsibilities:** The customer configures contact flows, routing, queues, hours of operation, users, security settings, and integrations with other systems. The customer is responsible for customer data, access control policies, contact center configuration, recordings retention choices, and any external applications or code used with the service, such as Lambda functions or CRM integrations. The customer monitors business usage, contact handling, and the behaviour of their configuration, and maintains any systems they deploy outside Amazon Connect.

**Patching responsibilities:** AWS patches the physical infrastructure and the Amazon Connect service platform. There is no customer-managed guest operating system or hypervisor for Amazon Connect because it is a managed service. The customer patches any external applications, libraries, dependencies, or code they run alongside the service, such as custom integration functions or supporting business applications.

## 🎯 Commonly Used With

- AWS Lambda
- Amazon CloudWatch
- Amazon S3
- AWS Identity and Access Management
- Amazon Lex

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    C["Customer"]
    P["Public phone or web chat"]
    A["Amazon Connect"]
    F["Contact flow"]
    G["AWS Lambda"]
    S["Amazon S3"]
    M["Amazon CloudWatch"]
    AG["Agent workspace"]
    C --> P
    P --> A
    A --> F
    F --> G
    F --> AG
    A --> S
    A --> M
```

## 💡 Top 5 Features

- Configurable contact flows let you define how calls, chats, and tasks are routed and handled.
- Omnichannel support helps a single contact center manage multiple interaction types in one service.
- Built-in routing can send contacts to the right queue or agent based on rules you configure.
- Native agent and supervisor tools support day-to-day contact center operations.
- Service metrics and logs help teams monitor call handling and contact center activity.

## ✅ Top 5 Use Cases

- A retail company uses Amazon Connect to route customer support calls to the right queue and reduce manual call handling.
- A healthcare provider uses Amazon Connect for patient appointment queries with controlled routing and recorded interactions.
- A bank uses Amazon Connect to manage inbound service requests and connect callers to authenticated support teams.
- A telecom operator uses Amazon Connect to handle voice and chat contacts in a shared customer service operation.
- A software company uses Amazon Connect to coordinate support agents, self-service steps, and follow-up tasks in one platform.

## 🏗 Architecture Placement

Amazon Connect sits at the customer contact layer of the architecture and receives inbound calls, chats, or tasks from end users. It typically connects to agent desktops, contact flows, AWS Lambda for custom logic, Amazon S3 for stored artifacts such as recordings, and Amazon CloudWatch for monitoring. If configured, it can also integrate with customer business systems such as CRM or identity services.

## 🌍 5 Real-World Examples

- A bank uses Amazon Connect to receive support calls, route them by issue type, and present caller details to agents.
- A hospital uses Amazon Connect to manage patient service calls and connect them to the correct support queue.
- A retailer uses Amazon Connect to handle seasonal support demand without deploying a separate on-premises call center platform.
- A government service desk uses Amazon Connect to route citizen enquiries to specialised support teams.
- A logistics company uses Amazon Connect to coordinate shipment support contacts and store call artifacts for review.

## 🎓 AWS Exam Clues

- The question is about a cloud contact center rather than a generic CRM or ticketing system.
- The service handles voice, chat, or tasks and uses configurable contact flows.
- The customer configures queues, routing, and users while AWS manages the platform.
- Integrations with Lambda or CRM systems are described, but the contact center itself is the AWS service.
- Charges are generally driven by the contact center usage model and the services it calls, not by managing servers.

## 📝 Quick Revision

> Amazon Connect is a managed cloud contact center for voice, chat, and task handling. Use it when you need configurable routing, agent support, and customer interaction management without running your own telephony stack. Remember that AWS manages the service platform, while the customer controls access, contact flows, and any connected systems or code.

## 🏷 Keywords

`contact center` • `contact flow` • `queues` • `routing profile` • `agent workspace` • `omnichannel` • `voice` • `chat` • `tasks` • `recordings` • `telephony` • `customer support`
