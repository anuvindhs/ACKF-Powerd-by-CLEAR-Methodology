# Amazon FSx

`Amazon FSx is a family of fully managed file storage services that provide native file system protocols (for example SMB, NFS, Lustre, ONTAP, OpenZFS) for applications running on AWS or on-premises. It operates as a regional, VPC-based managed file system platform where AWS runs the control plane and storage infrastructure while exposing standard file protocols to clients. It is used where applications require shared file semantics, specific file system features, or compatibility with existing on-premises file protocols in an AWS architecture.`

## 🗂 Resource Category

Storage

## 🧠 Exam Memory Hook

> **Think: "Shared managed file storage + protocol requirement = Amazon FSx"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and manages the Amazon FSx control plane, the underlying physical infrastructure, storage hosts, networking to the service endpoint, and the managed file system software stack; AWS secures and patches the physical infrastructure and the managed service platform components according to the service model. AWS provides service APIs, monitoring integration points, and automated infrastructure-level durability features where supported by the specific FSx file system type. AWS does not manage customer data, customer access policies, or client hosts that mount file systems.

**Customer responsibilities:** The customer configures file system parameters, access controls (for example IAM policies controlling API actions, security groups, and NFS/SMB/ONTAP/Windows permissions), network connectivity (VPC subnets, route tables, Direct Connect or VPN), Active Directory integration when required, mount configurations on client hosts, and retention or lifecycle policies for backups and snapshots. The customer is responsible for securing and monitoring data stored on the file system, managing user and group permissions, auditing access, and for patching and maintaining the client hosts and any applications that access the file system.

**Patching responsibilities:** AWS patches and maintains the physical infrastructure, hypervisor, and the managed file system platform (the runtime and service software that AWS exposes as FSx). The customer patches guest operating systems, runtimes, application libraries, dependencies, and applications running on client hosts that mount FSx file systems; customers also manage any on-premises Active Directory or client OS patching and maintenance. If a deployment uses customer-managed gateway or proxy VMs, those VMs are the customer's responsibility to maintain and patch.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    CLIENTS["Clients (EC2, ECS, EKS, on-prem)"]
    DIRECT["Direct Connect / VPN"]
    FSX["Amazon FSx"]
    S3["Amazon S3 (optional for Lustre)"]
    AD["Active Directory (AWS or on-prem)"]
    CLIENTS --> FSX
    DIRECT --> FSX
    AD --> FSX
    FSX --> S3
```

## 💡 Top 5 Features

- Provides managed file systems that expose native file protocols such as SMB and NFS or specialized file systems like Lustre, ONTAP, and OpenZFS.
- Runs as a regional, VPC-attached service with mountable endpoints reachable by EC2, containers, and on-premises clients over Direct Connect or VPN.
- Supports automated, service-managed backups and snapshot capabilities appropriate to the selected FSx file system type.
- Allows Active Directory integration and native NTFS/SMB permission support for Windows file shares where applicable.
- Offers encryption at rest and in transit configuration options and integrates with AWS IAM and VPC network controls for access management.

## ✅ Top 5 Use Cases

- Providing Windows SMB file shares (home directories, shared application file stores, file-based Windows applications) for lift-and-shift enterprise workloads.
- High-performance, POSIX-compatible scratch or persistent storage for compute-intensive workloads using FSx for Lustre that can integrate with Amazon S3 for input/output data flow.
- Centralized, managed POSIX file storage for containerized workloads running on Amazon ECS or EKS that require shared file semantics.
- Using FSx for ONTAP as a managed enterprise file service for applications that need advanced data management features such as snapshots and cloning.
- Replacing or extending on-premises SMB/NFS file servers during migrations while preserving file permissions and authentication through Active Directory integration.

## 🏗 Architecture Placement

Amazon FSx sits in a customer's VPC as a regional, managed file system endpoint; compute instances (Amazon EC2, containers), on-premises systems over Direct Connect/VPN, or other AWS services mount the file system using the appropriate protocol. It commonly integrates with Amazon S3 for Lustre workloads and with Active Directory for Windows file systems; network controls (security groups, NACLs) and IAM govern access to the FSx control plane. Placement and access patterns depend on the selected FSx file system type and organizational networking choices.

## 🎯 Commonly Used With

```
- Amazon VPC
- Amazon EC2
- AWS Identity and Access Management
- Amazon S3
- Amazon CloudWatch
```

## 🌍 5 Real-World Examples

- A financial services team uses FSx for Windows File Server to provide shared user directories and application file shares while maintaining AD-based authentication and NTFS permissions.
- A media processing pipeline mounts FSx for Lustre from EC2 instances to provide high-throughput temporary storage for video transcoding and exchanges large input/output datasets with Amazon S3.
- A genomics research group uses FSx for Lustre to provide POSIX-compliant storage for HPC clusters running short-lived analysis jobs that require high IOPS and throughput.
- A retail IT team migrates legacy SMB file shares to FSx for Windows to consolidate file storage in AWS and retain existing access control and group policies.
- An enterprise database team uses FSx for ONTAP to provide managed file services with snapshot and cloning features for development and test environments.

## 🎓 AWS Exam Clues

- If the requirement specifies SMB/NTFS and Active Directory authentication, consider Amazon FSx for Windows File Server.
- When a workload needs POSIX semantics plus optional integration with S3 for high-performance data processing, FSx for Lustre is a candidate.
- Choose FSx when a managed, protocol-specific file system is required instead of object storage (Amazon S3) or a general POSIX network file system (Amazon EFS).
- Network configuration (VPC, security groups, Direct Connect/VPN) and client mount performance are common operational constraints to evaluate for FSx deployments.
- Integration with Active Directory and file-level permission requirements are key deciding factors for selecting FSx variants for enterprise Windows workloads.

## 📝 Quick Revision

> Amazon FSx delivers managed, protocol-specific file systems (Windows SMB, NFS/Lustre, ONTAP, OpenZFS) for applications that need shared file semantics. Use it when you require native file protocols or advanced file-system features; consider network design, AD integration, backup/snapshot policies, and client host patching.

## 🏷 Keywords

`SMB` • `NFS` • `Lustre` • `ONTAP` • `OpenZFS` • `VPC` • `Active Directory` • `Mount targets` • `Encryption at rest` • `Backups and snapshots` • `Amazon S3 integration` • `Security groups`
