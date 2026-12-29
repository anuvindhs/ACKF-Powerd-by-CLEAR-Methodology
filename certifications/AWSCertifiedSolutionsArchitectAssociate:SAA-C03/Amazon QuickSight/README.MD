# Amazon QuickSight

`Amazon QuickSight is a fully managed business intelligence (BI) and dashboard service on AWS. It connects to AWS and external data sources to create interactive dashboards, visualizations, and reports. It is typically used as the presentation and analytics layer on top of data in services such as Amazon S3, Amazon RDS, and Amazon Redshift.`

## 🗂 Resource Category

Analytics • Business Applications

## 🧠 Exam Memory Hook

> **Think: "Interactive dashboards + AWS-native BI over many data sources = Amazon QuickSight"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and secures the QuickSight service platform, including the control plane, managed query layer, and visualization engine. AWS manages the underlying physical infrastructure, networking, storage for managed artifacts, and the service software stack that runs QuickSight. AWS applies patches and updates to the QuickSight service, its runtimes, and managed components to keep the platform available and current.

**Customer responsibilities:** The customer configures QuickSight accounts, users, groups, namespaces, and permissions, including integration with AWS Identity and Access Management or external identity providers. The customer defines data sources and datasets, manages data access permissions, designs dashboards, analyses, and visuals, and controls who can view or modify them. The customer is responsible for securing and governing the underlying data in services such as Amazon S3, Amazon RDS, and Amazon Redshift, setting encryption options where configurable, and monitoring usage, access patterns, and compliance according to their requirements.

**Patching responsibilities:** AWS patches the physical infrastructure, operating systems, service runtimes, and the QuickSight application code that provides BI capabilities. The customer does not manage guest operating systems or containers for the QuickSight service itself but remains responsible for patching any databases, data processing jobs, or applications that feed data into QuickSight. The customer also maintains and updates any client-side code that embeds QuickSight dashboards, as well as any libraries or applications that call QuickSight APIs or integrate it into custom solutions.

## 🎯 Commonly Used With

- Amazon S3
- Amazon Redshift
- Amazon RDS
- AWS Glue
- AWS Identity and Access Management

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Business user"]
    Q["Amazon QuickSight"]
    S3["Amazon S3 (data lake)"]
    RS["Amazon Redshift (data warehouse)"]
    RDS["Amazon RDS (operational DB)"]
    GL["AWS Glue (ETL)"]

    U --> Q
    Q --> S3
    Q --> RS
    Q --> RDS
    GL --> S3
    GL --> RS
```

## 💡 Top 5 Features

- Provides interactive dashboards and visualizations that can be shared securely with users to answer business questions over AWS and external data sources.
- Supports direct queries to underlying data sources or use of imported data (SPICE in-memory engine) to improve interactive performance depending on workload patterns.
- Integrates with AWS data services such as Amazon S3, Amazon Redshift, and Amazon RDS to analyse data without moving it to a separate BI platform.
- Offers API and embedding capabilities so dashboards and visuals can be integrated into internal portals or external applications with fine-grained access control.
- Supports row-level and object-level security on datasets so different users see only the data they are authorised to view, helping meet data governance requirements.

## ✅ Top 5 Use Cases

- Providing product, finance, or operations teams with dashboards over data stored in Amazon Redshift and Amazon S3 so they can track KPIs without building a custom UI.
- Enabling executives to view near-real-time metrics from an application database in Amazon RDS with direct-query dashboards where pre-aggregation is not practical.
- Exposing embedded analytics inside a customer-facing web application, where QuickSight handles visualisation while the application manages authentication and context.
- Allowing a data team to quickly explore data in a new data lake on Amazon S3 to validate ingestion pipelines and identify quality issues without custom reporting code.
- Giving distributed business units governed access to a shared dataset with row-level security so each unit can self-serve reports only on its own data.

## 🏗 Architecture Placement

Amazon QuickSight sits in the analytics and presentation layer, consuming data from sources such as Amazon S3, Amazon Redshift, Amazon RDS, and other supported systems. Business users or applications send requests to QuickSight through the console, embedded dashboards, or APIs to render visuals and dashboards. QuickSight in turn connects to the configured data sources, either querying them directly or reading from imported in-memory datasets, and returns visual results to the user. It does not store primary application data; it reads from and complements existing data storage and processing services.

## 🌍 5 Real-World Examples

- A retail company builds sales performance dashboards in Amazon QuickSight on top of Amazon Redshift so store managers can monitor daily revenue and inventory trends.
- A healthcare analytics team uses Amazon QuickSight to visualise de-identified patient outcome data stored in Amazon S3, improving visibility into care effectiveness.
- A media streaming provider embeds Amazon QuickSight dashboards into an internal operations portal to show real-time streaming session metrics pulled from Amazon RDS.
- A financial services risk team connects Amazon QuickSight to curated risk data in Amazon S3 and Amazon Redshift to analyse exposure without giving analysts direct database access.
- An education platform uses Amazon QuickSight to provide instructors with dashboards on student engagement metrics stored in Amazon RDS and processed into a data lake on Amazon S3.

## 🎓 AWS Exam Clues

- Requirement for AWS-native business intelligence dashboards with minimal infrastructure management points strongly to Amazon QuickSight rather than running BI software on Amazon EC2.
- Scenario describing embedded interactive dashboards in a web or SaaS application with fine-grained viewer access commonly indicates Amazon QuickSight embedding features.
- When the question emphasises analysing data from multiple AWS analytics services (for example Amazon S3, Amazon Redshift, and Amazon RDS) in one BI tool, Amazon QuickSight is a likely fit.
- If the priority is interactive reports for business users on existing AWS data instead of building a custom analytics UI or exporting data, Amazon QuickSight is a strong candidate.
- When IAM integration, row-level security, and sharing governed dashboards to many users are highlighted together, this often indicates Amazon QuickSight is being referenced.

## 📝 Quick Revision

> Amazon QuickSight is AWS’s managed business intelligence service for building dashboards and interactive analytics over data in AWS and other sources. Use it when you need visual reporting and self-service analytics without managing BI infrastructure. Consider how it connects to your data sources, how security and row-level access are configured, and whether to use direct queries or imported data for performance and cost.

## 🏷 Keywords

`BI dashboards` • `Interactive visualizations` • `SPICE in-memory` • `Embedded analytics` • `Row-level security` • `AWS data sources` • `Data lake reporting` • `Redshift reporting` • `Business intelligence` • `Self-service analytics` • `Identity integration` • `Managed BI platform`
