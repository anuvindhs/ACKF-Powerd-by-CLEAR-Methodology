# AWS Resource Access Manager

`AWS Resource Access Manager (AWS RAM) is a service that lets you securely share specific AWS resources with other AWS accounts, within your organization in AWS Organizations, or with IAM roles and users. It centralizes resource sharing so you do not need to duplicate resources in every account. It is typically used in multi-account architectures to share networking, security, and data-plane resources while keeping account-level isolation.`

## 🗂 Resource Category

Management and Governance • Security, Identity, and Compliance

## 🧠 Exam Memory Hook

> **Think: "Multi-account setup + share specific resources across accounts = AWS Resource Access Manager"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates, secures, and patches the underlying infrastructure and control plane that powers AWS RAM, including its APIs, consoles, and backend data stores. AWS manages integration of AWS RAM with other AWS services that support resource sharing, such as Amazon VPC subnets and Route 53 Resolver rules, at the service-platform level. AWS maintains the security of the AWS network and the physical facilities, as well as the IAM and AWS Organizations integration mechanisms that RAM relies on.

**Customer responsibilities:** The customer decides which supported resources to share, with which principals (accounts, organizational units, or IAM roles/users), and with what permissions. The customer is responsible for configuring AWS RAM resource shares, tags, and acceptance settings, and for ensuring least-privilege access and compliance with organizational security policies. The customer must monitor access, review shared-resource usage, and integrate logging and monitoring using services such as AWS CloudTrail and Amazon CloudWatch.

**Patching responsibilities:** AWS patches the physical infrastructure, network, and managed control-plane software that implements AWS RAM and its integrations with AWS services. There is no guest operating system or customer-managed runtime within AWS RAM for the customer to patch directly. The customer remains responsible for patching and maintaining any shared resources that run on customer-managed compute (such as EC2 instances in shared subnets) and any applications or configurations that consume shared resources, as well as for updating resource-based policies and access controls over time.

## 🎯 Commonly Used With

- AWS Organizations
- AWS Identity and Access Management
- Amazon VPC
- Amazon Route 53
- AWS CloudTrail

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    O["AWS Organizations (multi-account)"]
    A1["Account A (Network account)"]
    A2["Account B (App account)"]
    A3["Account C (Security tools)"]
    RAM["AWS Resource Access Manager (RAM)"]
    VPCN["Amazon VPC (shared subnets)"]
    R53["Amazon Route 53 Resolver rules"]
    LOGS["AWS CloudTrail (logging)"]
    APPB["Workloads in Account B"]
    APPC["Workloads in Account C"]

    O --> A1
    O --> A2
    O --> A3

    A1 --> VPCN
    A1 --> R53
    A1 --> RAM

    RAM --> A2
    RAM --> A3

    A2 --> APPB
    A3 --> APPC

    A2 --> VPCN
    A3 --> VPCN

    A2 --> R53
    A3 --> R53

    RAM --> LOGS
    LOGS --> A3
```

## 💡 Top 5 Features

- Enables sharing of supported resources such as VPC subnets, Route 53 Resolver rules, and Transit Gateway attachments across AWS accounts or within an AWS Organization, reducing resource duplication in multi-account setups.
- Supports sharing at the organization or organizational unit level when integrated with AWS Organizations, simplifying onboarding of new accounts into standardized network and security patterns.
- Provides resource shares that can require explicit acceptance by recipient accounts, adding a control point for who can use shared resources.
- Integrates with AWS Identity and Access Management and resource-based policies so that least-privilege access can be applied to shared resources.
- Centralizes visibility of which resources are shared and with whom, helping operations and security teams audit cross-account access configurations.

## ✅ Top 5 Use Cases

- Sharing central networking components like VPC subnets and Route 53 Resolver rules from a dedicated network account to application accounts to enforce a hub-and-spoke design.
- Allowing multiple accounts to use a shared AWS Transit Gateway for inter-VPC and hybrid connectivity while keeping each account isolated for governance and billing.
- Providing security and logging accounts with access to specific shared resources, such as centralized VPC flow logs or DNS query logs, without moving data between accounts.
- Letting development, testing, and staging accounts consume shared infrastructure resources from a platform account to standardize environments and simplify management.
- Supporting a multi-tenant architecture where infrastructure is centralized but workloads run in separate accounts, by sharing specific layers like subnets or license configurations through RAM.

## 🏗 Architecture Placement

AWS Resource Access Manager operates at the account and organization level as a control-plane service that manages who can access which shared resources across accounts. It does not sit in the data path but configures relationships between resource owners and consumer accounts or principals. Workloads, users, or services interact directly with the underlying shared resources (such as subnets or DNS rules), not with RAM itself at runtime. RAM is typically used in multi-account architectures where central platform or network accounts share reusable infrastructure with application, security, or operations accounts.

## 🌍 5 Real-World Examples

- A financial services platform team uses AWS RAM to share standardized VPC subnets and routing from a central network account with dozens of application accounts, simplifying connectivity governance.
- A healthcare provider uses AWS RAM to share a Transit Gateway in a dedicated connectivity account so clinic, analytics, and back-office accounts can communicate without managing separate VPNs.
- A retail organization shares Route 53 Resolver rules from a central DNS account using AWS RAM so all application accounts can resolve on-premises hostnames consistently.
- A telecommunications company uses AWS RAM to share license configurations and selected subnets from a central platform account to project accounts to standardize deployments.
- An education technology provider uses AWS RAM to grant a security operations account access to specific networking resources for monitoring, while keeping full administrative control in platform accounts.

## 🎓 AWS Exam Clues

- Scenario mentions a multi-account AWS Organizations setup that needs to share VPC subnets or Transit Gateway attachments without duplicating resources in each account.
- Requirement states that a central networking or platform account must expose specific infrastructure components to application accounts while preserving account isolation.
- Question describes sharing DNS resolution rules or network configurations across accounts, pointing toward RAM instead of using IAM roles or resource copies.
- Need to standardize access for all accounts in an organization or organizational unit hints at using RAM with AWS Organizations-level sharing rather than per-account manual configuration.
- A design that separates ownership (network team) from usage (application teams) of infrastructure resources in a hub-and-spoke model often relies on AWS RAM for resource sharing.

## 📝 Quick Revision

> AWS Resource Access Manager lets you share supported AWS resources across accounts or within an AWS Organization without copying or recreating them. Use it in multi-account architectures where a central platform or network team owns infrastructure and other accounts only consume it. Consider which resources are supported by RAM, how sharing aligns with AWS Organizations structure, and how to enforce least-privilege and auditability for shared resources.

## 🏷 Keywords

`Resource share` • `Cross-account sharing` • `Organization-wide sharing` • `Subnet sharing` • `Transit Gateway sharing` • `Route 53 Resolver rules` • `Hub-and-spoke network` • `Centralized networking account` • `Consumer account` • `AWS Organizations integration` • `Least-privilege access` • `Account isolation`
