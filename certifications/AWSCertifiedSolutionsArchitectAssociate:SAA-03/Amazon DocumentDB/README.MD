# Amazon DocumentDB

`Amazon DocumentDB is a managed document database service designed to be compatible with MongoDB APIs. It runs as a cluster of instances with shared storage and provides managed backups, replication, and scaling options. It typically sits in your VPC as the backend data store for applications needing JSON document storage and query capabilities.`

## 🗂 Resource Category

Database

## 🧠 Exam Memory Hook

> **Think: "Managed MongoDB-compatible document store on AWS = Amazon DocumentDB"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and patches the physical infrastructure, networking, and storage layers that host Amazon DocumentDB clusters. AWS manages the DocumentDB control plane, cluster management, replication mechanisms, backup and snapshot functionality when enabled, and the managed database engine binaries. AWS is responsible for securing and maintaining the underlying database platform and applying engine and firmware patches according to the service maintenance model.

**Customer responsibilities:** The customer designs the schema and document structure, chooses instance sizes and cluster configuration, and manages database users, roles, and access control settings. The customer configures networking, VPC placement, security groups, encryption settings, backup retention options, and parameter groups. The customer remains responsible for data classification, query patterns, performance tuning, application-level security, auditing, and integrating DocumentDB into monitoring, alerting, and operational procedures.

**Patching responsibilities:** AWS patches the data center infrastructure, operating system on the managed hosts, storage platform, and the Amazon DocumentDB engine software. The customer does not access or patch the underlying OS but is responsible for updating database drivers, application libraries, and client-side code that connect to DocumentDB. The customer also handles any schema migrations, index changes, and application-level patches needed to maintain compatibility and performance.

## 🎯 Commonly Used With

- Amazon VPC
- AWS Identity and Access Management
- Amazon CloudWatch
- AWS Lambda
- Amazon Kinesis Data Firehose

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Application users"]
    ALB["Application Load Balancer"]
    APP["App tier (Amazon EC2 / AWS Lambda / Amazon ECS)"]
    VPC["Amazon VPC"]
    DOCDB["Amazon DocumentDB cluster"]
    CW["Amazon CloudWatch (metrics and logs)"]
    KMS["AWS KMS (encryption keys)"]
    BAK["Automated backups / snapshots"]

    U --> ALB
    ALB --> APP
    APP --> VPC
    VPC --> DOCDB
    DOCDB --> CW
    DOCDB --> BAK
    DOCDB --> KMS
```

## 💡 Top 5 Features

- MongoDB API compatibility allows many existing MongoDB drivers and tools to work with minimal changes, helping migrations from self-managed MongoDB clusters.
- Managed replication across multiple instances in a cluster can increase read capacity and improve resilience compared to a single database node.
- Storage and compute separation allows the cluster to share a storage volume among instances, simplifying replication and failover compared to managing copies yourself.
- Integrated backups and snapshots can be configured for point-in-time recovery, supporting recovery from data corruption or accidental deletion within retention settings.
- Encryption at rest using AWS KMS keys and in-transit encryption using TLS help protect document data to meet security and compliance requirements.

## ✅ Top 5 Use Cases

- Migrating an on-premises or self-managed MongoDB workload to a managed service to reduce database administration overhead while keeping a familiar API.
- Powering a content management or product catalog application that stores flexible JSON documents where the schema may evolve over time without major migrations.
- Supporting microservices that need a document-oriented backend with rich querying but where the team prefers AWS-managed operations over running MongoDB themselves.
- Storing user profiles, preferences, or session data as JSON documents where read and write patterns fit a document model and benefit from managed replication.
- Providing a managed datastore for logs or semi-structured operational data when teams want MongoDB-like querying and indexing while offloading patching and backups.

## 🏗 Architecture Placement

Amazon DocumentDB typically runs inside a customer VPC in private subnets as the document database layer behind application services. Application code running on Amazon EC2, AWS Lambda, or containers connects to DocumentDB using compatible MongoDB drivers over the VPC network. It often integrates with AWS KMS for encryption keys and Amazon CloudWatch for metrics and logs. Network access is controlled with security groups and sometimes network ACLs to restrict which resources can reach the cluster endpoints.

## 🌍 5 Real-World Examples

- A retail company migrates its product catalog from self-managed MongoDB to Amazon DocumentDB so developers keep using MongoDB drivers while database operations are managed by AWS.
- A media streaming provider stores user watchlists and preferences as JSON documents in Amazon DocumentDB to handle evolving attributes without strict relational schemas.
- A healthcare analytics platform uses Amazon DocumentDB to store de-identified clinical event documents, relying on managed encryption and backups to support governance requirements.
- A financial services firm runs microservices on Amazon ECS that query Amazon DocumentDB for customer interaction histories, simplifying cluster maintenance compared to self-hosted MongoDB.
- An education technology platform stores course content structures and configuration metadata in Amazon DocumentDB, enabling rapid schema changes without complex relational migrations.

## 🎓 AWS Exam Clues

- Requirement mentions MongoDB compatibility or existing MongoDB applications but the team wants a managed AWS database instead of running their own clusters.
- Scenario describes migrating from self-managed MongoDB with minimal code changes while offloading backups, patching, and replication to AWS.
- Workload uses flexible JSON document data with varying fields and needs document-style queries rather than strict relational joins, pointing away from Amazon RDS engines.
- Design requires the database to live inside a VPC with security groups, KMS-based encryption, and integration with CloudWatch metrics and logs, consistent with Amazon DocumentDB.
- Question contrasts running open-source MongoDB on Amazon EC2 with a managed option, where reduced operational burden and MongoDB API compatibility indicate Amazon DocumentDB.

## 📝 Quick Revision

> Amazon DocumentDB is a managed, MongoDB-compatible document database service running in your VPC with managed replication, backups, and patching. Use it when you need a document-oriented store and want to offload database operations while keeping MongoDB APIs. Consider instance sizing and cluster design for performance and cost, and design security around VPC placement, security groups, IAM, and KMS encryption options.

## 🏷 Keywords

`MongoDB compatibility` • `Document database` • `JSON documents` • `Cluster endpoint` • `Replica instances` • `Shared storage volume` • `Automated backups` • `Point-in-time recovery` • `TLS encryption` • `VPC access` • `Security groups` • `KMS integration`
