# Amazon S3 Glacier

`Amazon S3 Glacier is a family of archival storage classes within Amazon S3 designed for long-term, infrequently accessed data. It stores objects at low cost with retrieval options that trade off speed and price. It is typically used behind applications, backup tools, and data lifecycle policies rather than being accessed directly by end users.`

## 🗂 Resource Category

Storage

## 🧠 Exam Memory Hook

> **Think: "Long-term archive + infrequent access + low storage cost = Amazon S3 Glacier"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS manages and patches the physical infrastructure, storage hardware, and the S3 service control and data planes that implement the Glacier storage classes. AWS is responsible for durability mechanisms, internal replication, integrity checking, and the managed service software that moves objects between S3 storage classes when lifecycle rules are configured. AWS secures the underlying infrastructure, including facilities, networking hardware, and the platform that enforces access control decisions for S3 APIs.

**Customer responsibilities:** The customer designs bucket structure, chooses appropriate S3 storage classes (including Glacier options), and configures lifecycle policies to transition and expire data. The customer defines and maintains IAM policies, bucket policies, and S3 Block Public Access settings, as well as client-side or optional server-side encryption keys configuration. The customer monitors usage, configures logging and metrics, manages data retention and legal holds, and ensures that retrieval patterns and performance expectations align with selected Glacier retrieval options.

**Patching responsibilities:** AWS patches and maintains the underlying physical servers, storage media, networking equipment, and the S3 managed software platform that implements Glacier storage classes. There is no customer-managed operating system or runtime layer for Glacier; patching at those layers is not applicable. The customer remains responsible for patching any client systems, applications, backup tools, and data processing software that interact with S3 Glacier, as well as libraries and dependencies used to call S3 APIs or manage encryption keys.

## 🎯 Commonly Used With

- Amazon S3
- AWS Backup
- AWS Identity and Access Management
- AWS Key Management Service
- Amazon CloudWatch

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Backup application"]
    A["Amazon S3 (standard storage)"]
    G["Amazon S3 Glacier storage class"]
    K["AWS Key Management Service (encryption keys)"]
    C["Amazon CloudWatch (metrics/alarms)"]
    B["AWS Backup or lifecycle policies"]

    U --> A
    A --> B
    B --> G
    U --> K
    A --> K
    G --> K
    A --> C
    G --> C
```

## 💡 Top 5 Features

- Low-cost object storage classes for long-term and infrequently accessed data to reduce ongoing storage spend compared with frequently accessed classes.
- Multiple retrieval options that allow you to trade off retrieval time and retrieval cost based on workload urgency.
- Native integration with Amazon S3 lifecycle policies so objects can automatically transition into and out of Glacier storage classes based on age or rules.
- Support for server-side encryption options through S3, including keys managed by AWS Key Management Service, to protect data at rest.
- Tight integration with S3 access controls and IAM so the same bucket policies and IAM roles can govern archive and non-archive data.

## ✅ Top 5 Use Cases

- Archiving compliance or regulatory records that must be retained for many years but are rarely accessed, keeping storage costs low while meeting retention requirements.
- Storing point-in-time backups or snapshots exported to S3 where restore operations are infrequent but data durability is critical.
- Preserving raw log or telemetry data for long-term analytics where only a subset is occasionally restored for historical investigations.
- Maintaining an archive of media assets, such as video or images, that do not require frequent access but must remain available on demand when needed.
- Holding decommissioned project data or older document versions so production buckets stay lean while historical data remains recoverable with longer retrieval times.

## 🏗 Architecture Placement

Amazon S3 Glacier is used as an archival storage tier behind Amazon S3 buckets and is accessed through S3 APIs rather than being a separately addressed endpoint. Applications, backup systems, or data pipelines write data into S3 and either immediately store it in a Glacier storage class or transition it later via lifecycle policies. It typically sits on the storage side of an architecture, receiving data from compute, database exports, or backup tools and providing retrievals back to those components when required. It is regional and participates in the same access control and encryption model as the hosting S3 bucket, with design attention on retrieval patterns and data lifecycle boundaries.

## 🌍 5 Real-World Examples

- A financial services organization archives historical trade records in S3 Glacier to meet long regulatory retention periods while reducing the cost of keeping data online.
- A healthcare provider exports periodic database backups to Amazon S3 and transitions older backups to S3 Glacier so only recent backups stay in higher-cost storage.
- A media archive platform stores finished video masters in S3 Glacier, retrieving them only when a remaster or redistribution is requested, which limits ongoing storage spend.
- A telecommunications company keeps years of network telemetry in S3 Glacier for occasional forensic analysis after major incidents, freeing up primary storage for current data.
- A public sector agency archives scanned documents and case files in S3 Glacier to satisfy audit requirements while minimising the cost of archival storage.

## 🎓 AWS Exam Clues

- Scenario describes data retained for years with very infrequent access and a strong emphasis on low storage cost over retrieval speed.
- Requirement mentions automatic transition of aging data from standard S3 storage to archival tiers using lifecycle policies rather than custom scripts.
- Workload can tolerate hours for data restoration or supports planning retrievals ahead of time to control retrieval charges and timing.
- Design asks for a cost-effective archive for backups or compliance records without requiring direct file system access or block storage semantics.
- Question emphasises using the same S3 bucket access controls and encryption model while changing only the storage tier for older objects.

## 📝 Quick Revision

> Amazon S3 Glacier provides archival storage classes within Amazon S3 for long-term, infrequently accessed data at low storage cost. Use it when data must be durable and retained but can tolerate slower and potentially more expensive retrievals. Design around lifecycle policies, retrieval patterns, and encryption to balance compliance, performance expectations, and total cost of ownership.

## 🏷 Keywords

`Archive storage` • `Infrequent access` • `S3 storage class` • `Lifecycle transition` • `Long-term retention` • `Retrieval options` • `Cold data` • `Backup archive` • `Compliance data` • `Low storage cost` • `Durable object storage` • `KMS-encrypted data`
