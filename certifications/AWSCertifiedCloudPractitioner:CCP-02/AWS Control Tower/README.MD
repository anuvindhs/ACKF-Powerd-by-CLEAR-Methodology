# AWS Control Tower

`AWS Control Tower is a managed service that helps you set up and govern a secure, multi-account AWS environment based on AWS best practices. It automates creation of a landing zone using multiple AWS accounts, shared security services, and standardized configurations. It provides centralized governance through guardrails, blueprints, and visibility across accounts.`

## 🗂 Resource Category

Management and Governance • Security, Identity, and Compliance

## 🧠 Exam Memory Hook

> **Think: "Multi-account landing zone + automated best-practice governance = AWS Control Tower"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS designs, operates, and patches the AWS Control Tower service itself, including its control plane, automation workflows, and prebuilt blueprints and guardrails. AWS maintains the underlying infrastructure that provisions and configures AWS Organizations, shared services accounts, and integrated services that Control Tower calls on your behalf. AWS provides and updates the set of available guardrails and landing zone versions, and manages the service integrations required for Control Tower to orchestrate changes safely.

**Customer responsibilities:** The customer decides the overall multi-account structure, naming, and purpose of accounts created through AWS Control Tower. The customer enables or disables guardrails, reviews and remediates guardrail violations, and configures the policies, security controls, and network designs inside each account. The customer is responsible for IAM design, data protection, workload configuration, monitoring and logging policies, and day‑to‑day operations of resources in each AWS account. The customer also manages change control for updating the landing zone configuration and must verify that changes align with organizational policies and compliance requirements.

**Patching responsibilities:** AWS patches the physical infrastructure, networking, and service platform on which AWS Control Tower runs, including its orchestration engine and integrations. AWS also patches the managed components of integrated services that it directly provisions as part of the Control Tower service, according to those services’ shared responsibility models. The customer is responsible for patching operating systems, runtimes, container images, libraries, and applications deployed inside accounts managed by Control Tower, as well as any custom security tools or shared services they install. Patching is not directly performed by Control Tower; instead, it governs the environment in which other tools such as AWS Systems Manager or third‑party solutions can be used for patching.

## 🎯 Commonly Used With

- AWS Organizations
- AWS Single Sign-On
- AWS CloudTrail
- AWS Config
- AWS Service Catalog

---

## 🏗 Typical Architecture

```mermaid
flowchart TD
    O["AWS Organizations (management account)"]
    CT["AWS Control Tower (landing zone governance)"]
    SA["Shared services account"]
    LA["Log archive account"]
    WA1["Workload account A"]
    WA2["Workload account B"]
    IDP["Corporate identity provider / AWS IAM Identity Center"]
    SEC["Security team"]
    OPS["Operations team"]

    O --> CT
    CT --> SA
    CT --> LA
    CT --> WA1
    CT --> WA2

    SEC --> CT
    OPS --> CT
    IDP --> O
    IDP --> WA1
    IDP --> WA2

    subgraph Accounts
        SA
        LA
        WA1
        WA2
    end

    WA1 --> LA
    WA2 --> LA
```

## 💡 Top 5 Features

- Provides an automated landing zone that creates a preconfigured multi-account environment aligned with AWS best practices.
- Offers guardrails that use AWS Organizations and AWS Config to enforce or detect policy and security controls across accounts.
- Includes account factory capabilities to create new accounts with standardized blueprints and configurations.
- Gives centralized visibility into account compliance status and guardrail violations through a unified dashboard.
- Supports lifecycle management of the landing zone, allowing you to update configurations and extend governance over time.

## ✅ Top 5 Use Cases

- Setting up a new multi-account AWS environment quickly with a prescriptive, best-practice baseline for security and governance.
- Standardizing how new AWS accounts are created so that all teams start with required security, logging, and network settings.
- Applying organization-wide preventive and detective controls to help meet regulatory or internal compliance requirements across many accounts.
- Providing central security and cloud platform teams with a single place to view governance status and policy drift across the organization.
- Onboarding new business units or projects to AWS while ensuring they follow consistent guardrails without manual, per-account configuration.

## 🏗 Architecture Placement

AWS Control Tower operates at the organization and account-management layer on top of AWS Organizations, orchestrating the creation and configuration of multiple AWS accounts. Administrators interact with it through the AWS Management Console or APIs to define landing zone settings, account blueprints, and guardrails. It, in turn, configures underlying services in each account, such as logging, security controls, and governance tools that then interact with workloads. Application traffic does not flow through Control Tower; instead it governs the environment in which application VPCs, compute, and data services run.

## 🌍 5 Real-World Examples

- A financial services company uses AWS Control Tower to roll out a governed landing zone so new trading and analytics teams receive pre-hardened AWS accounts with centralized logging.
- A healthcare provider adopts AWS Control Tower to enforce baseline security guardrails across clinical, research, and corporate accounts to help support compliance objectives.
- A retail organization uses AWS Control Tower’s account factory to rapidly provision standardized sandbox and production accounts for multiple product teams while keeping central oversight.
- A public sector agency configures AWS Control Tower to separate development, test, and production workloads into different accounts with consistent security and monitoring settings.
- A technology startup grows into multiple business units and uses AWS Control Tower to formalize their multi-account structure, centralize security controls, and reduce manual setup work.

## 🎓 AWS Exam Clues

- Scenario mentions quickly setting up a secure, multi-account AWS environment following AWS best practices and governance.
- Requirement focuses on enforcing guardrails or controls across many AWS accounts using AWS Organizations and AWS Config in a coordinated way.
- Question refers to a landing zone or standardized blueprint for account creation managed from a central console.
- Need is for centralized visibility into compliance status and policy violations across multiple AWS accounts in an organization.
- Scenario asks how a cloud platform team can centrally define and roll out governance to new and existing AWS accounts with minimal custom automation.

## 📝 Quick Revision

> AWS Control Tower is a managed service that sets up and governs a secure, multi-account AWS landing zone based on AWS best practices. Use it when you need standardized account creation, central guardrails, and organization-wide governance without building custom automation from scratch. Costs are mainly driven by the underlying services it provisions in your accounts, while Control Tower itself focuses on orchestration and governance.

## 🏷 Keywords

`landing zone` • `multi-account` • `guardrails` • `account factory` • `governed accounts` • `central governance` • `AWS best practices` • `organization-wide controls` • `log archive account` • `shared services account` • `governance dashboard` • `policy enforcement`
