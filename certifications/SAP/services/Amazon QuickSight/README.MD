# Amazon QuickSight

`Amazon QuickSight is a managed, cloud-native business intelligence and data visualization service that provides interactive dashboards, ad-hoc analysis, and reporting. It operates as a serverless service that connects to a variety of data sources and can use an in-memory engine for accelerated queries. In an AWS architecture it sits above data stores and query engines to deliver visualizations to end users and embedded applications.`

## 🗂 Resource Category

Analytics • Business Applications

## 🧠 Exam Memory Hook

> **Think: Serverless BI + AWS data connectors + embeddable dashboards = Amazon QuickSight**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and patches the underlying service platform, control plane, managed runtime, and the physical infrastructure that runs Amazon QuickSight, including the managed in-memory engine and APIs used to create and deliver dashboards. AWS secures the service infrastructure and provides the managed service interfaces, availability constructs, and built-in integrations with other AWS services. AWS maintains and updates the QuickSight service software and managed runtime according to its service lifecycle.

**Customer responsibilities:** The customer configures data sources, credentials, IAM permissions, analyses, dashboards, embedding integration, row-level security rules, and any content lifecycle processes. The customer is responsible for securing data at rest and in transit on the data sources they own, managing user access and authentication, monitoring usage and billing, and maintaining the data schemas, queries, and business logic that produce visualizations.

**Patching responsibilities:** AWS patches the physical infrastructure, hypervisor where applicable, the managed runtime, and the QuickSight service platform. The customer is responsible for patching and maintaining any data source infrastructure they control, including guest operating systems, database engines, libraries, and applications; customer-managed applications and dependencies used to integrate with QuickSight must also be patched by the customer.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Users"]
    APP["Web application"]
    QS["Amazon QuickSight"]
    S3["Amazon S3"]
    RED["Amazon Redshift"]
    ATH["Amazon Athena"]
    U --> APP
    APP --> QS
    S3 --> QS
    RED --> QS
    ATH --> QS
```

## 💡 Top 5 Features

- Serverless, fully managed BI service that removes the need to manage underlying visualization infrastructure.
- Interactive dashboards and visualizations with support for ad-hoc exploration and filtering.
- SPICE in-memory calculation engine for accelerated query performance and complex aggregations.
- Embedding APIs that allow dashboards to be integrated into web applications and portals.
- Built-in ML-powered capabilities for insights such as anomaly detection and basic forecasting.

## ✅ Top 5 Use Cases

- Operational business dashboards that aggregate metrics from data lakes and data warehouses for executive and operational users.
- Self-service analytics for analysts to build ad-hoc reports on data exposed through Athena, Redshift, or S3.
- Embedded analytics within SaaS or internal web applications to provide customers or internal users with interactive reports.
- Ad-hoc exploration and rapid visualization of large datasets using SPICE to reduce repeated queries against source systems.
- Scheduled reporting and alerting that delivers periodic snapshot reports or threshold-based notifications to stakeholders.

## 🏗 Architecture Placement

Amazon QuickSight is a regional, account-level BI layer that sits above data stores and query engines; it receives queries or reads data from sources such as S3, Redshift, Athena, and external connectors. End users access QuickSight directly or through embedded dashboards in applications, and it can cache data in its in-memory engine to reduce repeated source queries. QuickSight relies on IAM and data-source credentials to access and secure source data, and it integrates with other AWS services for data cataloguing and ETL when configured.

## 🎯 Commonly Used With

```
- Amazon S3
- Amazon Redshift
- Amazon Athena
- AWS Glue
- AWS Identity and Access Management
```

## 🌍 5 Real-World Examples

- A retail operations team uses QuickSight dashboards fed from a data lake on S3 and Athena to monitor daily sales and inventory levels for rapid operational decisions.
- A financial services group builds interactive risk and compliance reports sourced from Redshift to enable analysts to explore transaction trends and supporting drill-downs.
- A healthcare provider uses QuickSight to deliver operational dashboards showing appointment volumes and resource utilization to administrative staff for capacity planning.
- A telecommunications operations center embeds QuickSight visualizations into an internal portal to provide network performance and incident dashboards to engineers.
- An education institution delivers enrollment and course performance dashboards to faculty by connecting student records in a managed data warehouse to QuickSight.

## 🎓 AWS Exam Clues

- Choose QuickSight when a managed, serverless BI solution is required that integrates directly with AWS data services and supports embedding.
- Consider SPICE when you need to reduce query load on source systems for interactive, repeated dashboard use.
- Customer is responsible for data access controls, IAM policies, and securing the underlying data sources accessed by QuickSight.
- QuickSight is suitable when you prefer a managed visualization service rather than deploying and operating a self-hosted BI stack.
- Evaluate network access and data transfer patterns when connecting QuickSight to VPC-restricted data sources or on-premises databases.

## 📝 Quick Revision

> Amazon QuickSight is a managed, serverless BI and visualization service for creating interactive dashboards and embedded analytics from AWS and external data sources. Use it when you want a managed visualization layer with optional in-memory acceleration; plan for data access controls, IAM configuration, and the operational impact of source queries and caching.

## 🏷 Keywords

`Serverless BI` • `SPICE` • `Dashboard embedding` • `Ad-hoc analysis` • `Data source connectors` • `Scheduled reports` • `ML insights` • `Anomaly detection` • `Row-level security` • `Enterprise edition` • `Session-based access` • `Interactive visualizations`
