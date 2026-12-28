# Amazon EFS

`Amazon EFS is a managed, elastic, shared file system for Linux workloads that multiple EC2 instances or other compute services can mount concurrently. It provides a POSIX-compliant file system over NFS without capacity planning, growing and shrinking as files are added or removed. It typically sits as shared storage behind compute fleets that need the same files at the same time.`

## 🗂 Resource Category

Storage

## 🧠 Exam Memory Hook

> **Think: "Linux shared file system over NFS for many instances at once = Amazon EFS"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS operates and secures the physical infrastructure, networking, and storage systems that host Amazon EFS file systems. AWS manages the EFS control plane, regional availability, NFS endpoints, and the managed service software that implements the file system. AWS patches and maintains the underlying hardware, firmware, and service platform that delivers EFS functionality within the AWS network.

**Customer responsibilities:** The customer designs the file system layout, controls who and what can mount it, and manages all data stored in Amazon EFS. The customer configures security groups, network access, IAM policies, access points, and POSIX permissions to meet least-privilege and compliance requirements. The customer is responsible for backup strategy, lifecycle policies, monitoring usage and performance, and integrating EFS with their applications and deployment pipelines.

**Patching responsibilities:** AWS patches the physical servers, storage hardware, network devices, and managed EFS service software, including the platform that exposes NFS endpoints. There is no customer-managed operating system for the EFS service itself, but the customer patches guest operating systems on EC2 instances or other clients that mount EFS, along with their runtimes, libraries, and applications. The customer remains responsible for hardening and updating client-side NFS configurations and any tools or agents that interact with the file system.

## 🎯 Commonly Used With

- Amazon EC2
- AWS Lambda
- Amazon ECS
- Amazon VPC
- AWS Backup

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Application user"]
    ALB["Application Load Balancer"]
    EC2A["Amazon EC2 (App Server A)"]
    EC2B["Amazon EC2 (App Server B)"]
    EFS["Amazon EFS (shared file system)"]
    RDS["Amazon RDS (database)"]
    VPC["Amazon VPC"]

    U --> ALB
    ALB --> EC2A
    ALB --> EC2B

    EC2A --> EFS
    EC2B --> EFS

    EC2A --> RDS
    EC2B --> RDS

    EC2A --- VPC
    EC2B --- VPC
    EFS --- VPC
    RDS --- VPC
```

## 💡 Top 5 Features

- Provides a fully managed, POSIX-compliant file system that multiple Linux clients can mount concurrently over NFS for shared data access.
- Automatically scales storage capacity up or down as files are created or deleted, removing the need for manual volume resizing.
- Supports different performance and throughput modes so workloads can be tuned for general-purpose access patterns or higher aggregate throughput needs.
- Integrates with VPC networking and security groups, allowing network-level control over which resources can mount the file system.
- Supports IAM, access points, and POSIX permissions to isolate application directories and enforce least-privilege access to shared file data.

## ✅ Top 5 Use Cases

- Host shared application assets for a fleet of web servers that need the same code, configuration files, or media without managing block volume replication.
- Provide a persistent, shared file repository for container tasks that must read and write the same files across multiple task instances in a VPC.
- Support analytics or content-processing pipelines where multiple compute nodes need concurrent read/write access to large sets of files.
- Enable home directories or shared workspaces for Linux users in a central file system that can be mounted from multiple EC2 instances or environments.
- Store intermediate files for machine learning training jobs where distributed workers need access to the same datasets concurrently.

## 🏗 Architecture Placement

Amazon EFS sits in a VPC as a regional, network file system that exposes mount targets in subnets, and clients connect over NFS from within that VPC or connected networks. It is typically mounted by Amazon EC2 instances, container tasks, or AWS Lambda functions that require shared file storage. EFS often works alongside databases such as Amazon RDS or Amazon DynamoDB, where EFS handles file-based data and the database handles transactional or structured data. Traffic flows from application compute to EFS, so its performance and network placement affect application latency and throughput.

## 🌍 5 Real-World Examples

- A media company runs multiple transcoding EC2 instances that all read source videos and write output files to a shared Amazon EFS file system to simplify coordination.
- An education platform uses Amazon ECS tasks and Amazon EFS for shared course content so new tasks can scale out quickly without replicating large asset bundles.
- A healthcare analytics team mounts Amazon EFS from a set of EC2 instances to process clinical data files collaboratively while maintaining a central storage location.
- A retail analytics workload uses Amazon EFS as shared scratch space for nightly batch jobs that aggregate sales files from multiple regions in one place.
- A technology startup uses Amazon EFS for shared configuration and plugin directories across an auto scaling group of application servers, reducing deployment complexity.

## 🎓 AWS Exam Clues

- Requirement mentions a shared file system that many Linux EC2 instances or containers can mount concurrently within a VPC, pointing to an NFS-based solution.
- Scenario describes unpredictable file growth where capacity planning is undesirable, suggesting an elastic file store instead of fixed-size volumes.
- Workload needs POSIX-compliant file access semantics such as file locking and directory permissions, making object storage like Amazon S3 less suitable.
- Question contrasts per-instance block storage with a centralized, network-attached file system for multiple writers, indicating Amazon EFS over Amazon EBS.
- Design asks for shared storage across Availability Zones in a region for Linux workloads without managing storage replication logic, aligning with Amazon EFS capabilities.

## 📝 Quick Revision

> Amazon EFS is a managed, elastic NFS file system for Linux clients that need concurrent, shared access to the same files. Choose it when you need POSIX file semantics and multi-instance access without managing volume sizing or replication. Consider VPC placement, performance mode, and data-access patterns because they influence latency, throughput, and storage cost.

## 🏷 Keywords

`NFS` • `POSIX file system` • `Shared storage` • `Multi-AZ access` • `Mount targets` • `Access points` • `Security groups` • `Elastic capacity` • `Regional file system` • `Linux clients` • `Concurrent access` • `VPC integration`
