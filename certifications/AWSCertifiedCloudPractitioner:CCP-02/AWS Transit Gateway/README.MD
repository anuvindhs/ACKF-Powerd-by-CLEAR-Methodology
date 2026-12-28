# AWS Transit Gateway

`AWS Transit Gateway is a regional network transit hub that connects Amazon VPCs and on-premises networks through a single, central gateway. It simplifies complex network topologies by replacing many individual peering and VPN connections with a hub-and-spoke model. It typically sits at the center of an organisation's hybrid and multi-VPC network design.`

## 🗂 Resource Category

Networking and Content Delivery

## 🧠 Exam Memory Hook

> **Think: "Many VPCs and sites + one central network hub = AWS Transit Gateway"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS operates, secures, and patches the underlying Transit Gateway infrastructure, control plane, and data plane that route traffic between attached VPCs and on-premises networks. AWS manages the physical networking hardware, facilities, and the software that implements Transit Gateway routing functionality within the AWS network. AWS maintains service availability features built into the managed Transit Gateway platform within a Region.

**Customer responsibilities:** The customer designs the overall network topology, chooses when and where to create Transit Gateways, and configures attachments to VPCs, VPNs, and other supported network types. The customer defines and maintains Transit Gateway route tables, propagation and association settings, and any segmentation between different network domains. The customer is responsible for securing traffic end-to-end using services such as security groups, network ACLs, and third-party or AWS-native security appliances, as well as monitoring network flows, logging, and compliance with internal policies.

**Patching responsibilities:** AWS patches the physical network devices, host operating systems, and software components that implement the Transit Gateway service. There is no customer-accessible guest operating system or runtime layer on Transit Gateway nodes for the customer to patch. The customer remains responsible for patching operating systems, runtimes, and applications on resources connected through Transit Gateway, such as Amazon EC2 instances, virtual appliances, and on-premises devices, as well as updating any network device firmware they operate on-premises.

## 🎯 Commonly Used With

- Amazon VPC
- AWS Site-to-Site VPN
- AWS Direct Connect
- Amazon CloudWatch
- AWS Identity and Access Management

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    ONP["On-premises data center"]
    DX["AWS Direct Connect or VPN"]
    TGW["AWS Transit Gateway"]
    VPC1["Amazon VPC (Production)"]
    VPC2["Amazon VPC (Shared services)"]
    VPC3["Amazon VPC (Development)"]
    FW["Network firewall or inspection tier in VPC"]

    ONP --> DX
    DX --> TGW
    TGW --> VPC1
    TGW --> VPC2
    TGW --> VPC3
    VPC2 --> FW

A central AWS Transit Gateway in a Region connects multiple Amazon VPCs and on-premises networks over Direct Connect or VPN, with optional security or shared services VPCs on spokes.
```

## 💡 Top 5 Features

- Provides a hub-and-spoke routing model so multiple VPCs and on-premises networks can interconnect through a single central gateway instead of many peering meshes.
- Supports separate Transit Gateway route tables so you can segment traffic between different groups of VPCs or networks for isolation and control.
- Integrates with AWS Site-to-Site VPN and AWS Direct Connect to bring on-premises networks into the same routing domain as VPCs.
- Supports propagation and association of routes from attachments, reducing manual route management compared to managing many individual peering connections.
- Is a regional service that can attach VPCs in the same Region, supporting scalable multi-VPC designs within that Region.

## ✅ Top 5 Use Cases

- Connecting dozens of VPCs in a Region to each other and to on-premises data centers without configuring a full mesh of VPC peering connections.
- Centralising connectivity so a shared services VPC, such as for directory services or monitoring, is reachable securely from multiple application VPCs.
- Building hybrid network architectures where branch offices and headquarters connect into AWS using VPN or Direct Connect and reach multiple workloads.
- Segmenting environments such as production, development, and testing while still allowing controlled, routed connectivity through separate Transit Gateway route tables.
- Simplifying network operations in large organisations by consolidating routing, monitoring, and network change management around a central AWS Transit Gateway.

## 🏗 Architecture Placement

AWS Transit Gateway typically sits at the center of an organisation's AWS network in a Region, acting as the routing hub between attached VPCs and on-premises networks. VPCs, Site-to-Site VPN connections, and Direct Connect gateways send traffic into the Transit Gateway, which then forwards it based on configured route tables. It usually connects to workloads in Amazon VPCs, shared services or inspection VPCs, and corporate networks extending into AWS. It operates at the networking layer and does not inspect application-layer payloads unless traffic is steered through separate security appliances.

## 🌍 5 Real-World Examples

- A financial services organisation connects multiple regulated VPCs and its on-premises trading systems through a single AWS Transit Gateway to simplify routing and compliance reviews.
- A healthcare provider uses AWS Transit Gateway to connect clinical applications in separate VPCs to a central shared services VPC that hosts identity and logging systems.
- A retail company links regional branch office networks into its AWS environment via VPN and Direct Connect through Transit Gateway so stores can securely access inventory applications.
- A telecommunications provider uses Transit Gateway to interconnect multiple VPCs that host different network functions while maintaining traffic segmentation through separate route tables.
- A government agency centralises connectivity for multiple departmental VPCs and its main data center using AWS Transit Gateway to reduce the number of individual VPN and peering configurations.

## 🎓 AWS Exam Clues

- Scenario mentions connecting many VPCs and on-premises networks using a central hub instead of managing many individual VPC peering links.
- Requirement calls for centralised, scalable routing between multiple VPCs and on-premises via VPN or Direct Connect in a single AWS Region.
- Need to logically segment network connectivity between environments such as production and development while still using a shared central network hub.
- Current VPC peering design is becoming complex to manage and the question asks how to simplify or centralise network connectivity.
- Comparison with AWS PrivateLink or VPC peering where the need is for full network-level connectivity between many networks, not just access to specific services.

## 📝 Quick Revision

> AWS Transit Gateway is a regional network transit hub that connects multiple VPCs and on-premises networks using a hub-and-spoke model. Use it when you need scalable, centralised routing instead of many VPC peering and VPN connections. For exams, remember that you control attachments, route tables, and segmentation, and costs are typically driven by attachments and data processed through the gateway.

## 🏷 Keywords

`hub-and-spoke` • `multi-VPC connectivity` • `hybrid networking` • `centralised routing` • `Transit Gateway route table` • `attachments` • `route propagation` • `VPC segmentation` • `shared services VPC` • `Site-to-Site VPN integration` • `Direct Connect integration` • `regional network hub`
