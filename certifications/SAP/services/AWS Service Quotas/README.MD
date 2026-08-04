# AWS Service Quotas

`AWS Service Quotas provides a central view of service quotas (limits) for AWS services and a programmatic and console-based way to request quota increases. It exposes quota metadata and the current applied values for supported services and quotas. It normally sits in the management plane to support administrators and automation that must validate or change service limits before provisioning or scaling resources.`

## 🗂 Resource Category

Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Centralized limits view + request increases = AWS Service Quotas"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and maintains the Service Quotas control plane and service platform, including the underlying physical infrastructure and managed runtime that runs the console, APIs, and background processing. AWS secures, patches, and monitors the infrastructure that hosts the Service Quotas service. AWS exposes APIs, console UI, and service metadata but does not manage customers' resource configurations or quota-aware automation inside customer accounts.

**Customer responsibilities:** The customer configures access control (IAM policies), views and interprets quota values, requests quota increases where needed, and integrates quota checks into deployment or autoscaling automation. The customer is responsible for monitoring quota usage in their accounts and regions, invoking quota increase requests, and maintaining any automation that calls the Service Quotas API or responds to quota-related CloudWatch metrics or alerts.

**Patching responsibilities:** AWS patches and maintains the underlying physical infrastructure, hypervisor, operating system, and managed runtime that host the Service Quotas control plane. The customer has no patching responsibility for the Service Quotas platform itself, but is responsible for patching any customer-managed software that queries Service Quotas (for example automation scripts or applications), including their OS, runtimes, libraries, and application dependencies.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Administrator or Automation"]
    SQ["AWS Service Quotas"]
    SVC["AWS Service (e.g., Amazon EC2)"]
    SUP["AWS Support"]
    CW["Amazon CloudWatch"]
    U --> SQ
    SQ --> SVC
    SQ --> SUP
    SQ --> CW
```

## 💡 Top 5 Features

- Centralized dashboard and API to view service quota metadata and current applied values for supported AWS services.
- API and console operations to submit quota increase requests for quotas that are adjustable.
- Displays whether a quota is adjustable or fixed so administrators can determine if a request can be made.
- Integrates with AWS Support when a quota increase requires support case handling.
- Provides quota metadata that can be consumed by automation to validate limits before provisioning resources.

## ✅ Top 5 Use Cases

- Validate account and region quotas programmatically before automated provisioning or CI/CD deployments.
- Request and track quota increases for production scaling of compute, networking, or other service resources.
- Integrate quota checks into autoscaling or capacity planning tools to avoid provisioning failures due to limits.
- Provide governance and reporting of applied service limits across accounts for platform or operations teams.
- Trigger alerts or workflow actions when quota metadata or published quota metrics indicate a risk of exhaustion.

## 🏗 Architecture Placement

AWS Service Quotas operates in the management plane and is used by administrators, platform automation, and CI/CD pipelines to read and request changes to service limits for an account and region where applicable. Requests originate from the AWS Management Console, CLI, SDKs, or automation and may result in interactions with AWS Support or changes applied to the target AWS service. It normally exposes quota metadata and request endpoints rather than handling resource traffic, and it is used alongside monitoring and governance services.

## 🎯 Commonly Used With

```
- Amazon CloudWatch
- AWS Identity and Access Management
- AWS Organizations
- AWS Support
- AWS CloudTrail
```

## 🌍 5 Real-World Examples

- A banking operations team queries quotas for Amazon EC2 vCPUs before launching a high-frequency trading test environment to ensure capacity is available.
- A healthcare platform automates checks of RDS instance quotas before scheduled batch provisioning to avoid deployment failures during peak operations.
- An e-commerce platform requests quota increases for networking or NAT gateway resources ahead of Black Friday capacity runs to ensure scaling headroom.
- A telecommunications team includes Service Quotas checks in CI/CD pipelines to prevent infrastructure-as-code from failing due to default account limits.
- An education technology provider audits applied quotas across multiple accounts to plan capacity and open support cases for constrained resources.

## 🎓 AWS Exam Clues

- Use Service Quotas when you need a central, account-level view of service limits and the ability to request increases.
- Integrate Service Quotas into automation when deployments must validate limits before provisioning resources.
- Some quotas are adjustable and some are not, so check the quota's attributes before planning capacity changes.
- Quota increase requests may interact with AWS Support depending on the service and the type of quota.
- Control access to quota operations using IAM because quota viewing and request capabilities should be restricted.

## 📝 Quick Revision

> AWS Service Quotas provides a central way to view and request changes to service limits using the console or API. Use it when deployments or scaling require validation of limits, and remember that some quotas are not adjustable and some increase requests may involve AWS Support.

## 🏷 Keywords

`quota` • `limit` • `adjustable quota` • `default quota` • `applied quota` • `quota increase` • `quota API` • `quota request` • `quota metadata` • `quota history` • `quota metrics` • `account-level quota`
