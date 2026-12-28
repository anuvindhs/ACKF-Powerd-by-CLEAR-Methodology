# Amazon FSx

`Amazon FSx is a family of managed file storage services that provide fully managed file systems based on popular enterprise and open-source file systems. It offers options for Windows file shares, high-performance Lustre for compute workloads, NetApp ONTAP for advanced NAS features, and OpenZFS. It is typically used when applications need shared file storage with specific protocol or feature requirements rather than object or block storage.`

## 🗂 Resource Category

Storage

## 🧠 Exam Memory Hook

> **Think: "Need a managed shared file system with Windows, Lustre, ONTAP or OpenZFS semantics = Amazon FSx"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS operates and patches the FSx control plane, file system infrastructure, storage hardware, and managed file server software for each FSx type. AWS manages service availability zones integration, data replication within the file system according to the chosen configuration, and service-side encryption of data at rest using AWS Key Management Service keys when configured. AWS is responsible for securing and patching the underlying operating systems or storage appliances that implement the Windows, Lustre, NetApp ONTAP, or OpenZFS file system platforms, as well as managing backups and snapshots when those are enabled as FSx features.

**Customer responsibilities:** The customer chooses the FSx type (Windows, Lustre, NetApp ONTAP, or OpenZFS), configures file system size, throughput, performance tier, backup and snapshot policies, and network placement such as VPC, subnets, and security groups. The customer manages file shares, export rules, access control lists, Active Directory integration where applicable, and user and application permissions to files and folders. The customer remains responsible for data classification, compliance, monitoring file usage and performance, designing a backup and restore strategy using available FSx features, and integrating FSx with consuming compute resources such as Amazon EC2 instances or on-premises clients via AWS Direct Connect or VPN.

**Patching responsibilities:** AWS patches the physical servers, storage devices, and the managed file system platforms that back each FSx type, including their underlying operating systems or appliance firmware. The customer does not patch the FSx managed platform itself but is responsible for patching and maintaining any client systems, such as Amazon EC2 instances or on-premises hosts, that mount or access FSx file systems. The customer also maintains and updates application code, libraries, and operating systems on these client machines, while AWS maintains the FSx service software and infrastructure layers.

## 🎯 Commonly Used With

- Amazon EC2
- AWS Direct Connect
- AWS Storage Gateway
- AWS Backup
- AWS Identity and Access Management

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    VPC["Amazon VPC"]
    APP["Amazon EC2 (app servers)"]
    FSXW["Amazon FSx (Windows / ONTAP / OpenZFS)"]
    FSXL["Amazon FSx for Lustre"]
    S3["Amazon S3 (data repository)"]
    DX["AWS Direct Connect"]
    ONPREM["On-premises clients"]

    APP --> FSXW
    APP --> FSXL
    FSXL --> S3
    ONPREM --> DX
    DX --> VPC
    VPC --> FSXW
    VPC --> FSXL
```

## 💡 Top 5 Features

- Fully managed file systems that implement familiar file system technologies such as Windows, Lustre, NetApp ONTAP, and OpenZFS, reducing the need to self-manage file servers.
- Support for common file protocols like SMB and NFS depending on FSx type, enabling lift-and-shift of existing applications that expect those protocols.
- Integration with Amazon VPC so file systems can be accessed over private network connectivity from EC2 instances and from on-premises environments via VPN or AWS Direct Connect.
- Automatic and on-demand backup and snapshot features for compatible FSx types, helping meet recovery point and restore requirements without custom backup scripts.
- Performance and throughput configuration options, such as provisioned throughput or SSD tiers, so workloads can be matched to appropriate cost and performance profiles.

## ✅ Top 5 Use Cases

- Migrating on-premises Windows file shares to a managed SMB file system while maintaining user permissions and directory integration using Amazon FSx for Windows File Server.
- Providing high-performance shared storage for HPC or machine learning workloads that process large data sets using Amazon FSx for Lustre linked to Amazon S3.
- Running enterprise NAS workloads that need ONTAP features such as snapshots and NFS/SMB multi-protocol access using Amazon FSx for NetApp ONTAP.
- Hosting shared configuration, build artifacts, or media assets on a POSIX-compatible file system for Linux-based applications using Amazon FSx for OpenZFS.
- Supporting hybrid workflows where on-premises servers access shared file data hosted in AWS over AWS Direct Connect to reduce local storage footprint.

## 🏗 Architecture Placement

Amazon FSx file systems are deployed inside an Amazon VPC and are accessed by compute resources such as Amazon EC2 instances, containers, or on-premises clients over supported file protocols. They typically sit in the storage layer as shared file storage, while applications reside on separate compute resources that mount or connect to these file systems. FSx for Lustre often connects to Amazon S3 buckets as data repositories for ingest and export workflows. Network placement, security groups, and connectivity to on-premises environments define the failure boundaries and access patterns for FSx.

## 🌍 5 Real-World Examples

- A financial services firm moves home directories and team shares from aging Windows file servers to Amazon FSx for Windows File Server to reduce hardware management effort.
- A research organization runs large-scale simulations on Amazon EC2 with Amazon FSx for Lustre providing the shared high-throughput file system for input and output datasets.
- A media company centralizes video editing files on Amazon FSx for NetApp ONTAP so editors in multiple offices can access the same project files through SMB and NFS.
- A healthcare analytics platform stores reference genomic datasets on Amazon FSx for OpenZFS to provide low-latency POSIX-compliant access for containerized analysis workloads.
- A manufacturing business uses Amazon FSx file systems accessible over AWS Direct Connect to keep design files in AWS while allowing on-premises CAD workstations to work with them.

## 🎓 AWS Exam Clues

- Requirement for a fully managed Windows file share or SMB-based home directories in AWS often indicates Amazon FSx for Windows File Server rather than Amazon EFS.
- Need for high-performance shared storage tightly integrated with S3 for compute-intensive batch jobs points toward Amazon FSx for Lustre instead of simple S3 access.
- Scenario mentioning NetApp ONTAP features like snapshots, NFS and SMB multi-protocol, or existing ONTAP tools suggests Amazon FSx for NetApp ONTAP.
- When the question calls for a managed file system with POSIX semantics and advanced ZFS features rather than object or block storage, Amazon FSx for OpenZFS is a candidate.
- If the exam scenario needs a specific file protocol or enterprise file system feature set that EFS or EBS does not provide, Amazon FSx is often the file service to consider.

## 📝 Quick Revision

> Amazon FSx is a family of managed file systems that bring familiar Windows, Lustre, NetApp ONTAP, and OpenZFS file technologies into AWS as managed services. Use it when applications require specific file protocols or enterprise NAS features rather than generic object or block storage. Design with attention to VPC placement, network connectivity, backup and snapshot configuration, and the performance tier chosen for each file system.

## 🏷 Keywords

`Windows file system` • `SMB shares` • `Lustre` • `NetApp ONTAP` • `OpenZFS` • `Managed file storage` • `NFS access` • `HPC storage` • `Enterprise NAS` • `VPC file system` • `Hybrid access` • `S3 data repository`
