# Amazon EBS

`Amazon EBS provides block-level storage volumes for use with Amazon EC2 instances. It operates by attaching persistent storage to virtual servers, allowing data to persist independently of the compute lifecycle. It fits into AWS architectures as the durable storage layer for EC2 workloads requiring fast, consistent storage access and data persistence.`

## 🗂 Resource Category

Storage

## 🧠 Exam Memory Hook

> **Think: "Persistent block storage + EC2 integration + data durability = Amazon EBS"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS manages the underlying physical storage infrastructure, network, and hardware, ensuring service availability and durability of the volumes. AWS handles the maintenance and patching of the storage platform and infrastructure components that run the service.

**Customer responsibilities:** Customers configure volume size, type, encryption, snapshot policies, and attach volumes to EC2 instances. They secure data access through permissions, manage backup snapshots, monitor performance, and maintain the data integrity within their volumes.

**Patching responsibilities:** AWS patches and maintains the physical infrastructure and storage platform; customers are responsible for patching the operating system, software, applications, and data within the EBS volumes attached to their EC2 instances.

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
    B["Amazon EC2 instance"]
    V["Amazon EBS volume"]
    B --> V
```

## 💡 Top 5 Features

- Persistent block storage that maintains data independently of EC2 instances
- Multiple volume types optimized for performance and cost-efficiency
- Supports encryption of data at rest and in transit
- Ability to take point-in-time snapshots for backup and recovery
- High durability and availability within an AWS region

## ✅ Top 5 Use Cases

- Providing persistent storage for EC2 instances running databases
- Storing operating system and application files for virtual servers
- Creating regular snapshots to protect data for disaster recovery
- Supporting high-performance workloads needing low-latency block storage
- Scaling storage capacity independently from compute resources

## 🏗 Architecture Placement

Amazon EBS sits as block storage attached to Amazon EC2 instances within a VPC. EC2 instances send read/write requests to EBS volumes, which store persistent data independently of instance lifecycle. It is regional, with data replication within the same Availability Zone for durability. EBS connects closely with monitoring tools and security frameworks to manage performance and data access.

## 🌍 5 Real-World Examples

- A financial services company uses Amazon EBS to store transactional data with durable storage attached to EC2 for low latency access.
- A healthcare provider runs patient management systems on EC2 instances using EBS for persistent storage of sensitive files.
- An online retail platform stores combined application and database data on EBS volumes attached to EC2 to maintain durability and performance.
- A media company utilizes EBS for storing and editing large media files with snapshots enabled for backup.
- A logistics firm uses EBS to maintain operational data volumes attached to compute instances for real-time processing and resilience.

## 🎓 AWS Exam Clues

- Handles persistent block storage for EC2 rather than object-level storage like Amazon S3
- Allows attaching and detaching volumes from EC2 instances for flexible storage management
- Supports snapshot backups but does not automatically scale storage without customer action
- Charges based on provisioned volume size and IOPS, not data transfer alone
- Encryption at rest is supported and managed through AWS Key Management Service integration

## 📝 Quick Revision

> Amazon EBS provides durable, block-level storage volumes for EC2 instances. It is suitable when persistent storage independent from the instance's lifecycle is needed. Charges depend on the provisioned storage size and performance options, and access is controlled via IAM.

## 🏷 Keywords

`block storage` • `persistent volume` • `EC2 attachment` • `snapshots` • `encryption` • `provisioned IOPS` • `durability` • `Availability Zone` • `volume types` • `data persistence` • `backup` • `AWS KMS`
