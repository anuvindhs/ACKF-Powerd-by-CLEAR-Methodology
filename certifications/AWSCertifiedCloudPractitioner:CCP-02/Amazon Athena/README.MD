# Amazon Athena

`Amazon Athena is an interactive query service that lets you use standard SQL to query data stored in Amazon S3. It fits in the analytics layer of an AWS architecture and is commonly used for ad hoc analysis without loading data into a separate database. AWS manages the underlying service platform while you manage the data, permissions, and queries.`

## 🗂 Resource Category

Analytics • Storage

## 🧠 Exam Memory Hook

> **Think: SQL queries on data in Amazon S3 = Amazon Athena**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and patches the Athena service platform, including the managed query execution environment and the infrastructure used to run queries. AWS also maintains the service control plane, availability of the managed components, and the underlying physical infrastructure that supports the service. The customer does not manage servers for Athena; instead, AWS handles the platform needed to submit and run queries against supported data sources.

**Customer responsibilities:** The customer configures access permissions, data locations, query workgroups, output settings, and encryption options where applicable. The customer remains responsible for the data stored in Amazon S3, the structure of the files being queried, query design, cost awareness from query volume and scanned data, and monitoring query usage and results. The customer also secures IAM access, the source data, and any dependent resources used to store query results.

**Patching responsibilities:** AWS patches the physical infrastructure and the managed Athena service platform. There is no customer-managed guest operating system, hypervisor, or runtime to patch for Athena because it is a serverless query service. The customer is responsible for patching any applications, scripts, connectors, or data-producing systems that they operate outside Athena, as well as the data formats and dependencies they manage in their own environment.

## 🎯 Commonly Used With

- Amazon S3
- AWS Identity and Access Management
- AWS Glue
- Amazon QuickSight
- Amazon CloudWatch

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Analyst"]
    Q["SQL query"]
    A["Amazon Athena"]
    S["Amazon S3"]
    G["AWS Glue Data Catalog"]
    R["Amazon QuickSight"]
    U --> Q
    Q --> A
    A --> S
    A --> G
    A --> R
```

## 💡 Top 5 Features

- Runs SQL queries directly against data stored in Amazon S3 without loading it into a database first.
- Uses a serverless model so there are no servers to provision or manage for query execution.
- Supports standard SQL, which makes it familiar for users who already know relational querying.
- Can integrate with the AWS Glue Data Catalog to discover table metadata for queryable datasets.
- Supports workgroups to help organise queries and manage query execution settings by team or workload.

## ✅ Top 5 Use Cases

- Ad hoc analysis of business reports stored in Amazon S3 without building a data warehouse first.
- Exploring log files in S3 to answer operational questions from support or security teams.
- Querying CSV, JSON, or Parquet data in a data lake for finance or business reporting.
- Creating SQL-based datasets for visualization tools that read results from Athena queries.
- Running occasional investigations on large files in S3 without moving the data into another analytics store.

## 🏗 Architecture Placement

Amazon Athena sits in the analytics layer and is usually queried by analysts, BI tools, or applications that need SQL access to data in Amazon S3. It typically reads metadata from the AWS Glue Data Catalog and writes query results back to S3, with access controlled by IAM. It does not sit in front of application traffic; it sits behind SQL requests from users or tools that need to analyse stored data.

## 🌍 5 Real-World Examples

- A retail reporting team queries daily sales files in Amazon S3 to produce inventory and revenue dashboards without loading the data into a database.
- A financial services analyst runs SQL on transaction exports stored in S3 to investigate account activity for audit preparation.
- A healthcare data team queries de-identified records in S3 to support internal analysis while keeping the raw files in place.
- A telecommunications operations team analyses network logs in S3 to investigate incidents without building a separate log warehouse.
- A government reporting team uses SQL on archived documents in S3 to prepare recurring compliance extracts.

## 🎓 AWS Exam Clues

- The requirement mentions querying data in Amazon S3 with SQL rather than storing it in a database first.
- The service is described as serverless and used for ad hoc analysis or exploration.
- The question points to a data lake style architecture rather than a traditional data warehouse engine you manage.
- The answer should fit a use case where you pay for queries rather than managing database servers.
- The scenario involves analysts or BI tools reading files directly from S3 with permissions controlled by IAM.

## 📝 Quick Revision

> Amazon Athena is a serverless SQL query service for data stored in Amazon S3. Use it for ad hoc analytics, data-lake querying, and simple reporting when you do not want to manage database servers. Remember that AWS manages the platform, while the customer controls access, data layout, and query usage that drives charges.

## 🏷 Keywords

`serverless SQL` • `Amazon S3 data lake` • `ad hoc queries` • `AWS Glue Data Catalog` • `workgroup` • `query results` • `data lake analytics` • `IAM permissions` • `schema on read` • `CSV` • `Parquet` • `analytics`
