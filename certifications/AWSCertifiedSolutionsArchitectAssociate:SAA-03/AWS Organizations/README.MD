# AWS Organizations

`AWS Organizations is a service for centrally managing and governing multiple AWS accounts. It provides organizational units, consolidated billing, and guardrails through service control policies. It typically sits above individual accounts to enforce consistent governance, security, and cost controls across an environment.`

## 🗂 Resource Category

Management and Governance • Security, Identity, and Compliance

## 🧠 Exam Memory Hook

> **Think: "Multi-account governance + central guardrails and billing = AWS Organizations"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates, secures, and patches the underlying infrastructure, control plane, and APIs that power AWS Organizations, including the master/management account-side service platform. AWS maintains the service’s integration points with other AWS services, the persistence layer that stores organization metadata, and the mechanisms that evaluate and apply service control policies. AWS also manages availability, durability, and scaling of the Organizations control plane within the shared responsibility model.

**Customer responsibilities:** The customer designs the multi-account strategy, creates and structures organizational units, and decides which accounts to invite or create in the organization. They author and attach service control policies, manage delegated administrators, configure integration with other services such as AWS Single Sign-On and AWS Config, and monitor policy impact and compliance. Customers must manage IAM policies within accounts, implement security controls and logging inside each member account, handle incident response, and ensure that changes to Organizations configurations are reviewed, tested where possible, and access-controlled.

**Patching responsibilities:** AWS patches the physical infrastructure, networking, and service platform that runs AWS Organizations, including its control plane software and policy evaluation engines. There is no guest operating system for the customer to manage within AWS Organizations itself. Customers remain responsible for patching operating systems, runtimes, and applications that run inside member accounts (for example, on Amazon EC2, container platforms, or managed services), and for updating any tooling or automation that calls Organizations APIs. Customers must also maintain and update their policy definitions, security baselines, and organizational structures as business and compliance requirements evolve.

## 🎯 Commonly Used With

- AWS Identity and Access Management
- AWS Single Sign-On
- AWS CloudTrail
- AWS Config
- AWS Control Tower

---

## 🏗 Typical Architecture

```mermaid
flowchart TD
    ORG["AWS Organizations (management account)"]
    OU1["Organizational Unit - Security"]
    OU2["Organizational Unit - Production"]
    OU3["Organizational Unit - Sandbox"]
    ACC_SEC["Security tooling account"]
    ACC_PROD_APP["Production application account"]
    ACC_PROD_DATA["Production data account"]
    ACC_DEV["Development account"]
    SCP_GLOBAL["Service Control Policies (guardrails)"]
    SSO["AWS Single Sign-On"]
    CTL["AWS Control Tower"]

    ORG --> OU1
    ORG --> OU2
    ORG --> OU3

    OU1 --> ACC_SEC
    OU2 --> ACC_PROD_APP
    OU2 --> ACC_PROD_DATA
    OU3 --> ACC_DEV

    SCP_GLOBAL --> OU1
    SCP_GLOBAL --> OU2
    SCP_GLOBAL --> OU3

    SSO --> ORG
    CTL --> ORG

    ACC_SEC -->|Central logs, security tools| OU1
    ACC_PROD_APP -->|Workloads and resources| OU2
    ACC_PROD_DATA -->|Workloads and resources| OU2
    ACC_DEV -->|Workloads and resources| OU3
```

## 💡 Top 5 Features

- Provides a hierarchical organization structure with organizational units so you can group accounts by function, environment, or compliance needs and apply policies consistently.
- Supports consolidated billing across all member accounts so finance teams can view combined usage while still isolating workloads by account for security and blast-radius control.
- Enables service control policies that define maximum available permissions, helping enforce least privilege and prevent use of disallowed services or regions at scale.
- Integrates with other AWS services for delegated administration and organization-wide configurations, reducing duplicated setup in each account.
- Supports programmatic creation and management of accounts and policies via APIs, allowing automation of account vending and governance for growing environments.

## ✅ Top 5 Use Cases

- Enforcing organization-wide security guardrails where a security team needs to block specific services, actions, or regions across all production accounts using service control policies.
- Implementing a multi-account landing zone where workloads are separated by environment and business unit, but billing and governance remain centralized.
- Providing a separate security tooling account that can monitor and aggregate logs from multiple member accounts while still being controlled centrally by the organization.
- Supporting compliance requirements that mandate strict separation of duties and data by placing sensitive workloads into dedicated accounts under tightly scoped organizational units.
- Automating account provisioning for project teams with predefined guardrails, so new accounts inherit baseline security and cost controls without manual setup each time.

## 🏗 Architecture Placement

AWS Organizations operates at the organization and account level, above individual application architectures, and is managed primarily from the management account. It defines how accounts are grouped and what high-level permissions and restrictions apply to those accounts through service control policies. Applications running in member accounts interact indirectly with AWS Organizations because IAM permissions must still fall within the guardrails it defines. It is global in scope for the organization it manages, while individual workloads and regional services continue to operate within their respective accounts and regions.

## 🌍 5 Real-World Examples

- A financial services company groups trading, risk, and back-office workloads into separate organizational units and uses service control policies to restrict non-compliant services in regulated accounts.
- A healthcare provider creates dedicated accounts for clinical systems, analytics, and sandbox environments, using AWS Organizations to separate workloads while keeping consolidated billing and central governance.
- A retail business centralizes logging and security tooling in a separate account and uses AWS Organizations so security teams can manage organization-wide guardrails while application teams manage their own accounts.
- A telecommunications operator uses AWS Organizations to enforce that production accounts can only operate in approved regions, helping align with data residency policies.
- An education institution provisions student project accounts via automation using AWS Organizations APIs, ensuring each account inherits baseline controls without manual setup by administrators.

## 🎓 AWS Exam Clues

- Scenario mentions multiple AWS accounts with a need for central governance, consolidated billing, and consistent guardrails across all accounts.
- Requirement to limit which AWS services or regions can be used across many accounts, beyond what individual IAM policies inside accounts can enforce.
- Need to structure accounts by environment or business unit (for example, security, shared services, production, sandbox) and apply different policies to each group.
- Organization wants to automate account creation with predefined baselines rather than manually creating and configuring each account in the console.
- Security or compliance teams require a mechanism to define maximum permissions that IAM policies in member accounts cannot override, pointing to service control policies.

## 📝 Quick Revision

> AWS Organizations is used to centrally manage multiple AWS accounts with organizational units, consolidated billing, and guardrails via service control policies. Use it when you need multi-account governance, separation of workloads by account, and centralized control of what services and regions are allowed. Consider how SCPs interact with IAM policies and how your OU structure and account vending process affect resilience, security boundaries, and operational complexity.

## 🏷 Keywords

`management account` • `member account` • `organizational unit` • `OU hierarchy` • `service control policy` • `SCP guardrails` • `consolidated billing` • `multi-account strategy` • `delegated administrator` • `account vending` • `landing zone` • `central governance`
