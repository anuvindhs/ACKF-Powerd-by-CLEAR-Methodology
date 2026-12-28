# Amazon EFS

`Amazon EFS is a fully managed elastic network file system designed to provide scalable and shared file storage for use with AWS Cloud services and on-premises resources. It operates as a managed file system accessible via the NFS protocol, supporting concurrent access from multiple compute instances. It typically fits as a shared file storage layer in an AWS architecture supporting Linux-based workloads requiring concurrent access and persistence.`

## 🗂 Resource Category

Storage

## 🧠 Exam Memory Hook

> **Think: "Shared file storage + scalable + multiple EC2 instances = Amazon EFS"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates the physical infrastructure, networking, managed storage backend, service platform, and handles maintenance including patches on the underlying service platform and infrastructure. AWS also secures the service infrastructure and manages availability within the configured region.

**Customer responsibilities:** The customer configures access permissions, network connectivity, mounts the file system on clients, manages file and directory security using POSIX permissions, monitors usage and performance, and maintains application-level data. The customer secures data in transit and at rest through configuration and manages data lifecycle policies.

**Patching responsibilities:** AWS patches and maintains all hardware, firmware, hypervisor, and managed service runtime components. The customer is responsible for managing and patching guest OS, application layers, libraries, and dependencies on client compute instances accessing EFS.

## 🎯 Commonly Used With

- Amazon EC2
- Amazon ECS
- AWS Lambda
- Amazon VPC
- Amazon CloudWatch

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    C["Compute instances"]
    EFS["Amazon EFS"]
    C -->|Mount via NFS| EFS
    EFS -->|File storage| C
    C --> VPC["Amazon VPC"]
    C --> CW["Amazon CloudWatch"]
```

## 💡 Top 5 Features

- Elastic and scalable file storage that grows and shrinks automatically with usage.
- Supports concurrent read and write access from multiple EC2 instances using NFS protocol.
- Maintains POSIX file system semantics for compatibility with Linux-based workloads.
- Provides options for encryption at rest and in transit to secure data.
- Integrates with AWS Identity and Access Management (IAM) and security groups for access control.

## ✅ Top 5 Use Cases

- Providing a shared file system for web servers or application servers running on multiple EC2 instances.
- Storing persistent shared data for containerized applications using Amazon ECS.
- Sharing datasets across serverless functions using AWS Lambda.
- Supporting big data analytics workloads needing high-throughput shared storage.
- Centralising user home directories or development environments with consistent file access.

## 🏗 Architecture Placement

Amazon EFS is positioned as a shared network file storage service accessible primarily by Linux-based compute services like Amazon EC2 or container workloads. These clients mount the file system over the network using NFS to read and write shared files. It connects to compute resources within an Amazon VPC, providing a scalable file system that can be accessed concurrently. EFS stores data persistently and can be monitored through AWS CloudWatch.

## 🌍 5 Real-World Examples

- A media company uses Amazon EFS to provide shared storage for multiple video processing servers, enabling collaborative editing and transcoding.
- A financial services firm implements Amazon EFS to centralize log files from multiple EC2 instances for compliance purposes.
- A healthcare provider uses Amazon EFS to share configuration and data files securely among containerized applications processing patient data.
- An ecommerce company runs web server clusters on EC2 instances that access product images and site content on Amazon EFS.
- A research institution uses Amazon EFS to provide scalable shared file storage for HPC and big data analytics clusters.

## 🎓 AWS Exam Clues

- File storage shared concurrently by multiple compute instances over network using NFS.
- Scales automatically without provisioning storage capacity upfront.
- Supports POSIX file system permissions suitable for Linux workloads.
- Used when multiple EC2 instances or containers need to access shared files simultaneously.
- Differs from Amazon S3 which is object storage without shared file system semantics.

## 📝 Quick Revision

> Amazon EFS provides scalable, elastic, and shared file storage primarily for Linux-based workloads needing NFS access from multiple compute instances. It is appropriate when a managed network file system with POSIX compliance and concurrent multi-instance access is required. Charges are driven by storage used, and access control is configured via network and file permissions.

## 🏷 Keywords

`Elastic file system` • `NFS protocol` • `POSIX permissions` • `Shared storage` • `Concurrent access` • `Scalable storage` • `Amazon EC2 integration` • `Container storage` • `Encryption at rest` • `Encryption in transit` • `AWS IAM integration` • `Amazon VPC`
