# Amazon DocumentDB

`Amazon DocumentDB is a fully managed document database service that supports MongoDB workloads. It operates by managing the database infrastructure, including backups and scaling, while allowing developers to use MongoDB APIs and tools to work with JSON-like documents. It typically fits in architectures as a NoSQL database for applications that require flexible, schema-less document storage and querying.`

## 🗂 Resource Category

Database

## 🧠 Exam Memory Hook

> **Think: "Managed document database + MongoDB compatibility + JSON data = Amazon DocumentDB"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and maintains the underlying physical infrastructure, network, storage, and the managed DocumentDB service platform including backups and availability. AWS secures the infrastructure, patches the managed database engine platform, and monitors service health.

**Customer responsibilities:** The customer configures database schemas, queries, user access controls, and monitors database usage and performance. They are responsible for securing data through access management and encryption settings, as well as application-level security and data design.

**Patching responsibilities:** AWS patches the underlying physical infrastructure and the managed database engine platform. The customer is responsible for patching any client applications and managing application dependencies, but not the managed database engine itself.

## 🎯 Commonly Used With

- Amazon EC2
- Amazon VPC
- AWS Identity and Access Management
- Amazon CloudWatch
- AWS Lambda

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    C["Client application"]
    VPC["Amazon VPC"]
    DOCDB["Amazon DocumentDB cluster"]
    MON["Amazon CloudWatch"]
    IAM["AWS Identity and Access Management"]
    CLIENT --> VPC
    VPC --> DOCDB
    DOCDB --> MON
    CLIENT --> IAM
    DOCDB --> IAM
```

## 💡 Top 5 Features

- Managed MongoDB-compatible document database service that supports flexible JSON-like document storage.
- Automatic backups to protect data and enable point-in-time recovery.
- Integration with AWS Identity and Access Management for fine-grained access control.
- Designed for high availability with replication across multiple Availability Zones.
- Scalable storage that grows automatically as data volume increases.

## ✅ Top 5 Use Cases

- Building scalable applications that require flexible schema with JSON document storage.
- Migrating MongoDB workloads to a managed service to reduce operational overhead.
- Storing user profiles, metadata, and content management data with flexible document models.
- Developing content management, cataloging, and personalization features that need rapid iteration of data structure.
- Implementing event logging and operational monitoring data storage with flexible schema.

## 🏗 Architecture Placement

Amazon DocumentDB sits as a regional managed NoSQL document database within an Amazon VPC. Client applications running on compute services like Amazon EC2 or AWS Lambda send requests to it using MongoDB APIs. It stores and replicates JSON-like document data and integrates with AWS Identity and Access Management for security and with Amazon CloudWatch for monitoring.

## 🌍 5 Real-World Examples

- A financial services company using Amazon DocumentDB to store dynamic customer profiles for tailored portfolio management.
- A healthcare provider storing patient records in JSON format to enable flexible extensions to data models as regulations change.
- An e-commerce retailer managing product catalog data with rapidly evolving schemas for personalized shopping experiences.
- A media company storing user-generated content metadata to support fast content retrieval and recommendations.
- A logistics firm logging real-time shipment status events in flexible document format for operational tracking.

## 🎓 AWS Exam Clues

- Used when MongoDB compatibility or document model is specifically required.
- Managed service so AWS handles infrastructure and database engine patching.
- Supports flexible JSON-like document storage instead of relational SQL tables.
- Typically accessed from within Amazon VPC using MongoDB drivers or SDKs.
- Scales storage automatically without user intervention, reducing operational effort.

## 📝 Quick Revision

> Amazon DocumentDB is a fully managed document database service compatible with MongoDB that stores JSON-like documents. It is appropriate when flexible schema document storage is needed with managed infrastructure and scaling. Access control with AWS IAM and storage volume growth usually drive key configuration and cost considerations.

## 🏷 Keywords

`Document database` • `JSON documents` • `MongoDB compatible` • `Managed service` • `Replication` • `High availability` • `Amazon VPC integration` • `Access control` • `Automatic backups` • `Scalable storage` • `AWS CloudWatch integration` • `NoSQL`
