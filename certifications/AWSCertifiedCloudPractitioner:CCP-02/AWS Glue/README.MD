# AWS Glue

`AWS Glue is a serverless data integration service used to discover, prepare, catalog, and move data for analytics. It commonly sits between data sources and services such as Amazon S3, Amazon Redshift, and analytics tools. You use it to automate ETL work without managing servers.`

## 🗂 Resource Category

Analytics • Management and Governance

## 🧠 Exam Memory Hook

> **Think: serverless ETL and data catalog for analytics = AWS Glue**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates the Glue service platform, including the managed control plane and underlying infrastructure needed to run jobs, crawlers, and the data catalog service. AWS secures and maintains the service infrastructure and patches the managed platform components that support the service. AWS also operates the runtime environment that runs customer Glue jobs according to the chosen Glue version and job type, but it does not manage customer data, permissions, job logic, or source and target systems.

**Customer responsibilities:** The customer configures data sources, destinations, IAM permissions, networking access, job definitions, crawlers, schemas, transforms, schedules, and monitoring. The customer is responsible for securing data, governing access, validating mappings, and maintaining ETL scripts, job logic, and any dependencies packaged with the job. The customer also manages source data quality and downstream data design choices.

**Patching responsibilities:** AWS patches the physical infrastructure and the managed Glue service platform. There is no customer-managed guest operating system for standard Glue jobs, so the customer does not patch the service host OS. The customer patches any code, scripts, libraries, or dependencies included in their ETL jobs, and patches application logic that uses Glue APIs; if custom compute is used alongside Glue, that external environment remains separately managed.

## 🎯 Commonly Used With

- Amazon S3
- AWS Identity and Access Management
- Amazon Athena
- Amazon Redshift
- Amazon EventBridge

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    S["Data sources"]
    G["AWS Glue"]
    C["AWS Glue Data Catalog"]
    S3["Amazon S3"]
    A["Amazon Athena"]
    R["Amazon Redshift"]
    S --> G
    G --> C
    G --> S3
    C --> A
    S3 --> R
```

## 💡 Top 5 Features

- Managed ETL jobs let you transform data without provisioning servers.
- Glue crawlers can inspect data stores and infer schemas for cataloging.
- The Glue Data Catalog stores metadata that analytics tools can query.
- Job scheduling and orchestration support repeatable data pipeline execution.
- Versioned Glue runtimes support running ETL code in a managed service environment.

## ✅ Top 5 Use Cases

- Build an ETL pipeline that extracts files from Amazon S3, transforms them, and loads curated data back into Amazon S3 or a warehouse.
- Automatically discover table metadata in data lakes so analysts can query data without manual catalog updates.
- Prepare and cleanse raw operational data before loading it into Amazon Redshift for reporting.
- Convert semi-structured log data into queryable tables for Amazon Athena and other analytics tools.
- Coordinate recurring batch data preparation tasks as part of a reporting pipeline.

## 🏗 Architecture Placement

AWS Glue sits in the data integration layer of an analytics architecture. It typically receives data from Amazon S3, databases, or streaming sources, then writes transformed data to Amazon S3, Amazon Redshift, or another analytics store. Its Data Catalog can be read by services such as Amazon Athena and used by other data processing services for schema metadata.

## 🌍 5 Real-World Examples

- A retail team uses AWS Glue to standardise product and sales files before analysts query them in Amazon Athena.
- A bank uses Glue crawlers to catalog new transaction data landing in Amazon S3 for compliance reporting.
- A healthcare organisation uses Glue to transform lab feeds into structured datasets for downstream analytics.
- A logistics team uses Glue jobs to combine shipment events from multiple systems into a reporting dataset.
- A software company uses Glue to prepare application logs for investigation and dashboarding in an analytics lake.

## 🎓 AWS Exam Clues

- The question mentions serverless ETL or data preparation without managing servers.
- The scenario refers to crawling data sources and building a central metadata catalog.
- The service is used to move or transform data before analytics rather than to query it directly.
- The wording suggests schema discovery for data lakes, especially with Amazon S3.
- The answer usually involves data integration, not application hosting or database storage.

## 📝 Quick Revision

> AWS Glue is a serverless service for ETL, schema discovery, and the Glue Data Catalog. Use it when you need to prepare and catalogue data for analytics without managing servers; access control is handled with IAM, and charges are driven by the Glue resources you run and use.

## 🏷 Keywords

`ETL` • `Data catalog` • `Crawler` • `Schema discovery` • `Serverless` • `Data lake` • `Job bookmark` • `Transform` • `Glue Data Catalog` • `Spark` • `PySpark` • `IAM`
