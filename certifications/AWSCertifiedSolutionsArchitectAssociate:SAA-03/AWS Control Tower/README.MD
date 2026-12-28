# AWS Control Tower

`AWS Control Tower is a managed service that sets up and governs a secure multi-account AWS landing zone based on AWS best practices. It automates creation of new accounts, guardrails, and central logging across an AWS organization. It is typically used as the starting point for enterprise or multi-team AWS environments that need consistent governance and controls.`

## 🗂 Resource Category

Management and Governance • Security, Identity, and Compliance

## 🧠 Exam Memory Hook

> **Think: "Multi-account landing zone + prebuilt governance guardrails = AWS Control Tower"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and patches the underlying AWS Control Tower service, including its control plane, APIs, and integrations with AWS Organizations and other supporting services. AWS manages the infrastructure that hosts the orchestration workflows, blueprints, and the reference landing zone configuration used by Control Tower. AWS secures and maintains the availability of the managed platform components that perform automated account provisioning and guardrail orchestration.

**Customer responsibilities:** The customer designs the overall organization structure, chooses guardrails, and configures organizational units, identity settings, and logging destinations. The customer decides which accounts to create and enrol, how workloads are deployed in those accounts, and which additional security and compliance requirements to implement. The customer must monitor guardrail findings, remediate non-compliance, manage access permissions, and configure and secure all resources inside member accounts created or governed by Control Tower.

**Patching responsibilities:** AWS patches the physical infrastructure, hypervisors, and managed platform components that run AWS Control Tower and its orchestration logic. The customer is responsible for patching guest operating systems, runtimes, applications, and dependencies inside provisioned member accounts, including Amazon EC2 instances, containers, and databases. Patching of other managed services used in the landing zone (such as AWS Config rules and AWS CloudTrail configuration) follows each service’s shared responsibility model, with AWS patching the service platform and the customer managing configuration and any customer-deployed code or resources.

## 🎯 Commonly Used With

- AWS Organizations
- AWS Identity and Access Management
- AWS CloudTrail
- AWS Config
- Amazon CloudWatch

---

## 🏗 Typical Architecture

```mermaid
flowchart TD
    U["Central cloud team"]
    CT["AWS Control Tower"]
    ORG["AWS Organizations (management account)"]
    OU1["Workloads OU"]
    OU2["Security OU"]
    ACC1["Member account (dev)"]
    ACC2["Member account (prod)"]
    LOG["Central logging account"]
    SEC["Security tooling account"]
    CT --> ORG
    ORG --> OU1
    ORG --> OU2
    OU1 --> ACC1
    OU1 --> ACC2
    OU2 --> LOG
    OU2 --> SEC
    CT --> LOG
    CT --> SEC
    DEVTEAM["Dev team"] --> ACC1
    PRODTEAM["Ops team"] --> ACC2
    SECOPS["Security team"] --> SEC
    NOTE["Guardrails via AWS Config, AWS CloudTrail, and IAM policies"]
    CT --> NOTE
```

## 💡 Top 5 Features

- Automated landing zone setup that provisions a multi-account baseline with logging, security, and networking patterns for organizations starting or standardizing on AWS.
- Blueprint-based account provisioning that lets you create new accounts consistently with preconfigured security, logging, and guardrails.
- Predefined preventive and detective guardrails that use underlying services like AWS Config and AWS Organizations to enforce or monitor policies across accounts.
- Centralized visibility of guardrail compliance status across organizational units and accounts through a consolidated dashboard.
- Account enrollment workflows that can bring existing accounts under Control Tower governance with standardized controls where supported.

## ✅ Top 5 Use Cases

- Establishing a new enterprise AWS environment that needs a secure, governed multi-account landing zone with minimal custom automation at the start.
- Standardizing how development, test, and production accounts are created and configured for multiple teams in a large organization.
- Rolling out consistent security and compliance guardrails across business units that each use their own AWS accounts.
- Onboarding new projects or teams quickly by delegating account requests to a defined workflow instead of manual, one-off account configuration.
- Providing a central cloud platform function with a managed way to view and manage guardrail compliance across many AWS accounts.

## 🏗 Architecture Placement

AWS Control Tower operates at the organization and account level as an orchestration and governance layer on top of AWS Organizations and related services. Platform or cloud foundation teams interact with it from the management account to define organizational units, guardrails, and landing zone settings. It then provisions and configures member accounts, central logging, and security tooling accounts that host workloads and controls. Other AWS services and workloads run inside those governed accounts and are affected by the controls and configuration that Control Tower applies.

## 🌍 5 Real-World Examples

- A financial services platform team uses AWS Control Tower to build a standardized landing zone so each product line gets its own governed dev, test, and prod accounts.
- A healthcare organization adopts AWS Control Tower to enforce central logging and basic guardrails when new research teams request AWS accounts for data analysis.
- A retail company uses AWS Control Tower to create separate accounts for e-commerce, analytics, and back-office systems while applying shared security controls across them.
- A public sector department sets up AWS Control Tower to ensure all project accounts have baseline monitoring, logging, and mandatory preventive policies aligned with internal standards.
- A technology startup that is rapidly growing uses AWS Control Tower to organize multiple teams into separate accounts while keeping security and governance centrally managed.

## 🎓 AWS Exam Clues

- Requirement mentions setting up a secure multi-account landing zone with AWS best practices and guardrails out of the box.
- Scenario describes a central cloud team needing to standardize how new AWS accounts are created and governed across many business units.
- Question emphasizes organization-wide guardrails using AWS Organizations and AWS Config without building custom automation from scratch.
- Workload context is about foundational governance and account structure rather than individual workload deployment in a single account.
- Comparison with custom AWS Organizations plus AWS Config asks for the lowest effort way to adopt an AWS-recommended landing zone baseline.

## 📝 Quick Revision

> AWS Control Tower provides an opinionated, managed landing zone for multi-account AWS environments with automated account provisioning and guardrails. Use it when you need a standardized, centrally governed foundation rather than building custom multi-account tooling. Consider how its opinionated design, supported regions and features, and interaction with existing AWS Organizations structures affect long-term flexibility and governance models.

## 🏷 Keywords

`landing zone` • `multi-account` • `organizational units` • `guardrails` • `account provisioning` • `management account` • `governed accounts` • `central logging account` • `security tooling account` • `AWS best practices` • `organization-wide governance` • `account enrollment`
