# AWS Data Exchange

`A managed service that provides a catalog and subscription model for third-party and private data products, enabling publishers to publish datasets and subscribers to discover and subscribe. It operates as a control plane for listing, entitlement, and delivery of data assets, typically delivering dataset files to subscriber-managed Amazon S3 buckets. It fits in architectures where organisations procure, distribute, or monetize data and integrate delivered datasets into S3-based analytics or processing pipelines.`

## 🗂 Resource Category

Business Applications • Analytics

## 🧠 Exam Memory Hook

> **Think: "Third-party data procurement + S3 delivery + subscription controls = AWS Data Exchange"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and maintains the AWS Data Exchange control plane, APIs, console, catalog infrastructure, metadata indexing, and the service runtime that manages listings, subscriptions, and entitlements. AWS secures the underlying service infrastructure and is responsible for patching and maintaining the managed service platform and its availability. AWS does not manage customer data stored in subscriber or publisher Amazon S3 buckets except where AWS owns the storage infrastructure.

**Customer responsibilities:** Publishers are responsible for preparing and uploading dataset assets, defining product metadata, pricing (when applicable), and revisions; subscribers are responsible for subscribing, configuring the destination S3 bucket, setting IAM permissions, and processing or storing received data. Customers must configure access controls, encryption (including any customer-managed KMS keys), lifecycle policies, data format handling, monitoring, and any downstream processing or analytics. Customers are responsible for ensuring data compliance, data quality, and any contractual terms with data providers.

**Patching responsibilities:** AWS patches and maintains the physical infrastructure and the AWS Data Exchange managed service platform and control plane. Customers patch and maintain any guest operating systems, runtimes, libraries, dependencies, and applications running in their own accounts (for example on Amazon EC2, containers, or serverless functions) that consume or process delivered data. If customers use other managed services to process received data, patching responsibilities follow those services' models.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    PUBLISHER["Data provider (publisher)"]
    ADE["AWS Data Exchange"]
    SUBS3["Amazon S3 (subscriber bucket)"]
    IAM["AWS Identity and Access Management"]
    LAMBDA["AWS Lambda (processing)"]
    GLUE["AWS Glue (catalog/ETL)"]
    PUBLISHER --> ADE
    ADE --> SUBS3
    ADE --> IAM
    SUBS3 --> LAMBDA
    LAMBDA --> GLUE
```

## 💡 Top 5 Features

- Managed catalog for publishing and discovering data products with descriptive metadata.
- Subscription and entitlement controls that manage who can access a data product.
- Delivery of data assets to subscriber-managed Amazon S3 buckets as the primary distribution mechanism.
- Support for assets and revisions so publishers can deliver dataset updates to subscribers.
- Programmatic APIs and console operations for automating product lifecycle and subscription workflows.

## ✅ Top 5 Use Cases

- Procure third-party datasets and deliver assets into an S3-based data lake for downstream analytics.
- Publish and monetize datasets as a provider using a managed marketplace-style catalog and subscription model.
- Enrich machine learning training pipelines by subscribing to curated data products and ingesting them into processing workflows.
- Acquire reference or market data for downstream reconciliation, risk models, or reporting by delivering files to subscriber S3.
- Automate data ingestion pipelines by delivering product revisions to S3 and triggering downstream processing using S3 events or Lambda.

## 🏗 Architecture Placement

AWS Data Exchange sits between data publishers and subscribers as a managed control plane and catalog; publishers push or register assets with the service and subscribers request entitlements and configure delivery to their S3 buckets. Requests originate from publisher or subscriber accounts via the console or APIs, and delivered assets land in subscriber-managed Amazon S3 where normal data processing and analytics services consume them. Access and encryption are typically governed by IAM and KMS in the subscriber account.

## 🎯 Commonly Used With

```
- Amazon S3
- AWS Identity and Access Management
- AWS Key Management Service
- AWS Lambda
- AWS Glue
```

## 🌍 5 Real-World Examples

- A retail analytics team subscribes to third-party demographic datasets and ingests them into S3 to join with sales data for segmentation analysis.
- A financial services firm subscribes to market reference data delivered to S3 to feed reconciliation and risk calculation pipelines.
- A healthcare analytics vendor publishes de-identified claims datasets to AWS Data Exchange so customers can subscribe and integrate them into their data lakes.
- A telecommunications operator subscribes to mobility and geospatial datasets and imports them into S3 for network planning analytics.
- An advertising technology platform uses subscription-based audience datasets delivered to S3 to enrich targeting and ETL workflows.

## 🎓 AWS Exam Clues

- Used when you need a managed catalog and subscription/entitlement model for third-party or private datasets.
- Choose when data delivery to subscriber-owned Amazon S3 is an acceptable distribution method for consuming datasets.
- Consider IAM and KMS configuration since subscribers control access and encryption for delivered data in their account.
- Not intended to replace direct data sharing solutions inside AWS accounts; it addresses marketplace-style distribution and procurement.
- APIs and programmatic operations are available, so evaluate automation requirements for product lifecycle and ingestion workflows.

## 📝 Quick Revision

> AWS Data Exchange is a managed catalog and subscription service for publishing and consuming third-party or private datasets, delivering assets to subscriber S3 buckets. Use it when you need marketplace-style distribution and entitlement control; consider IAM/KMS access, data format compatibility, and downstream processing automation when designing production pipelines.

## 🏷 Keywords

`data products` • `data assets` • `subscriptions` • `entitlements` • `data delivery` • `Amazon S3 delivery` • `catalog` • `dataset revisions` • `publisher` • `subscriber` • `marketplace` • `APIs`
