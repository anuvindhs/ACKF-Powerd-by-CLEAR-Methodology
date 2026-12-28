# Amazon RDS

`Amazon RDS is a managed relational database service that runs popular database engines without you managing the underlying database software and servers. It handles routine database administration tasks such as provisioning, backup, and software patching according to your configuration. It typically sits in a VPC and is accessed by applications running on services like Amazon EC2, AWS Lambda, or containers.`

## 🗂 Resource Category

Database

## 🧠 Exam Memory Hook

> **Think: "Managed relational database engine in the cloud = Amazon RDS"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS provisions, operates, and patches the underlying hardware, storage, networking, and managed database platform for supported engines such as Amazon Aurora, MySQL, PostgreSQL, MariaDB, Oracle Database, and SQL Server. AWS manages automated backup infrastructure, snapshot storage, Multi-AZ infrastructure, and the control plane APIs used to create, modify, and delete RDS instances and clusters. AWS secures the underlying infrastructure, hypervisor, and database host operating systems, and applies engine software patches to RDS according to the chosen maintenance window.

**Customer responsibilities:** The customer chooses the database engine, instance size, storage type and size, network placement in VPC subnets, and security groups and access controls using AWS Identity and Access Management and database credentials. The customer designs schemas, tables, indexes, queries, and application logic, and is responsible for data classification, encryption configuration, backup and restore strategy, high availability choices, and retention of snapshots. The customer monitors performance and logs, tunes configuration parameters, manages users and privileges inside the database, and ensures compliance with internal and external policies.

**Patching responsibilities:** AWS patches and maintains the physical infrastructure, storage, networking, and hypervisor layers, as well as the managed database host operating system and database engine binaries for RDS instances and clusters. The customer is responsible for timing and approval of version upgrades where configuration choices are offered, and for testing application compatibility with new engine versions or parameter changes. The customer manages and patches any client-side drivers, application frameworks, and libraries that connect to RDS, along with application code and logic; there is no customer-accessible guest operating system on the RDS host to patch directly.

## 🎯 Commonly Used With

- Amazon EC2
- AWS Lambda
- Amazon VPC
- Amazon CloudWatch
- AWS Identity and Access Management

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["User or Application Client"]
    API["Application layer (EC2, containers, or Lambda)"]
    ALB["Application Load Balancer"]
    VPC["Amazon VPC (private subnets)"]
    RDS["Amazon RDS (DB instance)"]
    CW["Amazon CloudWatch (monitoring)"]

    U --> ALB
    ALB --> API
    API --> VPC
    VPC --> RDS
    RDS --> CW

    CW --> API
```

## 💡 Top 5 Features

- Provides managed relational database engines so you do not need to install or manage database software on your own servers.
- Supports features such as automated backups and snapshots that can be used for point-in-time restore within your configured retention settings.
- Offers Multi-AZ deployment options where a standby database instance is synchronously replicated to another Availability Zone for improved availability when configured.
- Integrates with Amazon VPC so databases can run in private subnets with controlled network access using security groups and routing.
- Supports encryption at rest using AWS Key Management Service keys and encryption in transit using supported database protocols when configured.

## ✅ Top 5 Use Cases

- Hosting a transactional application database for a web or mobile app so the team can focus on schema and queries instead of managing database servers.
- Migrating an existing on-premises relational database to a managed service to reduce operational overhead and simplify backup and maintenance.
- Running a line-of-business system such as finance, HR, or inventory management that requires a traditional relational schema and SQL queries.
- Providing a managed database backend for microservices running on Amazon EC2, containers, or AWS Lambda within a VPC.
- Supporting reporting and analytics queries on operational data by creating read replicas to offload read traffic from the primary database when the engine supports it.

## 🏗 Architecture Placement

Amazon RDS typically runs inside private subnets within an Amazon VPC, and it is accessed by application components such as EC2 instances, containers, or Lambda functions. Clients and users do not connect directly over the internet in most designs; instead, they connect to the application layer, which then uses the RDS endpoint over internal network connections. RDS instances store structured relational data and may connect to services like AWS KMS for encryption, CloudWatch for monitoring, and AWS Backup where configured. Network access is controlled by security groups and VPC routing, and database authentication is controlled by engine-level users and optional integrations such as IAM-based authentication for supported engines.

## 🌍 5 Real-World Examples

- A retail company runs its e-commerce catalog and orders database on Amazon RDS for MySQL so developers can focus on features rather than managing database servers.
- A healthcare provider migrates its patient scheduling system database to Amazon RDS for PostgreSQL to simplify backups and maintenance while keeping data in a controlled VPC environment.
- A financial services organisation uses Amazon RDS with Multi-AZ deployments for its core transaction system to improve availability during infrastructure failures.
- An education platform stores user profiles, course enrollments, and progress tracking in Amazon RDS so multiple front-end applications can share a consistent relational data store.
- A media company uses Amazon RDS read replicas to serve high-volume read traffic for content metadata while keeping write operations on the primary database instance.

## 🎓 AWS Exam Clues

- Scenario mentions a relational database with SQL where the team does not want to manage database software or patch operating systems.
- Requirement calls for Multi-AZ relational database deployment managed by AWS instead of building your own replication on EC2.
- Question highlights automated backups, snapshots, and point-in-time restore for a relational database without managing storage yourself.
- Need to place a database inside a VPC with restricted network access using security groups while AWS operates the database platform.
- Requirement compares running a database on EC2 versus a managed relational database service, pointing toward Amazon RDS for reduced administrative effort.

## 📝 Quick Revision

> Amazon RDS is a managed relational database service that runs popular database engines without you administering the underlying servers. Use it when you need a relational SQL database but want AWS to handle provisioning, patching, and many operational tasks. Costs are mainly driven by instance size and class, storage type and amount, data transfer, and additional options such as backups and Multi-AZ deployment.

## 🏷 Keywords

`managed relational database` • `DB instance` • `DB cluster` • `Multi-AZ deployment` • `automated backups` • `snapshots` • `read replicas` • `VPC integration` • `SQL engines` • `database endpoint` • `storage scaling` • `KMS encryption`
