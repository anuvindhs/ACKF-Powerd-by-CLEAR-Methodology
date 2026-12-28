# Amazon VPC

`Amazon VPC (Virtual Private Cloud) lets you create an isolated, logically separate network inside AWS where you place and control your resources. You configure IP address ranges, subnets, routing, and basic network security for services such as Amazon EC2. It sits at the core of most AWS architectures, acting as the private network foundation for your applications.`

## 🗂 Resource Category

Networking and Content Delivery • Security, Identity, and Compliance

## 🧠 Exam Memory Hook

> **Think: "Private network + control IPs, subnets, and routing = Amazon VPC"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS designs, operates, and secures the underlying physical network infrastructure, including data centers, cabling, routers, and switches that support Amazon VPC. AWS maintains and patches the VPC control plane that processes API calls for VPC, subnets, route tables, security groups, and network ACLs. AWS manages the hypervisor network virtualization layer that presents virtual networks and interfaces to customer resources.

**Customer responsibilities:** The customer designs the VPC layout, including CIDR ranges, subnet structure (public and private), route tables, and network segmentation according to business and security needs. The customer configures and maintains security groups, network ACLs, routing rules, internet gateways, NAT gateways, and connectivity options such as VPNs and AWS Direct Connect. The customer is responsible for monitoring traffic, enforcing network security policies, and ensuring that resources placed in the VPC (such as EC2, RDS, or containers) are configured securely and appropriately for the network design.

**Patching responsibilities:** AWS patches and maintains the physical networking equipment, the virtualization layer that provides VPC networking, and the managed control plane APIs. Customers patch operating systems, runtimes, and applications running on resources attached to the VPC, such as EC2 instances, self-managed databases, or container tasks. For managed services placed in a VPC (such as managed databases or load balancers), AWS typically patches the service platform while the customer remains responsible for configuration, access control, and application-level libraries and dependencies; there is no customer-accessible operating system to patch for the VPC networking layer itself.

## 🎯 Commonly Used With

- Amazon EC2
- Elastic Load Balancing
- Amazon RDS
- AWS Direct Connect
- AWS Site-to-Site VPN

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["User device"]
    I["Internet"]
    IGW["Internet Gateway"]
    ALB["Application Load Balancer (public subnet)"]
    VPC["Amazon VPC"]
    PUB["Public subnet"]
    PRIV["Private subnet"]
    EC2["Amazon EC2 (app servers)"]
    RDS["Amazon RDS (database)"]
    NAT["NAT Gateway"]
    U --> I
    I --> IGW
    IGW --> PUB
    VPC --> PUB
    VPC --> PRIV
    PUB --> ALB
    ALB --> EC2
    PRIV --> EC2
    PRIV --> RDS
    PRIV --> NAT
    NAT --> IGW
```

## 💡 Top 5 Features

- Lets you define your own IP address ranges (CIDR blocks) and subnets to structure your AWS network similarly to an on-premises data center.
- Provides security groups that act as stateful virtual firewalls for instances and ENIs to control inbound and outbound traffic by rule.
- Supports route tables so you can direct traffic between subnets, to the internet, or to on-premises networks using VPN or AWS Direct Connect.
- Enables isolation and segmentation through multiple subnets, private subnets without direct internet access, and optional VPC peering or transit connectivity.
- Integrates with internet gateways and NAT gateways so resources in your VPC can reach the internet in a controlled and auditable way.

## ✅ Top 5 Use Cases

- Hosting a web application where public subnets hold load balancers and private subnets hold application servers and databases for better security separation.
- Creating a secure network environment for internal line-of-business applications that should only be reachable from a corporate network through VPN or AWS Direct Connect.
- Migrating on-premises applications to AWS while preserving IP address structures and routing relationships using hybrid networking.
- Building multi-tier architectures where each tier (web, application, database) lives in different subnets with tightly controlled traffic between them.
- Segmenting workloads by environment, such as separate VPCs for development, testing, and production, with controlled connectivity between them.

## 🏗 Architecture Placement

Amazon VPC sits at the network layer of your AWS account and provides the private networking environment into which you deploy many compute and database resources. Traffic typically enters or leaves the VPC through internet gateways, NAT gateways, VPN connections, load balancers, or Direct Connect links. Within the VPC, traffic flows between subnets according to route tables and is filtered by security groups and network ACLs. Other AWS services either run inside the VPC (such as EC2 and RDS) or connect to it using configured VPC endpoints or attachment options when supported.

## 🌍 5 Real-World Examples

- A retail company runs its e-commerce website in an Amazon VPC with public subnets for load balancers and private subnets for application servers and databases to reduce exposure.
- A bank connects its on-premises data center to an Amazon VPC using a VPN so back-office applications in AWS can communicate securely with core banking systems.
- A healthcare provider hosts an internal appointment management system in an Amazon VPC reachable only over AWS Direct Connect from clinic locations for controlled network access.
- A media streaming service uses Amazon VPC to isolate its transcoding workers in private subnets while load balancers in public subnets receive viewer requests.
- A government agency uses multiple Amazon VPCs for separate departments and connects them via centralized networking to maintain segmentation while allowing controlled resource sharing.

## 🎓 AWS Exam Clues

- Scenario mentions private, isolated network in AWS with control over IP ranges, subnets, and routing, pointing to Amazon VPC.
- Requirement to place EC2 instances in public and private subnets or to use security groups at the instance level indicates Amazon VPC is involved.
- Need to connect on-premises networks securely to AWS using VPN or Direct Connect into a defined AWS network often implies designing an Amazon VPC.
- Discussion of internet gateways, NAT gateways, or route tables in AWS questions usually relates to Amazon VPC design and configuration.
- Question contrasts network-level controls like security groups and network ACLs with other security tools, which is a strong indicator of Amazon VPC topics.

## 📝 Quick Revision

> Amazon VPC is your configurable private network inside AWS where you define IP ranges, subnets, routing, and basic network security for many resources. Use it whenever you run compute or databases that require controlled network access and segmentation. Costs are mainly driven by related components such as NAT gateways, data transfer, and connected networking services rather than by the basic VPC construct itself.

## 🏷 Keywords

`virtual private cloud` • `CIDR block` • `subnet` • `public subnet` • `private subnet` • `security group` • `network ACL` • `route table` • `internet gateway` • `NAT gateway` • `VPC peering` • `hybrid connectivity`
