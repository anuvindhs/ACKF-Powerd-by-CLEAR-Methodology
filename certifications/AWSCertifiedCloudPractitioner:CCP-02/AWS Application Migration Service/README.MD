# AWS Application Migration Service

`AWS Application Migration Service is a managed service that helps you migrate physical, virtual, and cloud servers to AWS by replicating them as Amazon EC2 instances. It continuously copies source servers at the block level with an agent, then launches test and cutover instances in AWS. It is typically used during migration projects to rehost existing workloads with minimal changes and downtime.`

## 🗂 Resource Category

Migration and Transfer • Compute

## 🧠 Exam Memory Hook

> **Think: "Lift-and-shift server migration to EC2 with continuous block-level replication = AWS Application Migration Service"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS manages and patches the underlying infrastructure hosting Application Migration Service, including physical servers, networking, storage used for replication, and the control plane that coordinates replication and conversion to Amazon EC2. AWS provides and maintains the managed replication service, service APIs, console, and integration points with other AWS services. AWS also handles durability and availability of the replication and staging resources according to the service design.

**Customer responsibilities:** The customer plans the migration strategy, selects which source servers to replicate, installs and updates the Application Migration Service agent on supported source servers when required, and configures replication settings and launch templates. The customer is responsible for network connectivity between the source environment and AWS, security configurations such as IAM policies and roles, security groups, and any encryption options that must be enabled. The customer must validate test instances, schedule cutovers, update DNS and application dependencies, and operate and secure the resulting Amazon EC2 instances and other AWS resources after migration.

**Patching responsibilities:** AWS patches and maintains the physical infrastructure, networking, storage systems, and the managed Application Migration Service control plane. The customer is responsible for patching the operating systems, middleware, databases, and applications on the source servers before migration, and on the resulting Amazon EC2 instances after cutover. Updates to the migration agent software are managed by AWS as a product, but deploying new versions and ensuring compatibility on customer servers is a customer responsibility. There is no customer-managed hypervisor in this service; hypervisor patching in AWS data centers is handled by AWS, while any on-premises hypervisors hosting source VMs remain the customer’s responsibility.

## 🎯 Commonly Used With

- Amazon EC2
- Amazon VPC
- AWS Identity and Access Management
- Amazon CloudWatch
- AWS CloudTrail

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    SRC["On-premises or other cloud servers"]
    AG["AWS Application Migration Service agent"]
    RSB["Replication server and staging area in AWS"]
    LT["Launch templates and configuration"]
    EC2["Amazon EC2 (launched target instances)"]
    VPC["Amazon VPC (subnets, security groups)"]
    U["End users or applications"]

    SRC --> AG
    AG --> RSB
    RSB --> LT
    LT --> EC2
    EC2 --> VPC
    U --> EC2
```

## 💡 Top 5 Features

- Block-level continuous replication from source servers to AWS, helping reduce data loss during migration cutover windows.
- Automated conversion of replicated source servers into Amazon EC2 instances, including generation of launch templates and basic configurations.
- Support for test launches that allow you to verify migrated servers in AWS before performing the final cutover.
- Orchestration features to group servers into waves and control migration events such as test launches and cutovers in batches.
- Integration with AWS security and monitoring services so that IAM, logging, and visibility can be applied to migration activities.

## ✅ Top 5 Use Cases

- Rehosting an on-premises data center of virtual machines to Amazon EC2 with minimal application changes and limited downtime.
- Migrating workloads from another cloud provider to AWS by continuously replicating servers and cutting over during a planned maintenance window.
- Moving legacy line-of-business applications to AWS when rewriting or containerizing them is not currently feasible.
- Performing phased migrations of multi-tier applications by organizing related servers into migration waves and cutover groups.
- Supporting disaster recovery strategy changes where an organization first lifts and shifts workloads to AWS before implementing more advanced architectures.

## 🏗 Architecture Placement

AWS Application Migration Service typically sits between source environments (on-premises or other clouds) and target AWS infrastructure, coordinating replication and cutover to Amazon EC2 in a chosen VPC. Agents or connectivity from source servers send block-level changes to a replication environment in AWS, which then feeds Amazon EC2 launches using predefined templates. It connects primarily to Amazon EC2, Amazon VPC networking components, and IAM roles that control its access. Users and applications ultimately interact with the migrated workloads through the EC2 instances and associated AWS networking resources, not directly with Application Migration Service.

## 🌍 5 Real-World Examples

- A financial services company migrates dozens of legacy Windows and Linux application servers from its data center to Amazon EC2, reducing reliance on aging hardware.
- A healthcare provider moves a clinical reporting application from another cloud to AWS, using test launches to validate compliance and functionality before final cutover.
- A retail organization lifts and shifts its seasonal e-commerce backend to Amazon EC2 to gain capacity flexibility while keeping application changes to a minimum.
- A telecommunications company migrates internal support systems to AWS in structured waves, grouping interdependent servers and carefully coordinating cutover times.
- A university moves research workloads from an on-premises virtual environment to Amazon EC2, using continuous replication to limit downtime during semester breaks.

## 🎓 AWS Exam Clues

- Scenario mentions lift-and-shift or rehosting existing servers to Amazon EC2 with minimal code changes and limited downtime.
- Requirement focuses on continuous replication of entire servers (not only data) from on-premises or another cloud into AWS.
- Question describes migrating many servers in structured waves or batches, including test launches before final cutover.
- Need is to migrate full operating system images and applications, which distinguishes it from services that only move files or databases.
- Scenario contrasts with AWS DataSync or AWS Database Migration Service by emphasizing whole-server migration rather than file or database-level transfer.

## 📝 Quick Revision

> AWS Application Migration Service helps you migrate full servers from on-premises or other clouds to Amazon EC2 using continuous block-level replication and automated cutover. Use it when you need lift-and-shift rehosting with minimal application changes and controlled downtime. Access is controlled with IAM, and costs are mainly driven by replicated data, staging resources, and the number and size of resulting EC2 instances.

## 🏷 Keywords

`lift-and-shift` • `rehosting` • `block-level replication` • `server migration` • `cutover` • `test launch` • `migration waves` • `EC2 target` • `on-premises to AWS` • `agent-based replication` • `launch templates` • `staging area`
