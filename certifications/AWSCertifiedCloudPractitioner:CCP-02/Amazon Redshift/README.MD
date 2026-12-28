# Amazon Redshift

`Amazon Redshift is a fully managed data warehouse service for running analytical queries on large datasets. It is used to store, organize, and analyze structured and semi-structured data for reporting and business intelligence. It typically sits behind ETL or ELT pipelines and BI tools in an analytics architecture.`

## 🗂 Resource Category

Analytics • Database

## 🧠 Exam Memory Hook

> **Think: fast SQL analytics on warehouse data = Amazon Redshift**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and patches the underlying physical infrastructure, the service platform, and the managed components required to run Amazon Redshift. AWS also maintains the control plane, availability of the managed service components, and the infrastructure needed to store and query data, while the customer configures access, network settings, data loading, backups, monitoring, and security controls.

**Customer responsibilities:** The customer designs the warehouse, loads and models data, manages users and permissions, configures security groups and encryption settings, chooses node or serverless settings, monitors query performance and capacity usage, and maintains schemas, tables, views, queries, and business logic. The customer also remains responsible for the data stored in Redshift and for any applications, BI tools, or pipelines that connect to it.

**Patching responsibilities:** AWS patches the physical infrastructure and the managed Redshift service platform, including the operating system layer used by the service. The customer does not patch the underlying host OS or hypervisor, but remains responsible for patching SQL objects, client tools, connectors, ETL code, and any custom application components that interact with the warehouse. If custom software runs outside Redshift, that software follows the patching model of the service on which it runs.

## 🎯 Commonly Used With

- AWS Glue
- Amazon S3
- AWS Identity and Access Management
- Amazon QuickSight
- Amazon VPC

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    S["Data sources"]
    G["AWS Glue"]
    B["Amazon S3"]
    R["Amazon Redshift"]
    Q["Amazon QuickSight"]
    I["AWS Identity and Access Management"]
    N["Amazon VPC"]
    S --> G
    G --> B
    B --> R
    I --> R
    N --> R
    R --> Q
```

## 💡 Top 5 Features

- Columnar storage is optimized for analytical queries across large datasets.
- SQL support lets analysts use familiar query patterns for reporting and dashboards.
- Managed warehousing reduces the need to operate database servers and storage systems.
- Data can be loaded from common AWS data sources and queried from a central warehouse.
- Access control integrates with AWS identity and network controls for governed analytics.

## ✅ Top 5 Use Cases

- A retail company centralizes sales, inventory, and customer data to run daily reporting and trend analysis.
- A bank stores transaction history in a warehouse for compliance reporting and risk analysis.
- A media team queries advertising and subscription data to produce management dashboards.
- A logistics organisation combines shipment and fleet data for operational reporting and planning.
- A technology team uses a shared warehouse for BI queries without running its own database servers.

## 🏗 Architecture Placement

Amazon Redshift sits in the analytics layer of an AWS architecture and is typically populated from data lakes, ETL or ELT pipelines, and application data sources. BI tools, SQL clients, and reporting applications query it directly, while access is commonly governed with IAM and network controls in a VPC. It can also work alongside Amazon S3 for staged or lake-based data and Amazon QuickSight for visualisation.

## 🌍 5 Real-World Examples

- A finance team loads monthly ledger and billing data into Amazon Redshift for management reporting and audit queries.
- A healthcare analytics team stores de-identified clinical and operational data in Amazon Redshift for reporting and research analysis.
- A retailer combines point-of-sale and e-commerce data in Amazon Redshift to support sales dashboards and inventory planning.
- A telecommunications team uses Amazon Redshift to analyse usage and churn data for customer reporting.
- A public sector team queries operational records in Amazon Redshift to create controlled reporting for internal stakeholders.

## 🎓 AWS Exam Clues

- The requirement mentions a data warehouse for analytical SQL queries rather than transactional application writes.
- The workload needs centralised reporting across large historical datasets from multiple sources.
- The scenario describes BI dashboards, ad hoc analytics, or business reporting on structured data.
- The question focuses on managed warehousing instead of running your own database server on EC2.
- The clue mentions loading data from S3 or ETL tools before running analytics queries.

## 📝 Quick Revision

> Amazon Redshift is a managed data warehouse for SQL analytics, reporting, and BI over large datasets. Use it when you need centralised analytical queries rather than transactional application processing. Remember that AWS manages the service platform, while the customer manages data, access, schemas, queries, and cost drivers such as storage and query usage.

## 🏷 Keywords

`data warehouse` • `SQL analytics` • `columnar storage` • `BI reporting` • `ETL` • `ELT` • `data lake` • `query workload` • `managed service` • `schema` • `dashboards` • `Amazon Redshift Serverless`
