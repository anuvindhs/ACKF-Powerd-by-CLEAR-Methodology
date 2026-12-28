# Amazon S3

`Amazon S3 is an object storage service for storing data as objects in buckets over the network. It provides durable, scalable storage that you access through APIs, the console, or SDKs instead of a traditional file system. It typically sits behind applications, analytics tools, and content delivery services as the central place to store and retrieve data.`

## 🗂 Resource Category

Storage

## 🧠 Exam Memory Hook

> **Think: "Durable object storage for files and data in buckets = Amazon S3"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and patches the physical infrastructure, storage hardware, networking, and the managed S3 control and data plane software. AWS manages the scaling, replication mechanisms, and durability features that protect stored objects within the service according to its design. AWS secures the underlying service platform and enforces the S3 service APIs, including integration with AWS Identity and Access Management for authorization at the service layer.

**Customer responsibilities:** The customer is responsible for designing the bucket structure, naming, and data organization, and for uploading, managing, and deleting objects. The customer configures bucket policies, IAM policies, access control lists, encryption settings, lifecycle rules, logging, and replication options to meet security, compliance, and cost needs. The customer must monitor access, review logs, control data sharing, classify data, and ensure that applications correctly handle data consistency, performance patterns, and error handling when using S3.

**Patching responsibilities:** AWS patches the underlying hardware, hypervisors if used, and all S3 service software, including the managed storage platform. There is no guest operating system or customer-managed runtime inside Amazon S3, so operating system and runtime patching within the service does not apply to the customer. The customer remains responsible for patching and maintaining any client applications, SDKs, tools, or middleware that read from or write to S3, as well as any compute resources that process S3 data such as Amazon EC2 instances, AWS Lambda functions, or on-premises systems.

## 🎯 Commonly Used With

- Amazon CloudFront
- AWS Lambda
- Amazon EC2
- AWS Glue
- Amazon Athena

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["User or Application"]
    CF["Amazon CloudFront (CDN)"]
    S3["Amazon S3 (data bucket)"]
    APP["Application servers (Amazon EC2 / AWS Lambda)"]
    ANA["Analytics tools (Amazon Athena)"]

    U --> CF
    CF --> S3
    U --> APP
    APP --> S3
    ANA --> S3
```

## 💡 Top 5 Features

- Stores data as objects in buckets, which simplifies handling files, metadata, and permissions at scale without managing underlying storage infrastructure.
- Offers multiple storage classes so you can align cost and resilience characteristics with how frequently and quickly you need to access your data.
- Supports bucket policies, IAM policies, access control lists, and encryption settings to help control and protect access to stored data.
- Provides lifecycle management rules that can automatically transition objects between storage classes or expire them to help manage long-term storage costs.
- Integrates with many AWS services so S3 can act as a central data lake or file repository for analytics, backup, and application workloads.

## ✅ Top 5 Use Cases

- Storing static website assets such as images, CSS, and JavaScript files that are then distributed using Amazon CloudFront.
- Acting as a data lake to store raw and processed data for analytics tools such as Amazon Athena and AWS Glue.
- Serving as a backup and archival target for databases, on-premises systems, or user-generated content to support recovery and retention requirements.
- Providing a shared object store for application logs that are later analyzed or monitored by log processing tools.
- Holding large media files, documents, and reports for internal business applications that need reliable, scalable storage accessed over the network.

## 🏗 Architecture Placement

Amazon S3 typically sits as a central storage layer that applications, analytics tools, and content delivery networks access over the network using S3 APIs. Web or mobile applications, batch jobs, and data pipelines read and write objects to buckets rather than using a traditional file system. Services such as Amazon CloudFront, Amazon Athena, AWS Glue, and compute services like Amazon EC2 or AWS Lambda commonly connect to S3 to retrieve or store data. It is a regional service, and buckets reside in a specific AWS Region that you choose for data residency and latency considerations.

## 🌍 5 Real-World Examples

- A media company stores video files in Amazon S3 and uses those files as the source for streaming through a content delivery solution, reducing the need for on-premises storage arrays.
- A healthcare analytics team keeps de-identified patient data in S3 as a data lake so analysts can query it using Amazon Athena without moving the data.
- A retail business stores daily sales reports and exports from point-of-sale systems in S3, enabling finance teams to access and process reports reliably from a single location.
- A telecommunications provider writes application and network logs to S3, then runs periodic analytics jobs to detect patterns and plan capacity.
- An education platform stores course materials and student-submitted assignments in S3 so they can be accessed from multiple applications and backed up centrally.

## 🎓 AWS Exam Clues

- Requirement to store any amount of data as files or objects in buckets and access it over the internet or from AWS resources points to Amazon S3.
- Scenario mentioning storage classes, lifecycle policies, or object-level access control is commonly associated with Amazon S3.
- When the question describes a data lake or central repository for analytics tools such as Amazon Athena, Amazon S3 is often the storage layer being referenced.
- If the question highlights durability of stored data without managing disks, file servers, or block storage, Amazon S3 is a strong candidate.
- For static website hosting or hosting static content behind Amazon CloudFront, Amazon S3 is a common origin service mentioned in exam scenarios.

## 📝 Quick Revision

> Amazon S3 is AWS object storage for storing and retrieving data as objects in buckets over the network. Use it for durable, scalable storage of files, backups, logs, and analytics data when you do not want to manage storage hardware or file servers. Remember that AWS manages the storage platform while you manage bucket configuration, access controls, encryption, data lifecycle, and you pay mainly for how much you store and how often you access or transfer it.

## 🏷 Keywords

`object storage` • `bucket` • `storage class` • `lifecycle policy` • `server-side encryption` • `bucket policy` • `access control list` • `data lake` • `static website hosting` • `versioning` • `cross-region replication` • `S3 API`
