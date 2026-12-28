# AWS Outposts

`AWS Outposts is a family of fully managed AWS infrastructure and services that run in your on-premises or co-location facility. It extends selected AWS services, APIs, and tools to local racks for low-latency or data residency–sensitive workloads. It is typically used as a hybrid cloud building block that operates as an extension of an AWS Region into your data center network.`

## 🗂 Resource Category

Compute • Migration and Transfer

## 🧠 Exam Memory Hook

> **Think: "AWS cloud APIs + on-premises rack + low-latency or data residency = AWS Outposts"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS is responsible for designing, delivering, installing (for Outposts rack), and operating the Outposts hardware and its AWS-managed control plane components. AWS manages and patches the physical servers, storage, networking hardware within the Outpost, and the AWS-managed service software layers that provide supported services such as Amazon EC2 and Amazon EBS. AWS monitors hardware health, replaces failed components, and maintains connectivity between the Outpost and its parent AWS Region when that connectivity exists. AWS also secures the underlying infrastructure layers similar to those in AWS Regions, including physical security and the virtualization layer for supported managed services.

**Customer responsibilities:** The customer is responsible for providing suitable facility space, power, cooling, and network connectivity for the Outpost when using Outposts rack. The customer configures VPC networking, security groups, IAM policies, subnets, routing, and any integrated on-premises network devices such as routers, firewalls, and switches. The customer manages operating systems, applications, and data that run on services such as EC2 instances or container platforms deployed on Outposts, including account-level security, backup strategy, and resilience planning across Region and on-premises. The customer must plan for failure domains, including potential Region connectivity loss, and configure monitoring, incident response, and change management for workloads hosted on Outposts.

**Patching responsibilities:** AWS patches and maintains the physical Outposts hardware, its firmware, and the AWS-managed virtualization and service platforms that run supported services on the Outpost. For EC2 instances and similar compute resources running on Outposts, the customer patches the guest operating systems, installed runtimes, frameworks, and application dependencies, just as in a standard Region deployment. The customer is also responsible for updating their deployed applications, container images, and configuration, as well as any on-premises network and facility systems that integrate with the Outpost. There is no customer responsibility for patching the Outposts hardware itself or the AWS-managed control software that enables Outposts to function as an extension of the AWS Region.

## 🎯 Commonly Used With

- Amazon EC2
- Amazon EBS
- Amazon VPC
- AWS Direct Connect
- AWS Identity and Access Management

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["On-premises users"]
    CORP["Corporate LAN"]
    FW["On-premises firewall"]
    DX["AWS Direct Connect or VPN"]
    OP["AWS Outposts rack"]
    OPVPC["VPC (Outposts subnet)"]
    EC2OP["Amazon EC2 on Outposts"]
    RREG["AWS Region"]
    VPCREG["VPC (Region subnets)"]
    S3REG["Amazon S3 (Region)"]
    CW["Amazon CloudWatch (Region)"]

    U --> CORP
    CORP --> FW
    FW --> OP
    OP --> OPVPC
    OPVPC --> EC2OP

    OP --- DX
    DX --> RREG
    RREG --> VPCREG
    EC2OP --> DX
    VPCREG --> S3REG

    EC2OP --> CW

The corporate LAN routes traffic to applications running on EC2 instances hosted on AWS Outposts subnets, while the Outpost maintains a service link to the parent Region for control plane and integrated services.
```

## 💡 Top 5 Features

- Provides fully managed AWS infrastructure in your data center, allowing workloads to run locally while using familiar AWS APIs and tooling for hybrid designs.
- Supports running selected AWS services such as Amazon EC2 and Amazon EBS on the Outpost, enabling consistent compute and storage primitives across Region and on-premises.
- Maintains a logical extension of your Amazon VPC into the Outpost, simplifying network design with a single VPC spanning Region and local subnets.
- Integrates with AWS control-plane services in the parent Region, so you can use the same IAM, monitoring, and deployment pipelines for Outposts-based workloads.
- Can reduce application latency to on-premises users or equipment by hosting compute physically close to where data is generated or consumed while still integrating with the AWS Region.

## ✅ Top 5 Use Cases

- Running latency-sensitive manufacturing or healthcare applications on-premises while using AWS services and APIs for deployment and management.
- Supporting workloads with strict data residency or local processing requirements by keeping data and compute within a specific facility but under AWS-managed infrastructure.
- Modernizing existing on-premises applications by gradually migrating components onto Outposts-based EC2 instances without moving entirely to an AWS Region at once.
- Providing local processing and caching for branch offices or co-location sites while storing long-term data or backups in an AWS Region via VPC connectivity.
- Hosting edge analytics or control systems that must interact with local equipment in real time while sending summaries or batch data to cloud services for further processing.

## 🏗 Architecture Placement

AWS Outposts sits in the customer data center or co-location facility as a physical extension of an AWS Region, logically attached to a VPC in that Region. On-premises users, systems, or networks send traffic to applications running on EC2 instances or other supported services on the Outpost via local LAN routing. The Outpost connects back to the parent Region using a service link over the customer network, which can be integrated with AWS Direct Connect or VPN for secure connectivity. It typically integrates with regional services such as IAM, CloudWatch, S3, and others while forming a separate failure domain when connectivity to the Region is interrupted.

## 🌍 5 Real-World Examples

- A hospital runs a clinical system on AWS Outposts to keep patient data and critical applications inside the facility while integrating with regional analytics services.
- A manufacturing plant uses AWS Outposts to host low-latency control applications near factory equipment and forwards aggregated telemetry to an AWS Region for analysis.
- A financial trading firm deploys trading gateways on Outposts in a co-location site to reduce network hops while still using regional AWS services for risk calculations.
- A retail chain installs Outposts racks in regional data centers to run local point-of-sale and inventory services with consistent AWS tooling and centralized governance.
- A telecommunications provider uses AWS Outposts at edge locations to host network functions and customer-facing APIs close to users while coordinating with central systems in an AWS Region.

## 🎓 AWS Exam Clues

- Requirement to run AWS services on-premises or in a co-location facility using the same APIs and tools as in the Region strongly indicates AWS Outposts.
- Scenarios mentioning ultra-low latency to on-premises equipment or data sources while retaining AWS-managed infrastructure frequently align with AWS Outposts rather than only using Direct Connect.
- A need for consistent hybrid networking where a single VPC spans both Region and on-premises subnets suggests using AWS Outposts instead of a purely on-premises stack.
- If the question highlights data residency or local processing requirements with AWS-managed hardware in the customer facility, AWS Outposts is a likely design choice.
- When comparing with AWS Local Zones or AWS Wavelength, explicit on-premises or customer data center deployment points toward AWS Outposts as the hybrid option.

## 📝 Quick Revision

> AWS Outposts delivers fully managed AWS infrastructure and selected services into your data center as a logical extension of an AWS Region. Use it when you need low-latency or data residency–sensitive workloads to run on-premises while still relying on AWS APIs, IAM, and tooling. Design carefully for the Outpost as a separate failure domain and consider connectivity, hybrid networking, and where data is stored for resilience and cost.

## 🏷 Keywords

`hybrid cloud` • `on-premises AWS` • `Outposts rack` • `VPC extension` • `low latency to data center` • `local data processing` • `Region service link` • `managed hardware on-prem` • `data residency` • `co-location deployment` • `EC2 on Outposts` • `EBS on Outposts`
