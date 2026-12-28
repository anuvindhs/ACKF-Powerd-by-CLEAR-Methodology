# Amazon QuickSight

`Amazon QuickSight is a serverless business intelligence and data visualization service. It helps users build dashboards and visual reports from data stored in AWS and other supported sources. It usually sits near the analytics layer, after data has been stored or prepared for reporting.`

## 🗂 Resource Category

Analytics

## 🧠 Exam Memory Hook

> **Think: dashboarding and business intelligence from many data sources = Amazon QuickSight**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and secures the underlying QuickSight service platform, including the managed infrastructure that runs the service and the control plane used to create and share analyses, dashboards, datasets, and related resources. AWS maintains and patches the service platform and the supporting AWS infrastructure. AWS also provides the managed connectivity and service features that let QuickSight access supported data sources, while the customer configures access permissions, data sources, and content permissions.

**Customer responsibilities:** The customer configures data sources, datasets, analysis content, dashboard sharing, and access control using AWS Identity and Access Management and QuickSight permissions. The customer remains responsible for securing the underlying data, choosing who can view or edit content, preparing or governing the data, and monitoring usage and governance requirements. If source data or network access needs maintenance, the customer manages those parts of the architecture.

**Patching responsibilities:** AWS patches the physical infrastructure and the managed QuickSight service platform. There is no customer-managed guest operating system, hypervisor, or runtime for QuickSight itself. The customer is responsible for patching any source systems, custom data preparation components, applications that publish data into QuickSight, and any customer-managed infrastructure used outside the service.

## 🎯 Commonly Used With

- Amazon S3
- Amazon Redshift
- AWS Identity and Access Management
- AWS Lake Formation
- Amazon Athena

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Business user"]
    A["Amazon QuickSight"]
    S3["Amazon S3"]
    ATH["Amazon Athena"]
    RS["Amazon Redshift"]
    IAM["AWS Identity and Access Management"]
    U --> A
    A --> S3
    A --> ATH
    A --> RS
    A --> IAM
```

## 💡 Top 5 Features

- Creates interactive dashboards for visualising business data without managing servers.
- Connects to supported AWS and external data sources so users can analyse data from multiple systems.
- Supports datasets and analyses that can be shared with other users through permissions.
- Provides built-in visualisations so non-technical users can explore data in a browser.
- Runs as a managed service, so the customer does not manage the underlying analytics servers.

## ✅ Top 5 Use Cases

- Building executive dashboards from cloud data warehouses and data lakes for recurring reporting.
- Giving finance teams a self-service view of spending, revenue, or operational data across systems.
- Publishing operational dashboards for managers who need near-real-time business visibility from prepared data.
- Sharing controlled analytics views with business users without giving them direct database access.
- Presenting customer or sales metrics in a browser-based report for distributed teams.

## 🏗 Architecture Placement

Amazon QuickSight is typically at the presentation layer of an analytics architecture. It receives data from prepared datasets, query services, or data warehouses such as Amazon S3, Amazon Athena, and Amazon Redshift, and users access it through a browser. It can also rely on AWS Identity and Access Management for access control and permissions.

## 🌍 5 Real-World Examples

- A retail reporting team uses Amazon QuickSight to display store sales and inventory trends from warehouse data.
- A bank shares branch performance dashboards with managers while keeping direct database access restricted.
- A healthcare operations team reviews appointment and throughput reports through browser-based dashboards.
- A logistics team visualises shipment delays and regional fulfilment metrics from analysed data sources.
- A software company publishes product usage dashboards for internal teams that need consistent reporting.

## 🎓 AWS Exam Clues

- The question is about dashboards, charts, and business intelligence rather than storing or querying raw data.
- Users need browser-based reporting without managing analytics servers or desktop reporting tools.
- The service reads from data sources such as data lakes or data warehouses and presents visual reports.
- Access control and dashboard sharing matter because different viewers may need different permissions.
- The focus is on analysis and presentation of data, not on primary storage or ETL processing.

## 📝 Quick Revision

> Amazon QuickSight is a managed business intelligence service for building dashboards and visual reports from data sources such as Amazon S3, Amazon Athena, and Amazon Redshift. Use it when users need browser-based analytics without operating reporting servers. Remember that the customer controls access to the data and dashboards, and charges are driven by usage and the QuickSight pricing model rather than by running customer-managed servers.

## 🏷 Keywords

`business intelligence` • `dashboards` • `data visualisation` • `analysis` • `datasets` • `SPICE` • `Athena` • `Redshift` • `S3` • `IAM` • `shared dashboards` • `managed service`
