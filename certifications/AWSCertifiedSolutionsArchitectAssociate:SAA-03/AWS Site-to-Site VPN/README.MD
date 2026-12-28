# AWS Site-to-Site VPN

`AWS Site-to-Site VPN provides IPSec VPN connections between your on-premises networks or other clouds and your Amazon VPCs over the public internet. It establishes encrypted tunnels between a customer gateway device and an AWS virtual private gateway or AWS Transit Gateway. It is typically used to extend private IP connectivity securely from data centers and branch offices into AWS.`

## 🗂 Resource Category

Networking and Content Delivery

## 🧠 Exam Memory Hook

> **Think: "Encrypted network link over the internet between data center and VPC = AWS Site-to-Site VPN"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS provisions and operates the VPN endpoints inside AWS such as virtual private gateways and Transit Gateways that terminate Site-to-Site VPN tunnels. AWS manages and patches the underlying physical network infrastructure, data center facilities, and the software platform that implements the AWS side of the IPSec VPN endpoints. AWS secures the AWS-managed network fabric and control plane and provides configuration options, monitoring metrics, and logs for the VPN connections.

**Customer responsibilities:** The customer designs the network topology, chooses between virtual private gateway or Transit Gateway, and configures routing, security groups, and network ACLs in their VPC. The customer must configure, secure, and maintain the on-premises VPN devices or software appliances, including IPSec policies, BGP settings when used, and routing on-premises. The customer monitors tunnel status, handles key rotation schedules where applicable, reacts to alarms, and updates configurations when networks, prefixes, or security requirements change.

**Patching responsibilities:** AWS patches and maintains the physical hardware, networking equipment, hypervisors, and VPN endpoint software that run inside AWS for Site-to-Site VPN. The customer patches firmware and software on customer gateway devices, such as routers, firewalls, and virtual appliances, as well as any operating systems hosting software-based VPN endpoints. There is no guest operating system for the AWS-managed VPN endpoints exposed to the customer, but customers remain responsible for patching any OS, runtimes, libraries, and applications on their own side of the connection.

## 🎯 Commonly Used With

- Amazon VPC
- AWS Transit Gateway
- AWS Direct Connect
- Amazon CloudWatch
- AWS Identity and Access Management

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    DC["On-premises data center"]
    CGW["Customer gateway device (router/firewall)"]
    INET["Public internet"]
    VGW["Virtual private gateway (or AWS Transit Gateway)"]
    VPC["Amazon VPC"]
    APP["Application instances in private subnets"]

    DC --> CGW
    CGW <-->|IPSec tunnels| INET
    INET <-->|Encrypted traffic| VGW
    VGW --> VPC
    VPC --> APP

    subgraph OnPrem["Customer network"]
        DC
        CGW
    end

    subgraph AWS["AWS region"]
        VGW
        VPC
        APP
    end
```

## 💡 Top 5 Features

- Creates IPSec VPN tunnels between customer gateway devices and AWS VPN endpoints to provide encrypted connectivity over the public internet.
- Supports connecting to a virtual private gateway or AWS Transit Gateway so multiple VPCs or networks can share a single VPN attachment point.
- Integrates with dynamic routing using BGP to exchange routes between on-premises networks and AWS, helping adapt to routing changes without manual updates.
- Provides tunnel status metrics and logging through AWS services so customers can monitor availability and troubleshoot connectivity issues.
- Supports multiple tunnels per connection for increased availability by allowing traffic to fail over between tunnels when configured with appropriate routing on both sides.

## ✅ Top 5 Use Cases

- Securely extending a corporate data center network into a single VPC when dedicated connectivity like AWS Direct Connect is not required or not yet available.
- Providing encrypted connectivity from many branch offices to AWS by terminating multiple Site-to-Site VPN connections on an AWS Transit Gateway.
- Establishing a backup path to AWS for workloads that primarily use AWS Direct Connect but require an internet-based failover link for resilience.
- Connecting AWS to another cloud provider or partner network using IPSec so that private IP ranges can communicate securely between environments.
- Supporting disaster recovery scenarios where applications can fail over to AWS and access on-premises resources securely during migration or recovery windows.

## 🏗 Architecture Placement

AWS Site-to-Site VPN sits at the network edge of your VPC, terminating on a virtual private gateway or AWS Transit Gateway in a specific region. On-premises routers or firewalls initiate or accept IPSec tunnels over the public internet to this AWS edge endpoint. Once traffic is decrypted, routing sends packets into VPC subnets where resources such as EC2 instances, databases, or load balancers reside. It typically coexists with Direct Connect, security controls, and routing policies that define how traffic flows between on-premises networks and AWS resources.

## 🌍 5 Real-World Examples

- A financial services organization connects its primary data center to an AWS VPC using Site-to-Site VPN to access development and testing environments without exposing them to the internet.
- A healthcare provider uses multiple Site-to-Site VPN connections from regional clinics into a Transit Gateway so clinicians can securely access centralized clinical applications in AWS.
- A retail company configures Site-to-Site VPN as a backup path to its Direct Connect link, ensuring store systems retain connectivity to AWS-hosted inventory services during a circuit issue.
- A media company connects its on-premises video transcoding farm to an AWS VPC via Site-to-Site VPN so it can read and write media assets stored in the cloud during migration.
- A government agency uses Site-to-Site VPN between a secure on-premises network and AWS to allow selected internal applications to reach analytics workloads hosted in private subnets.

## 🎓 AWS Exam Clues

- Requirement mentions secure IP-level connectivity from on-premises to a VPC over the public internet rather than a private physical link, pointing to Site-to-Site VPN.
- Scenario describes using dynamic routing with BGP between on-premises and AWS for route exchange without manual updates, which aligns with Site-to-Site VPN capabilities.
- Design requires many VPCs or accounts to share the same encrypted on-premises connection via a central hub, which suggests using Site-to-Site VPN with AWS Transit Gateway.
- Workload needs a backup or failover link for AWS Direct Connect using internet-based encryption, commonly solved by adding an AWS Site-to-Site VPN connection.
- Question differentiates between connecting individual client devices and entire networks; when whole subnets need connectivity, Site-to-Site VPN is favored over AWS Client VPN.

## 📝 Quick Revision

> AWS Site-to-Site VPN provides encrypted IPSec tunnels between on-premises networks and AWS VPCs over the public internet. Use it for secure, network-level connectivity when you need to extend private IP space into AWS without dedicated circuits. Consider tunnel redundancy, routing design with virtual private gateways or Transit Gateway, and the impact of internet-path latency and availability on your workload.

## 🏷 Keywords

`IPSec tunnel` • `Customer gateway` • `Virtual private gateway` • `Transit Gateway attachment` • `BGP dynamic routing` • `Static routes` • `Encrypted over internet` • `Hybrid connectivity` • `VPN failover` • `Dual tunnels` • `Backup to Direct Connect` • `On-premises integration`
