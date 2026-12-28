# AWS Organizations

`AWS Organizations is an account management service for centrally governing and grouping multiple AWS accounts. It lets you create organizational units, apply policies, and consolidate billing across accounts. It typically sits above individual accounts to enforce organization-wide controls and guardrails.`

## 🗂 Resource Category

Management and Governance • Security, Identity, and Compliance

## 🧠 Exam Memory Hook

> **Think: "Multiple AWS accounts + central governance and billing = AWS Organizations"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and secures the underlying AWS Organizations control plane, APIs, and related infrastructure that stores organization metadata and policies. AWS manages availability, scalability, and patching of the service backend and consoles. AWS also enforces organization policies as configured by the customer, such as service control policies and tagging policies, within the limits of the service design.

**Customer responsibilities:** The customer designs the multi-account structure, creates and organizes accounts and organizational units, and defines all policies such as service control policies and tagging policies. The customer configures invitations, delegated administrators, consolidation of billing, and relationships with integrated services like AWS Single Sign-On or AWS IAM Identity Center. The customer is responsible for access control (for example, IAM permissions to manage the organization), reviewing policy impact, monitoring activity using services like AWS CloudTrail and AWS Config, and ensuring that policies align with security, compliance, and business requirements.

**Patching responsibilities:** AWS patches the physical infrastructure, networking, and service software that powers AWS Organizations. There is no customer-managed operating system, runtime, or application component inside AWS Organizations, so there is no OS- or platform-level patching for the customer to perform. The customer remains responsible for keeping their IAM policies, organization structure, service control policies, and integrated account configurations up to date and aligned with current security and compliance requirements in each member account, including patching workloads that run in those accounts using appropriate services and processes.

## 🎯 Commonly Used With

- AWS Identity and Access Management
- AWS IAM Identity Center
- AWS Control Tower
- AWS CloudTrail
- AWS Config

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    OU["AWS Organizations (management account)"]
    OU1["Organizational Unit: Prod"]
    OU2["Organizational Unit: Dev/Test"]
    ACC1["Member Account: Production"]
    ACC2["Member Account: Dev"]
    ACC3["Member Account: Test"]
    SCP["Service Control Policies"]
    BILL["Consolidated Billing"]
    CLOUDTRAIL["AWS CloudTrail (per account)"]

    OU --> OU1
    OU --> OU2
    OU1 --> ACC1
    OU2 --> ACC2
    OU2 --> ACC3
    SCP --> OU1
    SCP --> OU2
    BILL --> ACC1
    BILL --> ACC2
    BILL --> ACC3
    ACC1 --> CLOUDTRAIL
    ACC2 --> CLOUDTRAIL
    ACC3 --> CLOUDTRAIL

AWS Organizations defines the hierarchy of accounts and OUs, attaches service control policies, and aggregates billing, while each account runs its own resources and logging.
```

## 💡 Top 5 Features

- Supports creating and managing multiple AWS accounts in a single organization with a defined hierarchy of organizational units.
- Provides service control policies to set permission guardrails across accounts and organizational units without modifying individual IAM policies.
- Offers consolidated billing and cost visibility across all member accounts under a single payer (management) account.
- Integrates with several AWS services for organization-wide configuration, such as centralized security controls and delegated administration.
- Supports tagging policies to help enforce consistent resource tags across accounts, improving cost allocation and governance.

## ✅ Top 5 Use Cases

- Implementing a multi-account strategy to separate production, development, and shared services with centralized governance.
- Enforcing organization-wide security guardrails using service control policies to restrict use of specific regions or services.
- Centralizing billing and cost analysis for multiple departments or business units while allowing each to have its own AWS account.
- Delegating administration of specific AWS services, such as security or logging, to specialized central teams while keeping account ownership distributed.
- Applying consistent tag standards across accounts to improve reporting, chargeback, and compliance tracking.

## 🏗 Architecture Placement

AWS Organizations operates at the organization level above individual AWS accounts, with a management account that creates and manages member accounts and organizational units. Requests typically come from administrators using the console, CLI, or API in the management account or delegated administrator accounts. It interacts with identity services like IAM and AWS IAM Identity Center, and with integrated services that can apply organization-wide settings, such as AWS Config or security services. It does not run inside a VPC and does not host application workloads; instead, it governs how accounts and their resources are structured and controlled.

## 🌍 5 Real-World Examples

- A financial services company uses AWS Organizations to separate trading, analytics, and corporate IT accounts while applying strict service control policies to production workloads.
- A healthcare provider creates separate accounts for each business unit and uses consolidated billing in AWS Organizations to manage enterprise-level spending visibility.
- A retail group uses AWS Organizations to create sandbox accounts for experimentation and restricts certain high-risk services in those accounts using service control policies.
- A telecommunications provider centralizes security operations by delegating administration of security services from the management account across all member accounts in the organization.
- An education institution uses AWS Organizations to provide separate accounts for research teams while enforcing tagging policies to track grant-related costs.

## 🎓 AWS Exam Clues

- Scenario mentions multiple AWS accounts that need central governance, policy control, or structural hierarchy.
- Requirement calls for organization-wide permission guardrails that limit what accounts can do without editing individual IAM policies.
- Use case describes consolidated billing or a single payer account for many AWS accounts within one organization.
- Question references organizational units, management accounts, or member accounts as part of a multi-account strategy.
- Need to delegate administration of an AWS service or apply consistent policies across many accounts from a central place.

## 📝 Quick Revision

> AWS Organizations is used to centrally manage and govern multiple AWS accounts with hierarchies, policies, and consolidated billing. Choose it when you need organization-wide guardrails, multi-account structure, or central cost visibility. Costs are primarily driven by the usage in member accounts, while Organizations itself is used as a governance and management layer.

## 🏷 Keywords

`multi-account` • `management account` • `member account` • `organizational unit` • `service control policy` • `SCP guardrails` • `consolidated billing` • `payer account` • `delegated administrator` • `tagging policies` • `central governance` • `organization-wide controls`
