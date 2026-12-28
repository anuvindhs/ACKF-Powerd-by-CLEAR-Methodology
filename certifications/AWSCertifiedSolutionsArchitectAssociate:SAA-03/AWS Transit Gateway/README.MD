# AWS Transit Gateway

`AWS Transit Gateway is a regional hub service that connects multiple Amazon VPCs and on-premises networks using a central, managed router. It provides scalable, hub-and-spoke routing so you avoid complex VPC peering meshes. It is typically used as the core network layer in multi-VPC, multi-account, or hybrid architectures.`

## 🗂 Resource Category

Networking and Content Delivery

## 🧠 Exam Memory Hook

> **Think: "Many VPCs and sites + single routing hub = AWS Transit Gateway"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS operates, secures, and patches the underlying Transit Gateway control plane and data plane infrastructure, including physical networking hardware and the managed router platform. AWS maintains service availability, scaling of the managed routing layer, and integration points with Amazon VPC and AWS Site-to-Site VPN. AWS is responsible for securing the underlying network fabric within the AWS cloud and updating the managed software that implements Transit Gateway routing features.

**Customer responsibilities:** The customer designs the network topology, attaches VPCs and VPNs, and configures route tables, propagation, and associations on the Transit Gateway. The customer defines and maintains security boundaries using VPC route tables, network ACLs, security groups, and any on-premises firewalls or routers. The customer monitors network traffic and health using services such as Amazon CloudWatch and VPC Flow Logs, and adjusts the configuration to meet performance, resilience, and compliance requirements.

**Patching responsibilities:** AWS patches the physical network infrastructure, hypervisors, and the managed Transit Gateway routing platform; customers do not manage any operating system or router software for the Transit Gateway itself. The customer is responsible for patching operating systems, runtimes, and applications on Amazon EC2 instances, as well as firmware and software on on-premises routers, firewalls, and appliances that connect to the Transit Gateway. There is no guest operating system or application layer directly on the Transit Gateway, so patching at that layer is not applicable.

## 🎯 Commonly Used With

- Amazon VPC
- AWS Direct Connect
- AWS Site-to-Site VPN
- AWS CloudFormation
- Amazon CloudWatch

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    A["On-premises data center"]
    DX["AWS Direct Connect gateway"]
    VPN["AWS Site-to-Site VPN"]
    TGW["AWS Transit Gateway"]
    VPC1["Amazon VPC (Shared services)"]
    VPC2["Amazon VPC (Production)"]
    VPC3["Amazon VPC (Development)"]
    ALB["Application Load Balancer"]
    EC2["Amazon EC2 (App tier)"]

    A --> DX
    A --> VPN
    DX --> TGW
    VPN --> TGW
    TGW --> VPC1
    TGW --> VPC2
    TGW --> VPC3
    VPC2 --> ALB
    ALB --> EC2
```

## 💡 Top 5 Features

- Hub-and-spoke connectivity that lets many VPCs and on-premises networks communicate through a single managed routing hub instead of complex peering meshes.
- Support for multiple Transit Gateway route tables so you can segment traffic between groups of VPCs or network domains for isolation and security.
- Integration with AWS Site-to-Site VPN and AWS Direct Connect gateways to provide hybrid connectivity between AWS and on-premises networks.
- Centralised routing control where you can enable or disable route propagation from attached VPCs and VPNs to manage which networks see each other.
- Regional service scope that can simplify routing policy within a Region, with the option to connect Transit Gateways in different Regions using peering attachments.

## ✅ Top 5 Use Cases

- Building a scalable multi-VPC architecture where many application VPCs need controlled connectivity to shared services VPCs and on-premises networks.
- Centralising hybrid connectivity so multiple VPCs in a Region can share the same Direct Connect and VPN connections instead of each VPC having individual links.
- Segmenting environments such as production, development, and testing by using separate Transit Gateway route tables while still enabling selected shared access.
- Connecting multi-account environments created with AWS Organizations or AWS Control Tower using a single network hub rather than full-mesh VPC peering.
- Supporting network migration projects where legacy on-premises systems must communicate with new workloads spread across several VPCs with consistent routing policies.

## 🏗 Architecture Placement

AWS Transit Gateway sits at the core network layer in a Region as a centralized router that connects Amazon VPCs, VPN connections, and Direct Connect gateways. VPCs and on-premises networks send traffic to the Transit Gateway via attachments, and the Transit Gateway forwards packets according to its route tables. It typically does not terminate user traffic directly but instead routes it between network domains that host applications, databases, and shared services. Placement and configuration determine which networks can communicate and which failure boundaries exist between VPCs and on-premises locations.

## 🌍 5 Real-World Examples

- A financial services provider connects separate VPCs for trading, analytics, and identity services through a Transit Gateway, simplifying routing while keeping environments segmented.
- A healthcare organization uses Transit Gateway to connect multiple VPCs across accounts to a central Direct Connect gateway, ensuring consistent hybrid connectivity to hospital data centers.
- A retail company adopts Transit Gateway to allow new application VPCs to securely reach a shared logging and monitoring VPC without creating individual VPC peering links.
- A telecommunications provider uses Transit Gateway route tables to isolate partner VPCs while still exposing shared APIs hosted in a central services VPC.
- An education technology platform migrates from a single VPC to many account-specific VPCs and uses Transit Gateway as the network hub so all can reach core authentication services.

## 🎓 AWS Exam Clues

- Requirement to connect many VPCs and on-premises locations using a central hub, avoiding full-mesh VPC peering, strongly points to AWS Transit Gateway.
- Mention of multiple accounts or organizational units needing shared hybrid connectivity over a single Direct Connect or VPN infrastructure suggests AWS Transit Gateway over individual VPC attachments.
- A need to segment traffic between groups of VPCs using different route tables at the network core is a clue toward using AWS Transit Gateway.
- Scenarios where network operations teams want a single place to manage AWS routing policy and monitor central connectivity often align with AWS Transit Gateway.
- When the question contrasts VPC peering with a more scalable, hub-and-spoke alternative for many-to-many VPC communication, AWS Transit Gateway is a likely fit.

## 📝 Quick Revision

> AWS Transit Gateway is a regional, managed routing hub that connects multiple VPCs and on-premises networks using a hub-and-spoke model. Use it when scaling beyond a few VPC peerings or when centralizing hybrid connectivity and routing policy. Design carefully around route tables, propagation, and attachments, as they define isolation boundaries and influence both resilience and network data-processing cost.

## 🏷 Keywords

`Hub-and-spoke connectivity` • `Centralized routing` • `Transit Gateway attachment` • `Transit Gateway route table` • `Route propagation` • `Multi-VPC architecture` • `Hybrid connectivity` • `Direct Connect gateway` • `Site-to-Site VPN` • `Multi-account networking` • `Route isolation` • `Regional network hub`
