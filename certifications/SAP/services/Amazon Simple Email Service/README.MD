# Amazon Simple Email Service

`A cloud-based service for sending and receiving email that provides SMTP and API-based outbound delivery plus inbound mail processing. It operates as a managed email platform that verifies identities, applies receipt rules for inbound mail, and emits delivery events. SES typically sits at the application layer to provide notification, user communication, and automated inbound email workflows.`

## 🗂 Resource Category

Business Applications • Application Integration

## 🧠 Exam Memory Hook

> **Think: Transactional or bulk email + SMTP/API + identity verification = Amazon Simple Email Service**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and maintains the SES control plane and the underlying AWS infrastructure (compute, networking, storage) that hosts the managed email platform. AWS secures and patches the service platform, networking, and managed runtime components of SES and provides the APIs, SMTP endpoints, and management console. AWS provides built-in mechanisms for identity verification, DKIM signing, bounce/complaint reporting, and integrations with other AWS services, but does not manage customer configuration or message content.

**Customer responsibilities:** The customer configures sending identities (email addresses and domains), DNS records (SPF, DKIM, MX for inbound), IAM permissions, message content, templates, and configuration sets; implements application logic to call SES via SMTP or APIs; monitors delivery metrics, bounces, complaints, and suppression lists; and manages reputation-related actions such as IP pool selection and warm-up procedures. The customer is responsible for ensuring compliance with relevant email regulations and for handling application-level security and data protection for message content.

**Patching responsibilities:** AWS patches the physical infrastructure and the managed service platform that runs SES, including the underlying hypervisor and managed runtimes. The customer patches and maintains any guest operating systems, application runtimes, libraries, dependencies, and applications they run (for example, on EC2 instances or other compute used to generate or process messages). Patching of customer-managed servers, container images, or functions is the customer's responsibility, while AWS manages patches for the SES service platform itself.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    APP["Application (send)"]
    SES["Amazon Simple Email Service"]
    SNS["Amazon Simple Notification Service"]
    LAMBDA["AWS Lambda"]
    S3["Amazon S3"]
    APP --> SES
    SES --> SNS
    SNS --> LAMBDA
    SES --> S3
```

## 💡 Top 5 Features

- Outbound email delivery via SMTP interface or AWS SDK/SendEmail APIs for transactional and programmatic sending.
- Inbound email receiving with receipt rules that can store messages to Amazon S3, invoke AWS Lambda, or publish notifications to Amazon SNS.
- Identity verification and email authentication support, including domain and address verification and DKIM signing.
- Configuration sets for event tracking and publishing delivery, bounce, and complaint events to downstream targets.
- Support for dedicated IP addresses and IP pools to segment sending and manage sending reputation.

## ✅ Top 5 Use Cases

- Transactional email delivery for order confirmations, password resets, and billing receipts by calling SES via API or SMTP.
- Bulk or marketing email sending when integrated with application workflows and configuration sets for event tracking.
- Inbound email processing where SES receives mail, stores messages in S3, and triggers Lambda functions for automated handling.
- Notification and alert distribution from applications or monitoring systems using SES as an outbound channel.
- Automated bounce and complaint handling with event publishing to SNS or other services for programmatic remediation.

## 🏗 Architecture Placement

SES is an application-layer email service that accepts SMTP or API requests from applications and mail systems and can receive inbound mail when DNS MX records point to SES. It normally publishes delivery and reputation events to monitoring or integration services and can store inbound messages in S3 or invoke Lambda for processing. SES is operated at the account and regional level depending on configuration, and it commonly integrates with IAM for access control and CloudWatch/SNS/Lambda/S3 for operational workflows.

## 🎯 Commonly Used With

```
- Amazon CloudWatch
- AWS Lambda
- Amazon S3
- AWS Identity and Access Management
- Amazon Simple Notification Service
```

## 🌍 5 Real-World Examples

- An e-commerce platform sends order confirmations and shipping notifications through SES to ensure programmatic, API-driven transactional email delivery.
- A financial services application publishes account alerts via SES and routes bounce and complaint events to SNS for automated remediation workflows.
- A healthcare scheduling system uses SES to receive appointment replies, stores inbound messages in S3, and invokes Lambda to update patient records (with appropriate data protection measures).
- A media company sends subscription newsletters using SES configuration sets to track delivery and engagement events for downstream processing.
- A SaaS provider issues verification and welcome emails through SES and uses dedicated IP pools to separate high-volume marketing traffic from transactional messages.

## 🎓 AWS Exam Clues

- Choose SES when the requirement is managed outbound or inbound email with SMTP or API access and identity verification.
- Consider identity verification, DKIM/SPF DNS changes, and suppression list handling when designing email workflows with SES.
- Use SES receipt rules and S3/Lambda integration when inbound email needs automated processing or archival.
- Select dedicated IPs or IP pools in designs where sending reputation separation and control are required.
- Expect event publishing (delivery, bounce, complaint) to be consumed by CloudWatch, SNS, Lambda, or downstream analytics for operational monitoring.

## 📝 Quick Revision

> Amazon Simple Email Service is a managed SMTP/API email platform for sending and receiving mail with identity verification and event tracking. Use it for transactional and programmatic email where you control identities, DNS records, and application-level handling; plan for deliverability, bounce/complaint workflows, and monitoring integrations.

## 🏷 Keywords

`SMTP endpoint` • `SendEmail API` • `SendRawEmail` • `DKIM` • `SPF` • `MX records` • `Receipt rules` • `Configuration sets` • `Dedicated IP` • `Suppression list` • `Bounce handling` • `Deliverability dashboard`
