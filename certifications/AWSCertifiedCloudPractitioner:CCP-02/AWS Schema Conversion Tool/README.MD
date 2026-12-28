# AWS Schema Conversion Tool

`AWS Schema Conversion Tool (AWS SCT) is a client application that helps convert database schemas, code, and some data warehouse objects from one engine to another. It analyses source database objects and generates equivalent target database structures where possible, highlighting manual work when needed. It is commonly used with AWS migration services to modernize or move databases into AWS-managed engines.`

## 🗂 Resource Category

Migration and Transfer • Database

## 🧠 Exam Memory Hook

> **Think: "Convert database schema and code between engines for migration = AWS Schema Conversion Tool"**

---

## 📖 Ownership

**Classification:** User Managed Service

**AWS responsibilities:** AWS provides the AWS Schema Conversion Tool software, documentation, and related managed services such as AWS Database Migration Service that it integrates with. AWS secures and operates the backend services that support SCT connectivity to AWS resources, such as AWS Identity and Access Management for authentication and any AWS endpoints SCT connects to. AWS maintains and patches the downloadable SCT application versions it releases, making updated installers available when features or security fixes are needed.

**Customer responsibilities:** The customer installs, configures, and operates the AWS Schema Conversion Tool on their own workstation or server environment. The customer is responsible for securing host machines running SCT, including operating system hardening, network access controls, user access policies, and protection of database credentials used by SCT. The customer must decide which objects to convert, review conversion assessments, adjust generated code, test converted schemas and applications, and manage the overall migration and cutover plan.

**Patching responsibilities:** AWS is responsible for developing and publishing updated versions of the AWS Schema Conversion Tool application and securing the AWS-side infrastructure that SCT connects to. The customer is responsible for patching and maintaining the operating system, drivers, and other software on the machine where SCT is installed, as well as installing newer SCT versions when required. Database engines, target schemas, application code, and any libraries used by migrated applications are patched and managed by the customer or by other AWS managed database services according to their own shared responsibility models.

## 🎯 Commonly Used With

- AWS Database Migration Service
- Amazon RDS
- Amazon Aurora
- Amazon Redshift
- AWS Identity and Access Management

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    A["On-premises database"]
    T["AWS Schema Conversion Tool (client)"]
    DMS["AWS Database Migration Service"]
    RDS["Amazon RDS or Amazon Aurora"]
    RS["Amazon Redshift"]
    U["Database administrator"]

    U --> T
    A --> T
    T --> RDS
    T --> RS
    A --> DMS
    DMS --> RDS

    %% The DBA runs SCT on a client machine, connects to the source database, converts schema and code for RDS/Aurora or Redshift, and then uses DMS for data migration.
```

## 💡 Top 5 Features

- Provides automated conversion of database schemas from one engine to another where compatible, reducing manual effort in migrations.
- Generates assessment reports that show conversion complexity, unsupported objects, and estimated manual work needed for a migration project.
- Supports conversion of database code objects such as views, stored procedures, and functions when mappings to target engine features are available.
- Can convert some on-premises or other engine data warehouse schemas and code into Amazon Redshift-compatible objects to aid analytics migrations.
- Allows selective object conversion so teams can choose which schemas, tables, and code elements to migrate and how to organize them on the target side.

## ✅ Top 5 Use Cases

- Helping a team move from a commercial on-premises relational database to Amazon RDS or Amazon Aurora while converting schemas and code objects.
- Assessing how complex it will be to migrate an existing database estate to AWS-managed database engines and where manual changes will be required.
- Converting legacy data warehouse schemas into Amazon Redshift-compatible structures as part of a business intelligence modernization project.
- Standardizing schemas when consolidating multiple database engines into fewer target engines on AWS for easier ongoing management.
- Supporting application modernization projects where backend databases are being re-platformed onto different database technologies in the AWS Cloud.

## 🏗 Architecture Placement

AWS Schema Conversion Tool sits outside the core AWS runtime environment as a client application typically run on a developer or database administrator machine. It connects over the network to source databases, which can be on-premises or in the cloud, and to target AWS database endpoints such as Amazon RDS, Amazon Aurora, or Amazon Redshift. It is usually used before or alongside data migration services, preparing schemas and code so that data migration tools can load data into compatible structures. In a broader architecture, SCT supports the migration phase but is not part of the production data path once applications are running on AWS.

## 🌍 5 Real-World Examples

- A financial services company uses AWS Schema Conversion Tool to convert schemas and stored procedures from an on-premises commercial database to Amazon Aurora for a core risk application.
- A healthcare provider runs AWS Schema Conversion Tool to assess and convert its reporting database to Amazon Redshift, improving analytics while understanding manual rewrite needs.
- A retail business migrates its e-commerce platform database to Amazon RDS and uses AWS Schema Conversion Tool to automatically convert most tables and views, speeding up the project.
- A telecommunications operator consolidates several regional databases into a central Amazon Aurora cluster and uses AWS Schema Conversion Tool to align schemas between differing source systems.
- An education institution moves its student information system database into AWS and uses AWS Schema Conversion Tool to generate target schemas and highlight incompatible stored routines.

## 🎓 AWS Exam Clues

- Requirement mentions converting database schemas or SQL code from one database engine to another as part of a migration project.
- Scenario focuses on assessing migration complexity and identifying which database objects cannot be automatically converted.
- Question describes moving from an on-premises or commercial database engine to Amazon RDS, Amazon Aurora, or Amazon Redshift and needs help with schema conversion.
- Context includes using AWS Database Migration Service for data movement but needs a separate tool to handle schema and code changes.
- Clue mentions a downloadable client application used by database administrators to analyse and transform schemas before migrating data to AWS databases.

## 📝 Quick Revision

> AWS Schema Conversion Tool is a client application that helps convert database schemas and code between engines when migrating to AWS databases or Amazon Redshift. Use it to assess migration complexity and automatically generate compatible target schemas, then pair it with data migration tools such as AWS Database Migration Service. Focus on access to source and target databases, permissions, and the effort required to review and test converted objects.

## 🏷 Keywords

`schema conversion` • `database migration assessment` • `code conversion` • `Amazon RDS targets` • `Amazon Aurora targets` • `Amazon Redshift targets` • `on-premises database source` • `heterogeneous migration` • `schema compatibility report` • `stored procedure conversion` • `client application` • `migration tooling`
