# AWS Directory Service

`AWS Directory Service provides managed directory options so AWS resources and applications can use Microsoft Active Directory or directory-aware features without running AD infrastructure yourself. It supports AWS managed Microsoft AD, as well as directory connectors to on-premises AD. It typically sits as the identity backbone for Windows workloads, user authentication, and group-based access within AWS.`

## 🗂 Resource Category

Security, Identity, and Compliance

## 🧠 Exam Memory Hook

> **Think: "Need Active Directory features in AWS without running DCs yourself = AWS Directory Service"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS operates and secures the underlying physical infrastructure, networking, and storage that host the AWS Directory Service offerings. For AWS managed Microsoft AD, AWS deploys, maintains, and monitors the domain controllers, including installing updates to the Windows Server operating system and Active Directory software on those managed instances according to the service maintenance model. AWS manages service availability zones placement, replication between managed domain controllers, and the managed service control plane APIs. AWS also secures and patches the hypervisor layer and the managed directory platform software that is not directly exposed to the customer.

**Customer responsibilities:** The customer designs the directory integration pattern (for example, standalone managed AD, resource forest, or trusting an existing on-premises AD). The customer defines users, groups, organizational units, group policies, and access control within the directory according to their security and compliance requirements. The customer configures how applications and AWS services use the directory (such as Amazon RDS for SQL Server, Amazon WorkSpaces, or EC2 instances joined to the domain) and manages IAM policies that control access to AWS Directory Service APIs. The customer remains responsible for monitoring directory usage for security and audit purposes, integrating logs with their monitoring tools, and handling account lifecycle and credentials within the directory.

**Patching responsibilities:** AWS patches the physical servers, networking hardware, storage, and the hypervisor that host the managed directory infrastructure. For AWS managed Microsoft AD, AWS applies operating system and Active Directory software patches to the managed domain controller instances that are part of the service. The customer is responsible for patching any EC2 instances, Windows clients, or servers joined to the directory, including their operating systems, application runtimes, libraries, and applications. For directory-aware applications, the customer maintains and patches those applications and any custom integrations, while AWS continues to manage only the managed directory platform components.

## 🎯 Commonly Used With

- Amazon EC2
- Amazon RDS
- Amazon WorkSpaces
- AWS Single Sign-On
- Amazon FSx for Windows File Server

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Corporate user"]
    LPT["On-premises laptop"]
    DX["AWS Direct Connect or VPN"]
    VPC["Amazon VPC"]
    DIR["AWS Directory Service (AWS Managed Microsoft AD)"]
    EC2APP["Amazon EC2 (domain-joined app server)"]
    RDS["Amazon RDS for SQL Server (Windows auth)"]
    WS["Amazon WorkSpaces"]

    U --> LPT
    LPT --> DX
    DX --> VPC
    VPC --> DIR
    EC2APP --> DIR
    RDS --> DIR
    WS --> DIR

    U --> WS
    U --> EC2APP
```

## 💡 Top 5 Features

- Provides AWS managed Microsoft Active Directory, giving Windows workloads an AD domain in AWS without deploying and managing your own domain controllers.
- Supports trust relationships with existing on-premises Active Directory, addressing hybrid identity requirements for users and computers across environments.
- Enables EC2 Windows instances to be joined to the managed domain, simplifying centralized authentication and Group Policy management for servers.
- Integrates with compatible AWS services such as Amazon RDS for SQL Server and Amazon WorkSpaces to use directory authentication and group-based access control.
- Offers directory connectivity options that allow AWS resources to authenticate against an existing on-premises Active Directory, helping reuse current identity investments.

## ✅ Top 5 Use Cases

- Migrating Windows line-of-business applications to AWS while preserving Active Directory authentication and Group Policy for EC2 instances.
- Providing managed Active Directory for Amazon WorkSpaces so users can log in with existing corporate credentials and have domain-based access control.
- Enabling Amazon RDS for SQL Server to use Windows authentication against a managed AD domain instead of managing separate SQL logins.
- Building a hybrid environment where on-premises users access domain-joined EC2 application servers in AWS using existing AD identities and policies.
- Centralizing identity for file services on Amazon FSx for Windows File Server by joining the file system to an AWS managed Microsoft AD domain.

## 🏗 Architecture Placement

AWS Directory Service is typically deployed at the account and VPC layer as a regional identity backbone for Windows-based workloads and directory-aware applications. EC2 instances, Amazon RDS for SQL Server, Amazon WorkSpaces, and other compatible services connect to it for authentication, authorization, and directory lookups. It may establish trust or connectivity to an existing on-premises Active Directory over VPN or AWS Direct Connect for hybrid identity. Its failure boundaries are usually per region and directory deployment, so architectures often consider redundant application tiers across Availability Zones that all point to the same managed directory endpoints.

## 🌍 5 Real-World Examples

- A financial services firm migrates its trading support tools to domain-joined EC2 instances using AWS managed Microsoft AD so traders keep using their existing Windows accounts.
- A healthcare provider deploys Amazon WorkSpaces integrated with AWS managed Microsoft AD to give clinicians secure, domain-based access to clinical applications from remote locations.
- A retail company moves its internal reporting tools to Amazon RDS for SQL Server and uses AWS Directory Service so staff authenticate with corporate AD credentials.
- A telecommunications operator sets up a trust between on-premises Active Directory and AWS managed Microsoft AD to allow call center staff to access cloud-hosted tools without new accounts.
- An education institution uses AWS Directory Service to provide domain services for lab environments on EC2, isolating them from the on-premises campus directory while retaining AD features.

## 🎓 AWS Exam Clues

- Requirement to support Windows authentication or Group Policy for EC2 or RDS in AWS strongly suggests AWS Directory Service with managed Microsoft AD.
- Scenario mentioning domain join for Amazon WorkSpaces or FSx for Windows File Server commonly points to integrating with AWS managed Microsoft AD.
- Hybrid identity where users keep on-premises Active Directory credentials while accessing AWS-hosted Windows workloads indicates using AWS Directory Service with trust or directory connector options.
- Need to avoid managing domain controllers while still providing full AD capabilities in AWS is a key driver for choosing AWS managed Microsoft AD over self-managed AD on EC2.
- When exam text contrasts IAM users/roles with Windows logins and Kerberos-based authentication, it often implies using AWS Directory Service for the Windows side of identity.

## 📝 Quick Revision

> AWS Directory Service provides managed directory options so AWS workloads can use Microsoft Active Directory features without operating domain controllers directly. Use it when you need AD-based authentication, Group Policy, or integration with Windows-aware AWS services such as WorkSpaces or RDS for SQL Server. Design considerations include hybrid connectivity to existing on-premises AD, regional placement of the directory, and ensuring application tiers are resilient to directory connectivity issues.

## 🏷 Keywords

`Managed Microsoft AD` • `Domain join` • `Group Policy` • `Kerberos authentication` • `Trust relationship` • `Hybrid identity` • `On-premises AD integration` • `Windows workloads` • `Amazon WorkSpaces integration` • `SQL Server Windows authentication` • `Amazon FSx for Windows` • `Directory-aware applications`
