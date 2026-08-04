# AWS Schema Conversion Tool

`A client-side tool that analyses and converts database schemas, SQL code, and other database objects between heterogeneous database engines. It operates by connecting to source and target databases to produce schema conversion artifacts and compatibility assessment reports. It is typically used during database migration planning and execution alongside services such as AWS Database Migration Service.`

## 🗂 Resource Category

Migration and Transfer • Database

## 🧠 Exam Memory Hook

> **Think: "Heterogeneous database migration + schema conversion + assessment = AWS Schema Conversion Tool"**

---

## 📖 Ownership

**Classification:** User Managed Service

**AWS responsibilities:** AWS provides the Schema Conversion Tool distribution, documentation, and updates, and operates the AWS services it integrates with (for example AWS Database Migration Service and Amazon S3). AWS also maintains and patches its own cloud infrastructure used when SCT integrates with AWS services.

**Customer responsibilities:** The customer installs, runs, configures, and updates the SCT client, configures network access and database credentials, runs assessments and conversions, reviews and tests converted objects, and deploys converted schemas or objects to target databases; the customer also manages any host (workstation or EC2 instance) where SCT runs.

**Patching responsibilities:** AWS patches AWS-owned physical infrastructure and the managed AWS service platforms; the customer patches the guest operating system and runtime on the machine where SCT is installed and is responsible for applying SCT application updates and for patching any libraries, dependencies, and customer-deployed applications that run on that host.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["DBA"]
    SCT["AWS Schema Conversion Tool"]
    SRC["Source database"]
    DMS["AWS Database Migration Service"]
    TG["Target database"]
    S3["Amazon S3"]
    U --> SCT
    SCT --> SRC
    SCT --> DMS
    SCT --> TG
    SCT --> S3
    SRC --> DMS
    DMS --> TG
```

## 💡 Top 5 Features

- Performs schema conversion between heterogeneous database engines and attempts to translate SQL dialects and procedural code where possible.
- Generates assessment reports that identify incompatibilities, conversion effort, and objects requiring manual intervention.
- Exports converted schema objects and conversion logs as artifacts that can be stored in Amazon S3 or applied directly to target databases.
- Provides a rules-based conversion engine and allows custom conversion rules to be applied to mappings and data types.
- Integrates with AWS Database Migration Service to coordinate schema conversion with subsequent data migration tasks.

## ✅ Top 5 Use Cases

- Assessing an on-premises commercial database for compatibility before migrating to Amazon RDS or Amazon Aurora.
- Converting stored procedures, functions, and triggers from one SQL dialect to another to prepare a heterogeneous migration.
- Preparing a data warehouse schema for migration to Amazon Redshift by producing converted DDL and a compatibility report.
- Generating conversion artifacts and exportable scripts to store in Amazon S3 for automated deployment pipelines.
- Identifying schema objects that require manual refactoring to estimate migration effort and plan remediation tasks.

## 🏗 Architecture Placement

AWS Schema Conversion Tool is typically run by a database engineer from a local workstation, jump host, or an EC2 instance with network access to both source and target databases; it connects directly to source databases to read metadata and to target databases to apply converted schema or store artifacts. It commonly integrates with AWS Database Migration Service for data replication and with Amazon S3 for artifact storage. Placement is customer-controlled and depends on where network access and credentials are available.

## 🎯 Commonly Used With

```
- AWS Database Migration Service
- Amazon RDS
- Amazon Redshift
- Amazon S3
- AWS Identity and Access Management
```

## 🌍 5 Real-World Examples

- A bank runs SCT to convert Oracle schema and PL/SQL routines to a target Amazon RDS PostgreSQL-compatible schema, allowing engineers to identify functions that need manual rewriting before migration.
- A healthcare provider uses SCT to assess SQL Server databases and produce a compatibility report to plan migration to Amazon Aurora while documenting manual conversion tasks for stored procedures.
- A retail company converts on-premises data warehouse DDL into Amazon Redshift-compatible DDL using SCT and stores conversion artifacts in Amazon S3 for deployment automation.
- A government IT team runs SCT from an EC2 jump host to convert legacy database schema and to export converted scripts for review and compliance auditing prior to migration.
- A software company uses SCT to generate converted database scripts and a list of incompatible objects to integrate into their CI/CD pipeline and schedule developer remediation work.

## 🎓 AWS Exam Clues

- Use SCT when migrating between different database engines that have incompatible SQL dialects or procedural code.
- If schemas are already compatible or only data movement is needed, AWS Database Migration Service alone may be sufficient.
- SCT produces assessment reports that list objects requiring manual conversion, indicating migration effort and risk.
- SCT must have network and credential access to source and target databases and the converted output must be validated and tested by the customer.
- Schema conversion can be automated partly but typically requires manual review and testing of converted stored procedures and functions.

## 📝 Quick Revision

> AWS Schema Conversion Tool analyses and converts database schemas and procedural code for heterogeneous migrations and produces assessment reports. Use it when source and target database engines differ; ensure network access, credentials, and plan for manual remediation and testing of converted objects.

## 🏷 Keywords

`schema conversion` • `assessment report` • `heterogeneous migration` • `stored procedure conversion` • `data type mapping` • `conversion rules` • `compatibility report` • `artifacts export` • `target SQL dialect` • `integration with DMS` • `manual remediation` • `conversion logs`
