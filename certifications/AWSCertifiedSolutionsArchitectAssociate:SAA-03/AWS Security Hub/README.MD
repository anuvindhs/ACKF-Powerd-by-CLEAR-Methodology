# AWS Security Hub

`AWS Security Hub is a security posture management service that aggregates and normalizes findings from multiple AWS security services and supported third-party tools. It provides a central view of security alerts and compliance status across AWS accounts and Regions. It can evaluate resources against security standards using automated checks and prioritized findings.`

## 🗂 Resource Category

Security, Identity, and Compliance • Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Centralized AWS security findings and standards checks = AWS Security Hub"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates, secures, and patches the underlying infrastructure, control plane, and managed data stores that power AWS Security Hub. AWS maintains the service APIs, consoles, ingestion pipelines, standards framework implementation, and built-in correlation and normalization logic. AWS secures the service endpoints and is responsible for durability and availability of the Security Hub service itself within the shared responsibility model.

**Customer responsibilities:** The customer enables AWS Security Hub in selected Regions and accounts, configures standards, controls, and integrations with other AWS and third-party services, and manages cross-account organization settings. The customer is responsible for interpreting findings, deciding on risk tolerance and remediation actions, and configuring automation through services such as AWS Lambda, AWS Systems Manager, or AWS Step Functions. The customer must configure IAM permissions, guardrails, and logging, as well as monitor dashboards and findings to ensure issues are triaged and resolved according to internal processes.

**Patching responsibilities:** AWS patches the physical infrastructure, hypervisors, and the managed platforms that host the Security Hub control plane and data processing components. There is no customer-managed operating system or runtime within Security Hub itself. The customer is responsible for patching and hardening any resources that generate findings, such as Amazon EC2 instances, container workloads, databases, or applications, using appropriate tools and processes. The customer also maintains and patches any remediation automation components they deploy, such as Lambda functions, Systems Manager documents, or custom applications that consume Security Hub findings.

## 🎯 Commonly Used With

- AWS Config
- Amazon GuardDuty
- Amazon Inspector
- AWS CloudTrail
- AWS Systems Manager

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    A["AWS Organizations (management account)"]
    SHM["AWS Security Hub (management account)"]
    SHA1["AWS Security Hub (member account 1)"]
    SHA2["AWS Security Hub (member account 2)"]
    GD1["Amazon GuardDuty (member 1)"]
    GD2["Amazon GuardDuty (member 2)"]
    INSP1["Amazon Inspector (member 1)"]
    CFG1["AWS Config (member 1)"]
    CT1["AWS CloudTrail (member 1)"]
    EVB["Amazon EventBridge"]
    LBD["AWS Lambda (remediation)"]
    OPS["Operations/Security team dashboards"]

    A --> SHM
    A --> SHA1
    A --> SHA2

    GD1 --> SHA1
    GD2 --> SHA2
    INSP1 --> SHA1
    CFG1 --> SHA1
    CT1 --> SHA1

    SHA1 --> SHM
    SHA2 --> SHM

    SHM --> EVB
    EVB --> LBD
    SHM --> OPS
```

## 💡 Top 5 Features

- Aggregates security findings from multiple AWS security services and supported partners into a single normalized findings format for centralized visibility.
- Supports automated security checks against security standards and best practices, such as common AWS security controls, to highlight misconfigurations and non-compliant resources.
- Provides cross-account and multi-Region views when integrated with AWS Organizations, helping central security teams see posture across many environments.
- Integrates with Amazon EventBridge so that findings can trigger near-real-time workflows, notifications, or custom remediation actions.
- Supports customizable insights and filtering so teams can prioritize findings based on attributes such as severity, resource type, or account.

## ✅ Top 5 Use Cases

- Centralizing security and compliance findings across many AWS accounts so a security operations team does not have to monitor multiple consoles individually.
- Detecting configuration drift from security baselines by enabling standards checks and using findings to drive remediation workstreams.
- Driving automated security workflows where high-severity findings from GuardDuty or Inspector are routed via EventBridge to Lambda or ticketing systems for follow-up.
- Providing a consistent security posture view to risk and compliance teams during audits by exporting and filtering findings across standards and accounts.
- Helping migrate from ad-hoc, per-service security views to an organization-wide continuous monitoring model that highlights misconfigurations and risky resources.

## 🏗 Architecture Placement

AWS Security Hub operates at the account and organization level as a regional service that ingests findings from integrated AWS security services and partners. Other services such as Amazon GuardDuty, Amazon Inspector, AWS Config, and AWS CloudTrail send or expose findings that Security Hub consumes. Security teams and automation tools then query or subscribe to Security Hub findings to drive investigation and remediation workflows. In multi-account setups, a designated Security Hub administrator account can collect and manage findings from member accounts for centralized operations.

## 🌍 5 Real-World Examples

- A financial services organization uses AWS Security Hub to aggregate GuardDuty, Inspector, and Config findings across regulated accounts, enabling a central security team to prioritize remediation for critical resources.
- A healthcare provider uses AWS Security Hub security standards to identify misconfigured storage or logging settings and then feeds prioritized findings into an internal ticketing system for compliance tracking.
- A retail company with separate development, testing, and production accounts uses Security Hub with AWS Organizations so their security operations center can monitor all environments from a single dashboard.
- A telecommunications provider integrates Security Hub with EventBridge and Lambda to automatically tag and quarantine certain resources when high-severity findings are detected, reducing manual triage work.
- A technology startup uses AWS Security Hub insights to create executive-level views of security posture trends over time, helping leadership understand residual risk in their cloud environment.

## 🎓 AWS Exam Clues

- Requirement for a single pane of glass for security findings from GuardDuty, Inspector, Config, and other security tools across multiple AWS accounts points to AWS Security Hub.
- A scenario describing automated checks against AWS security best practices or security standards with prioritized findings suggests using AWS Security Hub controls and standards.
- If the question asks for central security visibility while detection is already handled by services like GuardDuty or Inspector, Security Hub is typically the aggregation and posture service.
- When the requirement is to route security findings into automated remediation workflows using EventBridge and Lambda, Security Hub is a likely component in the design.
- If an organization wants an administrator account to centrally manage member account security posture using AWS Organizations integration, AWS Security Hub fits that requirement.

## 📝 Quick Revision

> AWS Security Hub is a managed security posture management service that aggregates, normalizes, and prioritizes findings from AWS and partner security tools. Use it when you need centralized visibility and automated checks against security standards across many accounts and Regions. Design considerations include configuring cross-account administration, integrating with EventBridge or ticketing tools for remediation, and understanding that it relies on other services to generate findings.

## 🏷 Keywords

`security posture management` • `findings aggregation` • `security standards` • `centralized dashboard` • `multi-account visibility` • `AWS Organizations integration` • `EventBridge integration` • `security insights` • `prioritized findings` • `security compliance checks` • `member accounts` • `administrator account`
