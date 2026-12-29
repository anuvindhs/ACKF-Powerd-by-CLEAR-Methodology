# VMware Cloud on AWS

`VMware Cloud on AWS is a jointly engineered service that runs VMware Software-Defined Data Center (SDDC) stacks on AWS infrastructure. It lets you run vSphere-based workloads on dedicated, bare-metal AWS hosts while managing them with familiar VMware tools. It typically acts as a VMware-managed cluster that connects to native AWS services inside an AWS Region VPC.`

## 🗂 Resource Category

Migration and Transfer • Compute

## 🧠 Exam Memory Hook

> **Think: "vSphere workloads + minimal refactor on AWS = VMware Cloud on AWS"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS provides and operates the underlying physical infrastructure, networking, power, cooling, and the dedicated bare-metal hosts on which VMware SDDC runs. AWS is responsible for securing and patching AWS-owned facilities, hardware, and the virtualization layer that exposes the bare-metal capacity to the VMware-managed SDDC. AWS manages the regional networking constructs such as AWS backbone connectivity and the Amazon VPC infrastructure that peers with or connects to the VMware Cloud on AWS SDDC environment when configured.

**Customer responsibilities:** The customer is responsible for deciding which workloads run on VMware Cloud on AWS, configuring and securing guest operating systems, applications, and data, and controlling access through IAM, VMware access controls, and network rules. The customer configures connectivity to on-premises environments, sets up and manages security groups, VPNs or AWS Direct Connect, and integrates with native AWS services such as storage, databases, and monitoring. The customer must also design backup, disaster recovery, and business continuity processes using VMware tools and/or AWS services and monitor workload health, performance, and costs.

**Patching responsibilities:** AWS patches and maintains the underlying physical infrastructure and the host-level platform used to run VMware SDDC. VMware generally maintains and patches the SDDC software stack (vSphere, vSAN, NSX, and related VMware components) running on these hosts. The customer is responsible for patching guest operating systems, middleware, databases that they manage inside virtual machines, application libraries, and custom applications; they also decide when and how to apply in-guest agents or additional security controls. If the customer deploys additional third-party or custom components alongside the VMware environment, they are responsible for patching and maintaining those components as well.

## 🎯 Commonly Used With

- AWS Direct Connect
- AWS Site-to-Site VPN
- Amazon S3
- Amazon VPC
- AWS Identity and Access Management

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    OP["On-premises VMware cluster"]
    DX["AWS Direct Connect or VPN"]
    SDDC["VMware Cloud on AWS SDDC"]
    VPC["Amazon VPC (native services)"]
    EC2["Amazon EC2 (native apps)"]
    S3["Amazon S3 (backups, data store)"]
    IAM["AWS IAM (access control)"]

    OP --> DX
    DX --> SDDC
    SDDC --> VPC
    VPC --> EC2
    VPC --> S3
    IAM --> VPC
    IAM --> SDDC
```

## 💡 Top 5 Features

- Runs a full VMware Software-Defined Data Center stack on dedicated bare-metal AWS hosts, allowing existing vSphere workloads to move with minimal changes.
- Supports hybrid connectivity between on-premises VMware environments and VMware Cloud on AWS using options such as AWS Direct Connect or VPN, enabling extended data centers.
- Integrates with Amazon VPC so VMware-based workloads can privately access native AWS services such as storage, databases, and analytics when configured.
- Uses familiar VMware management tools and APIs so operations teams can apply existing processes for provisioning, monitoring, and lifecycle management of virtual machines.
- Supports elastic host-level scaling of the SDDC cluster so capacity can be increased or decreased by adding or removing VMware Cloud on AWS hosts when operationally required.

## ✅ Top 5 Use Cases

- Rehosting large vSphere workloads into AWS when application refactoring is not immediately feasible but migration timelines are short.
- Implementing hybrid architectures where on-premises VMware environments burst to VMware Cloud on AWS for seasonal or project-based capacity while maintaining consistent tools and processes.
- Providing a disaster recovery target for on-premises VMware workloads by replicating virtual machines to VMware Cloud on AWS and failing over when the primary site is unavailable.
- Co-locating VMware applications near native AWS services to gradually modernize or integrate with managed databases, analytics, or storage while keeping the core workload on vSphere.
- Consolidating regional data centers by moving legacy VMware workloads into VMware Cloud on AWS to reduce physical footprint while maintaining familiar VMware operations.

## 🏗 Architecture Placement

VMware Cloud on AWS typically sits as a VMware SDDC cluster running on dedicated AWS bare-metal hosts within an AWS Region and connects to an Amazon VPC. On-premises data centers usually connect to this SDDC using AWS Direct Connect or VPN to form a hybrid environment. The SDDC network is often linked to a customer VPC, where native services such as Amazon S3, Amazon EC2, and managed databases run. Failure boundaries include individual VMware hosts, the SDDC cluster, connectivity between on-premises and AWS, and any peering or transit networking between the SDDC and native AWS VPCs.

## 🌍 5 Real-World Examples

- A financial services organization moves a portfolio of critical vSphere-based risk analysis applications to VMware Cloud on AWS to exit a data center while retaining existing VMware controls.
- A healthcare provider uses VMware Cloud on AWS as a secondary site for their on-premises electronic medical record system, enabling controlled failover during regional outages.
- A global retailer extends its on-premises VMware environment into VMware Cloud on AWS to handle seasonal web traffic peaks without expanding its physical hardware footprint.
- A telecommunications company connects its VMware Cloud on AWS SDDC to an Amazon VPC to store call detail records in Amazon S3 and process them with native analytics services.
- An education institution migrates legacy administrative systems to VMware Cloud on AWS to be closer to managed databases in AWS while deferring full application modernization.

## 🎓 AWS Exam Clues

- Scenario mentions large existing vSphere estate, minimal refactoring, and fast migration to AWS while keeping VMware tools and processes unchanged.
- Requirement describes hybrid operations between on-premises VMware and AWS with consistent VM formats and management interfaces across both environments.
- Question mentions using AWS Direct Connect or VPN to extend a data center into AWS while retaining VMware features such as vMotion and vSphere-based management.
- Design constraint highlights running VMware workloads close to native AWS services for gradual modernization rather than direct migration to Amazon EC2 or containers.
- Background knowledge scenario contrasts rehosting vSphere VMs on VMware Cloud on AWS with replatforming to Amazon EC2, Amazon ECS, or Amazon EKS for cloud-native workloads.

## 📝 Quick Revision

> VMware Cloud on AWS runs a full VMware SDDC stack on dedicated AWS hosts so you can move vSphere workloads to AWS with minimal changes. It is appropriate when you need rapid migration or hybrid VMware operations and prefer to keep existing VMware tools and processes. Consider host-level capacity planning, connectivity between on-premises and AWS, and the cost of dedicated hosts and data transfer when designing with this service.

## 🏷 Keywords

`vSphere workloads` • `VMware SDDC` • `bare-metal hosts` • `hybrid cloud` • `vMotion to cloud` • `Direct Connect integration` • `VPN connectivity` • `VPC integration` • `legacy migration` • `data center extension` • `disaster recovery target` • `minimal refactor`
