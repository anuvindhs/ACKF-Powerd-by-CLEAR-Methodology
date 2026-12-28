# AWS Direct Connect

`AWS Direct Connect provides a dedicated network connection between your on-premises environment and AWS. It uses private, dedicated or hosted physical links that bypass the public internet. It is typically used to connect data centers, offices, or colocation facilities directly to AWS networks and VPCs.`

## 🗂 Resource Category

Networking and Content Delivery

## 🧠 Exam Memory Hook

> **Think: "Consistent private link from data center to AWS = AWS Direct Connect"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS provisions, operates, and maintains the physical network infrastructure that underpins AWS Direct Connect, including AWS-side routers, switches, and cabling in AWS Points of Presence and Regions. AWS manages the Direct Connect service platform, virtual interfaces, and connectivity into AWS networks and services once traffic reaches the AWS edge. AWS secures and patches the AWS-owned network devices and service software that terminate and process Direct Connect connections.

**Customer responsibilities:** The customer orders and manages the connection from their location to the AWS Direct Connect location, typically through a network provider, including cross-connects and last-mile circuits. The customer configures and secures their on-premises routers, firewalls, and network devices, including BGP peering, VLANs for virtual interfaces, and routing policies. The customer monitors link health end-to-end, plans capacity, designs redundancy, and protects data in transit using encryption if required, for example, by layering VPN over Direct Connect or using their own encryption hardware. The customer must integrate Direct Connect with their VPC networking design, such as route tables, AWS Transit Gateway, and AWS Direct Connect gateways.

**Patching responsibilities:** AWS is responsible for patching and maintaining the physical infrastructure and AWS-owned network devices and service software that implement Direct Connect at AWS locations. The customer or their network provider is responsible for maintaining and patching any on-premises routers, switches, and firewalls, as well as any customer-owned devices in colocation facilities connecting to Direct Connect. There is no guest operating system in the Direct Connect service itself, but any supporting systems, such as network management servers, VPN appliances, or routers, are patched and maintained by the customer or provider according to their ownership.

## 🎯 Commonly Used With

- Amazon VPC
- AWS Transit Gateway
- AWS Site-to-Site VPN
- AWS Direct Connect Gateway
- Amazon CloudWatch

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    DC["On-premises data center"]
    CE["Customer router"]
    XC["Cross-connect / network provider"]
    DXL["AWS Direct Connect location"]
    DX["AWS Direct Connect"]
    DXGW["AWS Direct Connect Gateway"]
    TGW["AWS Transit Gateway"]
    VPC1["Amazon VPC (prod)"]
    VPC2["Amazon VPC (dev)"]

    DC --> CE
    CE --> XC
    XC --> DXL
    DXL --> DX
    DX --> DXGW
    DXGW --> TGW
    TGW --> VPC1
    TGW --> VPC2
```

## 💡 Top 5 Features

- Provides dedicated physical or hosted network connections to AWS that can offer more consistent performance than typical internet paths for hybrid workloads.
- Supports private virtual interfaces to access VPCs so traffic can stay on private IP space instead of traversing the public internet.
- Integrates with AWS Direct Connect Gateway and AWS Transit Gateway to share a single connection across multiple VPCs and Regions, simplifying large hybrid networks.
- Can be combined with AWS Site-to-Site VPN for encrypted connectivity or failover paths, improving security and resilience for hybrid connectivity.
- Offers link aggregation support so multiple connections can be grouped to increase available bandwidth and provide redundancy at the connection layer.

## ✅ Top 5 Use Cases

- Establishing stable, high-throughput connectivity between a primary data center and multiple AWS VPCs when internet variability does not meet application latency or consistency needs.
- Building a hybrid cloud network where enterprise applications in a corporate WAN require private IP connectivity to AWS resources without routing over the public internet.
- Supporting data replication or batch data transfer from on-premises storage or databases to AWS services when predictable, dedicated bandwidth is required.
- Connecting multiple geographically dispersed offices through an existing WAN into AWS via a central Direct Connect location for access to shared cloud-hosted services.
- Adding a private link for workloads that have compliance or governance requirements to avoid using the public internet for connectivity between on-premises environments and AWS.

## 🏗 Architecture Placement

AWS Direct Connect sits at the network edge between customer-controlled infrastructure and the AWS global network, typically at an AWS Direct Connect location. Customer routers in data centers or colocation facilities connect through network providers and cross-connects to AWS Direct Connect ports. From there, traffic is routed to AWS services such as VPCs using private virtual interfaces and constructs like AWS Direct Connect Gateway or Transit Gateway. It is part of the connectivity layer and interacts closely with VPC routing, VPNs, and on-premises network design, forming a critical failure boundary for hybrid workloads.

## 🌍 5 Real-World Examples

- A financial services firm connects its trading systems in a data center to AWS through Direct Connect to achieve more consistent connectivity for latency-sensitive risk analytics workloads.
- A healthcare provider uses Direct Connect from its primary hospital data center to AWS to support hybrid electronic health record applications that require private connectivity to backend databases in VPCs.
- A retail company links its central warehouse systems to AWS analytics platforms over Direct Connect so large volumes of operational data can be transferred with predictable network paths.
- A telecommunications provider uses Direct Connect to integrate its on-premises network management systems with VPC-based microservices, ensuring traffic flows over a controlled private network path.
- A government agency connects its on-premises secure network to isolated VPCs via Direct Connect and additional encryption controls to meet internal governance for restricted internet exposure.

## 🎓 AWS Exam Clues

- Requirement mentions dedicated or private network connectivity from an on-premises data center to AWS instead of using the internet, indicating AWS Direct Connect.
- Scenario emphasises consistent network performance or reduced variability in latency for hybrid workloads rather than bursty web traffic, pointing to Direct Connect over VPN-only solutions.
- Design calls for sharing a single physical connection across multiple VPCs and possibly multiple Regions, often combined with AWS Direct Connect Gateway or AWS Transit Gateway.
- Compliance or governance requirements specify that traffic should not traverse the public internet, but still need IP-level connectivity between on-premises and VPCs, suggesting Direct Connect.
- Hybrid design mentions using both private connectivity and VPN for encryption or backup, where Direct Connect provides primary private connectivity and Site-to-Site VPN offers encryption or failover.

## 📝 Quick Revision

> AWS Direct Connect provides dedicated network links from customer environments into the AWS global network for private, IP-based connectivity to AWS resources. It is appropriate when hybrid workloads need more consistent network paths or governance requires avoiding public internet transit. Design considerations include building redundancy across locations or connections and combining it with VPN or Transit Gateway for encryption, failover, and multi-VPC connectivity.

## 🏷 Keywords

`Dedicated connection` • `Private connectivity` • `Hybrid networking` • `Direct Connect location` • `Virtual interface` • `Private VIF` • `Public VIF` • `AWS Direct Connect Gateway` • `Transit Gateway integration` • `Cross-connect` • `Link aggregation` • `Hybrid WAN`
