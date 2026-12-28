# Amazon S3

`Amazon S3 is an object storage service for storing and retrieving data as objects in buckets over the network. It provides highly durable, scalable storage with different storage classes for access patterns and cost profiles. It typically holds application assets, data lake files, backups, and logs accessed by AWS services, applications, and users.`

## 🗂 Resource Category

Storage

## 🧠 Exam Memory Hook

> **Think: "Durable object storage for any amount of data over HTTP = Amazon S3"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS designs, operates, and patches the physical infrastructure, networks, and storage systems that back Amazon S3. AWS manages the S3 control plane, including APIs, authentication integration points, and bucket lifecycle machinery. AWS is responsible for internal replication mechanisms, hardware-level data durability, and encryption implementation for AWS-managed keys. AWS monitors and maintains the S3 service platform and applies security patches to the underlying operating systems and storage software that run S3.

**Customer responsibilities:** The customer creates and configures buckets, objects, prefixes, and storage classes, and defines bucket policies, IAM policies, ACLs where used, and block public access settings. The customer enables and configures features such as versioning, lifecycle rules, replication, logging, encryption options, and S3 Access Points according to security and compliance needs. The customer is responsible for data classification, access control design, object naming and partitioning strategy for performance, monitoring of usage and access logs, and responding to security events. The customer manages application-side encryption when using client-side keys and must ensure correct integration with dependent services and networks.

**Patching responsibilities:** AWS patches the physical servers, storage hardware, networking devices, and the internal operating systems and software stacks that implement Amazon S3. There is no customer-managed guest operating system or hypervisor layer for S3 because it is a fully managed service exposed via APIs. AWS maintains the managed runtime environment that processes S3 requests, including security updates. The customer remains responsible for patching any client systems, applications, SDKs, and libraries that call S3, as well as any compute resources, such as Amazon EC2 instances or AWS Lambda functions, that interact with S3 and contain application code or dependencies.

## 🎯 Commonly Used With

- Amazon CloudFront
- AWS Lambda
- Amazon EC2
- AWS Identity and Access Management
- Amazon Athena

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["User or device"]
    CF["Amazon CloudFront (CDN)"]
    S3["Amazon S3 (static assets and data)"]
    API["Application API (ALB/API Gateway)"]
    APP["Application compute (EC2/Lambda/Containers)"]

    U --> CF
    CF --> S3
    U --> API
    API --> APP
    APP --> S3

    LOGS["Logging and analytics"]
    CW["Amazon CloudWatch"]
    ATH["Amazon Athena"]

    S3 --> LOGS
    LOGS --> ATH
    LOGS --> CW
```

## 💡 Top 5 Features

- Stores data as objects in buckets accessed over HTTP(S), allowing virtually unlimited scale for files and media without managing underlying storage infrastructure.
- Supports multiple storage classes with different durability, availability, and retrieval characteristics so you can align storage cost with access patterns.
- Provides fine-grained access control using IAM policies, bucket policies, ACLs, S3 Access Points, and Block Public Access to enforce least privilege and protect data.
- Offers built-in features such as versioning, lifecycle policies, and replication that help with retention, archival, and cross-Region or same-Region data copy requirements.
- Integrates with many AWS services for event notifications, logging, data lake analytics, and backup workflows, making S3 a common central data store.

## ✅ Top 5 Use Cases

- Hosting static websites and front-end assets where the constraint is serving many users without managing web servers, often combined with a content delivery network.
- Storing application logs and audit trails to meet retention and analytics requirements while separating compute from storage for scalability and cost control.
- Building a data lake that ingests files from multiple sources into S3 so analytics services can run queries without moving or copying data into separate storage systems.
- Serving user-uploaded content, such as media files or documents, where applications need durable storage that can handle bursty uploads and downloads without capacity planning.
- Creating backups and archives of databases, file systems, and on-premises workloads to satisfy disaster recovery and compliance needs with configurable lifecycle to colder tiers.

## 🏗 Architecture Placement

Amazon S3 typically sits as a central storage layer accessed over the network by browsers, mobile apps, back-end applications, analytics services, and data pipelines. Static content can be served directly from S3 or via a content delivery network, while dynamic applications usually store or retrieve objects from S3 using AWS SDKs. It often acts as the landing zone and long-term store for logs, backups, and data lake files that are then processed by services such as compute or analytics engines. S3 is a regional service, with buckets created in a specific Region, though some features can replicate data between Regions when configured.

## 🌍 5 Real-World Examples

- A media company stores video assets in Amazon S3 and uses it as the origin for content delivery, reducing the need to manage large-scale storage systems.
- A financial services organization writes application and security logs to Amazon S3 for long-term retention and later analysis with analytics services.
- A healthcare provider exports de-identified clinical data into Amazon S3 as part of a data lake, enabling research teams to run queries without impacting transactional systems.
- A retail business backs up on-premises file servers to Amazon S3 using data transfer tools, improving disaster recovery posture without maintaining additional physical storage.
- A software vendor stores software release binaries and container images in Amazon S3 as a durable distribution store for deployment pipelines across multiple environments.

## 🎓 AWS Exam Clues

- Requirement mentions storing any amount of unstructured files or objects with durability needs and variable access patterns, pointing toward Amazon S3 object storage with suitable storage classes.
- Scenario describes static website hosting or serving assets without managing web servers, often combined with a content delivery network, indicating S3 as the origin storage.
- Question focuses on data lake architecture with raw, curated, and processed data in a central store accessed by analytics services, which commonly implies Amazon S3 buckets and prefixes.
- Requirement calls for lifecycle-based tiering from frequently accessed data to archival storage within the same service, suggesting S3 storage classes with lifecycle rules.
- Prompt emphasizes blocking public access by default and using bucket policies, IAM, and encryption controls for stored files, which are characteristic of securing Amazon S3 buckets.

## 📝 Quick Revision

> Amazon S3 is regional object storage accessed over HTTP(S), commonly used for static assets, backups, logs, and data lakes. Use it when you need durable, scalable storage without managing file systems or block devices and can design around object semantics. Consider the right storage class, access patterns, security controls, and replication or versioning configuration because these strongly affect cost, resilience, and recovery options.

## 🏷 Keywords

`Object storage` • `Bucket` • `Prefix` • `Storage class` • `Lifecycle policy` • `Versioning` • `Replication` • `S3 Access Points` • `Bucket policy` • `Block Public Access` • `Server-side encryption` • `Static website hosting`
