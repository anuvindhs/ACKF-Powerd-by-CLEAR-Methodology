# AWS Outposts

`AWS Outposts is a family of services that extends native AWS infrastructure, services, APIs, and tools into customer premises or colocations. It provides AWS-managed racks or smaller form-factor devices that run selected AWS services locally while connecting to the nearest AWS Region. It is used when workloads need low-latency or local data processing but still want a consistent AWS experience and operations model.`

## 🗂 Resource Category

Compute • Migration and Transfer

## 🧠 Exam Memory Hook

> **Think: "AWS in your data center for low-latency or local data needs = AWS Outposts"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS designs, delivers, installs (for rack form factors), and operates the Outposts hardware, including physical servers, storage, networking equipment, and the underlying AWS service control plane running on the Outposts infrastructure. AWS monitors and maintains the hardware health and the Outposts service software layer, including firmware and hypervisor-level components. AWS also manages connectivity between Outposts and the associated AWS Region for control plane operations and supported managed services.

**Customer responsibilities:** The customer provides suitable physical environment, power, networking, and (where required) physical security controls for the Outposts equipment at their premises or colocation. The customer is responsible for configuring VPC networking on Outposts, IAM access, security groups, routing, and any workload-specific security controls. For resources like EC2 instances or databases running on Outposts, the customer configures, secures, and operates the guest operating systems, applications, data protection controls, and monitoring appropriate for their workloads.

**Patching responsibilities:** AWS patches the physical Outposts hardware, including firmware, and maintains the virtualization layer and Outposts service software that enables AWS-managed services to run on premises. The customer patches guest operating systems, middleware, runtimes, libraries, and applications running on EC2 instances or other customer-controlled compute on Outposts, similar to how they would in the AWS Region. For AWS managed services running on Outposts (such as certain database or container services when available), AWS patches the managed service platform, while customers remain responsible for schema, configurations, and application-level dependencies. Physical facility infrastructure such as power and cooling is maintained by the customer or their colocation provider, not by AWS.

## 🎯 Commonly Used With

- Amazon EC2
- Amazon VPC
- Amazon EBS
- Amazon RDS
- AWS Direct Connect

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["On-premises users"]
    CORP["Corporate network"]
    OPOUT["AWS Outposts rack"]
    OVPC["VPC on Outposts"]
    EC2O["Amazon EC2 on Outposts"]
    RDSO["Amazon RDS on Outposts (where supported)"]
    REG["AWS Region"]
    RVPC["VPC in Region"]
    DX["AWS Direct Connect or VPN"]
    S3["Amazon S3 in Region"]
    IAM["AWS Identity and Access Management"]

    U --> CORP
    CORP --> OPOUT
    OPOUT --> OVPC
    OVPC --> EC2O
    OVPC --> RDSO
    OPOUT --> DX
    DX --> REG
    REG --> RVPC
    RVPC --> S3
    IAM --> OPOUT
    IAM --> REG
```

## 💡 Top 5 Features

- Extends selected AWS infrastructure and services into customer premises so workloads can run locally with a consistent AWS control plane and APIs.
- Supports running Amazon EC2 instances and EBS volumes on Outposts for compute and storage with similar operational patterns as in an AWS Region.
- Provides local VPC subnets on Outposts that integrate with Amazon VPC in the associated Region for unified networking and routing.
- Integrates with AWS management tools such as AWS Identity and Access Management and Amazon CloudWatch for centralized access control and monitoring of Outposts resources.
- Maintains connectivity to an AWS Region so that control plane operations, backups, and regional services can be used alongside local Outposts workloads when configured.

## ✅ Top 5 Use Cases

- Running latency-sensitive applications on premises that need to stay under local network control while still using AWS APIs and tools.
- Supporting workloads that must keep data processing or storage inside a specific facility for regulatory or data residency reasons while integrating with AWS services.
- Modernizing an on-premises application by moving it onto EC2 on Outposts without moving it fully to a distant AWS Region.
- Providing a consistent hybrid environment for factories, hospitals, or branch sites that need local compute near equipment or users but centralized operations in AWS.
- Hosting local development or test environments that behave like the cloud for teams that must run workloads inside existing data centers or secure facilities.

## 🏗 Architecture Placement

AWS Outposts sits physically in a customer data center or colocation facility but logically connects into an AWS Region and its VPC networking. Applications, devices, or users on the local network typically send traffic to resources such as EC2 instances running on Outposts subnets. The Outposts infrastructure connects back to the associated Region over a network link so that regional services, storage, and management tools can be used together with local workloads. It effectively becomes an extension of the customer’s VPC, providing AWS-style infrastructure at the edge of their own network.

## 🌍 5 Real-World Examples

- A healthcare provider runs a patient record application on AWS Outposts in its hospitals so doctors access records with low latency while data stays on premises.
- A financial trading firm hosts part of its order-matching engine on Outposts in a colocation near an exchange to reduce network hops while managing it with AWS tools.
- A manufacturing company deploys machine-data processing workloads on Outposts installed in a factory to analyze data locally and send summaries to the AWS Region.
- A media production studio uses AWS Outposts to run high-performance render nodes inside its facility while integrating with regional storage and archive services.
- A government agency places AWS Outposts in a secure building to run workloads that must remain within a controlled facility but still use familiar AWS services and APIs.

## 🎓 AWS Exam Clues

- Requirement states that AWS services must run inside the company’s data center or colocation while still using native AWS APIs and operations.
- Scenario mentions ultra-low latency to on-premises systems or users and a need to keep compute physically close to existing equipment.
- Regulatory or data residency constraints require workloads or data to remain on premises but the team wants a consistent AWS environment.
- Architecture diagrams or wording describe Outposts as an extension of a VPC or as AWS-managed racks installed in customer facilities.
- Question contrasts running fully in an AWS Region versus running AWS infrastructure on premises, highlighting hybrid cloud or consistent tooling across locations.

## 📝 Quick Revision

> AWS Outposts brings AWS infrastructure and selected services into customer premises while remaining connected to an AWS Region for control and integration. It is appropriate when you need low-latency or local data processing but want the same APIs, tools, and management model as in AWS. Access control uses IAM and networking via VPC, and costs are influenced by chosen Outposts configuration and capacity commitment rather than per-instance on-demand metering alone.

## 🏷 Keywords

`AWS in your data center` • `Hybrid cloud` • `Outposts rack` • `Local AWS services` • `On-premises VPC subnets` • `Low-latency workloads` • `Data residency` • `EC2 on Outposts` • `EBS on Outposts` • `Regional connectivity` • `Consistent AWS APIs` • `Customer premises hardware`
