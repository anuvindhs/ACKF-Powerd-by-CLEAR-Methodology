# AWS Control Tower

`AWS Control Tower is a managed service that automates the setup and governance of a multi-account AWS landing zone using prescriptive blueprints and guardrails. It operates at the organization level to provision accounts, apply baseline configurations, and provide compliance visibility. It typically fits where organisations need a standardized, centrally governed multi-account environment during cloud adoption or ongoing operations.`

## 🗂 Resource Category

Management and Governance • Security, Identity, and Compliance

## 🧠 Exam Memory Hook

> **Think: "Multi-account governance + preconfigured guardrails + organization-level = AWS Control Tower"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS operates and maintains the AWS Control Tower service platform and its management control plane, including the underlying AWS infrastructure and the Control Tower console and APIs; AWS is responsible for patching the physical infrastructure and the Control Tower service platform. AWS also provides the prepackaged landing zone blueprints and the service integration points used to implement guardrails, but integrated services (for example AWS Config or AWS Organizations) remain separate services with their own responsibilities. AWS secures the Control Tower service infrastructure and the service control plane.

**Customer responsibilities:** The customer configures landing zone parameters, organizational units, account structure, selects and configures available guardrails, and operates resources inside provisioned accounts. The customer manages identities, access policies, account-level resource configuration, data, and any automation that interacts with accounts; they must monitor compliance, respond to detected violations, and maintain resources within member accounts.

**Patching responsibilities:** AWS patches the physical infrastructure and the Control Tower service platform; AWS patches managed control plane components. The customer patches guest operating systems, application runtimes, libraries, dependencies, and applications deployed in provisioned accounts. For compute resources such as Amazon EC2, AWS patches the underlying physical infrastructure and hypervisor while the customer patches the guest OS and installed software. If customer-managed worker nodes or other customer-managed compute models are used, those remain the customer's patching responsibility.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    Admin["Administrator"]
    CT["AWS Control Tower"]
    ORG["AWS Organizations"]
    ACCT["Provisioned accounts"]
    CONFIG["AWS Config (guardrails)"]
    LOG["Central logging (CloudTrail/S3)"]
    Admin --> CT
    CT --> ORG
    ORG --> ACCT
    CT --> CONFIG
    CT --> LOG
```

## 💡 Top 5 Features

- Automated landing zone deployment that configures a multi-account baseline and organizational units.
- Account Factory for templated account provisioning with standardized baseline settings.
- Prepackaged preventive and detective guardrails to enforce governance across accounts.
- Centralized audit and logging configuration for new accounts to collect CloudTrail and log data to a designated account.
- A compliance dashboard that provides visibility into guardrail and account compliance status.

## ✅ Top 5 Use Cases

- Establishing a standardized multi-account baseline for a new cloud adoption programme to accelerate secure account provisioning.
- Providing an approved account provisioning workflow for platform teams to request and receive new AWS accounts with corporate defaults.
- Enforcing organization-wide preventive and detective governance policies during developer onboarding across many accounts.
- Centralizing audit and logging configuration for compliance or security teams to simplify log collection from new accounts.
- Accelerating cloud migration waves by provisioning target accounts with predefined guardrails and baseline configurations.

## 🏗 Architecture Placement

AWS Control Tower is an organization-level governance and automation service that is configured by administrators and operates against an AWS Organizations root. It receives administrative requests via the console or APIs to provision accounts and apply guardrails, and it configures centralized logging and compliance visibility that integrates with other services. Control Tower typically invokes or configures other AWS services to implement guardrails and account baselines and does not replace those services.

## 🎯 Commonly Used With

```
- AWS Organizations
- AWS Config
- AWS Service Catalog
- AWS CloudTrail
- AWS IAM Identity Center
```

## 🌍 5 Real-World Examples

- A financial-services team uses Control Tower to provision segregated accounts for development, testing, and production while applying mandatory detective guardrails for auditing.
- A healthcare organisation uses Control Tower to create standardized accounts with centralized logging and baseline controls to support compliance reviews.
- A retail platform team uses Control Tower Account Factory to provision new project accounts quickly with approved security baselines to accelerate feature development.
- A government IT department uses Control Tower to enforce organization-wide preventive guardrails and centralize audit data into a designated logging account.
- A technology company uses Control Tower to standardize multi-account structure and provide a self-service pathway for product teams to request new accounts.

## 🎓 AWS Exam Clues

- Choose Control Tower when the requirement is organization-level multi-account governance with prebuilt guardrails and account provisioning.
- If exam wording highlights Account Factory or landing zone automation with prepackaged guardrails, consider Control Tower.
- If the scenario requires highly custom or nonstandard automation, examine using AWS Organizations plus custom automation instead of Control Tower.
- Control Tower is presented when centralised logging, a compliance dashboard, and prescriptive guardrails are required across many accounts.
- When questions note that administrators must provision accounts with standardized baselines and governance, Control Tower is a candidate.

## 📝 Quick Revision

> AWS Control Tower automates creation and governance of a multi-account landing zone with Account Factory and prepackaged guardrails. Use it when you need a prescriptive, organization-level baseline and centralized compliance visibility; consider integration limits, required AWS Organizations control, and whether custom governance requires additional automation.

## 🏷 Keywords

`Landing zone` • `Account Factory` • `Guardrails` • `Organizational Units` • `Centralized logging` • `Compliance dashboard` • `Account provisioning` • `Preventive guardrails` • `Detective guardrails` • `Baseline configuration` • `Audit account` • `Organization-level governance`
