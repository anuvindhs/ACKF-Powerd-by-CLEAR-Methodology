# AWS Database Migration Service

`AWS Database Migration Service (AWS DMS) is a managed service that helps move data between databases with minimal application downtime. It supports both one-time migration and ongoing replication between source and target data stores. It typically sits between on-premises or cloud databases and AWS databases or data warehouses to copy and continuously replicate data.`

## 🗂 Resource Category

Migration and Transfer • Database

## 🧠 Exam Memory Hook

> **Think: "Database migration or continuous replication with minimal downtime = AWS Database Migration Service"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and patches the underlying AWS DMS service infrastructure, including the control plane, replication engine software, and the managed components of replication instances when you use AWS-managed infrastructure. AWS secures the physical hardware, networking, and facilities where the service runs and manages the availability, scalability characteristics, and basic service health of AWS DMS. AWS also maintains integrations with supported AWS data stores so that the service can reliably connect to common AWS source and target databases.

**Customer responsibilities:** The customer is responsible for choosing source and target endpoints, configuring connectivity (such as VPC networking, security groups, and routing), and managing database credentials used by AWS DMS. The customer designs and configures migration tasks, including table mappings, transformation rules, migration type (full load, ongoing replication, or both), and cutover strategy to minimize application impact. The customer must also secure data in transit and at rest through appropriate encryption options, manage access through AWS Identity and Access Management, validate migrated data, and coordinate application changes and testing around the migration or replication process.

**Patching responsibilities:** AWS patches the physical servers, networking equipment, and hypervisor layers used by AWS DMS, as well as the AWS DMS replication engine software and managed runtime environment for the service. When using AWS-managed replication instances, AWS maintains the underlying platform components, but the customer remains responsible for patching and maintaining the source and target databases themselves. The customer is responsible for patching any database engines, operating systems, client tools, and applications that participate in the migration or that consume migrated data, including schemas, stored procedures, and application libraries that interact with the databases.

## 🎯 Commonly Used With

- Amazon RDS
- Amazon Aurora
- Amazon Redshift
- AWS Schema Conversion Tool
- Amazon S3

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    SRC["On-premises database"]
    VPN["AWS Site-to-Site VPN or AWS Direct Connect"]
    VPC["Amazon VPC"]
    DMS["AWS Database Migration Service (replication instance)"]
    RDS["Amazon RDS or Amazon Aurora (target database)"]
    S3["Amazon S3 (staging or analytics)"]
    APP["Application"]

    SRC --> VPN
    VPN --> VPC
    VPC --> DMS
    DMS --> RDS
    DMS --> S3
    APP --> SRC
    APP --> RDS
```

## 💡 Top 5 Features

- Supports one-time full load and optional ongoing change data capture to keep source and target databases in sync during migration.
- Can migrate between homogeneous databases (same engine) and heterogeneous databases (different engines) across on-premises and cloud environments.
- Uses replication instances to run migration tasks, allowing configuration of performance and connectivity within an Amazon VPC.
- Provides table mapping and basic transformation capabilities so you can include, exclude, or rename tables and columns during migration.
- Supports integration with AWS Schema Conversion Tool for converting database schema and code when moving between different database engines.

## ✅ Top 5 Use Cases

- Migrating on-premises relational databases into Amazon RDS or Amazon Aurora with minimal downtime for a production application.
- Continuously replicating data from a transactional database into Amazon Redshift or Amazon S3 to support reporting or analytics workloads.
- Replatforming from a commercial database engine to an open-source engine on AWS while keeping data synchronized during application cutover.
- Consolidating multiple regional or departmental databases into a central AWS database for simplified management and reporting.
- Maintaining a near-real-time replica of an on-premises database in AWS for disaster recovery or read-only workloads.

## 🏗 Architecture Placement

AWS Database Migration Service typically runs inside an Amazon VPC, using replication instances that connect to source and target data stores over private networks, VPN, Direct Connect, or the public internet depending on configuration. Source systems can be on-premises databases, self-managed databases on Amazon EC2, or managed databases such as Amazon RDS and Amazon Aurora. Targets are often Amazon RDS, Amazon Aurora, Amazon Redshift, or Amazon S3 buckets used for staging or analytics. It sits in the data path only for migration and replication traffic, while applications usually connect directly to their databases before, during, and after cutover based on the migration plan.

## 🌍 5 Real-World Examples

- A retail company uses AWS Database Migration Service to move its on-premises order management database into Amazon Aurora while keeping data changes synchronized until the final cutover window.
- A healthcare analytics team uses AWS Database Migration Service to replicate transactional data from a clinical system into Amazon Redshift to support reporting and dashboarding with minimal impact on the source system.
- A financial services organisation migrates from a commercial on-premises database to Amazon RDS for PostgreSQL using AWS Database Migration Service and AWS Schema Conversion Tool to handle schema changes.
- A media streaming platform keeps a near-real-time replica of its billing database in Amazon RDS using AWS Database Migration Service so that reporting queries do not affect the production workload.
- A government agency uses AWS Database Migration Service to consolidate separate departmental databases into a central Amazon RDS instance, simplifying data sharing and compliance reporting.

## 🎓 AWS Exam Clues

- Requirement to migrate databases to AWS with minimal downtime or to keep source and target synchronized points strongly to AWS Database Migration Service.
- Scenario mentioning continuous replication or change data capture between heterogeneous database engines often aligns with AWS Database Migration Service rather than simple backup and restore.
- If the question mentions schema conversion or changing database engines together with migration, think of AWS Database Migration Service working alongside AWS Schema Conversion Tool.
- When a use case involves streaming data from an operational database to a data warehouse or data lake for analytics, AWS Database Migration Service is often relevant.
- For exam questions, distinguish AWS Database Migration Service from AWS DataSync by noting that AWS Database Migration Service focuses on databases, while AWS DataSync focuses on file and object storage.

## 📝 Quick Revision

> AWS Database Migration Service is a managed service for migrating and replicating data between databases with minimal downtime. Use it when you need ongoing change data capture or heterogeneous database migrations into AWS-managed databases or data stores. Remember to control access with AWS Identity and Access Management and that costs are driven mainly by replication instance size, runtime duration, and data processing.

## 🏷 Keywords

`database migration` • `continuous replication` • `change data capture` • `replication instance` • `homogeneous migration` • `heterogeneous migration` • `full load` • `ongoing replication` • `table mappings` • `schema conversion` • `source endpoint` • `target endpoint`
