# AWS Storage Gateway

`AWS Storage Gateway is a hybrid storage service that connects on-premises applications to AWS cloud storage using standard file, volume, or tape interfaces. It runs as a virtual appliance or hardware appliance on-premises and caches or transfers data to AWS. It is typically used to extend or replace on-premises storage with Amazon S3 and other AWS storage services while keeping local access protocols.`

## 🗂 Resource Category

Storage • Migration and Transfer

## 🧠 Exam Memory Hook

> **Think: "On-prem apps + need cloud-backed storage via NFS/SMB/iSCSI/tape = AWS Storage Gateway"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS designs, operates, and patches the Storage Gateway service control plane and associated AWS-side components, including the managed cloud-side storage integration with services such as Amazon S3 and Amazon EBS snapshots where applicable. AWS manages and secures the physical infrastructure, networking, and hypervisor layers that host the AWS side of the service and the hardware appliance platform, including firmware on AWS-managed appliances. AWS maintains the managed endpoints that interface with AWS storage services and applies service-side security updates and performance improvements.

**Customer responsibilities:** The customer deploys, configures, and operates the Storage Gateway appliance (virtual or hardware) within their environment, including resource sizing, network configuration, and connectivity to AWS. The customer configures gateway type (File, Volume, or Tape), shares, volumes, backup policies, data lifecycle policies, encryption settings, access control, and integration with applications, identity systems, and backup software. The customer is responsible for securing on-premises networks, hypervisors for virtual appliances, guest operating environments around the appliance, monitoring usage and performance, and managing data classification, retention, and compliance requirements.

**Patching responsibilities:** AWS patches and maintains the underlying AWS infrastructure, the Storage Gateway service platform, and the software image delivered through the managed appliance and its automatic updates when enabled. For virtual appliances, the customer is responsible for patching and maintaining the hypervisor and host operating system on which the gateway runs, as well as any surrounding tooling, scripts, and applications that consume the gateway. For hardware appliances, AWS manages appliance firmware and the gateway software, while the customer manages physical security, placement, and environmental conditions. The customer is responsible for patching any client systems, backup applications, and integrations that use the gateway, as well as managing application libraries and data-level security controls on their side.

## 🎯 Commonly Used With

- Amazon S3
- Amazon S3 Glacier Flexible Retrieval
- Amazon EBS
- AWS Backup
- AWS Identity and Access Management

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    A["On-premises application server"]
    G["AWS Storage Gateway appliance (on-prem)"]
    N["On-premises network"]
    DX["AWS Direct Connect or VPN"]
    S3["Amazon S3 (bucket)"]
    GL["Amazon S3 Glacier Flexible Retrieval (archive)"]
    BK["AWS Backup (backup policies)"]

    A --> N
    N --> G
    G --> DX
    DX --> S3
    S3 --> GL
    BK --> S3

The on-premises application uses NFS, SMB, iSCSI, or virtual tape to access the Storage Gateway appliance, which transfers and stores data in Amazon S3 and related AWS storage services over a private or encrypted connection.
```

## 💡 Top 5 Features

- Provides file, volume, and tape gateway modes so on-premises applications can keep using familiar protocols like NFS, SMB, iSCSI, and virtual tape while data is stored in AWS.
- Uses local caching on the gateway appliance to keep frequently accessed data on-premises, reducing latency for hot data while offloading bulk storage to the cloud.
- Integrates with Amazon S3 so data stored through gateways can use S3 durability, storage classes, and lifecycle policies for archival and cost optimization.
- Supports integration with backup applications via Tape Gateway, enabling existing tape workflows to write to virtual tapes that are stored in AWS instead of physical tape libraries.
- Can be centrally monitored and managed through AWS tools, allowing operations teams to track gateway health, throughput, and capacity usage across sites.

## ✅ Top 5 Use Cases

- Replacing or augmenting on-premises NAS file shares with File Gateway when a workload needs NFS or SMB access but the data should reside primarily in Amazon S3.
- Providing block storage via Volume Gateway for on-premises servers that require iSCSI-attached volumes with snapshots stored in AWS for backup and recovery objectives.
- Migrating from physical tape libraries to cloud-based virtual tapes with Tape Gateway to remove tape handling while keeping existing backup software and schedules.
- Supporting remote or branch office file storage where local caching is needed for performance but centralized, durable object storage in the cloud is the long-term data repository.
- Implementing hybrid backup and archive solutions where data is written locally for quick access but must meet longer-term retention and cost constraints using S3 storage classes.

## 🏗 Architecture Placement

AWS Storage Gateway typically sits at the edge of an organization’s network in on-premises data centers or branch offices, acting as a bridge between local applications and AWS storage. Applications and backup software talk to the gateway using standard file, block, or tape protocols over the local network. The gateway then connects over the internet, VPN, or AWS Direct Connect to back data into Amazon S3 and related services. It forms a key boundary between on-premises infrastructure and AWS, with failure domains including local hardware, connectivity, and AWS regional storage services.

## 🌍 5 Real-World Examples

- A healthcare provider uses File Gateway so clinical systems can store medical images to NFS shares while the underlying data is durably stored and managed in Amazon S3.
- A financial institution uses Volume Gateway to maintain iSCSI-attached volumes for on-premises databases with periodic snapshots to AWS to support disaster recovery requirements.
- A media company adopts Tape Gateway to replace physical tape libraries, allowing its existing backup software to store virtual tapes in AWS instead of off-site tape facilities.
- A retail chain deploys gateways in branch locations so point-of-sale systems can access local SMB shares with cached data while long-term records are stored centrally in the cloud.
- A government agency uses File Gateway to present SMB shares to users while lifecycle policies in Amazon S3 move older documents into lower-cost storage for archival needs.

## 🎓 AWS Exam Clues

- Requirement mentions on-premises applications must keep using NFS, SMB, iSCSI, or virtual tape while data is stored in Amazon S3 or AWS-based backups.
- Scenario describes replacing physical tape libraries while retaining existing backup software and workflows, pointing towards Tape Gateway mode.
- Design requires local low-latency access to a subset of data but long-term retention and durability in Amazon S3, which suggests a cached hybrid storage solution.
- Question mentions hybrid migration or backup from on-premises to S3 without changing application protocols, indicating AWS Storage Gateway over direct S3 API integration.
- Distinguish from AWS DataSync when the requirement is ongoing hybrid storage access via standard protocols instead of one-off or scheduled high-speed data transfers.

## 📝 Quick Revision

> AWS Storage Gateway provides hybrid storage by exposing local file, block, or tape interfaces while storing data in AWS storage services. Use it when on-premises applications must keep using existing protocols but you want cloud-backed durability, backup, or archive. Consider connectivity reliability and data access patterns, because local cache sizing and network bandwidth strongly influence performance and ongoing cloud storage costs.

## 🏷 Keywords

`File Gateway` • `Volume Gateway` • `Tape Gateway` • `Hybrid cloud storage` • `On-premises cache` • `NFS share` • `SMB share` • `iSCSI volume` • `Virtual tape library` • `S3-backed storage` • `Backup and archive` • `Direct Connect or VPN`
