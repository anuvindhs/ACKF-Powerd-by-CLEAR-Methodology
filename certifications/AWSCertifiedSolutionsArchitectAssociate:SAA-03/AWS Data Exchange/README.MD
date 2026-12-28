# AWS Data Exchange

`AWS Data Exchange is a managed service to publish, find, subscribe to, and license third-party and internal data products in the cloud. It streamlines secure delivery of data from providers to subscribers into AWS analytics and storage services. It fits as a data sourcing and distribution layer before analytics, machine learning, or application workloads consume the data.`

## 🗂 Resource Category

Analytics • Migration and Transfer

## 🧠 Exam Memory Hook

> **Think: Curated third-party or internal datasets delivered into AWS analytics pipelines = AWS Data Exchange**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and secures the AWS Data Exchange control plane, including catalog, subscription, entitlements, and data delivery workflows. AWS manages and patches the underlying infrastructure, service APIs, console, and integrations that move entitled data from providers to subscribers. AWS enforces licensing and entitlement constraints at the service layer according to product configuration.

**Customer responsibilities:** Data providers define data products, pricing models, licenses, revision schedules, and which underlying data sources to expose. Providers remain responsible for the accuracy, quality, and compliance of published data and for securing the upstream datasets in services such as Amazon S3 or Amazon Redshift. Subscribers choose which data products to subscribe to, manage IAM permissions, control how and where subscribed data lands (for example into S3 or Redshift), and design downstream analytics, security controls, and monitoring.

**Patching responsibilities:** AWS patches the physical hosts, networking, storage, and managed AWS Data Exchange service components. For data stored in integrated services such as Amazon S3 or Amazon Redshift, AWS patches the underlying managed infrastructure, while customers configure bucket, table, or cluster settings. Customers are responsible for patching any compute or applications that process exchanged data, such as Amazon EC2 instances, container images, or application code, including their operating systems, libraries, and dependencies as applicable. There is no customer-managed operating system inside AWS Data Exchange itself.

## 🎯 Commonly Used With

- Amazon S3
- Amazon Redshift
- AWS Lake Formation
- AWS Glue
- Amazon Athena

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    P["Data provider AWS account"]
    ADE["AWS Data Exchange"]
    CAT["Data product catalog"]
    SUB["Subscriber AWS account"]
    S3["Amazon S3 (landing bucket)"]
    RS["Amazon Redshift (analytics cluster)"]
    GLUE["AWS Glue (ETL jobs)"]
    ATH["Amazon Athena (query)"]

    P --> ADE
    ADE --> CAT
    SUB --> CAT
    CAT --> ADE
    ADE --> S3
    ADE --> RS
    S3 --> GLUE
    GLUE --> RS
    S3 --> ATH
```

## 💡 Top 5 Features

- Enables data providers to publish data products with defined licenses, pricing, and revision history, addressing the need for controlled commercial data sharing.
- Supports subscribers discovering and subscribing to third-party and internal data products through a central catalog, reducing custom data onboarding work.
- Delivers entitled data directly into AWS services such as Amazon S3 or Amazon Redshift, simplifying integration with existing analytics pipelines.
- Manages entitlements and access to subscribed data products at the service level, helping enforce who can access which datasets across accounts.
- Supports revision-based updates so subscribers can receive updated datasets on an ongoing basis without rebuilding ingestion flows from scratch.

## ✅ Top 5 Use Cases

- An analytics team needs external market or demographic data regularly delivered into Amazon S3 to combine with internal data for business intelligence workloads.
- A financial institution wants to monetize proprietary indices by safely distributing them to subscribers’ AWS accounts without building a custom delivery platform.
- A data engineering team wants a governed way to share curated datasets between separate business-unit AWS accounts without manual file transfers.
- A retail company wants to consume up-to-date location or weather datasets into Amazon Redshift for demand forecasting models without managing separate ingestion code.
- A healthcare organization needs to subscribe to de-identified healthcare or research datasets with clear licensing terms and receive them into a governed data lake.

## 🏗 Architecture Placement

AWS Data Exchange sits in the data sourcing layer, between data providers and subscriber accounts, controlling catalog, entitlement, and delivery of datasets. Providers typically back their products with data in services such as Amazon S3 or Amazon Redshift, and subscribers configure destinations in their own accounts. Downstream, analytics services, ETL pipelines, and machine learning workloads read from these destinations. Its main failure boundaries relate to catalog availability, entitlement enforcement, and connectivity to underlying storage destinations rather than application serving paths.

## 🌍 5 Real-World Examples

- A bank subscribes to macroeconomic indicators via AWS Data Exchange and lands them in Amazon S3, enabling risk models to run without building separate ingestion feeds.
- A media company publishes anonymized viewing metrics as a paid data product, allowing partners to subscribe through AWS Data Exchange instead of custom APIs.
- A logistics provider subscribes to high-quality location and traffic datasets and delivers them to Amazon Redshift for route optimization analysis.
- A healthcare research team uses AWS Data Exchange to subscribe to de-identified clinical datasets and lands them into a governed S3 data lake for compliant analysis.
- A retailer shares standardized product catalog data with external partners via AWS Data Exchange so partners can integrate updates directly into their AWS analytics stacks.

## 🎓 AWS Exam Clues

- Requirement mentions subscribing to curated third-party datasets directly into Amazon S3 or Amazon Redshift without building ingestion infrastructure.
- Scenario emphasizes monetizing proprietary datasets to external customers with managed entitlements and licensing controls.
- Question describes internal data sharing between AWS accounts using cataloged data products with revision tracking rather than ad hoc file transfer.
- Workload needs external data regularly updated and integrated into an AWS-based data lake or warehouse with minimal custom ETL for ingestion.
- Design asks for a governed way to control who can access which datasets while using existing analytics tools like Amazon Athena or Amazon Redshift.

## 📝 Quick Revision

> AWS Data Exchange is used to publish, discover, and subscribe to third-party and internal data products delivered into AWS analytics and storage services. Choose it when you need governed, catalog-driven data sharing or monetization instead of building custom delivery pipelines. Consider entitlement configuration, data destinations, and how updates and revisions propagate into your downstream analytics architecture.

## 🏷 Keywords

`Data marketplace` • `Third-party data` • `Data products` • `Entitlements` • `Licensing` • `Revisions` • `Data subscriptions` • `S3 delivery` • `Redshift delivery` • `Cross-account data sharing` • `Data catalog` • `External datasets`
