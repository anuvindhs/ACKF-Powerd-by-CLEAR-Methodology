# AWS License Manager

`AWS License Manager is a managed service that centralises tracking, configuration, and enforcement of software licenses across AWS accounts and supported on-premises environments. It provides a control plane for creating license configurations, applying license rules, and reporting consumption, and it integrates with other AWS services for discovery and auditing. It normally fits in the management layer of an AWS architecture to help operations and compliance teams control license usage.`

## 🗂 Resource Category

Management and Governance • Security, Identity, and Compliance

## 🧠 Exam Memory Hook

> **Think: "Central license inventory + policy enforcement + cross-account sharing = AWS License Manager"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and patches the License Manager control plane, underlying service platform, APIs, and the physical infrastructure that hosts the service. AWS secures the managed service platform and maintains service availability and platform-level logging, and provides integration points (APIs, console, and event hooks) used by customers. AWS does not manage customer license data, customer policies, or the software installed inside customer compute resources.

**Customer responsibilities:** The customer configures license configurations and rules, applies them to resources, provides license metadata or brings-your-own-license (BYOL) information, and configures cross-account sharing through AWS Organizations when required. The customer secures IAM permissions that control who can create or modify license rules, tags and resource inventory used for license tracking, monitors usage and audit logs, and reconciles reported consumption with vendor agreements. The customer is responsible for discovering software on their resources (for example by configuring AWS Systems Manager inventory) and for any remediation or remediation automation.

**Patching responsibilities:** AWS patches and maintains the physical infrastructure and the managed License Manager control plane and runtime. For compute resources that License Manager inventories or enforces rules on (for example Amazon EC2), the customer patches the guest operating system, installed runtimes, libraries, dependencies, and customer applications. The customer is also responsible for patching any on-premises inventory agents or management tooling they deploy. AWS is responsible for patching the managed service platform; guest OS and application patching remain the customer's responsibility.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    Admin["Administrator"]
    Org["AWS Organizations"]
    LM["AWS License Manager"]
    SSM["AWS Systems Manager"]
    EC2["Amazon EC2 instances"]
    CT["AWS CloudTrail"]
    Admin --> LM
    Org --> LM
    LM --> SSM
    SSM --> EC2
    LM --> CT
    EC2 --> CT
```

## 💡 Top 5 Features

- Centralised license configurations and rules to model vendor licensing requirements and entitlements.
- Policy enforcement and tracking of license consumption across accounts when configurations are applied.
- Integration with AWS Organizations to share license configurations across multiple AWS accounts.
- Can use AWS Systems Manager inventory to discover installed software for reporting and reconciliation.
- Audit and operational visibility through API, console, and integration with AWS CloudTrail for logging.

## ✅ Top 5 Use Cases

- Managing BYOL (bring-your-own-license) scenarios for software running on EC2 instances and ensuring usage is tracked.
- Enforcing vendor-specific licensing rules across multiple AWS accounts using shared license configurations.
- Collecting license consumption data to support compliance audits and internal reporting workflows.
- Automating license configuration distribution across organizational units using AWS Organizations integration.
- Reconciling discovered software inventory with purchased entitlements to identify potential over- or under-usage.

## 🏗 Architecture Placement

AWS License Manager sits in the management and governance layer and is configured by administrators through the AWS console or APIs; it receives inventory or discovery data (commonly from AWS Systems Manager) and stores license configurations that can be applied to resources. It typically connects to compute resources such as Amazon EC2 for consumption tracking and integrates with AWS Organizations for cross-account sharing and with AWS CloudTrail for audit logs. Requests originate from administrators, Systems Manager inventory jobs, and AWS APIs when license checks or reporting are performed.

## 🎯 Commonly Used With

```
- Amazon EC2
- AWS Systems Manager
- AWS Organizations
- AWS Identity and Access Management
- AWS CloudTrail
```

## 🌍 5 Real-World Examples

- A financial services operations team uses License Manager to track SQL Server licenses deployed on EC2 for audit reporting and to ensure compliance with vendor rules.
- A healthcare provider uses License Manager together with Systems Manager inventory to reconcile Windows Server license consumption across accounts before a compliance review.
- A retail company applies shared license configurations through AWS Organizations to enforce a BYOL policy for a commercial analytics package deployed on EC2 instances.
- A government IT team records license configuration changes and usage events in CloudTrail to support procurement and audit trails.
- A technology platform team uses License Manager to centralise license metadata and to generate reports that inform contract renewals with software vendors.

## 🎓 AWS Exam Clues

- Use when you need a central inventory and policy layer for software licenses across AWS accounts.
- Choose License Manager when enforcing BYOL policies or vendor-specific rule enforcement on AWS resources.
- Consider integration with AWS Systems Manager for discovery of installed software before relying on consumption reports.
- Use AWS Organizations integration when license rules must be consistently applied across multiple accounts.
- Expect to use CloudTrail and IAM for auditing and restricting who can modify license configurations.

## 📝 Quick Revision

> AWS License Manager centralises license configuration, tracking, and enforcement across accounts and supported environments. Use it for BYOL management, policy enforcement, and audit reporting, and remember it relies on accurate discovery (for example Systems Manager) and correct IAM controls for secure operation.

## 🏷 Keywords

`license configurations` • `bring-your-own-license` • `BYOL` • `license inventory` • `license consumption` • `AWS Organizations integration` • `Systems Manager inventory` • `license enforcement` • `cross-account sharing` • `audit logging` • `CloudTrail` • `software discovery`
