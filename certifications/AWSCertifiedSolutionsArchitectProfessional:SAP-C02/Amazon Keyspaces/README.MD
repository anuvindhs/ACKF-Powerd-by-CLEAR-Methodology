# Amazon Keyspaces

`A managed, Apache Cassandra-compatible wide-column database service that provides an AWS-hosted endpoint for running Cassandra Query Language (CQL) workloads. It operates as a fully managed service that accepts CQL requests from applications and Cassandra drivers and stores data across AWS infrastructure. It fits as a scalable, managed data storage layer for applications that require Cassandra semantics without managing Cassandra clusters.`

## 🗂 Resource Category

Database

## 🧠 Exam Memory Hook

> **Think: "Cassandra compatibility + managed AWS endpoint + CQL driver support = Amazon Keyspaces"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and manages the service control plane, the underlying physical infrastructure, networking, storage, and the managed Cassandra-compatible database platform; AWS secures, maintains, monitors, and patches the service platform and underlying infrastructure components it controls.

**Customer responsibilities:** The customer configures keyspaces and table schemas, data modeling, CQL queries, client drivers, access control (IAM policies), KMS key usage when applicable, monitoring and alerting, and application-level backup or export workflows; the customer is responsible for securing credentials, authorising access, and application-level data correctness.

**Patching responsibilities:** AWS patches and maintains the physical infrastructure and the managed database platform/runtime; customers are responsible for patching and maintaining their client applications, language runtimes, drivers, libraries, dependencies, and any guest operating systems or containers they run outside of the managed service.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    APP["Application (EC2/EKS/Lambda)"]
    VPC["Amazon VPC"]
    KEY["Amazon Keyspaces"]
    IAM["AWS Identity and Access Management"]
    CW["Amazon CloudWatch"]
    APP --> VPC
    VPC --> KEY
    APP --> IAM
    KEY --> IAM
    KEY --> CW
```

## 💡 Top 5 Features

- Compatibility with Apache Cassandra using CQL and existing Cassandra drivers for minimal application changes.
- Managed service model where AWS operates the database platform and underlying infrastructure.
- Integration with AWS Identity and Access Management for access control and authentication.
- Integration with Amazon CloudWatch for metrics and operational monitoring.
- Support for encryption at rest using AWS Key Management Service when configured.

## ✅ Top 5 Use Cases

- Migrating on-premises or self-managed Cassandra applications to a managed, AWS-hosted Cassandra-compatible service to reduce cluster operational overhead.
- Low-latency, high-throughput user profile or session stores that require wide-column data models and flexible schema.
- Time-series or event ingest workloads that require fast writes and partitioned wide-column storage.
- Gaming leaderboards and state stores where existing Cassandra data models and drivers are already in use.
- Microservices and serverless applications that need a managed Cassandra-compatible backing store accessible from Lambda or containerized services.

## 🏗 Architecture Placement

Amazon Keyspaces sits in the data storage layer as a regional, account-level managed database service that accepts CQL requests from application servers, containers, or serverless functions. Applications connect over the network (optionally via VPC endpoints) and use IAM for authentication and CloudWatch for operational telemetry. It typically integrates with KMS for encryption keys and IAM for access control; where applicable, client drivers handle connection pooling and consistency settings.

## 🎯 Commonly Used With

```
- Amazon VPC
- AWS Identity and Access Management
- Amazon CloudWatch
- AWS Key Management Service
- AWS Lambda
```

## 🌍 5 Real-World Examples

- A retail personalization service stores user session attributes in a wide-column schema to deliver low-latency read/write access for recommendations.
- A telecommunications billing pipeline uses Keyspaces to ingest and query event records with a Cassandra-style data model to support downstream processing.
- A gaming backend uses Keyspaces to store player state and leaderboard data to provide consistent, low-latency reads during peak activity.
- A healthcare application uses a Cassandra-compatible table model to store time-ordered device telemetry for later analytics and retrieval.
- A financial services firm migrates an existing Cassandra application to a managed service to reduce operational overhead while retaining CQL compatibility.

## 🎓 AWS Exam Clues

- Look for 'Cassandra-compatible' or 'CQL' requirement when a managed wide-column store is asked for.
- Choose when the question requires reducing Cassandra operational overhead while keeping existing drivers and queries.
- Consider integration requirements with IAM and VPC endpoints when secure network access is needed.
- Evaluate data-model considerations: wide-column partitioning and hot-partition risk remain the customer's responsibility.
- When questions specify managed platform patching and no cluster maintenance, a managed Cassandra-compatible service may be appropriate.

## 📝 Quick Revision

> Amazon Keyspaces is a managed, Cassandra-compatible wide-column database that accepts CQL and existing Cassandra drivers. Use it to offload Cassandra cluster operations while you remain responsible for schema design, access control, monitoring, and application-level data management.

## 🏷 Keywords

`Cassandra` • `CQL` • `wide-column` • `managed database` • `serverless` • `on-demand capacity` • `provisioned capacity` • `IAM authentication` • `AWS KMS` • `CloudWatch metrics` • `VPC endpoints` • `data modelling`
