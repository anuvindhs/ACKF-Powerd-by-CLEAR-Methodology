# AWS Client VPN

`AWS Client VPN is a managed client-based virtual private network service that provides secure TLS-encrypted connections from users’ devices into AWS and on-premises networks. It uses OpenVPN-based clients to connect remote users to Amazon VPC subnets and, when configured, to on-premises environments over existing connectivity. It typically sits at the edge of your VPC as a secure entry point for remote workforce access to internal resources.`

## 🗂 Resource Category

Networking and Content Delivery • Security, Identity, and Compliance

## 🧠 Exam Memory Hook

> **Think: "Remote user devices + secure VPN into VPC = AWS Client VPN"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and maintains the AWS Client VPN control plane, including the VPN endpoints, underlying network infrastructure, and associated service software within AWS. AWS secures and patches the physical hardware, networking equipment, and hypervisors that host the service, as well as the managed VPN service components. AWS manages availability, scaling characteristics of the managed endpoints, and integration of the service with AWS networking features such as VPC attachments according to service design.

**Customer responsibilities:** The customer is responsible for designing the network topology, deciding which subnets and VPCs the Client VPN endpoint can access, and configuring authorization rules and routes. The customer manages user access by configuring federated authentication or mutual authentication, assigning client certificates if used, and integrating with identity providers where required. The customer must monitor VPN usage and logs, configure CloudWatch integration, enforce security policies on connected resources, and secure and maintain the end-user devices and VPN client software configurations.

**Patching responsibilities:** AWS patches the physical infrastructure, networking hardware, and managed VPN service software that powers AWS Client VPN endpoints. The customer is responsible for patching and securing any connected Amazon EC2 instances, on-premises servers, and other resources accessible through the VPN. The customer also maintains and patches operating systems, applications, and security tools on end-user devices running the VPN client, as well as any identity provider or certificate infrastructure used for authentication. There is no customer-accessible guest operating system layer within the Client VPN endpoint itself.

## 🎯 Commonly Used With

- Amazon VPC
- AWS Directory Service
- AWS Identity and Access Management
- Amazon CloudWatch
- AWS Transit Gateway

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Remote user device"]
    C["AWS Client VPN endpoint"]
    TG["AWS Transit Gateway (optional)"]
    VPC1["Amazon VPC (application subnets)"]
    VPC2["Amazon VPC (shared services)"]
    DX["On-premises network"]
    DXC["AWS Direct Connect or VPN"]

    U --> C
    C --> TG
    C --> VPC1
    TG --> VPC2
    TG --> DXC
    DXC --> DX
```

## 💡 Top 5 Features

- Managed client VPN endpoints that use OpenVPN-based clients to provide secure encrypted access for remote users without managing your own VPN appliances.
- Integration with Amazon VPC to allow access to specific subnets using configured authorization rules and routing.
- Support for multiple authentication options, including Active Directory-based and mutual certificate-based authentication, to control who can connect.
- Ability to define fine-grained authorization rules that control which network ranges and resources authenticated users or groups can access.
- Built-in logging integration options so connection logs can be sent to logging destinations for monitoring and auditing when configured.

## ✅ Top 5 Use Cases

- Providing secure remote access for employees to private applications running in Amazon VPC without exposing them to the public internet.
- Allowing contractors or partners to reach specific internal AWS resources using controlled VPN access instead of opening network security groups widely.
- Extending secure connectivity for remote administrators to manage Amazon EC2 instances, databases, and internal tools in private subnets.
- Creating a secure remote-access path into a hub VPC that connects to multiple other VPCs through AWS Transit Gateway.
- Supporting business continuity plans by enabling staff to work remotely with secure access to critical internal systems hosted in AWS and on-premises networks.

## 🏗 Architecture Placement

AWS Client VPN typically sits at the edge of one or more Amazon VPCs as a managed remote-access entry point for end-user devices. Remote clients initiate TLS-encrypted VPN connections to the Client VPN endpoint using an OpenVPN-based client. Once connected, traffic is routed into attached VPC subnets and, when configured, through transit gateways or site-to-site connections to other VPCs and on-premises networks. It does not host applications itself but provides secure network-level access to the resources that do.

## 🌍 5 Real-World Examples

- A financial services organisation enables traders and analysts to securely access internal reporting tools hosted in private VPC subnets from their laptops when working remotely.
- A healthcare provider uses AWS Client VPN so clinicians can reach electronic medical record systems in AWS without opening public endpoints, supporting regulated access requirements.
- A software company gives support engineers controlled VPN access to staging and test environments in a VPC, limiting access to only necessary subnets and ports.
- A government agency uses AWS Client VPN as the remote-access front door into a central hub VPC that connects to multiple departmental VPCs via AWS Transit Gateway.
- A logistics firm enables remote operations staff to securely access internal dashboards and APIs in AWS while also reaching specific on-premises systems over existing network connectivity.

## 🎓 AWS Exam Clues

- Scenario mentions remote users connecting securely from laptops or home networks into private AWS resources using an OpenVPN-based client.
- Requirement is for user-to-network VPN into a VPC, not site-to-site connectivity between two networks, distinguishing it from AWS Site-to-Site VPN.
- Need to grant or restrict access to specific subnets or network ranges for different user groups over VPN, pointing to authorization rules in AWS Client VPN.
- Question highlights managed VPN endpoints without managing your own VPN hardware or EC2-based VPN appliances.
- Scenario includes integrating VPN access with an identity provider or directory for user authentication into AWS-hosted internal applications.

## 📝 Quick Revision

> AWS Client VPN is a managed client-based VPN service that lets remote users securely connect into Amazon VPCs and, when configured, on-premises networks. Use it when you need user-to-network VPN access without running your own VPN appliances, and you want to control which subnets and resources users can reach. Costs are typically driven by the number of active connections and associated network attachments, while you manage network design, access control, and client configurations.

## 🏷 Keywords

`client-based VPN` • `OpenVPN client` • `remote user access` • `VPC attachment` • `authorization rules` • `TLS encryption` • `user-to-network VPN` • `Active Directory authentication` • `mutual authentication` • `VPN endpoint` • `remote workforce` • `hub-and-spoke access`
