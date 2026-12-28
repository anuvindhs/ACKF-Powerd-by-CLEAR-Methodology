# Amazon WorkSpaces

`Amazon WorkSpaces is a managed virtual desktop service that provides Windows or Linux desktops from AWS to users over the network. Users access their desktops using client applications while the desktop resources run in AWS. It is commonly used to deliver secure corporate desktops without managing on-premises VDI infrastructure.`

## 🗂 Resource Category

End User Computing

## 🧠 Exam Memory Hook

> **Think: "Managed cloud virtual desktops for users anywhere = Amazon WorkSpaces"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS operates and secures the underlying physical data centers, networking, storage, and compute infrastructure that host Amazon WorkSpaces. AWS manages the WorkSpaces control plane, provisioning workflows, and the managed desktop platform components that deliver virtual desktops. AWS patches and maintains the underlying host infrastructure and hypervisor that run the WorkSpaces instances, and provides integration points with AWS Directory Service and other AWS services.

**Customer responsibilities:** The customer configures WorkSpaces directories, user assignments, desktop bundles, network settings, security groups, and access controls. The customer is responsible for managing user data, applications installed in the WorkSpaces, identity and access management policies, backups and retention policies where applicable, and compliance with internal and external security requirements. The customer must monitor usage, performance, and security posture at the desktop and application level, and integrate WorkSpaces usage with their corporate processes such as onboarding and offboarding.

**Patching responsibilities:** AWS is responsible for patching and maintaining the physical servers, storage, networking components, and hypervisor that host Amazon WorkSpaces. The customer is responsible for patching the guest operating system inside each WorkSpace, including OS updates, security patches, and configuration baselines, unless they use an AWS-provided image that they explicitly keep updated. The customer also patches and maintains any installed applications, libraries, endpoint protection agents, and configuration management tools running inside the WorkSpaces, and must validate that these patches align with their security and compliance requirements.

## 🎯 Commonly Used With

- AWS Directory Service
- AWS Identity and Access Management
- Amazon VPC
- Amazon WorkSpaces Web
- Amazon CloudWatch

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["End user device (PC, tablet, browser)"]
    C["Amazon WorkSpaces client"]
    W["Amazon WorkSpaces (virtual desktops)"]
    D["AWS Directory Service"]
    V["Amazon VPC (private subnets)"]
    A["On-premises network / corporate services"]

    U --> C
    C --> W
    W --> V
    W --> D
    V --> A
```

## 💡 Top 5 Features

- Provides managed Windows or Linux virtual desktops that users can securely access over the network from various client devices.
- Integrates with AWS Directory Service to use existing user identities and group policies for desktop access.
- Supports different hardware and storage bundles so administrators can match CPU, memory, and storage to user needs.
- Offers persistent user volumes so user data and settings can be preserved across sessions when configured with persistent storage.
- Provides administrative tools to provision, reboot, rebuild, and delete desktops centrally without managing on-premises VDI infrastructure.

## ✅ Top 5 Use Cases

- Providing secure remote desktops for employees or contractors who need access to internal applications without using a VPN to their own devices.
- Enabling temporary or seasonal staff with standardized desktops that can be quickly provisioned and terminated when the project ends.
- Supporting bring-your-own-device programs by delivering a managed corporate desktop separate from the user’s personal environment.
- Offering standardized lab or training environments where each student receives an identical desktop image managed centrally.
- Supporting workers in regulated environments by keeping applications and data within AWS instead of on local endpoint devices.

## 🏗 Architecture Placement

Amazon WorkSpaces typically sits between end user devices and application or data backends running in AWS or on-premises. Users connect from WorkSpaces clients over the internet or a private connection to their virtual desktops running inside an Amazon VPC. These desktops then access corporate applications, databases, and file shares through the VPC and any configured connectivity to on-premises networks. WorkSpaces often integrates with directory services for authentication and with monitoring and security tools for operations.

## 🌍 5 Real-World Examples

- A financial services firm provisions Amazon WorkSpaces for traders to access trading applications and market data from home while keeping sensitive data within AWS.
- A university runs computer lab environments on Amazon WorkSpaces so students can access lab desktops from campus or home without physical lab capacity constraints.
- A healthcare provider uses Amazon WorkSpaces to give remote clinicians access to electronic health record applications without storing patient data on personal laptops.
- A retail company uses Amazon WorkSpaces to quickly onboard seasonal call center agents by providing them standard desktops with preinstalled customer service tools.
- A technology consultancy issues Amazon WorkSpaces to contractors so they can access internal repositories and tools without installing corporate software on personal devices.

## 🎓 AWS Exam Clues

- Scenario mentions managed virtual desktops or cloud desktops accessed from many device types for staff or contractors.
- Requirement is to avoid deploying and managing on-premises VDI infrastructure while still providing Windows or Linux desktops.
- Need to provide secure remote access to internal applications where data should remain in the cloud, not on user devices.
- Use case mentions user desktop environments tied to a directory such as Active Directory with central management of who gets which desktop.
- Question contrasts delivering just application streaming versus full desktop environments, with full desktops pointing toward Amazon WorkSpaces.

## 📝 Quick Revision

> Amazon WorkSpaces is a managed virtual desktop service that delivers Windows or Linux desktops from AWS to end users. Use it when you need centrally managed, secure desktops for remote, temporary, or BYOD workers without running your own VDI. Remember that AWS manages the infrastructure and platform, while you manage desktop images, OS and application patching, user assignments, and directory integration.

## 🏷 Keywords

`virtual desktop` • `managed VDI` • `Windows desktops` • `Linux desktops` • `remote work` • `BYOD desktops` • `directory integration` • `VPC placement` • `persistent user volumes` • `end user computing` • `centralized desktop management` • `remote access security`
