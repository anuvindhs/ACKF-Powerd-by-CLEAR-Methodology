# Amazon S3 Glacier

`Amazon S3 Glacier is a set of Amazon S3 storage classes designed for low-cost archiving and long-term backup of infrequently accessed data. It stores objects durably across multiple AWS Availability Zones while optimizing for infrequent retrieval. It is typically used as the archival layer behind applications, backup systems, and data lifecycle policies.`

## 🗂 Resource Category

Storage

## 🧠 Exam Memory Hook

> **Think: "Long-term, infrequently accessed data archive in S3 = Amazon S3 Glacier"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS manages and patches the physical infrastructure, storage hardware, and networking that host Amazon S3 Glacier storage classes. AWS operates the S3 control plane, including APIs, durability mechanisms, and replication across Availability Zones. AWS is responsible for securing and maintaining the underlying service platform, including the storage software stack and managed encryption mechanisms when AWS-managed keys are used.

**Customer responsibilities:** The customer designs and applies S3 bucket and object-level settings, including which S3 Glacier storage class to use and when to transition data. The customer configures access policies, such as IAM policies, bucket policies, and S3 Block Public Access, and manages application-side encryption choices when using customer-managed keys. The customer monitors usage, retrieval patterns, lifecycle rules, and access logs, and ensures that data classification, retention policies, and compliance requirements are correctly implemented.

**Patching responsibilities:** AWS patches and maintains the physical servers, storage devices, networking equipment, and the internal software platform that delivers Amazon S3 Glacier. There is no customer-managed operating system, runtime, or database layer to patch within the S3 Glacier service. The customer is responsible for patching any client systems, applications, backup tools, or scripts that interact with S3 Glacier, as well as updating encryption libraries and SDKs in their own environments.

## 🎯 Commonly Used With

- Amazon S3
- AWS Backup
- AWS Identity and Access Management
- Amazon CloudWatch
- AWS Key Management Service

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Application / Backup tool"]
    API["Amazon S3 API"]
    B["Amazon S3 bucket"]
    GL["S3 Glacier storage classes"]
    IAM["AWS IAM (access control)"]
    KMS["AWS KMS (encryption keys)"]
    CW["Amazon CloudWatch (monitoring)"]

    U --> API
    API --> B
    B --> GL
    IAM --> API
    KMS --> B
    CW --> B

    U["Application / Backup tool"] -->|Uploads objects| API
    API -->|Stores objects| B
    B -->|Lifecycle transition| GL
    U -->|Retrieval requests| API
    API -->|Restores from| GL
```

## 💡 Top 5 Features

- Provides multiple archival storage classes within Amazon S3 that are optimized for infrequently accessed and long-term data storage.
- Supports lifecycle policies so objects can automatically transition from standard S3 storage to S3 Glacier storage classes based on age or rules.
- Offers different retrieval options that allow customers to trade off retrieval time against retrieval cost for archived objects.
- Integrates with S3 server-side encryption options so archived data can be encrypted at rest with AWS-managed or customer-managed keys.
- Stores data redundantly across multiple Availability Zones to provide durable object storage for archives.

## ✅ Top 5 Use Cases

- Archiving compliance records or financial documents that must be kept for many years but are rarely accessed.
- Storing periodic full backups from databases or file systems where quick access is only occasionally required for restores or audits.
- Retaining old media assets, such as video footage or audio recordings, that may be needed in the future but do not justify active storage costs.
- Preserving historical log data for security investigations or regulatory review without using higher-cost storage classes.
- Maintaining long-term scientific, research, or analytics datasets that are accessed infrequently but must remain available when needed.

## 🏗 Architecture Placement

Amazon S3 Glacier sits as an archival storage layer within Amazon S3, behind S3 buckets that applications and tools interact with using the S3 API. Applications typically write objects to S3, and lifecycle rules then transition older data into S3 Glacier storage classes. Backup and archive workflows request retrievals through the S3 API, which restores archived objects when needed. It connects primarily to identity, encryption, monitoring, and backup services that manage access, protection, and operations around archived data.

## 🌍 5 Real-World Examples

- A financial services organization uses S3 Glacier storage classes to retain trade records and statements for mandated retention periods while reducing active storage costs.
- A healthcare provider archives old imaging files and medical records into S3 Glacier to keep them available for future reference and regulatory review.
- A media company stores raw video footage and completed projects in S3 Glacier so past content can be retrieved for re-use without maintaining expensive on-premises tape libraries.
- A university research team archives completed experiment datasets in S3 Glacier, freeing primary storage for new work while still allowing retrieval for later analysis.
- A government agency uses S3 Glacier for long-term archiving of digitized documents and correspondence to meet records retention requirements.

## 🎓 AWS Exam Clues

- Requirement mentions long-term or compliance archiving of rarely accessed data within Amazon S3.
- Scenario describes automatically moving older objects to cheaper storage using lifecycle rules.
- Question highlights that retrieval can be slower and is acceptable in exchange for lower storage cost.
- Use case compares active S3 storage for frequently accessed data with a cheaper tier for infrequent access.
- Scenario involves replacing or avoiding traditional tape-based backup and archive systems in the cloud.

## 📝 Quick Revision

> Amazon S3 Glacier is a set of Amazon S3 storage classes for low-cost, durable archiving of data that is rarely accessed. Use it when you need to retain data for long periods and can tolerate slower retrieval in exchange for reduced storage charges. Costs are mainly driven by how much data you store, how long you keep it, and your retrieval patterns.

## 🏷 Keywords

`Archive storage` • `Infrequent access` • `Long-term backup` • `S3 storage class` • `Lifecycle transition` • `Retrieval options` • `Durable object storage` • `Cold storage` • `Regulatory retention` • `Data archiving` • `S3 API` • `Cost-optimized storage`
