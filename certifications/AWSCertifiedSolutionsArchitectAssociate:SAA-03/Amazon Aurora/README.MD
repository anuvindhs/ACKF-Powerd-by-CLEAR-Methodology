# Amazon Aurora

`Amazon Aurora is a fully managed relational database engine compatible with MySQL and PostgreSQL, provided through Amazon RDS. It separates compute from distributed, replicated storage to improve availability and durability. It typically runs inside a VPC as the primary transactional database for cloud-native applications that need relational features with managed operations.`

## 🗂 Resource Category

Database

## 🧠 Exam Memory Hook

> **Think: "Managed high-end MySQL/PostgreSQL with distributed storage and replicas = Amazon Aurora"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and patches the physical infrastructure, networking, and storage that underpin Aurora clusters. AWS manages the Aurora database engine software, cluster control plane, replication mechanisms, and backup features provided by the service. AWS secures the managed service platform, including the underlying operating systems, Aurora-specific runtimes, and the hypervisor in the RDS environment.

**Customer responsibilities:** The customer designs the schema, indexes, and queries, and is responsible for data integrity, access control configuration, and performance tuning within Aurora. The customer configures VPC networking, security groups, parameter groups, backup retention settings, and high-availability options such as reader instances and cross-Region replicas. The customer monitors database metrics, query performance, error logs, and handles application-level retry logic and connection management.

**Patching responsibilities:** AWS patches the hardware, storage layer, hypervisor, host operating systems, and Aurora database engine binaries according to the RDS maintenance model. The customer is responsible for testing and scheduling maintenance windows, validating application compatibility with engine and minor version updates, and adjusting configurations after upgrades. The customer patches any application libraries, ORM layers, client drivers, and application servers that connect to Aurora, as these run outside the managed database service.

## 🎯 Commonly Used With

- Amazon EC2
- Amazon Elastic Container Service
- Amazon Elastic Kubernetes Service
- AWS Lambda
- Amazon CloudWatch

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Application users"]
    WAF["AWS WAF (optional)"]
    ALB["Application Load Balancer"]
    APP["App tier (EC2/ECS/EKS/Lambda)"]
    RDS["Amazon Aurora cluster endpoint"]
    REPL["Aurora reader instances"]
    S3["Amazon S3 (backups/exports)"]
    CW["Amazon CloudWatch (metrics and logs)"]

    U --> WAF
    WAF --> ALB
    ALB --> APP
    APP --> RDS
    RDS --> REPL
    RDS --> S3
    RDS --> CW
    REPL --> APP
```

## 💡 Top 5 Features

- MySQL and PostgreSQL compatibility allows existing applications to migrate to Aurora with minimal code changes while using familiar SQL and client drivers.
- Cluster endpoints separate writer and reader traffic so applications can scale read workloads horizontally with read replicas while keeping a single primary writer.
- Aurora Storage automatically replicates data across multiple Availability Zones within a Region to reduce data loss risk from underlying infrastructure failures.
- Aurora supports features for creating read replicas, including cross-Region read replicas, to improve read scalability and support disaster recovery designs.
- Aurora integrates with other AWS services such as AWS Identity and Access Management and Amazon CloudWatch to centralize access control and monitoring for the database.

## ✅ Top 5 Use Cases

- Running a high-traffic transactional web or mobile backend that needs relational integrity and read scaling via Aurora readers to meet throughput requirements.
- Migrating an on-premises MySQL or PostgreSQL application to a managed database engine while reducing operational overhead linked to patching and backups.
- Designing a multi-AZ production database with managed replication to sustain infrastructure failures within a Region for critical business applications.
- Providing read-intensive analytics or reporting workloads with dedicated Aurora reader endpoints so analytical queries do not impact primary transaction performance.
- Implementing a disaster recovery strategy that uses Aurora cross-Region read replicas as a warm standby to reduce recovery complexity if a primary Region becomes unavailable.

## 🏗 Architecture Placement

Amazon Aurora runs as a managed relational database cluster inside a VPC and is accessed over the network by application tiers such as EC2, containers, or Lambda functions. Applications typically connect through cluster or reader endpoints, while management operations are performed via the Amazon RDS control plane. It often stores core transactional or operational data and may integrate with services such as Amazon S3 for exports or downstream analytics. Network access is usually restricted using security groups and other VPC controls to limit who can reach the database.

## 🌍 5 Real-World Examples

- A financial services application uses Amazon Aurora PostgreSQL as its main transactional store so trading APIs can rely on relational consistency and managed backups.
- A retail ecommerce site runs its catalog and orders on Aurora MySQL with several reader instances to handle peak shopping traffic without overloading the writer node.
- A healthcare provider centralizes appointment and patient scheduling data on Aurora with multi-AZ architecture to keep critical booking systems available during infrastructure issues.
- A media streaming backend stores subscription and session metadata in Aurora and uses reader endpoints for reporting dashboards without impacting live streaming sessions.
- A logistics company uses Aurora as the operational database behind its shipment tracking APIs and exports data periodically to Amazon S3 for downstream analytics.

## 🎓 AWS Exam Clues

- Requirement mentions MySQL or PostgreSQL compatibility with high availability and managed operations but also needs higher performance characteristics than standard Amazon RDS engines.
- Scenario needs many read replicas with separate endpoints for read scaling while maintaining a single write node in a managed relational database.
- Design asks for multi-AZ transactional storage where AWS manages database software, storage replication, and backups rather than the customer managing instances directly.
- Migration question involves moving an existing MySQL or PostgreSQL workload from on premises to a managed, high-availability database without re-architecting the application protocol.
- Requirement calls for relational joins, ACID transactions, and SQL features in a managed service, distinguishing Aurora from Amazon DynamoDB or other non-relational stores.

## 📝 Quick Revision

> Amazon Aurora is a fully managed, MySQL- and PostgreSQL-compatible relational database engine built on a distributed, replicated storage layer. Use it when you need managed high availability, read scaling via replicas, and compatibility with existing relational applications. Consider the cost of provisioned instances and storage, as well as how many reader instances and cross-Region replicas you enable for resilience and performance.

## 🏷 Keywords

`Aurora cluster` • `Writer endpoint` • `Reader endpoint` • `Aurora MySQL` • `Aurora PostgreSQL` • `Multi-AZ storage` • `Read replicas` • `Cluster endpoint` • `RDS-managed` • `VPC database` • `Relational engine` • `ACID transactions`
