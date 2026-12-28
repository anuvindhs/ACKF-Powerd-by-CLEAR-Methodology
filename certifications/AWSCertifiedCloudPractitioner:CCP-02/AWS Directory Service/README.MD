# AWS Directory Service

`AWS Directory Service is a set of managed directory options that let you run Microsoft Active Directory or connect your existing on-premises directory with AWS. It provides identity, authentication, and group-based access for AWS resources and directory-aware applications without you managing domain controllers. It typically sits between your identity systems and AWS services such as Amazon EC2, Amazon RDS, and Amazon WorkSpaces.`

## 🗂 Resource Category

Security, Identity, and Compliance • Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Active Directory in or connected to AWS = AWS Directory Service"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS operates and secures the underlying physical infrastructure, networking, storage, and compute that host the managed directory platforms. For managed directory types such as AWS Managed Microsoft AD, AWS provisions and maintains the domain controllers, configures replication within the managed directory, and applies platform-level patches and updates to the managed directory environment. AWS also manages the control plane APIs, integrates the service with other AWS services, and monitors the health of the managed directory infrastructure.

**Customer responsibilities:** The customer designs how the directory will be used (for example, choosing between AWS Managed Microsoft AD and Simple AD options, where available, or trusting an existing on-premises directory), configures users, groups, and organizational units according to internal policies, and sets directory security policies such as password and lockout rules where customer-configurable. The customer joins EC2 instances and supported services to the directory, manages application integration, and controls access using groups and permissions. The customer also monitors directory usage through logs and metrics, manages backups and recovery approaches where configuration is required, and ensures compliance with internal identity, audit, and data-protection requirements.

**Patching responsibilities:** AWS is responsible for patching and maintaining AWS-owned physical servers, networking devices, storage, and the hypervisor hosting directory infrastructure. For managed directory offerings like AWS Managed Microsoft AD, AWS patches and maintains the directory service software and domain controller operating systems that it manages as part of the service platform. The customer is responsible for patching any EC2 instances, application servers, or client machines joined to the directory, and for updating any application libraries or code that integrate with the directory. Patching is not applicable to the managed control plane APIs themselves from the customer side, but customers remain responsible for keeping their own integration components, scripts, and tooling up to date.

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
    U["On-premises users"]
    DC["On-premises Active Directory"]
    DX["AWS Direct Connect / VPN"]
    ADS["AWS Directory Service (AWS Managed Microsoft AD)"]
    VPC["Amazon VPC"]
    EC2["Amazon EC2 (domain-joined servers)"]
    RDS["Amazon RDS for SQL Server (domain-joined)"]
    WKS["Amazon WorkSpaces"]

    U --> DC
    DC --> DX
    DX --> ADS
    ADS --> VPC
    VPC --> EC2
    VPC --> RDS
    ADS --> WKS

    note["On-premises AD can trust or connect to AWS Directory Service, which provides authentication for EC2, RDS, and WorkSpaces workloads in the VPC."]
```

## 💡 Top 5 Features

- Provides a managed Microsoft Active Directory in AWS so you can use familiar AD features without running your own domain controllers on EC2.
- Supports trust relationships with existing on-premises Active Directory so users can use their existing corporate credentials to access AWS resources and applications.
- Enables domain join for compatible AWS services such as Amazon EC2 Windows instances, Amazon RDS for SQL Server, and Amazon WorkSpaces to centralize authentication.
- Offers directory-aware features such as group-based access control and Kerberos authentication for applications that integrate with Active Directory.
- Integrates with other AWS identity-related services to extend single sign-on and centralized user management into AWS-hosted workloads.

## ✅ Top 5 Use Cases

- Providing a fully managed Active Directory in AWS for Windows-based applications that require domain join and Group Policy without running your own AD infrastructure on EC2.
- Extending an existing on-premises Active Directory into AWS so staff can log in to cloud-hosted applications with their usual usernames and passwords.
- Centralizing authentication for Amazon WorkSpaces virtual desktops so users sign in with their corporate AD credentials.
- Enabling domain-joined Amazon RDS for SQL Server or file services so they can use Windows authentication and AD groups for access control.
- Supporting line-of-business applications that rely on LDAP or Kerberos by hosting or connecting a directory inside the AWS environment.

## 🏗 Architecture Placement

AWS Directory Service typically operates at the account and VPC level as an identity and directory backend for workloads running on AWS. It is accessed by domain-joined resources such as Amazon EC2 instances, Amazon RDS for SQL Server, and Amazon WorkSpaces within one or more VPCs, and it may also connect to an on-premises directory over VPN or AWS Direct Connect. Applications and services send authentication and directory queries indirectly through domain-joined clients or directory protocols rather than end users calling the service APIs. Depending on configuration, it can act as the primary directory in AWS or as an extension of an existing on-premises Active Directory environment.

## 🌍 5 Real-World Examples

- A financial services company runs domain-joined Windows application servers on Amazon EC2 using AWS Directory Service so employees can access systems with their existing AD accounts.
- A healthcare provider connects its on-premises Active Directory to AWS Directory Service and uses it to authenticate Amazon WorkSpaces, providing secure remote desktops for clinical staff.
- A retail business migrates its SQL Server databases to Amazon RDS and uses AWS Directory Service integration to maintain Windows authentication with existing AD groups.
- A government agency deploys a case management application on EC2 and leverages AWS Directory Service to provide Kerberos-based single sign-on for staff.
- An education institution creates a managed directory in AWS to support lab environments on WorkSpaces, isolating student accounts while still using familiar Active Directory tools.

## 🎓 AWS Exam Clues

- Scenario mentions Microsoft Active Directory support for AWS workloads without managing domain controllers on EC2 instances.
- Requirement states that on-premises AD users must authenticate to AWS-hosted applications using their existing credentials over a secure network connection.
- Question references joining Amazon EC2 or Amazon RDS for SQL Server instances to a domain managed by an AWS service.
- Use case describes Amazon WorkSpaces or Windows-based workloads needing centralized authentication and Group Policy in AWS.
- Background mentions directory services, LDAP, or Kerberos integration specifically in the context of AWS-managed identity for infrastructure rather than application-level logins.

## 📝 Quick Revision

> AWS Directory Service provides managed directory options, including Microsoft Active Directory, to support authentication and authorization for AWS workloads. Use it when you need AD features such as domain join, Group Policy, or trusts with on-premises directories without operating your own domain controllers in the cloud. Costs are typically driven by directory type, size, and hours of use, while you remain responsible for directory design, access control, and integration with your applications.

## 🏷 Keywords

`Managed Microsoft AD` • `Active Directory trust` • `Domain join` • `Kerberos authentication` • `LDAP directory` • `Group Policy support` • `Windows workloads` • `On-premises AD integration` • `Directory-aware applications` • `Amazon WorkSpaces authentication` • `Amazon RDS for SQL Server domain join` • `Identity backend`
