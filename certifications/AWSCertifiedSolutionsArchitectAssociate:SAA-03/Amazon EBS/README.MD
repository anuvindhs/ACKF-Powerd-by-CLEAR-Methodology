# Amazon EBS

`Amazon EBS is block storage for Amazon EC2 instances that behaves like virtual disks attached over the network. It provides durable, low-latency storage for operating systems, applications, and databases that need a file system. Volumes are created and managed within an AWS Region and attached to EC2 instances in a specific Availability Zone.`

## 🗂 Resource Category

Storage

## 🧠 Exam Memory Hook

> **Think:"Persistent block storage for EC2 instances = Amazon EBS"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS designs, operates, and patches the underlying physical storage infrastructure, networking, and EBS service control plane. AWS is responsible for the durability mechanisms, replication within the service, encryption implementation for EBS-managed keys, and the availability of EBS APIs. AWS secures the data at rest infrastructure when EBS encryption is enabled, manages hardware lifecycle, and monitors the health of the storage fleet.

**Customer responsibilities:** The customer designs the volume layout, chooses volume types and sizes, configures performance options such as IOPS where applicable, and attaches or detaches volumes from EC2 instances. The customer is responsible for access control using AWS Identity and Access Management and resource policies where supported, enabling and managing encryption keys when using customer-managed keys, and implementing backup and disaster recovery using services such as Amazon EBS snapshots. Customers must also monitor usage, performance, and errors, and ensure that sensitive data is protected with appropriate security controls and data lifecycle policies.

**Patching responsibilities:** AWS patches and maintains the physical storage hardware, storage servers, and service software that provides EBS functionality. There is no guest operating system inside an EBS volume; instead, the EC2 instance operating system that mounts the volume is patched and maintained by the customer. The customer patches file systems, packages, databases, and applications stored on the EBS volume, as well as any libraries and dependencies inside the EC2 instance. AWS is responsible for the encryption service platform when using EBS-managed keys, while the customer manages and rotates customer-managed keys, policies, and any application-level encryption on top of EBS.

## 🎯 Commonly Used With

- Amazon EC2
- Amazon RDS
- AWS Backup
- Amazon CloudWatch
- AWS Identity and Access Management

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["User"]
    W["Web or application client"]
    ALB["Application Load Balancer"]
    EC2["Amazon EC2 (application server)"]
    EBS["Amazon EBS (root and data volumes)"]
    SNAP["Amazon EBS snapshots"]
    S3["Amazon S3 (snapshot storage)"]
    CW["Amazon CloudWatch (monitoring)"]

    U --> W
    W --> ALB
    ALB --> EC2
    EC2 --> EBS
    EBS --> SNAP
    SNAP --> S3
    EC2 --> CW
```

## 💡 Top 5 Features

- Provides persistent block storage volumes that can be attached to EC2 instances, supporting file systems and databases that require low-latency random read/write access.
- Supports multiple volume types optimized for different performance profiles, enabling alignment of storage performance and cost with workload needs.
- Integrates with snapshot capabilities to create point-in-time, incremental backups of volumes for backup and disaster recovery planning.
- Supports encryption at rest using keys managed by AWS Key Management Service, helping protect data and manage access control requirements.
- Allows modification of some volume properties such as size and performance characteristics, enabling capacity and performance adjustments without replacing the volume.

## ✅ Top 5 Use Cases

- Running transactional databases on EC2 instances where consistent, low-latency block storage is required and the database manages its own replication and recovery.
- Hosting application servers with operating system root and data volumes that need persistence across instance stops and starts within the same Availability Zone.
- Supporting self-managed file systems or application data directories on EC2 where fine-grained control over performance and volume layout is required.
- Storing log files and analytics input on attached volumes when applications rely on local file paths and require predictable I/O performance characteristics.
- Providing storage for legacy monolithic applications lifted and shifted to EC2 that expect attached disks rather than object storage APIs.

## 🏗 Architecture Placement

Amazon EBS sits at the storage layer directly attached over the network to Amazon EC2 instances within a single Availability Zone in a Region. EC2 instances read and write to EBS volumes as if they were local disks, while snapshots of these volumes can be stored in Amazon S3-managed infrastructure. EBS is typically used underneath application servers, databases, and file systems that require block storage, and it is not directly accessed by end users. Resilience across Availability Zones or Regions requires additional mechanisms such as snapshots, replication at the application layer, or orchestration services.

## 🌍 5 Real-World Examples

- A financial services application runs a self-managed relational database on EC2 using provisioned IOPS EBS volumes to meet consistent transaction latency goals.
- A healthcare records system stores patient data and application binaries on separate EBS volumes attached to EC2 instances, simplifying backup and restore by snapshotting data volumes.
- A retail analytics workload uses EBS volumes for staging data and temporary processing space for batch jobs running on EC2, ensuring predictable I/O during processing windows.
- A telecommunications configuration management system keeps configuration files and state on EBS data volumes, enabling EC2 instance replacements while retaining configuration via volume reattachment.
- An education platform runs a content management system on EC2 with EBS root and data volumes, using snapshots to create restore points before major software upgrades.

## 🎓 AWS Exam Clues

- Requirement mentions persistent block storage for an EC2 instance that behaves like an attached disk rather than object access, pointing to Amazon EBS volumes.
- Scenario requires changing EC2 instance types while retaining the same disk contents, suggesting detaching and reattaching an EBS volume to a new instance.
- Need to take point-in-time backups of instance data or database volumes without stopping the EC2 instance indicates using Amazon EBS snapshots.
- Workload description distinguishes between high IOPS transactional volumes and lower-cost general-purpose volumes, highlighting selection among Amazon EBS volume types.
- Design includes EC2-based databases that need low-latency random reads and writes but do not mention network file systems, which often indicates Amazon EBS rather than Amazon EFS.

## 📝 Quick Revision

> Amazon EBS provides persistent block storage volumes for Amazon EC2 instances, suitable for operating systems, databases, and applications needing disk-like storage. Use it when you need low-latency random I/O, tight coupling to EC2, and the ability to snapshot volumes for backup and recovery. Consider volume type, IOPS and throughput requirements, and the need for cross-AZ or cross-Region resilience which require additional mechanisms beyond a single volume.

## 🏷 Keywords

`Block storage` • `EC2 volume` • `Root volume` • `EBS snapshot` • `Provisioned IOPS` • `General Purpose SSD` • `Throughput optimized` • `Cold HDD` • `Volume encryption` • `Attach and detach` • `Availability Zone scope` • `Volume modification`
