# AWS Direct Connect

`AWS Direct Connect is a networking service that provides a dedicated, private network connection between your on-premises environment and AWS. It bypasses the public internet by using physical network links through AWS and partner locations. It is typically used alongside Amazon VPC to create more predictable network performance and support specific security or compliance needs.`

## 🗂 Resource Category

Networking and Content Delivery

## 🧠 Exam Memory Hook

> **Think: "Dedicated private line from data center to AWS = AWS Direct Connect"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS provisions, operates, and maintains the Direct Connect infrastructure in AWS locations, including routers, switches, and the service control plane. AWS secures and patches the physical networking equipment and underlying infrastructure that terminates the Direct Connect connection in AWS. AWS manages the virtual interfaces (VIFs) within the service once created, and ensures they can connect into AWS services such as Amazon VPC according to the configured settings. AWS provides service-level monitoring data for Direct Connect connections and link state within the AWS environment.

**Customer responsibilities:** The customer orders and manages the physical cross-connect or last-mile circuit from their data center, office, or colocation facility to the AWS Direct Connect location, usually through a network provider. The customer configures and secures their on-premises network devices (such as routers and firewalls), including BGP routing, VLANs, and any encryption they choose to use over Direct Connect. The customer designs the overall network architecture, including how Direct Connect and VPN may work together, and controls access to AWS resources via security groups, network ACLs, and routing rules in Amazon VPC. The customer monitors connection health from their side, plans for redundancy, and responds to operational events affecting their own infrastructure or circuits.

**Patching responsibilities:** AWS patches and maintains all AWS-owned physical networking infrastructure that powers Direct Connect, including devices in AWS Direct Connect facilities and the AWS side of the connection. The customer or their network provider is responsible for patching and upgrading any on-premises routers, switches, firewalls, and customer-owned equipment in colocation facilities. There is no guest operating system or application runtime within Direct Connect itself; patching responsibilities relate to network device firmware and software on the customer side and AWS-managed devices on the AWS side. Any hosts or applications that use Direct Connect, such as Amazon EC2 instances or on-premises servers, must be patched according to the responsibilities of those respective environments.

## 🎯 Commonly Used With

- Amazon VPC
- AWS Site-to-Site VPN
- Amazon CloudWatch
- AWS Transit Gateway
- AWS Identity and Access Management

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    DC["On-premises data center"]
    R1["Customer router"]
    DXLO["AWS Direct Connect location"]
    DXGW["AWS Direct Connect gateway"]
    TGW["AWS Transit Gateway (optional)"]
    VPC["Amazon VPC"]
    EC2["Amazon EC2 (workloads)"]

    DC --> R1
    R1 --> DXLO
    DXLO --> DXGW
    DXGW --> TGW
    TGW --> VPC
    VPC --> EC2
```

## 💡 Top 5 Features

- Provides dedicated network connections from customer premises or colocation facilities to AWS without traversing the public internet.
- Supports private virtual interfaces to connect directly to Amazon VPC, enabling private IP connectivity to AWS resources.
- Supports public virtual interfaces to access AWS public services using private connectivity from on-premises networks.
- Can be combined with AWS Site-to-Site VPN for a hybrid model that allows encrypted traffic and potential failover options.
- Integrates with AWS Direct Connect gateway and AWS Transit Gateway to scale connectivity across multiple VPCs and AWS Regions, depending on configuration options.

## ✅ Top 5 Use Cases

- Connecting a corporate data center to AWS with more consistent network performance than typical internet-based VPN connections.
- Building hybrid applications that span on-premises systems and Amazon VPC with low-jitter connectivity for workloads such as real-time data processing.
- Supporting regulatory or internal policy requirements that prefer private network paths over using the public internet for connectivity to cloud resources.
- Creating dedicated connectivity from a large office or campus network to AWS to access development, testing, or production environments in VPCs.
- Linking multiple on-premises locations to multiple Amazon VPC environments using Direct Connect gateway and, when used, AWS Transit Gateway for hub-and-spoke architectures.

## 🏗 Architecture Placement

AWS Direct Connect sits between your on-premises network and AWS networking services, providing a dedicated link into the AWS network. Customer routers in data centers or offices connect through a network provider to an AWS Direct Connect location, where the connection terminates on AWS equipment. From there, Direct Connect integrates with resources such as Amazon VPC, Direct Connect gateway, and optionally AWS Transit Gateway to reach workloads like Amazon EC2. It is part of the hybrid networking layer and works alongside, rather than replacing, internet connectivity and VPN where those are used.

## 🌍 5 Real-World Examples

- A financial services organization uses AWS Direct Connect from its primary data centers to an AWS Region to support trading applications that require predictable network performance to backend analytics systems in Amazon VPC.
- A healthcare provider connects its on-premises electronic medical records system to workloads in AWS over Direct Connect to help meet internal network security policies that limit internet exposure.
- A retail chain uses Direct Connect from its central headquarters network to AWS to reliably send point-of-sale transaction data into analytics and reporting systems running on Amazon EC2 and Amazon RDS.
- A telecommunications company links multiple regional network hubs to AWS via Direct Connect and a Direct Connect gateway so internal operations tools can securely access resources across several VPCs.
- An education institution uses Direct Connect from its campus network to AWS so that research workloads hosted on Amazon EC2 can transfer large datasets from on-premises storage with more predictable throughput than typical internet paths.

## 🎓 AWS Exam Clues

- Requirement for a dedicated private network link from an on-premises data center or colocation facility into AWS resources.
- Scenario mentions consistent network performance, reduced reliance on the public internet, or compliance policies restricting internet-based connectivity to AWS.
- Question describes hybrid connectivity with both Direct Connect and VPN, often focusing on resilience or encryption considerations between on-premises and AWS.
- Need to connect multiple VPCs or multiple Regions to a single on-premises network via a central connectivity point suggests using Direct Connect along with Direct Connect gateway or AWS Transit Gateway.
- Comparison with AWS Site-to-Site VPN where the key difference is dedicated physical connectivity versus encrypted tunnels over the internet.

## 📝 Quick Revision

> AWS Direct Connect provides dedicated physical network connectivity from on-premises environments into AWS, typically used to improve predictability and meet specific security or compliance needs. It is appropriate when workloads require stable connectivity between data centers and Amazon VPC, often in hybrid architectures. Charges are primarily driven by port capacity choices, data transfer, and how much traffic flows over the Direct Connect links, while access control is managed through IAM, routing, and VPC network controls.

## 🏷 Keywords

`Dedicated connection` • `Private connectivity` • `Hybrid networking` • `Direct Connect location` • `Virtual interface (VIF)` • `Direct Connect gateway` • `Last-mile circuit` • `BGP routing` • `Private VIF` • `Public VIF` • `Network provider` • `Colocation facility`
