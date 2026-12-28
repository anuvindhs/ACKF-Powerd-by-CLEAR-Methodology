# AWS Site-to-Site VPN

`AWS Site-to-Site VPN provides an IPsec VPN connection between your on-premises network (or another cloud) and your Amazon VPC over the public internet. It lets you extend your private network to AWS so that resources in your VPC can be reached using private IP addressing. It is commonly used as a secure connectivity option alongside AWS Direct Connect or for smaller and remote locations.`

## 🗂 Resource Category

Networking and Content Delivery

## 🧠 Exam Memory Hook

> **Think: Extend on-premises private network securely into a VPC over the internet = AWS Site-to-Site VPN**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS provisions and operates the VPN gateway components on the AWS side, including the AWS managed virtual private gateway or AWS Transit Gateway attachment that terminates the VPN. AWS secures and maintains the underlying physical network, data centers, and the service control plane that establishes and monitors VPN tunnels. AWS is responsible for patching and maintaining the infrastructure and software that provides the VPN endpoint functionality inside AWS.

**Customer responsibilities:** The customer configures VPN connections, including customer gateway details, routing options, and security parameters such as pre-shared keys and tunnel settings. The customer deploys, configures, secures, and maintains the customer gateway device or software on-premises or in another environment. The customer is responsible for network design, routing policies, firewall rules, monitoring connectivity and logs, and ensuring that only approved traffic flows over the VPN in line with organizational security requirements.

**Patching responsibilities:** AWS patches and maintains the physical hardware, networking equipment, and the VPN endpoint software that runs the AWS VPN gateway or Transit Gateway attachment. The customer patches and maintains the firmware, operating system, and VPN software on the customer gateway device or router, and updates any client-side networking components involved in the connection. There is no guest operating system running on behalf of the customer in the AWS-managed VPN endpoints; patching of any operating systems, runtimes, or applications in connected VPC resources (such as EC2 instances or on-premises servers) remains the customer's responsibility.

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
    ONP["On-premises network"]
    CGW["Customer gateway device"]
    INT["Public internet"]
    VGW["AWS Site-to-Site VPN (VPN endpoint)"]
    VPC["Amazon VPC"]
    EC2["Amazon EC2 instances"]
    TGW["AWS Transit Gateway (optional)"]

    ONP --> CGW
    CGW --> INT
    INT --> VGW
    VGW --> VPC
    VPC --> EC2
    VGW --> TGW
    TGW --> VPC
```

## 💡 Top 5 Features

- Supports encrypted IPsec VPN tunnels so that data between your network and AWS travels securely over the public internet.
- Integrates with Amazon VPC virtual private gateways or AWS Transit Gateway to connect multiple VPCs to on-premises networks.
- Supports static or dynamic routing using Border Gateway Protocol (BGP) to exchange routes between AWS and your network, depending on configuration.
- Provides two VPN tunnels per connection to improve availability when configured with redundant customer gateway devices.
- Allows you to create multiple VPN connections so different on-premises sites or networks can connect to one or more VPCs.

## ✅ Top 5 Use Cases

- Connecting an on-premises data center to a VPC so internal applications in AWS are reachable using private IPs without exposing them to the public internet.
- Providing secure connectivity from branch offices to AWS when those branches have their own VPN-capable routers or firewalls.
- Using as a backup path to AWS Direct Connect so that connectivity can continue over the internet if the dedicated link is unavailable.
- Connecting an organization’s virtual private cloud in another provider to AWS VPCs for hybrid or multi-cloud architectures.
- Enabling secure administrative access from corporate networks to backend workloads running in private subnets within a VPC.

## 🏗 Architecture Placement

AWS Site-to-Site VPN sits at the network edge of your AWS environment, terminating on a virtual private gateway attached to a VPC or on an AWS Transit Gateway. Traffic originates from your on-premises or external network, passes through your customer gateway device, and then over encrypted tunnels across the internet into AWS. Once in AWS, the VPN endpoint forwards traffic into your VPCs according to routing configuration, where it can reach resources such as EC2 instances, databases, or application load balancers. It is regional in scope because it connects into region-specific VPCs or Transit Gateways.

## 🌍 5 Real-World Examples

- A retail company links its headquarters data center to an Amazon VPC using Site-to-Site VPN so staff can securely access inventory systems hosted on EC2 without exposing them publicly.
- A healthcare provider connects multiple clinics to an AWS Transit Gateway via separate Site-to-Site VPNs so each clinic can use a shared patient records platform in AWS while keeping traffic encrypted.
- A financial services firm sets up Site-to-Site VPN as a failover path for its Direct Connect link to maintain secure access to trading applications hosted in AWS during connectivity issues.
- An education institution connects its campus network to AWS through Site-to-Site VPN so students and staff can use internal learning platforms running in private subnets.
- A media organization connects its video editing studios to a VPC via Site-to-Site VPN to transfer content securely to processing and storage workloads hosted in AWS.

## 🎓 AWS Exam Clues

- Scenario mentions extending an on-premises private network into a VPC securely over the public internet using a VPN device or router.
- Requirement states that traffic must use private IP addresses between on-premises and AWS without exposing workloads to the public internet.
- Question describes a hybrid architecture with encrypted connectivity but does not require a dedicated physical link, pointing to a VPN rather than Direct Connect.
- Scenario mentions using AWS Transit Gateway or a virtual private gateway with IPsec tunnels for connectivity to multiple VPCs.
- Requirement calls for a backup or secondary path to Direct Connect using encrypted internet-based connectivity to AWS.

## 📝 Quick Revision

> AWS Site-to-Site VPN provides encrypted IPsec tunnels between your on-premises or external networks and Amazon VPCs over the public internet. Use it when you need secure hybrid connectivity without deploying a dedicated physical circuit, or as a backup to AWS Direct Connect. For production, focus on correctly configuring routing, redundancy across the two tunnels, IAM for management access, and understand that charges are driven mainly by VPN connection hours and data transfer.

## 🏷 Keywords

`IPsec VPN` • `Customer gateway` • `Virtual private gateway` • `AWS Transit Gateway` • `Hybrid connectivity` • `Encrypted tunnel` • `On-premises network` • `Dynamic routing` • `Static routing` • `Redundant tunnels` • `Internet-based connection` • `Private IP access`
