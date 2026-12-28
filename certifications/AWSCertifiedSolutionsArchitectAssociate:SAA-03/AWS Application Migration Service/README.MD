# AWS Application Migration Service

`AWS Application Migration Service (AWS MGN) is a managed service for lift-and-shift migration of physical, virtual, and cloud servers into AWS. It continuously replicates source servers at the block level to staging Amazon EC2 instances, then orchestrates test and cutover launches. It is typically used as the primary engine in rehost migration projects to move entire server workloads with minimal application changes.`

## 🗂 Resource Category

Migration and Transfer • Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Lift-and-shift servers + continuous block-level replication = AWS Application Migration Service"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS operates and secures the AWS Application Migration Service control plane, staging infrastructure, and underlying AWS hardware and network. AWS manages and patches the AWS-managed components that handle replication, conversion, and orchestration of launched target instances. AWS is responsible for the durability and operation of the underlying storage and compute resources that support the managed replication environment within AWS accounts, subject to the customer's configuration and lifecycle choices.

**Customer responsibilities:** The customer is responsible for selecting which source servers to migrate, configuring replication settings, choosing target AWS instance types, subnets, security groups, and storage options. The customer must validate application functionality after test and cutover launches, configure IAM access controls, and integrate migrated servers into existing backup, monitoring, and security tooling. The customer also determines decommissioning of source systems, handles change management, plans migration waves, and ensures compliance and data protection requirements are met.

**Patching responsibilities:** AWS patches the physical infrastructure, network, and managed replication service components that run as part of AWS Application Migration Service in AWS. The customer remains responsible for patching the guest operating system, application runtimes, middleware, and application code on both the source servers and the migrated Amazon EC2 instances. Any agents or software components installed on source servers as part of the migration must be maintained and uninstalled or updated by the customer according to project needs, while AWS maintains the hosted control plane and service-side components.

## 🎯 Commonly Used With

- Amazon EC2
- Amazon VPC
- AWS Identity and Access Management
- Amazon CloudWatch
- AWS Systems Manager

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    SRC["On-premises servers"]
    AG["AWS MGN replication agent"]
    MGN["AWS Application Migration Service"]
    STAGEEC2["Staging EC2 instances (replication)"]
    STAGESNAP["EBS volumes (staging data)"]
    CUTOUREC2["Cutover EC2 instances (production)"]
    VPC["Amazon VPC (target)"]
    CW["Amazon CloudWatch (monitoring)"]
    SSM["AWS Systems Manager (post-migration ops)"]

    SRC --> AG
    AG --> MGN
    MGN --> STAGEEC2
    STAGEEC2 --> STAGESNAP
    MGN --> CUTOUREC2
    CUTOUREC2 --> VPC
    CUTOUREC2 --> CW
    CUTOUREC2 --> SSM

    subgraph OnPrem["Source environment"]
        SRC
        AG
    end

    subgraph AWS["AWS account (target region)"]
        MGN
        VPC
        STAGEEC2
        STAGESNAP
        CUTOUREC2
        CW
        SSM
    end
```

## 💡 Top 5 Features

- Continuous block-level replication from source servers to AWS to minimize data loss during migration cutover windows.
- Staging area in the target AWS region that uses lightweight Amazon EC2 instances and Amazon EBS volumes to hold replicated data before final cutover.
- Automated conversion of source machines into bootable Amazon EC2 instances, reducing manual reconfiguration effort for rehost migrations.
- Support for test launches that allow validation of migrated servers in isolation before performing production cutover.
- Wave, launch, and lifecycle management capabilities that help organize and orchestrate large-scale migration projects across many servers.

## ✅ Top 5 Use Cases

- Rehost migration of a data center with many application servers to Amazon EC2 when application refactoring is not feasible in the short term.
- Moving legacy virtual machines from other clouds or hypervisors into AWS while keeping operating systems and applications largely unchanged.
- Performing phased migration waves where applications are tested in AWS using test launches before a scheduled production cutover.
- Reducing downtime during migration of critical line-of-business applications by using continuous replication and a short final cutover window.
- Standardizing server migration approach for an organization that wants a consistent, tool-driven process for discovery, replication, testing, and cutover.

## 🏗 Architecture Placement

AWS Application Migration Service typically sits between source environments and the target AWS region, acting as the replication and orchestration layer for server migration into Amazon EC2. Source servers send replicated block-level data through an installed agent or supported mechanism into a staging area managed in the customer's AWS account. The service then launches target EC2 instances into customer-selected VPC subnets and security groups, where they integrate with existing monitoring, backup, and operations tooling. It is regional, so customers choose target regions based on latency, compliance, and proximity requirements for the migrated workloads.

## 🌍 5 Real-World Examples

- A financial services organization migrates hundreds of Windows and Linux application servers from an on-premises data center to Amazon EC2 using AWS Application Migration Service to reduce manual rebuild effort.
- A healthcare provider moves legacy clinical systems from a virtualized environment into AWS using continuous replication to limit downtime during the cutover window.
- A retail company uses AWS Application Migration Service to rehost its e-commerce backend onto EC2 instances ahead of a data center contract expiry, then later refactors selected services.
- A telecommunications operator migrates internal support tools and ticketing systems into AWS, organizing servers into migration waves to coordinate with business change windows.
- An education institution consolidates multiple small data centers into a single AWS region and uses AWS Application Migration Service to standardize and automate server migrations.

## 🎓 AWS Exam Clues

- Scenario describes lift-and-shift of many existing servers into AWS with minimal changes and emphasis on rehosting rather than refactoring.
- Requirement mentions continuous replication of entire servers and short cutover windows to reduce downtime during migration.
- Question highlights staging area in AWS with eventual launch of EC2 instances representing the original servers.
- Design asks for a single migration service to handle physical, virtual, and cloud-based source servers moving into Amazon EC2.
- Scenario differentiates between migration (AWS Application Migration Service) and backup or disaster recovery tools, emphasizing permanent move rather than ongoing DR only.

## 📝 Quick Revision

> AWS Application Migration Service is used for lift-and-shift migrations of existing servers into Amazon EC2 using continuous block-level replication and managed cutover. Choose it when you need to move many servers with minimal application changes and want automated test and cutover launches. Consider region selection, replication network paths, staging resource usage, and post-migration operations such as backup, monitoring, and patching on the resulting EC2 instances.

## 🏷 Keywords

`lift-and-shift` • `block-level replication` • `staging area` • `EC2 cutover` • `rehost migration` • `migration waves` • `test launch` • `cutover launch` • `source servers` • `replication agent` • `on-premises migration` • `target VPC`
