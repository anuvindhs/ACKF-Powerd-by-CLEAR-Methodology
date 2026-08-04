# AWS Cost and Usage Report

`AWS Cost and Usage Report produces detailed, line-item billing and usage reports and delivers them to an Amazon S3 destination on a scheduled basis. It operates by generating configurable reports (account-level or organization-level) that can be output in CSV or Parquet and consumed by analytics tools. It fits in architectures as the authoritative source of AWS billing and usage data for FinOps, chargeback, and analytics workflows.`

## 🗂 Resource Category

Management and Governance • Analytics

## 🧠 Exam Memory Hook

> **Think: "Detailed billing + S3 delivery + analytics = AWS Cost and Usage Report"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and maintains the Cost and Usage Report service platform, the delivery pipeline that writes report files to customer-specified Amazon S3 buckets, the reporting generation infrastructure, and the service control plane. AWS secures and patches the underlying physical infrastructure and the managed service runtime used to generate and deliver reports. AWS provides the mechanisms to produce manifests and formatted output but does not operate or access customer S3 buckets beyond report delivery unless configured by the customer.

**Customer responsibilities:** The customer configures report definitions (granularity, content, format, delivery location, and whether organisation-level reports are enabled), configures and secures the destination Amazon S3 bucket (permissions, encryption, lifecycle), grants appropriate IAM permissions for report delivery and consumers, and configures downstream processing (Glue, Athena, Redshift or third-party tools). The customer is responsible for monitoring report delivery, managing retention, processing and analysing the data, and securing any analytics environments that consume the reports.

**Patching responsibilities:** AWS patches and maintains the physical infrastructure and the managed reporting platform used to generate and deliver Cost and Usage Reports. Patching of hypervisors or guest operating systems is performed by AWS where those layers are part of AWS infrastructure; there is no guest OS or runtime for customers to patch in the CUR service itself. The customer patches and maintains any applications, analytics engines, ETL code, container images, or compute resources they run to process or query the delivered reports.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    ACCT["AWS account billing"]
    CUR["AWS Cost and Usage Report"]
    S3["Amazon S3 (report bucket)"]
    GLUE["AWS Glue Data Catalog"]
    ATH["Amazon Athena"]
    ACCT --> CUR
    CUR --> S3
    S3 --> GLUE
    GLUE --> ATH
```

## 💡 Top 5 Features

- Scheduled delivery of detailed, line-item billing and usage files to an Amazon S3 destination.
- Supports multiple output formats, including CSV and Parquet, to enable downstream analytics.
- Can produce account-level or organization-level reports depending on configuration.
- Includes manifest files to describe delivered report objects and enable reliable ingestion.
- Configurable report content and granularity to include billing line items and usage dimensions.

## ✅ Top 5 Use Cases

- Provide source data for FinOps and chargeback systems that allocate AWS costs to teams or projects.
- Feed Amazon Athena or Redshift for ad hoc and historical cost and usage analytics using Parquet or CSV files stored in S3.
- Supply detailed billing data to third-party cost management and invoicing platforms via S3 ingestion.
- Validate tagging and cost allocation by correlating resource identifiers and cost line-items with application metadata.
- Retain authoritative historical billing records for audit, compliance, or internal reporting requirements.

## 🏗 Architecture Placement

AWS Cost and Usage Report is configured at the account or organization level in the AWS Billing console and writes output files to an Amazon S3 bucket chosen by the customer. It is typically invoked by the AWS billing control plane on a schedule and is consumed by analytics and ETL services such as AWS Glue and Amazon Athena or by third-party tools. The delivered reports act as the primary source of record for downstream cost analytics and chargeback workflows.

## 🎯 Commonly Used With

```
- Amazon S3
- AWS Glue
- Amazon Athena
- AWS Cost Explorer
- AWS Identity and Access Management
```

## 🌍 5 Real-World Examples

- A bank configures organization-level reports to aggregate multi-account billing data into a central S3 bucket for regulatory cost reporting and internal finance reconciliation.
- A retail company delivers CUR files in Parquet to S3 and uses Amazon Athena to analyse campaign-related infrastructure costs for marketing attribution.
- A healthcare provider stores detailed CUR output in S3 and ingests it into a data warehouse to support billing audits and internal cost governance.
- A telecommunications provider uses CUR at the account level to supply line-item usage data into a third-party chargeback system for internal billing across business units.
- An educational institution uses CUR to track cloud spending per research project and produces monthly chargeback reports from Athena queries.

## 🎓 AWS Exam Clues

- Choose CUR when you need line-item, scheduled billing data delivered to Amazon S3 for analytics or archival.
- If you require organization-level aggregation across multiple accounts, enable the organization-level report option in CUR configuration.
- Select Parquet output when you plan to run analytics with Athena or Glue to reduce downstream query processing overhead.
- Remember to secure and set bucket policies on the destination S3 bucket because CUR delivers report files directly there.
- Use CUR together with Glue Data Catalog and Athena for SQL-based cost analysis rather than expecting CUR to provide query capabilities itself.

## 📝 Quick Revision

> AWS Cost and Usage Report delivers detailed, line-item billing and usage files to an S3 bucket on a scheduled basis and supports CSV and Parquet formats. Use it when you need authoritative billing data for FinOps, analytics, or chargeback; ensure you configure S3 security, retention, and downstream processing responsibly.

## 🏷 Keywords

`line-item billing` • `manifest file` • `CSV` • `Parquet` • `Amazon S3` • `AWS Organizations` • `hourly granularity` • `daily granularity` • `Cost Allocation Tags` • `Amazon Athena` • `AWS Glue` • `chargeback reporting`
