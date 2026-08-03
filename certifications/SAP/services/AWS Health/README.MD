# AWS Health

`AWS Health provides a personalized view of AWS service and resource-level events that can affect your AWS environment, delivered through the Health Dashboard and APIs. It aggregates account-specific operational notifications and scheduled changes and can be integrated with automation and notification services for operational response.`

## 🗂 Resource Category

Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Account-specific service events + EventBridge automation = AWS Health"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and maintains the AWS Health control plane and backing infrastructure, collects and publishes service and account-level event data, hosts the Health Dashboard and Health APIs, and secures the service infrastructure. AWS is responsible for the availability and patching of the underlying physical infrastructure and the managed service platform that delivers Health data. AWS does not manage customer notifications or customer-run remediation logic triggered from Health events.

**Customer responsibilities:** The customer configures access control (IAM) and notification targets, subscribes to desired event types, and configures integrations such as Amazon EventBridge, Amazon SNS, and custom automation to receive and act on Health events. The customer is responsible for monitoring Health events relevant to their resources, implementing runbooks or automated remediation, and securing any downstream systems that consume Health data.

**Patching responsibilities:** AWS patches and maintains the AWS-owned physical infrastructure and the managed Health service platform. There is no guest operating system, managed runtime, or customer-deployed software within the AWS Health control plane for the customer to patch. Customers are responsible for patching any software, runtimes, or automation they run in their accounts that consume Health events (for example Lambda functions or EC2 instances).

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    SVC["AWS service events"]
    HEALTH["AWS Health"]
    EB["Amazon EventBridge"]
    SNS["Amazon SNS"]
    LAMBDA["AWS Lambda"]
    OP["Operators / On-call"]
    SVC --> HEALTH
    HEALTH --> EB
    EB --> SNS
    EB --> LAMBDA
    SNS --> OP
    LAMBDA --> OP
```

## 💡 Top 5 Features

- Provides account-specific operational and scheduled event notifications for AWS services.
- Delivers events via an interactive dashboard and programmatic APIs for automation.
- Integrates natively with Amazon EventBridge to route Health events to targets.
- Supports organization-level visibility when used with AWS Organizations for consolidated notifications.
- Includes filtering by resource, service, event type, and region for targeted notifications.

## ✅ Top 5 Use Cases

- Operational incident awareness where account-specific service disruptions must trigger on-call notifications or runbooks.
- Automated remediation workflows that start from Health events routed through EventBridge to Lambda or Systems Manager.
- Planned maintenance tracking to schedule application maintenance windows or backups in response to scheduled AWS changes.
- Compliance and audit pipelines that record service-impacting events for operational reviews and post-incident analysis.
- Organization-level health monitoring to centralize visibility of service events across multiple AWS accounts.

## 🏗 Architecture Placement

AWS Health sits at the account or organization level as a provider of AWS service and resource-level health events; AWS services and platform components publish events that Health surfaces. Operators and automation systems typically query the Health Dashboard or subscribe to Health events through Amazon EventBridge and notification services. It does not replace application-level monitoring (for example Amazon CloudWatch) but complements it by providing AWS-managed service event context.

## 🎯 Commonly Used With

```
- Amazon EventBridge
- Amazon CloudWatch
- AWS Identity and Access Management
- AWS Organizations
- Amazon Simple Notification Service
```

## 🌍 5 Real-World Examples

- A bank subscribes to Health events for database and networking notifications so on-call engineers are alerted and can run failover procedures when service events affect critical instances.
- A healthcare provider tracks scheduled maintenance events for managed services to coordinate downtime with clinicians and avoid impacting patient systems.
- A retail platform routes AWS Health events through EventBridge to trigger inventory cache refreshes and alert operations during storage service disruptions.
- A media company records Health events into its incident timeline to support post-incident reviews and compliance reporting for content delivery interruptions.
- A government IT team uses organization-level Health visibility to centralize operational notifications across multiple accounts and delegate response responsibilities.

## 🎓 AWS Exam Clues

- Choose AWS Health when the question asks for account-specific or resource-level AWS service notifications rather than public service status.
- When automating incident response from AWS platform events, expect integration with Amazon EventBridge or notification targets.
- Use organization-level Health visibility when the requirement includes consolidated health across multiple AWS accounts with AWS Organizations.
- Do not rely on AWS Health for application metrics or logs; use Amazon CloudWatch for telemetry and Health for platform event context.
- Access and delivery of Health data is controlled by IAM and requires explicit permissions for APIs and console access.

## 📝 Quick Revision

> AWS Health provides personalized, account-level AWS service and resource event notifications via a dashboard and APIs, and integrates with EventBridge for automation. Use it when you need AWS platform event context and automated notifications, and remember to configure IAM permissions and downstream automation securely.

## 🏷 Keywords

`Personal Health Dashboard` • `AWS Health API` • `Account-specific events` • `Service health events` • `EventBridge integration` • `Organization view` • `Scheduled changes` • `Operational notifications` • `Programmatic access` • `IAM permissions` • `Automated remediation` • `Notification targets`
