# Amazon RDS

`Amazon RDS is a managed relational database service that runs engines such as Amazon Aurora, PostgreSQL, MySQL, MariaDB, Oracle Database, and SQL Server. It handles provisioning, backups, and basic maintenance of database instances so you do not manage database software on virtual machines directly. It typically sits behind application tiers in a VPC as the transactional data store for web, mobile, and internal business applications.`

## 🗂 Resource Category

Database

## 🧠 Exam Memory Hook

> **Think: Managed relational database with automated operations = Amazon RDS**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS provisions and manages the underlying physical infrastructure, storage, network, and managed database platform used by Amazon RDS. AWS installs, operates, and patches the database engine software according to the chosen version and maintenance settings, including applying minor version updates during configured maintenance windows when enabled. AWS manages service-level features such as automated backups, snapshots, Multi-AZ deployments, read replicas, and basic monitoring integration when they are configured. AWS secures the RDS service control plane and provides mechanisms such as security groups, encryption options, and parameter groups for customers to use.

**Customer responsibilities:** The customer designs the database schema, indexes, queries, and connection patterns and is responsible for the integrity and classification of data stored in RDS. The customer configures instance classes, storage type and size, availability options such as Multi-AZ or read replicas, security groups, subnet groups, and encryption settings. The customer manages user accounts and database-level permissions within the engine, integrates with AWS Identity and Access Management for control-plane access, and configures auditing and logging features provided by the engine or by exporting logs. The customer monitors performance and errors, tunes parameters, manages application connectivity and failover logic, and decides when to take and retain manual snapshots and when to restore from backups.

**Patching responsibilities:** AWS is responsible for patching the physical hosts, networking, and storage infrastructure that run Amazon RDS, as well as the managed database engine binaries and underlying operating environment for the service. The customer chooses supported engine versions, controls when to apply some updates via maintenance windows and automatic minor version upgrade settings, and is responsible for testing application compatibility with new engine versions. There is no customer-accessible guest operating system on an RDS instance, so operating system patching is handled by AWS as part of the service platform. The customer remains responsible for updating application-side drivers, ORMs, libraries, and any code or tools that connect to RDS, as well as for handling schema migrations and data-level changes.

## 🎯 Commonly Used With

- Amazon EC2
- AWS Lambda
- Amazon VPC
- Amazon CloudWatch
- AWS Secrets Manager

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["User or Client App"]
    ALB["Application Load Balancer"]
    APP["Application tier (Amazon EC2 / AWS Lambda / containers)"]
    RDS["Amazon RDS (DB instance)"]
    SG["DB security group"]
    VPC["Amazon VPC"]
    CW["Amazon CloudWatch (metrics and alarms)"]

    U --> ALB
    ALB --> APP
    APP --> RDS
    RDS --> CW

    VPC --- ALB
    VPC --- APP
    VPC --- RDS
    APP --> SG
    SG --> RDS
```

## 💡 Top 5 Features

- Managed relational database engines, including Amazon Aurora, PostgreSQL, MySQL, MariaDB, Oracle Database, and SQL Server, reduce the need to install and operate database software on virtual machines.
- Support for Multi-AZ deployments can be used to improve database availability and durability by maintaining a standby replica in another Availability Zone and enabling managed failover for supported engines.
- Read replicas for supported engines allow offloading read traffic and can be used to scale read-heavy workloads or support certain disaster recovery patterns.
- Automated backups and support for point-in-time restore provide a managed way to recover from data corruption or user error within the retention period when configured.
- Integration with VPC networking, security groups, encryption options, and monitoring services helps you build secure, observable database tiers without managing low-level infrastructure components yourself.

## ✅ Top 5 Use Cases

- Running a transactional backend database for a multi-tier web application that requires SQL queries, ACID transactions, and managed high availability via Multi-AZ deployments.
- Hosting the relational database for a SaaS application where the team wants managed backups, snapshots, and controlled engine version upgrades instead of self-managing databases on EC2.
- Supporting business analytics and reporting workloads by creating read replicas to separate reporting queries from the primary transactional database and reduce contention.
- Migrating on-premises Oracle, SQL Server, MySQL, or PostgreSQL databases into AWS while keeping familiar engines but offloading infrastructure and engine patch management to AWS.
- Providing a managed relational data store for serverless or container-based microservices that need consistent schemas, foreign keys, and transactional integrity without running database software directly on compute nodes.

## 🏗 Architecture Placement

Amazon RDS typically resides in private subnets within an Amazon VPC as the relational data tier for applications running on services such as Amazon EC2, container platforms, or AWS Lambda. Application components connect to RDS over the VPC network using the database endpoint and a security group that controls inbound access. RDS instances can use Multi-AZ replication or read replicas to span Availability Zones while remaining regional services. Monitoring, logging, and administrative actions are performed through the AWS Management Console, CLI, SDKs, and integrated services that observe or configure the database layer.

## 🌍 5 Real-World Examples

- A retail ecommerce platform runs its product catalog and order management on Amazon RDS for MySQL with Multi-AZ enabled to reduce the risk of database downtime during infrastructure failures.
- A financial services application uses Amazon RDS for Oracle to host its core transactional database, relying on automated backups and snapshots to support recovery objectives and change control.
- A healthcare analytics solution stores normalized patient encounter data in Amazon RDS for PostgreSQL and uses read replicas to isolate heavy analytical queries from the write-intensive primary database.
- A media streaming backend keeps subscription, entitlement, and billing data in Amazon RDS for MariaDB, integrating with application servers in private subnets and using security groups to restrict direct access.
- An education platform deploys Amazon RDS for SQL Server as the backend for learning management features, using VPC networking to keep database traffic private and AWS CloudWatch metrics to monitor performance trends.

## 🎓 AWS Exam Clues

- Requirement mentions a managed relational database using engines such as MySQL, PostgreSQL, MariaDB, Oracle, or SQL Server without managing operating systems or database binaries yourself.
- Scenario calls for Multi-AZ database deployments with managed failover to improve availability for a transactional workload running in a single AWS Region.
- Workload needs to offload read traffic from the primary database using read replicas rather than building custom replication on top of virtual machines.
- Design requires automated backups with point-in-time restore controlled through service settings rather than manual backup scripts on EC2-hosted databases.
- Question highlights placing a database in private subnets, controlling connectivity with security groups, and integrating with CloudWatch metrics while keeping the engine managed by AWS.

## 📝 Quick Revision

> Amazon RDS is a managed relational database service that runs popular engines while offloading infrastructure and engine maintenance to AWS. Use it when you need SQL databases, ACID transactions, and managed operations instead of self-hosting on EC2. For production design, consider Multi-AZ for availability, read replicas for read scaling, storage and instance class choices for performance, and backup and snapshot settings for recovery and cost control.

## 🏷 Keywords

`Managed relational database` • `DB instance` • `Multi-AZ deployment` • `Read replica` • `Automated backups` • `Point-in-time restore` • `DB subnet group` • `Database parameter group` • `Security group access control` • `Engine version management` • `Database snapshots` • `RDS endpoint`
