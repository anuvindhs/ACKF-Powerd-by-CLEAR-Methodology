# Amazon VPC

`Amazon VPC (Virtual Private Cloud) lets you create logically isolated virtual networks in an AWS Region where you place and control AWS resources such as EC2 instances. It provides configurable IP addressing, subnets, routing, and network access controls similar to a traditional data center network. It usually acts as the network foundation for compute, database, and many other services in your AWS architecture.`

## 🗂 Resource Category

Networking and Content Delivery • Security, Identity, and Compliance

## 🧠 Exam Memory Hook

> **Think: Isolated virtual network with full control of IPs, subnets, routing, and security boundaries = Amazon VPC**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS designs, operates, and patches the underlying physical network infrastructure, including data center facilities, networking hardware, cabling, and the virtualization layer that enables VPC isolation. AWS maintains the VPC control plane APIs, ensures network segmentation between accounts and Regions, and operates managed networking features such as VPC peering, AWS PrivateLink endpoints, and VPN and Direct Connect termination on the AWS side. AWS secures and patches the systems that implement VPC routing, security groups, network ACL enforcement, and DHCP and DNS infrastructure used by VPCs.

**Customer responsibilities:** The customer designs the VPC architecture, including CIDR ranges, subnet layout, routing tables, internet and NAT gateway placement, and connectivity with on-premises networks. The customer configures and maintains security groups, network ACLs, VPC endpoints, and any bastion hosts or edge resources used to reach private workloads. The customer monitors network traffic and logs (for example, with VPC Flow Logs), manages IP addressing to avoid overlaps, and ensures that access controls meet organizational security and compliance requirements.

**Patching responsibilities:** AWS is responsible for patching the physical network devices, routers, switches, and the virtualization layer that isolates VPCs, as well as the managed VPC control plane components. There is no guest operating system associated with the VPC itself, but for resources placed inside a VPC such as Amazon EC2 instances or self-managed appliances, the customer patches the OS, runtimes, libraries, and applications. The customer also keeps configurations such as security groups, route tables, and VPN device firmware (on the customer side) up to date to meet security and operational requirements.

## 🎯 Commonly Used With

- Amazon EC2
- Elastic Load Balancing
- Amazon RDS
- AWS Transit Gateway
- AWS Direct Connect

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    I["Internet user"]
    IGW["Internet Gateway"]
    VPC["Amazon VPC"]
    PUBSUB["Public subnet"]
    PRISUB["Private subnet"]
    ALB["Application Load Balancer"]
    EC2["Amazon EC2 (app servers)"]
    RDS["Amazon RDS (database)"]
    NAT["NAT Gateway"]
    RT_PUB["Public route table"]
    RT_PRI["Private route table"]

    I --> IGW
    IGW --> ALB
    ALB --> EC2

    VPC --> PUBSUB
    VPC --> PRISUB

    PUBSUB --> ALB
    PUBSUB --> NAT

    PRISUB --> EC2
    PRISUB --> RDS

    RT_PUB --> IGW
    RT_PUB --> PUBSUB

    RT_PRI --> NAT
    RT_PRI --> PRISUB
```

## 💡 Top 5 Features

- Support for custom IPv4 and IPv6 CIDR blocks, public and private subnets, and multiple route tables allows you to design segmented networks that match your IP plan and isolation needs.
- Security groups and network ACLs provide stateful and stateless filtering so you can tightly control which traffic is allowed to and from resources in each subnet.
- Integration with internet gateways, NAT gateways, and egress-only internet gateways enables controlled outbound and inbound internet connectivity for selected subnets.
- VPC peering, AWS Transit Gateway, and AWS PrivateLink support private connectivity between VPCs, accounts, and supported AWS services without exposing traffic to the public internet.
- Support for VPN connections and AWS Direct Connect allows hybrid networking between on-premises environments and VPCs to meet latency, compliance, or data residency requirements.

## ✅ Top 5 Use Cases

- Hosting web and application tiers in public and private subnets to separate externally accessible endpoints from internal services while controlling access with security groups.
- Building hybrid architectures where on-premises data centers connect to VPCs using VPN or Direct Connect to extend private IP address spaces into AWS.
- Isolating workloads that require strict network separation, such as development, test, and production environments, into separate VPCs with controlled connectivity between them.
- Creating multi-tier architectures where databases, caches, and internal APIs are placed in private subnets with no direct internet exposure, improving the security posture.
- Implementing central networking patterns using AWS Transit Gateway and shared services VPCs to standardize connectivity, inspection, and egress for multiple application VPCs.

## 🏗 Architecture Placement

Amazon VPC is a regional, account-scoped virtual network that forms the foundation where you place compute, database, and many other resources. Traffic typically enters the VPC through internet gateways, VPN connections, Direct Connect, or VPC endpoints and is distributed using subnets, route tables, and load balancers. The VPC then connects to other VPCs, on-premises networks, and supported AWS services through VPC peering, AWS Transit Gateway, AWS PrivateLink, or edge connectivity. Its configuration defines key security and failure boundaries, such as which subnets are public, which are private, and how Availability Zones are used.

## 🌍 5 Real-World Examples

- A financial services organization deploys trading applications into multiple subnets across several Availability Zones within a VPC to improve fault isolation and control external access.
- A healthcare provider connects its on-premises data center to a VPC using VPN, allowing clinical applications to securely access cloud-hosted analytics workloads over private IPs.
- A retail company creates separate VPCs for development, staging, and production environments and controls connectivity between them using AWS Transit Gateway to reduce blast radius.
- A media streaming platform hosts stateless application servers in public subnets behind load balancers and places databases and caches in private subnets to limit inbound exposure.
- A government agency uses VPC endpoints to access services such as Amazon S3 and Amazon DynamoDB from private subnets without sending traffic over the public internet.

## 🎓 AWS Exam Clues

- Requirement mentions isolated virtual network, custom IP ranges, and control over subnets, routing, and security groups in a Region, pointing to Amazon VPC.
- Scenario describes separating public-facing web servers from private databases using subnets and security groups, indicating a VPC design question.
- Question discusses connecting on-premises networks to AWS using VPN or Direct Connect over private IPs, typically involving VPC configuration and hybrid networking patterns.
- Need to keep traffic to AWS services off the public internet while staying within a private subnet suggests using VPC endpoints in an Amazon VPC.
- Requirement to implement network-level segmentation between environments or workloads, sometimes with separate accounts, often implies multiple VPCs connected by peering or AWS Transit Gateway.

## 📝 Quick Revision

> Amazon VPC is your configurable virtual network in AWS, where you define IP ranges, subnets, routing, and network access controls for your workloads. Use it to isolate, segment, and securely connect compute and data resources within and across environments and to on-premises. For production design, pay attention to CIDR planning, Availability Zone placement, internet and hybrid connectivity, and how security groups and network ACLs define your access and failure boundaries.

## 🏷 Keywords

`CIDR block` • `Public subnet` • `Private subnet` • `Route table` • `Internet Gateway` • `NAT Gateway` • `Security group` • `Network ACL` • `VPC peering` • `AWS PrivateLink` • `VPN connection` • `AWS Transit Gateway`
