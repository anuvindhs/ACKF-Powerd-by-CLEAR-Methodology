# AWS Elastic Disaster Recovery

`AWS Elastic Disaster Recovery is a managed service that continuously replicates your on-premises or cloud-based servers into AWS for disaster recovery purposes. It keeps low-cost copies of your source servers in AWS and can launch fully functioning recovery instances when you declare a disaster or run a drill. It typically sits alongside your production environment and uses AWS infrastructure as the recovery site instead of a second physical data center.`

## 🗂 Resource Category

Migration and Transfer • Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Continuous server replication into AWS for fast failover after outages = AWS Elastic Disaster Recovery"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS operates and secures the physical facilities, networking, and hardware that run Elastic Disaster Recovery, along with the managed control plane, replication servers, and underlying storage used by the service. AWS manages and patches the service software that handles replication orchestration, conversion of replicated data into bootable instances, and integration with core AWS infrastructure. AWS is responsible for the durability and availability of the underlying AWS infrastructure that stores replicated data according to the standard shared responsibility model.

**Customer responsibilities:** The customer chooses which source servers to protect, configures replication settings, and defines recovery plans such as target instance sizing, networking, and launch templates. The customer is responsible for securing access to the service through AWS Identity and Access Management, controlling who can initiate drills or failovers, and protecting data with appropriate encryption options. The customer must validate recovery processes, test failover regularly, maintain application configurations on recovered instances, and ensure compliance and governance requirements are met when using AWS as a recovery site.

**Patching responsibilities:** AWS patches the underlying physical infrastructure, networking, and service control plane components that power Elastic Disaster Recovery, including the managed replication agents running on AWS infrastructure. The customer remains responsible for patching the operating systems, middleware, and applications on their original source servers as well as on any recovery instances launched in AWS. When servers are failed over into Amazon EC2, AWS patches the host infrastructure and hypervisor while the customer patches the EC2 guest operating systems, application runtimes, and custom software; there is no OS-level patching performed automatically by Elastic Disaster Recovery itself.

## 🎯 Commonly Used With

- Amazon EC2
- Amazon VPC
- AWS Identity and Access Management
- Amazon Route 53
- Amazon CloudWatch

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    P["On-premises servers"]
    A["AWS Elastic Disaster Recovery agent"]
    R["AWS Elastic Disaster Recovery"]
    S["Replicated data (AWS infrastructure)"]
    T["Amazon EC2 (recovery instances)"]
    V["Amazon VPC (recovery network)"]
    D["Amazon Route 53 (DNS failover)"]
    M["Operations team"]

    P --> A
    A --> R
    R --> S
    M --> R
    R --> T
    T --> V
    D --> T

    %% On-premises servers are continuously replicated into AWS, and during a disaster or drill, recovery instances are launched into a VPC and traffic can be redirected via DNS.
```

## 💡 Top 5 Features

- Continuous block-level replication from on-premises or other clouds into AWS to keep recovery copies of servers up to date.
- Automated conversion of replicated data into bootable Amazon EC2 instances during recovery or drills, reducing manual reconfiguration work.
- Support for launching recovery instances with configurable EC2 instance types, networking, and security group settings to match or right-size workloads.
- Centralized console to monitor replication status, perform test drills, and initiate failover actions for multiple servers and applications.
- Orchestration capabilities to perform recovery in waves, helping coordinate multi-server application failover sequences.

## ✅ Top 5 Use Cases

- Replacing a secondary physical disaster recovery data center by using AWS as the recovery site for critical on-premises applications.
- Providing disaster recovery for workloads running in another cloud provider by continuously replicating servers into AWS and launching EC2 instances during an outage.
- Protecting legacy applications that cannot be easily re-architected by replicating entire servers instead of refactoring the application.
- Enabling regular disaster recovery drills where IT teams can launch temporary recovery environments in AWS to validate recovery time and procedures.
- Supporting business continuity plans for key internal systems such as ERP or line-of-business applications by having pre-configured recovery runbooks in AWS.

## 🏗 Architecture Placement

AWS Elastic Disaster Recovery typically operates alongside your existing on-premises or cloud workloads, continuously replicating server data into an AWS Region. It acts as an orchestration and replication layer that prepares Amazon EC2 recovery instances and associated networking when a failover or drill is requested. In a production architecture, user traffic usually goes to the primary environment and can be redirected to AWS-based recovery instances using DNS or other routing tools after failover. The service is accessed and configured through the AWS Management Console or APIs and integrates with core AWS networking and compute resources for the recovery environment.

## 🌍 5 Real-World Examples

- A financial services organization replicates critical transaction processing servers into AWS so that it can rapidly launch a recovery environment in case its primary data center is unavailable.
- A healthcare provider uses AWS Elastic Disaster Recovery to protect legacy medical record systems hosted in a small on-premises server room, reducing reliance on a second facility.
- A retail company replicates its order management application from another cloud into AWS to have an independent disaster recovery site under its own AWS account.
- A telecommunications operator uses the service to run quarterly disaster recovery drills for network support applications without keeping a fully powered secondary data center.
- An education institution protects its student information system by configuring replication into AWS and defining recovery plans that launch right-sized EC2 instances during outages.

## 🎓 AWS Exam Clues

- Requirement mentions continuous replication of entire servers into AWS for disaster recovery rather than simple backup of files or databases.
- Scenario describes replacing or avoiding a secondary physical disaster recovery data center by using AWS as the failover site.
- Question talks about failing over legacy or lift-and-shift workloads into Amazon EC2 during a disaster with minimal re-architecture.
- Need to run disaster recovery drills or test failover processes on AWS without disrupting the primary production environment.
- Distinguish from AWS Backup or Amazon S3 scenarios where the focus is long-term backup storage instead of rapid failover of running servers.

## 📝 Quick Revision

> AWS Elastic Disaster Recovery provides continuous replication of servers into AWS so you can quickly launch recovery instances in Amazon EC2 during disasters or drills. Use it when you need a managed way to fail over whole servers from on-premises or other clouds into AWS without major application changes. Remember that AWS manages the underlying service platform and infrastructure, while you choose which servers to protect, configure recovery settings, and patch your operating systems and applications.

## 🏷 Keywords

`disaster recovery` • `continuous replication` • `failover to AWS` • `recovery instances` • `DR drills` • `on-premises protection` • `cross-cloud recovery` • `Amazon EC2 launch` • `recovery runbook` • `secondary site replacement` • `business continuity` • `server-level protection`
