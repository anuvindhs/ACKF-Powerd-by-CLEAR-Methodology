# AWS Glue

`AWS Glue is a managed serverless data integration and extract-transform-load (ETL) service. It discovers, catalogs, transforms, and moves data between data stores for analytics and applications. It typically sits between raw data sources and analytics or data warehouse services on AWS.`

## 🗂 Resource Category

Analytics • Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Serverless managed ETL and data catalog for analytics pipelines = AWS Glue"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and patches the underlying infrastructure for AWS Glue, including compute fleets used for Glue jobs, crawlers, and development endpoints. AWS manages the Glue control plane, job orchestration engine, Data Catalog service backend, and integrated serverless Spark runtime environments. AWS secures the AWS-managed infrastructure and service endpoints and maintains the managed runtimes and service components according to AWS policies.

**Customer responsibilities:** The customer designs and writes ETL code or uses visual jobs, defines jobs and workflows, configures crawlers, and manages databases and tables within the Glue Data Catalog. The customer configures IAM roles and policies, network access, encryption settings, data locations in data stores such as Amazon S3 or Amazon Redshift, and security settings such as connection credentials and secrets. The customer monitors job runs, crawler runs, errors, data quality, and performance, and is responsible for securing data sources and targets and for integrating Glue with broader monitoring and incident response processes.

**Patching responsibilities:** AWS patches physical servers, storage, networking, and the managed Glue service components, including control plane and managed runtimes like serverless Spark. There is no customer-managed operating system layer for Glue jobs using the standard serverless models, so customers do not patch OS or Glue runtime binaries. Customers remain responsible for updating their ETL scripts, libraries they package with jobs or use via custom images where supported, connection drivers they manage, and downstream applications or data stores. If customers integrate Glue with self-managed compute or databases, they patch those external systems separately.

## 🎯 Commonly Used With

- Amazon S3
- Amazon Redshift
- Amazon Athena
- AWS Lake Formation
- Amazon CloudWatch

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    SRC1["Operational DB (e.g., Amazon RDS)"]
    SRC2["Application logs in Amazon S3"]
    SRC3["Third-party data in Amazon S3"]
    CRAWL["AWS Glue crawler"]
    CATALOG["AWS Glue Data Catalog"]
    JOBS["AWS Glue ETL jobs"]
    LAKE["Amazon S3 (data lake)"]
    WAREHOUSE["Amazon Redshift"]
    QUERY["Amazon Athena"]
    BI["BI / analytics tools"]

    SRC1 --> CRAWL
    SRC2 --> CRAWL
    SRC3 --> CRAWL
    CRAWL --> CATALOG

    SRC1 --> JOBS
    SRC2 --> JOBS
    SRC3 --> JOBS

    JOBS --> LAKE
    JOBS --> WAREHOUSE

    CATALOG --> QUERY
    LAKE --> QUERY
    WAREHOUSE --> BI
    QUERY --> BI
```

## 💡 Top 5 Features

- Serverless ETL jobs allow you to run extract-transform-load workloads without managing servers, reducing operational overhead for batch and streaming data processing.
- Glue Data Catalog provides a central metadata store for table schemas and partitions that can be shared by services like Amazon Athena and Amazon Redshift Spectrum.
- Crawlers can scan data in supported sources and infer schema and partitions, helping automate catalog creation and updates for evolving datasets.
- Visual ETL job authoring supports building transformations in a low-code interface, which helps teams who prefer configuration over writing Spark code directly.
- Workflows and job triggers support orchestrating multi-step data pipelines, enabling dependency-based execution and scheduling of ETL processes.

## ✅ Top 5 Use Cases

- Building nightly ETL pipelines that transform raw application logs in Amazon S3 into partitioned, query-optimized data for analytics in Amazon Athena under a batch processing window.
- Loading data from transactional databases into Amazon Redshift on a schedule to support business intelligence reporting while handling schema evolution and basic transformations.
- Creating a central data catalog for a data lake so multiple analytics services can consistently discover and query datasets with shared schema definitions.
- Transforming semi-structured data such as JSON clickstream events into columnar formats in an S3 data lake to meet performance and cost constraints for ad-hoc queries.
- Orchestrating multi-step data preparation workflows that join data from several sources and write cleaned, curated datasets for machine learning feature stores.

## 🏗 Architecture Placement

AWS Glue typically sits in the data integration layer between source systems such as databases, SaaS exports, and S3 buckets, and target systems such as S3 data lakes, data warehouses, and analytics engines. Data sources feed Glue jobs and crawlers, which read data, infer or use defined schemas, transform it, and write the results to destinations like Amazon S3 or Amazon Redshift. The Glue Data Catalog is used as a central metadata service that other analytics services query to discover tables and schema. Glue is regional, and data transfer patterns, network configuration, and security controls must be designed per region and per data source or destination.

## 🌍 5 Real-World Examples

- A retail company uses AWS Glue jobs to clean and join point-of-sale transactions and e-commerce events into a unified S3-based data lake, improving downstream sales analytics.
- A healthcare provider runs AWS Glue workflows to de-identify and normalize clinical data from multiple systems before loading it into an analytics environment for reporting and research.
- A financial services organization uses the Glue Data Catalog and crawlers to maintain schemas over a growing set of regulatory reports stored in Amazon S3, simplifying compliance queries.
- A media streaming platform uses AWS Glue to convert raw streaming logs into partitioned Parquet files in S3 so data teams can run interactive analysis using Amazon Athena.
- A logistics company schedules AWS Glue jobs to aggregate shipment, sensor, and route data into a curated Redshift warehouse, enabling performance dashboards for operations teams.

## 🎓 AWS Exam Clues

- Requirement mentions serverless managed ETL or data integration with minimal infrastructure management for analytics workloads, suggesting AWS Glue over running ETL on Amazon EC2.
- Scenario highlights a central metadata catalog shared by Athena and Redshift Spectrum, which points to the AWS Glue Data Catalog.
- Need to automatically discover schema and partitions for files in S3 for query engines is a strong indicator of Glue crawlers and the Glue Data Catalog.
- Design requires orchestrated, dependency-aware data processing steps across multiple ETL jobs in a data pipeline, which aligns with Glue workflows and triggers.
- Question contrasts running custom ETL on managed compute versus using a managed data integration service, and the focus is on data prep for analytics rather than general-purpose compute, favoring AWS Glue.

## 📝 Quick Revision

> AWS Glue is a managed serverless data integration and ETL service that discovers, catalogs, transforms, and moves data for analytics and data lakes. Use it when you need managed ETL, a shared metadata catalog, and integration with services like Amazon S3, Athena, and Redshift. Consider job runtime duration, data volume, and the number of crawlers and catalog objects as key cost and performance drivers.

## 🏷 Keywords

`serverless ETL` • `data integration` • `Glue Data Catalog` • `crawlers` • `Spark jobs` • `data lake pipelines` • `schema discovery` • `Athena integration` • `Redshift integration` • `workflows and triggers` • `metadata catalog` • `batch data processing`
