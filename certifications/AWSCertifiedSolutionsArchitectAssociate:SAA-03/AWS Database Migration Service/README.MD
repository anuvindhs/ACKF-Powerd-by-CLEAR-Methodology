# AWS Database Migration Service

`AWS Database Migration Service (AWS DMS) is a managed migration and replication service for moving data between databases and data stores. It supports one-time migrations and ongoing replication with change data capture to keep sources and targets in sync. It typically sits between a source database and a target database or data warehouse, handling the data movement with minimal changes to applications.`

## 🗂 Resource Category

Migration and Transfer • Database

## 🧠 Exam Memory Hook

> **Think: "Managed database migration and ongoing replication with minimal downtime = AWS Database Migration Service"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and patches the AWS DMS control plane, replication engine software, and the underlying AWS infrastructure including physical hosts, networking, and storage used by the managed components. AWS secures the infrastructure that runs the service, provides service-level authentication and authorization via AWS Identity and Access Management, and manages service availability within the AWS responsibility scope. AWS maintains the managed replication instances and service components according to AWS maintenance practices.

**Customer responsibilities:** The customer selects source and target endpoints, configures migration and replication tasks, and defines mapping rules such as table and schema selection and basic transformation rules. The customer is responsible for securing data in transit and at rest using service features and other AWS services, managing IAM policies, network access controls, and any database users used for migration. The customer monitors task health, validates migrated data, manages cutover planning, and performs any schema creation or advanced transformation that AWS DMS does not provide natively.

**Patching responsibilities:** AWS patches the physical infrastructure, network, storage, and the AWS DMS managed replication platform, including the underlying operating systems and replication engine software used by the service. When using AWS DMS replication instances, AWS is responsible for patching the OS on those managed instances, while the customer manages configuration of tasks and endpoints that run on top of the platform. The customer remains responsible for patching source and target databases, operating systems where self-managed databases run, client applications, and any libraries or tools used outside the AWS DMS managed environment.

## 🎯 Commonly Used With

- Amazon RDS
- Amazon Aurora
- Amazon Redshift
- Amazon S3
- AWS Identity and Access Management

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    SRC["On-premises or cloud database (source)"]
    DX["AWS Direct Connect or VPN"]
    VPC["Amazon VPC"]
    DMS["AWS Database Migration Service (replication instance)"]
    TGT1["Amazon RDS (target database)"]
    TGT2["Amazon S3 (data lake target)"]
    MON["Amazon CloudWatch (monitoring)"]

    SRC --> DX
    DX --> VPC
    VPC --> DMS
    DMS --> TGT1
    DMS --> TGT2
    DMS --> MON
```

## 💡 Top 5 Features

- Supports one-time full load migrations and ongoing change data capture from supported database engines to minimize application downtime during cutover.
- Provides heterogeneous migration support between different database engines, reducing the need for custom migration tooling when changing database platforms.
- Uses replication instances to manage data movement, allowing configuration of performance characteristics such as allocated compute and storage for migration tasks.
- Includes task-level validation and monitoring metrics that can be sent to monitoring services to observe migration progress and troubleshoot issues.
- Supports replication to multiple types of targets such as relational databases, Amazon S3, and some analytics targets, enabling lift-and-shift or modernization patterns.

## ✅ Top 5 Use Cases

- Migrating a production relational database from an on-premises data center to Amazon RDS with minimal downtime using full load plus ongoing change data capture.
- Continuously replicating data from a transactional database to Amazon S3 to feed an analytics or data lake platform without impacting the production workload heavily.
- Moving a workload from one commercial database engine to another supported engine while using AWS DMS to handle data movement and basic transformations between schemas.
- Creating a near-real-time replica of a critical database in another AWS Region for reporting or disaster recovery purposes when supported by the service configuration.
- Consolidating several disparate databases into a central Amazon Aurora cluster while keeping them in sync during a phased application migration.

## 🏗 Architecture Placement

AWS Database Migration Service typically runs within a VPC using replication instances that connect to source and target databases over VPC networking, VPN, or AWS Direct Connect. Source systems such as on-premises or cloud-hosted databases send data to AWS DMS through secure network connections, and AWS DMS then writes data into targets like Amazon RDS, Amazon Aurora, Amazon Redshift, or Amazon S3. It usually operates alongside networking services and identity services that manage secure connectivity and access to databases. Applications continue to interact directly with their databases, while AWS DMS runs in parallel to move and replicate data until cutover is complete.

## 🌍 5 Real-World Examples

- A financial services organization migrates an on-premises trading database to Amazon Aurora while using AWS DMS change data capture to keep downtime during the final cutover small.
- A healthcare provider continuously replicates appointment and clinical data from clinic databases into Amazon S3 using AWS DMS to support centralized analytics and reporting.
- A retail business moves its order management database from one commercial engine to Amazon RDS for another engine, using AWS DMS to handle data transfer between different schemas.
- A telecommunications operator creates a reporting replica of billing data in Amazon Redshift while production workloads continue to run on an existing database, using AWS DMS for ongoing replication.
- An education platform consolidates multiple regional student databases into a single Amazon Aurora cluster, using AWS DMS to synchronize data while applications are gradually migrated.

## 🎓 AWS Exam Clues

- Requirement to migrate databases to AWS with minimal downtime and support for ongoing replication suggests using AWS Database Migration Service.
- Scenario mentions moving data between different database engines with managed replication rather than backups or exports, pointing toward AWS Database Migration Service instead of native tools.
- Need for continuous change data capture from a transactional database into Amazon S3 or Amazon Redshift for analytics often indicates AWS Database Migration Service involvement.
- When exam text highlights that the migration tool must be managed, scalable, and not require installing custom replication software on the database hosts, AWS Database Migration Service is a strong candidate.
- If the question contrasts schema conversion versus data movement, schema conversion points toward AWS Schema Conversion Tool while the data replication component points toward AWS Database Migration Service.

## 📝 Quick Revision

> AWS Database Migration Service is a managed tool for migrating and replicating data between databases and data stores with support for both one-time and ongoing replication. Use it when you need to move or synchronize databases with minimal downtime and without building custom replication solutions. Consider replication instance sizing, network connectivity, and ongoing task monitoring as key design and operational factors.

## 🏷 Keywords

`database migration` • `replication instance` • `change data capture` • `full load` • `ongoing replication` • `heterogeneous migration` • `source endpoint` • `target endpoint` • `task settings` • `minimal downtime` • `data validation` • `cutover planning`
