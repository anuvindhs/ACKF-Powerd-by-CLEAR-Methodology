# Amazon Aurora

`Amazon Aurora is a managed relational database service that is compatible with MySQL and PostgreSQL. It operates by automatically handling database management tasks such as backups, patching, and replication to improve availability and performance. Aurora is used within AWS architectures to provide scalable, highly available relational database storage for applications.`

## 🗂 Resource Category

Database

## 🧠 Exam Memory Hook

> **Think: "Managed relational database + MySQL/PostgreSQL compatibility + high availability = Amazon Aurora"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates the underlying physical infrastructure, database engines, replication, automated backups, and service platform, including security patching of the managed database software and hardware.

**Customer responsibilities:** Customers configure database schemas, user access permissions, query design, security settings within the database, and monitor database usage and performance.

**Patching responsibilities:** AWS patches the physical infrastructure, hypervisor, and managed database engine platform; the customer is responsible for patching any application components, schema structures, and client-side code related to the database.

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
    A["Application server on Amazon EC2"]
    V["Amazon VPC"]
    AU["Amazon Aurora database cluster"]
    CW["Amazon CloudWatch"]
    IAM["AWS Identity and Access Management"]
    L["AWS Lambda"]
    A --> V
    V --> AU
    AU --> CW
    A --> IAM
    A --> L
```

## 💡 Top 5 Features

- Compatibility with MySQL and PostgreSQL database engines for easy migration and integration.
- Automated backups and replication to improve data durability and fault tolerance.
- Separation of compute and storage to enable scaling independently.
- Amazon Aurora Global Database supports cross-region disaster recovery and low-latency global reads.
- Integration with AWS monitoring and security services to track performance and control access.

## ✅ Top 5 Use Cases

- Hosting highly available and scalable relational databases for business applications.
- Running transactional database workloads that require ACID compliance.
- Migrating existing MySQL or PostgreSQL databases to a managed service without refactoring.
- Building web and mobile back-end databases that need automatic failover capabilities.
- Supporting global applications requiring cross-region read replicas for latency reduction.

## 🏗 Architecture Placement

Amazon Aurora sits as a regional managed relational database service within an AWS Virtual Private Cloud. Application servers such as those running on Amazon EC2 typically send database requests to Aurora. It stores and manages persistent relational data and connects to monitoring services for performance metrics and identity services for access control. Aurora integrates with other compute or serverless services as a backend database.

## 🌍 5 Real-World Examples

- A banking application uses Aurora to handle online transaction processing for customer accounts, ensuring database availability and durability.
- An e-commerce platform uses Aurora for inventory and customer data management with automated backups to protect data.
- A healthcare provider stores patient records in Aurora with encryption and compliance monitoring for data privacy.
- A media company hosts user profiles and streaming metadata in Aurora to support high read and write throughput.
- A logistics company builds a mobile app backend with Aurora to ensure low-latency access to shipment and tracking information.

## 🎓 AWS Exam Clues

- Managed relational database service compatible with MySQL and PostgreSQL.
- Amazon handles database engine patching and backups, customers manage schema and data.
- Designed for high availability and fault tolerance with replicas and automated failover.
- Commonly used with EC2, Lambda, IAM, and CloudWatch services.
- Distinguished from Amazon RDS by better performance and Aurora Global Database capabilities.

## 📝 Quick Revision

> Amazon Aurora is a managed relational database service compatible with MySQL and PostgreSQL used for scalable, high availability applications. AWS manages the underlying infrastructure and database engine patching, while customers manage schemas, access, and query design. Charges depend on the instance size, storage, and I/O operations.

## 🏷 Keywords

`Relational database` • `Managed database service` • `MySQL compatible` • `PostgreSQL compatible` • `High availability` • `Automated backups` • `Replication` • `Aurora Global Database` • `Separation of compute and storage` • `Fault tolerant` • `ACID compliance` • `Cross-region replication`
