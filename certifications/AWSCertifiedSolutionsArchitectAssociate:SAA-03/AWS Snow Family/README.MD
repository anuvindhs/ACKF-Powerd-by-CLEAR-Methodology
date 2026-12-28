# AWS Snow Family

`AWS Snow Family is a set of physical devices and services for offline data migration and limited edge computing between customer locations and AWS. It helps move large data sets when network connectivity is slow, unreliable, or impractical for transfer over the internet. Devices are shipped to and from AWS and act as temporary storage or edge compute platforms that integrate with AWS storage and compute services.`

## 🗂 Resource Category

Migration and Transfer • Storage

## 🧠 Exam Memory Hook

> **Think: "Petabyte-scale offline data transfer or edge compute in harsh or disconnected sites = AWS Snow Family"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS designs, provides, and operates the Snow Family service, including device hardware, firmware, secure logistics processes, and the device management control plane. AWS is responsible for encrypting data at rest on the devices using AWS-managed keys or customer-provided keys, sanitizing or destroying media after data ingestion, and managing the software that handles data ingest and transfer into AWS storage services. AWS maintains and patches the internal operating environment of Snow devices and the back-end services that import the data into services such as Amazon S3 or Amazon EBS snapshots.

**Customer responsibilities:** The customer plans and initiates jobs, selects device types, and configures which AWS resources or buckets will receive the imported data or exports. The customer is responsible for physical security of the device while on-premises, logical access controls such as IAM permissions, network configuration at the site, and correct cabling and placement. The customer copies data to and from the device, validates data integrity for their workload, manages any applications running on Snowball Edge compute instances or Amazon EC2 compatible environments, and integrates the imported data into their production workflows. The customer must also comply with applicable regulations for handling data during shipping and onsite storage and monitor job status and exception handling.

**Patching responsibilities:** AWS patches the physical Snow device hardware, onboard firmware, and the managed software stack that implements encryption, job management, and data transfer into AWS. AWS also patches the control plane services that orchestrate Snow jobs and the AWS-side endpoints such as import workflows into Amazon S3 or other supported services. The customer patches any guest operating systems, applications, and container images they deploy on Snowball Edge compute instances or compatible runtimes, and remains responsible for application libraries and dependencies. There is no customer access to patch the device base operating system itself; that layer is fully managed by AWS.

## 🎯 Commonly Used With

- Amazon S3
- AWS Identity and Access Management
- AWS Key Management Service
- AWS DataSync
- Amazon EC2

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    ONPREM["On-premises data source"]
    SNOW["AWS Snow Family device"]
    SHIP["Secure shipping and ingest process"]
    S3["Amazon S3 (landing bucket)"]
    EC2["Amazon EC2 (processing)"]
    ARCH["Amazon S3 Glacier storage"]

    ONPREM --> SNOW
    SNOW --> SHIP
    SHIP --> S3
    S3 --> EC2
    S3 --> ARCH
```

## 💡 Top 5 Features

- Supports large-scale offline data import and export jobs to move data when network transfer is too slow or impractical.
- Provides hardware appliances designed for rugged or disconnected environments, addressing edge sites such as factories or remote locations.
- Encrypts all data on the device by default, helping protect data at rest during transit and while onsite.
- Snowball Edge models support running compute workloads at the edge, enabling local processing when network connectivity to AWS is limited.
- Integrates with AWS services such as Amazon S3 for data ingestion, simplifying post-transfer storage and further processing.

## ✅ Top 5 Use Cases

- Migrating many terabytes or petabytes of data from an on-premises storage system into Amazon S3 when the available network bandwidth would cause excessive transfer time.
- Performing a one-time data center decommissioning where large archives are exported from AWS to Snow devices and delivered to another facility or archive system.
- Collecting and pre-processing data in remote industrial or field locations using Snowball Edge compute capabilities and later syncing the results to AWS.
- Regularly transferring batches of data from a facility with limited or expensive connectivity, using Snow devices as periodic bulk transfer mechanisms instead of continuous network transfer.
- Seeding a large initial data set into the cloud for an analytics or backup solution and then using online tools such as AWS DataSync for ongoing incremental transfers.

## 🏗 Architecture Placement

AWS Snow Family typically sits at the boundary between customer physical locations and AWS, acting as a temporary storage and optional compute layer. Data-producing systems such as file servers, applications, or sensors write to the Snow device over local networks. After the device is shipped back to AWS, its contents are ingested into services such as Amazon S3, where other AWS compute and analytics services then access the data. The main failure boundaries include onsite handling of the device, shipping and logistics, and the ingestion step into AWS storage services.

## 🌍 5 Real-World Examples

- A healthcare research lab uses Snow devices to move large imaging archives from on-premises storage into Amazon S3, enabling cloud-based analytics without long network transfer windows.
- A media production company sends raw video footage on Snowball devices to AWS so that editing and transcoding workloads can run on Amazon EC2 and AWS Elemental services.
- A mining operation in a remote area runs local data processing on Snowball Edge devices, later shipping them back to AWS to centralize data in Amazon S3 for analysis.
- A financial services organization decommissions an old data center and exports historical data from AWS to Snowball devices to transfer into a long-term offline archive system.
- A public sector agency collects high-resolution mapping data in the field using Snow devices and imports it into Amazon S3 for further processing and sharing with other systems.

## 🎓 AWS Exam Clues

- Requirement mentions petabyte-scale data migration where network bandwidth is insufficient or time-constrained, pointing to physical data transfer with AWS Snow Family.
- Scenarios describing remote or disconnected environments needing local compute and storage with later sync to AWS often indicate Snowball Edge devices within the Snow Family.
- If the exam highlights secure, encrypted, and trackable physical shipment of data into AWS, it commonly aligns with AWS Snow Family rather than online transfer services.
- When the workload calls for one-time bulk data seeding into Amazon S3 followed by online incremental updates, Snow devices for the initial transfer can be an appropriate choice.
- Mention of ruggedized hardware, limited or unreliable network connectivity, and offline collection of data for later cloud ingestion is a strong indicator for AWS Snow Family.

## 📝 Quick Revision

> AWS Snow Family provides physical devices for secure offline data transfer and limited edge computing between customer sites and AWS. Use it when network-based transfer is too slow, unreliable, or impractical for the required data volume or timelines. Consider shipping logistics, encryption and physical security, supported ingestion targets, and the operational process for validating and integrating imported data.

## 🏷 Keywords

`Snowball Edge` • `Offline data transfer` • `Petabyte-scale migration` • `Rugged device` • `Edge compute` • `Data import job` • `Data export job` • `Encrypted at rest` • `Shipping logistics` • `On-premises to S3` • `Disaster migration` • `Limited connectivity`
