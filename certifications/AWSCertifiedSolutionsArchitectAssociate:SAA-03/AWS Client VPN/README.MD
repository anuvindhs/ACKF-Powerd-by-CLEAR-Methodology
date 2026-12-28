# AWS Client VPN

`AWS Client VPN is a managed client-based VPN service that provides secure remote access to AWS resources and on‑premises networks. It uses OpenVPN-based clients to establish encrypted connections over the internet into your Amazon VPCs. It typically sits at the edge of a VPC to terminate user VPN sessions and route traffic to private subnets.`

## 🗂 Resource Category

Networking and Content Delivery • Security, Identity, and Compliance

## 🧠 Exam Memory Hook

> **Think: Remote users + OpenVPN access into VPC and on-prem via managed endpoints = AWS Client VPN**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS operates and secures the underlying VPN service infrastructure, including the endpoint control plane, network appliances, and the physical hosts and networking. AWS manages availability, scaling behaviour of the managed endpoints, OpenVPN server software on the service side, and integration with Amazon VPC routing constructs. AWS patches and maintains the physical infrastructure, hypervisor, and the managed VPN service platform that terminates client connections.

**Customer responsibilities:** The customer designs and configures Client VPN endpoints, authorization rules, target networks, and routing to VPC subnets and on-premises networks. The customer integrates identity providers or Active Directory, defines access policies, configures client certificate or SAML-based authentication, and manages security groups and network ACLs protecting target resources. The customer monitors connections and logs using services such as Amazon CloudWatch, and secures and maintains the client devices and OpenVPN client software used by end users.

**Patching responsibilities:** AWS patches and maintains the physical hardware, networking, hypervisor, and the managed VPN server software that runs the Client VPN service. The customer is responsible for patching and securing client operating systems, OpenVPN clients, endpoint devices, and any self-managed identity providers or directory services used for authentication. There is no customer-managed guest operating system inside the Client VPN service itself, but the customer must patch operating systems and applications running on accessed resources such as Amazon EC2 instances or on-premises servers.

## 🎯 Commonly Used With

- Amazon VPC
- AWS Directory Service
- AWS Identity and Access Management
- AWS Transit Gateway
- Amazon CloudWatch

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Remote user laptop"]
    C["OpenVPN client"]
    CVPN["AWS Client VPN endpoint"]
    IGW["Internet Gateway"]
    VPC["Amazon VPC"]
    SUNA["Private subnet (application servers)"]
    TGW["AWS Transit Gateway (optional)"]
    ONP["On-premises network"]
    VGW["Customer VPN gateway / SD-WAN"]

    U --> C
    C --> IGW
    IGW --> CVPN
    CVPN --> VPC
    VPC --> SUNA
    VPC --> TGW
    TGW --> VGW
    VGW --> ONP
```

## 💡 Top 5 Features

- Managed OpenVPN-based remote access endpoints remove the need to deploy and operate your own VPN appliances for remote users.
- Integration with Amazon VPC routing and subnet associations allows fine-grained control over which private networks remote users can reach.
- Support for certificate-based and federated (SAML) authentication enables centralised access control aligned with existing identity providers or directories.
- Authorization rules tied to groups or CIDR ranges allow you to restrict which networks different user groups can access for least-privilege remote access.
- Support for routing through AWS Transit Gateway enables a single Client VPN endpoint to provide access to multiple VPCs and connected on-premises networks.

## ✅ Top 5 Use Cases

- Providing remote employees secure access to private subnets in one or more VPCs without exposing applications to the public internet.
- Enabling contractors or partners to reach specific AWS workloads using group-based authorization instead of granting full network access.
- Offering a secure path for administrators to manage EC2 instances and private endpoints when direct internet access or bastion hosts are restricted.
- Extending secure remote connectivity into multiple VPCs and an on-premises network via AWS Transit Gateway while keeping centralized network control.
- Replacing or augmenting legacy remote access VPN concentrators with a managed, scalable service tightly integrated with Amazon VPC networking.

## 🏗 Architecture Placement

AWS Client VPN sits at the edge of an Amazon VPC as a managed VPN endpoint that terminates OpenVPN client connections from remote users over the internet. It receives traffic from user devices running compatible VPN clients and forwards it into associated VPC subnets or through a transit gateway to other VPCs and on-premises networks. Security groups and authorization rules on the Client VPN endpoint and target resources control which traffic is allowed. It operates as a regional, VPC-integrated network access layer rather than an application-level gateway.

## 🌍 5 Real-World Examples

- A healthcare provider uses AWS Client VPN to give clinicians secure access to application servers in private subnets without exposing clinical systems to the public internet.
- A retail company uses AWS Client VPN with group-based authorization so store managers can access reporting tools in one VPC while corporate IT staff can reach multiple VPCs.
- A financial services firm integrates AWS Client VPN with an existing SAML identity provider so employees can use their corporate single sign-on to reach back-office systems in AWS.
- A media organization connects remote editors through AWS Client VPN into VPCs that host content management systems, allowing controlled access from unmanaged networks.
- A government agency uses AWS Client VPN and AWS Transit Gateway so distributed teams can reach workloads across several segmented VPCs and an on-premises data center through one entry point.

## 🎓 AWS Exam Clues

- Requirement for managed remote user VPN access into VPCs using OpenVPN clients, rather than site-to-site connectivity, points to AWS Client VPN.
- Scenario mentioning user-based or group-based authorization to specific subnets or networks, with integration to a directory or SAML, aligns with AWS Client VPN.
- If the requirement is remote access to multiple VPCs and on-premises networks through a single endpoint integrated with AWS Transit Gateway, consider AWS Client VPN.
- When the exam describes avoiding self-managed VPN appliances for remote workforce access and leveraging a managed VPN service, AWS Client VPN is a strong candidate.
- For site-to-site IPSec connectivity between a corporate network and a VPC, AWS Site-to-Site VPN is usually the match, while user device connectivity suggests AWS Client VPN.

## 📝 Quick Revision

> AWS Client VPN is a managed OpenVPN-based service that provides secure remote user access into Amazon VPCs and connected networks. Use it when laptops or other client devices must reach private subnets without exposing applications publicly and you want to avoid managing VPN appliances. Design considerations include how you integrate identity and authorization, how you route traffic across VPCs and on-premises networks, and how security groups and network boundaries are enforced.

## 🏷 Keywords

`Remote access VPN` • `OpenVPN client` • `Client VPN endpoint` • `Authorization rules` • `Target network association` • `Directory-based authentication` • `SAML federation` • `Split-tunnel configuration` • `Full-tunnel configuration` • `Transit Gateway integration` • `Security group filtering` • `VPC edge connectivity`
