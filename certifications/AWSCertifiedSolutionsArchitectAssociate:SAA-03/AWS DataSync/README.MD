# AWS DataSync

`AWS DataSync is a managed data transfer service for moving and synchronizing files between on-premises storage, edge locations, and AWS storage services. It uses a purpose-built protocol and an agent for efficient, secure transfers over the network or via AWS Direct Connect. It commonly sits between on-premises NAS or object storage and services like Amazon S3, Amazon EFS, and Amazon FSx.`

## 🗂 Resource Category

Migration and Transfer • Storage

## 🧠 Exam Memory Hook

> **Think: "Fast online file transfer between on-premises and AWS storage = AWS DataSync"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates, secures, and patches the DataSync service control plane, transfer endpoints, and managed transfer protocol within the AWS infrastructure. AWS manages the scalability, availability, and maintenance of DataSync tasks running in the AWS Region, including service-side encryption options and integration with AWS storage services. AWS patches the underlying physical infrastructure, network, and service platform that execute and coordinate DataSync operations.

**Customer responsibilities:** The customer deploys, configures, and maintains the DataSync agent in on-premises or self-managed environments, including connectivity, routing, and local security controls. The customer defines tasks, schedules, filters, and destination storage locations, and configures IAM roles, KMS keys, and access controls for the data being transferred. The customer monitors task status, validates data, tunes performance-related configuration such as bandwidth limits, and manages lifecycle, backup, and access policies on target storage services such as Amazon S3 or Amazon EFS.

**Patching responsibilities:** AWS is responsible for patching the AWS-hosted components of DataSync, including the control plane, managed transfer infrastructure, and underlying operating environments. The customer is responsible for updating and patching the DataSync agent they deploy on-premises or in self-managed compute environments, as well as patching any local file servers, NAS devices, or other storage systems that act as DataSync sources or destinations. There is no customer-accessible guest operating system within the AWS-managed portion of DataSync, but customers remain responsible for patching any applications that read from or write to the data in the connected storage services.

## 🎯 Commonly Used With

- Amazon S3
- Amazon EFS
- Amazon FSx
- AWS Direct Connect
- AWS Identity and Access Management

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    ONPREM["On-premises NAS / file server"]
    AGENT["AWS DataSync agent"]
    DX["AWS Direct Connect or VPN"]
    DS["AWS DataSync (service)"]
    S3["Amazon S3 bucket"]
    EFS["Amazon EFS file system"]
    APP["Application in AWS (EC2/EKS/Lambda)"]

    ONPREM --> AGENT
    AGENT --> DX
    DX --> DS
    DS --> S3
    DS --> EFS
    APP --> S3
    APP --> EFS
```

## 💡 Top 5 Features

- Automated, scheduled replication tasks let you keep on-premises file systems in sync with AWS storage for migration or ongoing hybrid workloads.
- An installed DataSync agent uses an optimized transfer protocol to move large amounts of data efficiently over existing network links.
- Built-in encryption in transit and integration with AWS Identity and Access Management help protect data and control who can run and configure transfers.
- Support for Amazon S3, Amazon EFS, and Amazon FSx as endpoints lets you reuse the same tool for multiple storage targets.
- Filtering and include/exclude rules allow you to control which files or directories are transferred to meet migration scope and bandwidth constraints.

## ✅ Top 5 Use Cases

- Lift-and-shift migration of large on-premises file shares into Amazon S3 when there is a limited migration window and no appetite for shipping physical devices.
- Ongoing synchronization between an on-premises NAS and Amazon EFS to support hybrid applications that gradually move compute into AWS.
- Replicating home directories or engineering project data from a corporate data center into Amazon FSx for Windows File Server to support Windows-based workloads in AWS.
- Regularly transferring log archives or medical imaging data from on-premises storage to Amazon S3 for long-term retention or analytics pipelines.
- Replacing ad hoc scripts and manual copy jobs with scheduled, monitored DataSync tasks for predictable and auditable data movement into AWS storage.

## 🏗 Architecture Placement

AWS DataSync sits between source storage systems and AWS storage services, acting as a managed transfer layer rather than a data store itself. A DataSync agent runs close to the source, sending data over the network to the DataSync service in an AWS Region, which then writes into Amazon S3, Amazon EFS, or Amazon FSx. Applications and analytics tools typically read from the target storage after DataSync has completed or synchronized transfers. Failure boundaries include the on-premises agent, network connectivity, and the target AWS storage service, so designs often include monitoring and retry strategies for transfer tasks.

## 🌍 5 Real-World Examples

- A healthcare provider uses AWS DataSync to move large imaging archives from on-premises NAS devices into Amazon S3, improving durability and enabling downstream analytics workflows.
- A media company synchronizes video assets from studio storage into Amazon FSx for Lustre using DataSync so render farms in AWS can access updated content quickly.
- A financial services organization migrates user home directories from an on-premises Windows file server to Amazon FSx for Windows File Server using staged DataSync tasks.
- A university research group uses DataSync to periodically transfer experiment datasets from lab file servers into Amazon EFS to support high-performance computing workloads in AWS.
- A logistics company uses DataSync to copy operational logs and telemetry files from regional warehouses into a central Amazon S3 bucket for centralized reporting and compliance retention.

## 🎓 AWS Exam Clues

- Requirement mentions online, high-throughput transfer of large file-based datasets between on-premises storage and Amazon S3, Amazon EFS, or Amazon FSx without shipping devices.
- Scenario describes replacing custom rsync scripts or manual copy jobs with a managed, scheduled, and monitored transfer service integrated with AWS storage.
- Question highlights existing network or AWS Direct Connect links and a need to use them efficiently for bulk data movement rather than importing physical disks.
- Workload needs ongoing synchronization between on-premises file servers and AWS file or object storage, not just a one-time import.
- Design requires per-task configuration, filtering of directories or file types, and clear visibility into transfer progress and errors in the AWS console or APIs.

## 📝 Quick Revision

> AWS DataSync is a managed service for securely and efficiently moving and synchronizing file-based data between on-premises storage and AWS storage services. Use it when you need online bulk transfer or ongoing sync into Amazon S3, Amazon EFS, or Amazon FSx without building custom tooling. Consider agent placement, network capacity, scheduling, and the durability and cost characteristics of the target storage when designing migrations or hybrid architectures.

## 🏷 Keywords

`data transfer` • `online migration` • `DataSync agent` • `file-based datasets` • `hybrid storage` • `on-premises NAS` • `Amazon S3 target` • `Amazon EFS target` • `Amazon FSx target` • `network-optimized protocol` • `scheduled tasks` • `data synchronization`
