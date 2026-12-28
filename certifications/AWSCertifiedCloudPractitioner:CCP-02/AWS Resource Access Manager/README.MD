# AWS Resource Access Manager

`AWS Resource Access Manager (AWS RAM) is a service that lets you securely share specific AWS resources across AWS accounts and with your organization or organizational units. It centralizes resource sharing so you do not need to duplicate infrastructure in every account. It fits into multi-account architectures where governance teams manage shared resources and other accounts consume them.`

## 🗂 Resource Category

Management and Governance • Security, Identity, and Compliance

## 🧠 Exam Memory Hook

> **Think: "Share AWS resources across accounts without copying them = AWS Resource Access Manager"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and secures the AWS RAM control plane, including its APIs, consoles, and backend infrastructure. AWS manages the storage of resource share metadata and enforces sharing policies at the service integration points when you accept or modify shares. AWS patches and maintains the underlying servers, networking, and service software that runs AWS RAM and its integration with AWS Organizations and supported resource types.

**Customer responsibilities:** The customer decides which resources to share, with whom to share them, and which permissions to grant through resource shares. The customer configures and maintains AWS Identity and Access Management (IAM) policies, AWS Organizations structure, and service-level settings for the resources being shared. The customer monitors usage, audit logs (for example with AWS CloudTrail), compliance with organizational policies, and revokes or updates shares as business needs change. The customer remains responsible for securing and managing the underlying shared resources themselves, such as subnets, Route 53 Resolver rules, or License Manager configurations.

**Patching responsibilities:** AWS patches the physical infrastructure, network, and managed service software that provides AWS RAM. Because AWS RAM is a fully managed control-plane service, there is no customer-managed operating system or runtime to patch within AWS RAM itself. For the underlying shared resources, AWS and the customer follow the shared responsibility model for each resource type: for example, AWS patches the infrastructure for Amazon VPC while the customer manages configuration such as route tables and security groups. The customer patches any guest operating systems, applications, and dependencies that run on resources accessed via a share, such as Amazon EC2 instances or Amazon RDS databases in shared subnets.

## 🎯 Commonly Used With

- AWS Organizations
- Amazon VPC
- AWS Identity and Access Management
- Amazon Route 53
- AWS License Manager

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    O["AWS Organizations (management account)"]
    A1["Member Account A"]
    A2["Member Account B"]
    RAM["AWS Resource Access Manager"]
    VPC["Amazon VPC (shared subnets)"]
    R53R["Amazon Route 53 Resolver rules"]

    O --> RAM
    RAM --> VPC
    RAM --> R53R
    RAM --> A1
    RAM --> A2
    A1 --> VPC
    A2 --> VPC

    note["A central account uses AWS RAM to share network resources with other accounts, which then deploy their workloads into the shared infrastructure."]
```

## 💡 Top 5 Features

- Lets you share supported AWS resources across AWS accounts and within an AWS Organization without copying or recreating them.
- Supports sharing at the organization, organizational unit, or individual account level, aligning with multi-account governance models.
- Provides resource share invitations and acceptance workflows so that receiving accounts explicitly accept or decline shared resources when required.
- Integrates with AWS Identity and Access Management and AWS Organizations to help control which principals and accounts can create or use resource shares.
- Allows central teams to own and manage shared infrastructure resources, such as VPC subnets or Route 53 Resolver rules, while application teams consume them from their own accounts.

## ✅ Top 5 Use Cases

- Central networking teams share VPC subnets and Route 53 Resolver rules with application accounts so workloads use a standardized network design.
- A security team shares AWS Firewall Manager or related network resources so multiple accounts consume consistent security controls from centrally managed infrastructure.
- License administrators share license configurations created in AWS License Manager with multiple accounts to track and control software license usage centrally.
- A platform team shares Transit Gateway attachments or related network resources so that many accounts can connect through a common hub-and-spoke design, when supported via integrations.
- An organization with separate dev, test, and production accounts shares specific infrastructure resources so each environment uses consistent foundational components while keeping workloads isolated.

## 🏗 Architecture Placement

AWS Resource Access Manager sits at the account and organization management layer and controls which AWS resources are shared across accounts or organizational units. It is typically used by a central platform, networking, or security team in a designated account that owns shared resources. Other accounts access the shared resources through their usual service APIs, such as launching workloads into shared VPC subnets or using shared DNS rules, after accepting the resource share. AWS RAM itself does not carry application traffic; it governs access relationships between accounts and the underlying services that do.

## 🌍 5 Real-World Examples

- A financial services company uses AWS RAM to share standardized VPC subnets and DNS resolver rules from a central networking account to dozens of application accounts, simplifying compliance reviews.
- A healthcare provider uses AWS RAM with AWS License Manager to share license configurations across multiple accounts so different departments stay within licensed limits for commercial software.
- A retail organization uses AWS RAM to let multiple e-commerce accounts consume shared network infrastructure while keeping billing and access control for each application separated by account.
- A telecommunications provider uses AWS RAM to share centralized DNS resolver rules so operational tooling in various accounts can consistently resolve on-premises and internal service domains.
- An education technology company uses AWS RAM so platform engineers manage a core network account while product teams deploy workloads in separate accounts using the shared infrastructure.

## 🎓 AWS Exam Clues

- Requirement mentions sharing AWS resources across multiple AWS accounts or organizational units without duplicating infrastructure.
- Scenario describes a central infrastructure or networking account that provides shared VPC components to many application accounts.
- Question refers to integrating with AWS Organizations for organization-wide resource sharing governance rather than per-account setup.
- Need is to keep workloads and billing isolated per account while using common network or license management resources centrally.
- Wording highlights cross-account resource access management, not identity federation or role assumption, distinguishing it from IAM and AWS Single Sign-On related options.

## 📝 Quick Revision

> AWS Resource Access Manager lets you securely share supported AWS resources across AWS accounts and your AWS Organization without copying them. Use it in multi-account architectures where a central team owns infrastructure and other accounts consume it. For exams, focus on cross-account resource sharing, ties to AWS Organizations and IAM, and that costs are driven by the underlying shared services, not by AWS RAM itself.

## 🏷 Keywords

`cross-account sharing` • `AWS Organizations integration` • `resource share` • `shared VPC subnets` • `Route 53 Resolver rules` • `centralized infrastructure` • `member accounts` • `management account` • `share invitations` • `organizational units` • `governance` • `multi-account architecture`
