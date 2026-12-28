# Amazon FSx

`Amazon FSx is a family of fully managed file storage services that provide shared file systems built on popular file technologies. It offers options such as Windows-compatible file systems, high-performance Lustre file systems, and other specialized file types without requiring you to manage the storage infrastructure. It is typically used by applications that need file-level access and compatibility with existing on-premises file protocols or enterprise file workloads.`

## 🗂 Resource Category

Storage

## 🧠 Exam Memory Hook

> **Think: "Fully managed shared file system using Windows or Lustre technology = Amazon FSx"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS designs, operates, and patches the underlying hardware, networking, and storage infrastructure that hosts Amazon FSx file systems. AWS manages the managed file system software platform for each FSx type (for example, the Windows or Lustre file system implementation), including installation, scaling mechanisms, and service-side security controls. AWS also manages service availability, service APIs, and most control-plane operations such as backups and snapshots where offered by the service.

**Customer responsibilities:** The customer selects the FSx file system type, size, performance options, and networking placement, and configures access controls such as security groups and identity integration options that the service supports. The customer is responsible for managing data stored on the file system, including folder structures, file permissions where applicable, data classification, and backup or disaster recovery strategy using the tools provided by FSx or other AWS services. The customer must monitor usage, performance, and security logs, integrate the service into their applications or clients, and ensure compliance with internal and external policies.

**Patching responsibilities:** AWS is responsible for patching the physical hosts, storage devices, networking components, and the managed file system software stack that constitutes the FSx service platform. There is no customer-accessible guest operating system layer to patch for the managed file system nodes, so the customer focuses on updating client operating systems, drivers, and applications that connect to FSx. The customer is also responsible for maintaining and patching any application code, middleware, or tools that read from or write to the FSx file systems, as well as managing security updates for identity providers or integration components they operate separately.

## 🎯 Commonly Used With

- Amazon EC2
- AWS Direct Connect
- AWS DataSync
- Amazon VPC
- AWS Backup

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Application server (Windows/Linux)"]
    V["Amazon VPC"]
    EC2["Amazon EC2 (file client)"]
    FSX["Amazon FSx (managed file system)"]
    DC["AWS Direct Connect or VPN"]
    ONP["On-premises servers"]
    BAK["AWS Backup"]

    U --> EC2
    EC2 --> V
    V --> FSX
    ONP --> DC
    DC --> V
    ONP --> FSX
    FSX --> BAK
```

## 💡 Top 5 Features

- Provides fully managed shared file storage using familiar file protocols such as SMB, NFS, or Lustre depending on the FSx type selected.
- Supports integration with common compute services like Amazon EC2 so multiple instances can access the same file data concurrently.
- Offers file system types optimized for specific workloads, such as Windows applications, high-performance computing, or other specialized needs.
- Provides built-in support for backups and data protection features at the file system level, depending on the selected FSx type.
- Integrates with Amazon VPC networking so you can control access using subnets, security groups, and routing rules.

## ✅ Top 5 Use Cases

- Running Windows-based applications on AWS that require a shared SMB file system compatible with on-premises Windows file servers.
- Supporting high-performance computing workloads that need fast, shared file access provided by FSx for Lustre connected to Amazon EC2 clusters.
- Migrating existing on-premises file shares to AWS while preserving file-level access patterns and compatibility for users and applications.
- Providing a central shared file repository for application servers in a VPC, avoiding the need to manage your own file server fleet.
- Storing and sharing large datasets used by analytics, media processing, or research applications that require parallel access from many compute nodes.

## 🏗 Architecture Placement

Amazon FSx typically resides inside an Amazon VPC as a managed file system that is mounted or mapped by compute resources such as Amazon EC2 instances or on-premises servers. Clients connect to it over supported file protocols using network paths controlled by VPC subnets, security groups, and possibly VPN or AWS Direct Connect links. It often sits between the application layer and other data stores, acting as the shared file layer for application data, user home directories, or high-performance datasets. Depending on configuration, it can also integrate with backup and data migration services for protection and movement of file data.

## 🌍 5 Real-World Examples

- A healthcare analytics team uses Amazon FSx for Lustre as a shared high-speed file system for EC2-based analytics jobs so multiple nodes can process medical imaging data concurrently.
- A financial services organisation moves its Windows file shares to Amazon FSx for Windows File Server so employees and applications can access familiar SMB shares without maintaining on-premises file servers.
- A media production studio uses Amazon FSx to host shared project files for rendering and editing workloads running on Amazon EC2, enabling multiple artists and render nodes to work on the same assets.
- A university research group stores large experimental datasets on Amazon FSx for consumption by a compute cluster, allowing students and researchers to run batch processing jobs in parallel.
- A manufacturing company connects its on-premises application servers to Amazon FSx over AWS Direct Connect so legacy applications can use cloud-hosted file storage while data is centrally managed in AWS.

## 🎓 AWS Exam Clues

- Scenario mentions fully managed shared file storage that must support Windows-compatible SMB file shares for applications or users.
- Requirement is for high-performance shared file storage for compute clusters, often associated with HPC or analytics workloads rather than simple object storage.
- The question states that applications running on multiple EC2 instances must access the same files using standard file protocols without managing file server infrastructure.
- There is a need to migrate existing on-premises file shares to AWS while keeping similar access patterns and user experience.
- The scenario contrasts object storage like Amazon S3 with the need for a POSIX-style or Windows file system that supports file-level operations and locking.

## 📝 Quick Revision

> Amazon FSx is a family of fully managed shared file systems based on popular file technologies such as Windows and Lustre, accessed using standard file protocols. Use it when applications or users need shared file-level storage and you do not want to operate your own file server infrastructure. Key considerations for exams include network placement and access control in a VPC, compatibility requirements, and that costs are driven by storage capacity, throughput or performance settings, and data protection options.

## 🏷 Keywords

`Managed file system` • `Shared file storage` • `SMB support` • `Lustre file system` • `High-performance computing storage` • `Windows file server replacement` • `VPC-attached storage` • `File protocol access` • `On-premises file share migration` • `EC2 shared storage` • `Backup integration` • `Network file system`
